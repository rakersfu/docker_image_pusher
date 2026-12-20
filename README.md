# docker_image_pusher

把一批上游镜像（Docker Hub / ghcr.io / quay.io …）同步到阿里云镜像仓库（ACR）。

工作流名：`push_to_aliyun`（文件名以仓库内实际为准），触发方式 `workflow_dispatch`，镜像清单在 `images.txt`。

---

## 0. 先看这里：验证状态

本文所有结论都标注了可信度，请按标记判断：

| 标记 | 含义 |
|---|---|
| ✅ 已验证 | 在真实 runner 上跑过，有日志 |
| ⚠️ 待验证 | 按代码逻辑应该可行，但**没有实跑过** |
| ❌ 已验证不可行 | 实跑失败过，**不要再试** |

| 内容 | 状态 |
|---|---|
| 方案 A：`pull --platform` → `tag` → `push --platform` → `rmi` | ✅ 跑通 |
| 磁盘处理：移除 `maximize-build-space` + 删预装工具链 | ✅ 有效，释放约 23G |
| 方案 B：`docker buildx imagetools` | ❌ 被阿里云拒绝，不可用 |
| `images.txt` 同一镜像写多行 `--platform` 拿多架构 | ⚠️ 逻辑成立，未实跑 |
| 单 tag 多架构（`docker manifest create`） | ⚠️ 未实跑 |
| 重名检测 / 平台前缀 tag 命名 | ⚠️ 代码沿用，只有「单镜像无前缀」这条路径被实跑验证过 |

**一句话结论：现在能用的是方案 A；方案 B 在本仓库已被证伪，仅作历史记录保留。**

---

## 目录

- [1. 背景：为什么不用 maximize-build-space](#1-背景为什么不用-maximize-build-space)
- [2. images.txt 格式](#2-imagestxt-格式)
- [3. 必填 Secrets](#3-必填-secrets)
- [4. Tag 命名规则](#4-tag-命名规则)
- [5. 方案 A：pull / tag / push（✅ 唯一可用方案）](#5-方案-apull--tag--push-唯一可用方案)
- [6. 方案 B：buildx imagetools（❌ 已验证不可用）](#6-方案-bbuildx-imagetools-已验证不可用)
- [7. 多架构需求怎么处理](#7-多架构需求怎么处理)
- [8. 常见问题排查](#8-常见问题排查)
- [9. 明确无效的做法（别再试）](#9-明确无效的做法别再试)
- [10. 维护记录](#10-维护记录)

---

## 1. 背景：为什么不用 maximize-build-space

早期工作流用 `easimon/maximize-build-space@master` 想「扩容」，结果反复把根分区写满。原因已查实：

- GitHub 托管 `ubuntu-latest` 只有**一块 150G NVMe**，根分区就是唯一数据盘：

  ```text
  nvme0n1        150G disk
  ├─nvme0n1p1  148.9G ext4   /          ← 唯一数据盘 = 根分区
  ├─nvme0n1p13  1023M ext4   /boot
  └─nvme0n1p15   106M vfat   /boot/efi
  ```

  ```text
  /dev/root  ext4  145G  59G  86G  41%  /
  ```

- 该 action 的做法是在**根分区上创建 loop 文件**（`/pv.img` 105G + `/mnt/tmp-pv.img` 4G），再建 LVM 挂到 `/var/lib/docker`。机器没有第二块盘、`/mnt` 也在根分区上，这 109G 实际写在 `/` 里：

  ```text
  -rw-r--r-- 1 root root  4.0G  /mnt/tmp-pv.img
  -rw-r--r-- 1 root root  105G  /pv.img
  /dev/root  145G  145G  100M  100%  /
  ```

- `/var/lib/docker` 上那个 106G 的 `buildvg-buildlv` 是 loop 文件伪装出来的，不是真实扩容盘。

**结论：该 action 在单盘 runner 上只会加速爆盘，已彻底移除。**

其他已确认的环境事实：

- `Storage Driver: overlayfs`、`Docker Root Dir: /var/lib/docker` → 不走 containerd image store，**无需**给 `/var/lib/containerd` 做 bind mount。
- 根分区 inode 充裕（6%），爆盘与 inode 无关。
- runner 镜像预装 6 个镜像（约 3.7G，`ghcr.io/github/gh-aw-*`、`github-mcp-server` 等），方案 A 开头的 `docker system prune -af` 会清掉，属正常。

---

## 2. images.txt 格式

每行一个镜像，空行忽略，`#` 开头为注释。可选带 `--platform`。

```text
# 普通镜像
xiongli870110/mediawall:nas20261129
nginx:1.27-alpine

# 指定平台（会体现在 tag 前缀上）
mcr.microsoft.com/mssql/server:2022-latest --platform linux/amd64

# 注释掉的行不会处理
# redis:7.4

# 也兼容 digest 形式
# ghcr.io/foo/bar@sha256:xxxxx
```

- `--platform` 可写在镜像名前后，脚本用 `sed` 剥离后取第一个 token 作为镜像名。
- digest 形式会去掉 `@sha256:...` 再取名字和 tag。

---

## 3. 必填 Secrets

`Settings → Secrets and variables → Actions`：

| Secret | 说明 | 示例 |
|---|---|---|
| `ALIYUN_REGISTRY` | 仓库域名 | `registry.cn-hangzhou.aliyuncs.com` |
| `ALIYUN_NAME_SPACE` | 命名空间 | `my-namespace` |
| `ALIYUN_REGISTRY_USER` | 账号 | `xxx@yyy` |
| `ALIYUN_REGISTRY_PASSWORD` | 密码 / AccessKey 密码 | — |

目标地址：`$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/<tag>`。

---

## 4. Tag 命名规则

```bash
new_image="$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/$platform_prefix$name_space_prefix$image_name_tag"
```

两条**前缀**规则，可叠加：

1. **重名检测**：不同 namespace 下出现**同名镜像**（比较镜像名，不含 tag）时，给所有同名镜像加 `namespace_` 前缀。
2. **平台前缀**：写了 `--platform linux/arm64` → 前缀 `linux_arm64_`（`/` 换成 `_`）。

| images.txt 行 | 目标 tag |
|---|---|
| `nginx:1.27-alpine` | `<ns>/nginx:1.27-alpine` ✅ 实跑验证过同形态 |
| `nginx:1.27-alpine --platform linux/amd64` | `<ns>/linux_amd64_nginx:1.27-alpine` ⚠️ 未实跑 |
| `foo/redis:7` + `bar/redis:7` | `<ns>/foo_redis:7`、`<ns>/bar_redis:7` ⚠️ 未实跑 |

⚠️ 前缀**拼在 tag 名之前**，`name` 部分会变，消费端拉取时要按这个规则写。

---

## 5. 方案 A：pull / tag / push（✅ 唯一可用方案）

### 5.1 原理

正常拉镜像到本地 Docker，改 tag 后推走，**每处理完一个立即 `rmi` + prune**，同一时刻只占一个镜像的空间。删掉预装工具链后根分区可用约 109G。

### 5.2 步骤顺序

```text
1. Report disk before prep            # df -hT / 与 inode
2. Remove unused preinstalled toolchains
   ├─ /usr/share/dotnet、/usr/local/lib/android、/opt/ghc
   ├─ /usr/local/swift、/usr/local/share/boost、/opt/hostedtoolcache/CodeQL
   └─ apt clean                        # 实测释放约 23G（59G → 36G）
3. Guard root disk usage              # 起始使用率 ≥90% 直接 fail
4. Prepare docker workspace           # docker system prune -af --volumes
5. Checkout Code
6. Build and push image Aliyun
   ├─ 第 1 轮：扫 images.txt，检测同名不同 namespace
   └─ 第 2 轮：逐行 pull --platform → tag → push --platform → rmi → 打印 df / docker system df
7. Check root disk usage at the end
8. Final disk report
```

### 5.3 关键环境变量

| 变量 | 默认 | 作用 |
|---|---|---|
| `DISK_LOW_WATER_MARK_GB` | `10` | 每个镜像处理前检查 `/` 剩余；低于该值先 prune 再拉 |
| `ROOT_DISK_USAGE_GUARD` | `90` | 开始前根分区使用率上限，超了直接 abort |
| `ROOT_DISK_USAGE_THRESHOLD` | `90` | 结束时的检查阈值 |
| `ROOT_DISK_USAGE_ACTION` | `fail` | 结束时超阈值的行为（`fail` / `warn`） |

> 监控对象是 **`/`**，不是 `/var/lib/docker`——后者在旧方案里是假扩容盘。

### 5.4 push 为什么必须带 `--platform`

```bash
push_platform=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$new_image")
docker image push --platform "$push_platform" "$new_image"
```

上游镜像多用 buildx 构建，index 里带 attestation manifest（config mediaType 为 `application/vnd.oci.empty.v1+json`），**阿里云会直接 403 拒收**。显式指定单一平台只推该平台 image manifest，不碰 index 也不碰 attestation，绕开该限制。

**代价**：一个 tag 只能落一个架构。要多架构见[第 7 节](#7-多架构需求怎么处理)。

### 5.5 实测数据（✅ 2026-12）

```text
开始          /dev/root  145G  59G  86G  41% /
删工具链后    /dev/root  145G  36G 109G  25% /
单镜像跑完    /dev/root  145G  33G 113G  23% /
inode        1072483 → 552494
```

单镜像 `xiongli870110/mediawall:nas20261129` 全程无压力，日志以 `All images processed successfully.` 结束。

---

## 6. 方案 B：buildx imagetools（❌ 已验证不可用）

> **本节仅作失败记录，防止后人重复踩坑。不要启用。**

### 6.1 原设想

`docker buildx imagetools create` 是纯 registry 操作，理论上直接搬 manifest，本地零磁盘占用，还能保留全平台。

### 6.2 实际结果（❌ 实跑失败）

```text
#1 copying sha256:0de27b0d…  ← 真实平台 manifest（方案 A 推上去的同一 digest）
#1 copying sha256:5436280…   ← 上游 buildx 留下的 attestation manifest
ERROR: failed commit on ref "manifest-sha256:5436280…"
        unexpected status from PUT … : 403 Forbidden
        denied: unknown manifest class for application/vnd.oci.empty.v1+json
```

`auto` 模式按设计降级为「只复制真实平台」后，**仍然失败**，报的是同一个 ref、同一个错误：

```text
Whole-index copy rejected, retrying with real platforms only...
ERROR: … 403 Forbidden
denied: unknown manifest class for application/vnd.oci.empty.v1+json
=== Result manifest … === ERROR: …: not found
```

### 6.3 原因

- `application/vnd.oci.empty.v1+json` 是 buildkit attestation 的「空 config」media type，**本 ACR 实例不支持**，见到就 403。
- `docker buildx imagetools create` **没有剔除 attestation 的开关**。只要源镜像带 provenance/sbom（buildx 默认开），无论整体复制 index 还是按平台 digest 复制，attestation 都会被一起 PUT。
- 因此这不是参数问题、也不是脚本 bug，是**服务端 + 工具组合的死路**，无法靠调参绕过。

### 6.4 移除原因总结

| 项 | 结果 |
|---|---|
| 整体 index 复制 | ❌ 403 |
| 平台过滤后重建 index | ❌ 403（attestation 仍被上传） |
| 换 `COPY_MODE` | ❌ 三档全部无效 |
| 磁盘占用 | 确实接近零，但推不上去没有意义 |

已从仓库移除该工作流。**方案 A 是当前唯一可用路径。**

---

## 7. 多架构需求怎么处理

方案 A 一个 tag 只能落一个架构，ACR 又不接受 attestation，所以「单 tag 多架构」没有轻松解法。两个方向：

### 7.1 分 tag 存放（⚠️ 待验证）

`docker pull --platform linux/arm64` 在 amd64 runner 上**只下载、不解压、不需要 qemu**，`push --platform linux/arm64` 也合法。所以在 `images.txt` 里同一个镜像写两行：

```text
xiongli870110/mediawall:nas20261129 --platform linux/amd64
xiongli870110/mediawall:nas20261129 --platform linux/arm64
```

按脚本逻辑应产出两个互不覆盖的 tag：

```text
<ns>/linux_amd64_mediawall:nas20261129
<ns>/linux_arm64_mediawall:nas20261129
```

- **优点**：零代码改动，磁盘仍是一次一个镜像。
- **注意**：写之前确认上游真有该架构，否则 pull 会报 `no matching manifest for linux/arm64`。
- **状态**：⚠️ 逻辑成立但未实跑，第一次用时请盯日志里 `Source / Target` 两行是否如预期。

### 7.2 单 tag 多架构（⚠️ 待验证，较脏）

用 `docker manifest` 手动拼一个 manifest list——它只推 manifest list，不涉及 attestation：

```bash
SRC="xiongli870110/mediawall:nas20261129"
DST="$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/mediawall:nas20261129"
parts=()

for p in linux/amd64 linux/arm64; do
  docker pull --platform "$p" "$SRC"
  tmp="${DST}-$(echo "$p" | tr '/' '-')"
  docker tag "$SRC" "$tmp"
  docker push "$tmp"
  docker rmi "$SRC" "$tmp" >/dev/null 2>&1 || true
  parts+=("$tmp")
done

docker manifest create "$DST" "${parts[@]}"
docker manifest push --purge "$DST"
```

已知缺陷：

- 临时 tag（`…-linux-amd64` 这类）会**残留在阿里云仓库里**，需要手动或走 API 删除，比 7.1 脏。
- `docker manifest create` 要求目标仓库已有对应 blob（上面已 push，满足）。
- **状态**：⚠️ 未实跑，若采用请先单镜像试验。

---

## 8. 常见问题排查

### 8.1 根分区 100%，或出现 `/pv.img`

确认 YAML 里没有 `maximize-build-space`：

```bash
grep -rn "maximize-build-space" .github/workflows/   # 应无输出
```

### 8.2 `Guard root disk usage` 直接 abort（≥90%）

托管 runner 本应干净，出现说明环境异常或有残留。先清一次：

```bash
docker system prune -af --volumes
df -hT /
```

### 8.3 报 `no space left on device`

- 单镜像解压后接近/超过 ~100G → 拆分 `images.txt` 分批跑。
- 或 `images.txt` 里有重复行导致反复拉取。

### 8.4 阿里云报 `unknown manifest class for application/vnd.oci.empty.v1+json`

- 用方案 A 的 `push --platform`（[5.4](#54-push-为什么必须带---platform)）即可，因为它不推 index。
- 如果你在用 `imagetools` / `buildx` / 任何基于 index 的方式：**放弃**，见[第 6 节](#6-方案-bbuildx-imagetools-已验证不可用)。

### 8.5 私有源 401 / Docker Hub 429

方案 A 只 `docker login` 了阿里云。私有源需额外登录：

```yaml
- name: Login source registry (optional)
  run: echo "${{ secrets.GHCR_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
```

### 8.6 `no matching manifest for linux/xxx`

上游没有该架构。先确认：

```bash
docker buildx imagetools inspect nginx:1.27-alpine   # 只读，不推，安全
```

注意 `imagetools inspect` **只读查看**是没问题的，出问题的只是 `create` 推送。

### 8.7 推上去发现只有 amd64

方案 A 的固有限制，按[第 7 节](#7-多架构需求怎么处理)处理。

---

## 9. 明确无效的做法（别再试）

以下手段在本仓库历史排查中**已验证无效**：

| ❌ 做法 | 原因 |
|---|---|
| 清理 `/tmp`、`/var/log`、`/home/runner/work` | 合计只有几百 MB，与爆盘无关 |
| 清 journal、apt cache、调 workspace 保留策略 | 同上，收益可忽略 |
| 给 `/var/lib/containerd` 做 bind mount | Storage Driver 是 `overlayfs`，不走 containerd image store |
| `easimon/maximize-build-space` | 单盘环境写 105G loop 文件，是爆盘根因 |
| 限制 runner 并发 / 申请专用 runner | 托管 runner 每次干净环境，问题不在这里 |
| 怀疑多人共用同一台 runner | 无证据；`/home/runner/work` 只有 2.4M~3MB |
| `docker buildx imagetools create` 推送到本 ACR | 403，attestation 无法剔除，见[第 6 节](#6-方案-bbuildx-imagetools-已验证不可用) |

---

## 10. 维护记录

```text
2026-12  定位爆盘根因（单块 150G 盘 + maximize-build-space 的 loop 文件），移除该 action
2026-12  方案 A 跑通：41% → 25% → 23%，单镜像 mediawall:nas20261129 成功
2026-12  尝试方案 B（buildx imagetools）：403 unknown manifest class，
         确认本 ACR 不支持 application/vnd.oci.empty.v1+json，方案 B 废弃
2026-12  重写 README，标注验证状态；临时诊断工作流 check_disk.yml 可删除
```

**维护原则**：新增任何推送方式前，先用单镜像实跑，并把「验证状态」同步更新到[第 0 节](#0-先看这里验证状态)的表里。没有实跑证据的写法不要写成「可用」。
