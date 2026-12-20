# docker_image_pusher

把一批上游镜像（Docker Hub / ghcr.io / quay.io …）同步到阿里云镜像仓库。

仓库里维护**两套可互换的工作流**，共用同一份 `images.txt`、同一套 tag 命名规则，产出结果在命名上完全一致，可以随时换着跑：

| 方案 | 工作流文件（示例） | 核心手段 | 磁盘占用 |
|---|---|---|---|
| **方案 A** | `push_to_aliyun.yml` | `docker pull` → `tag` → `push` → `rmi` | 峰值≈单镜像解压后大小 |
| **方案 B** | `push_to_aliyun_imagetools.yml` | `docker buildx imagetools create` | MB 级，层不落盘 |

> **快速选择**：想保留多架构镜像 → 用 B；B 被阿里云拒绝、或只想单平台 → 用 A。日常默认建议 B。

---

## 目录

- [1. 背景：为什么不用 maximize-build-space](#1-背景为什么不用-maximize-build-space)
- [2. images.txt 格式](#2-imagestxt-格式)
- [3. 必填 Secrets](#3-必填-secrets)
- [4. Tag 命名规则（两方案共用）](#4-tag-命名规则两方案共用)
- [5. 方案 A：pull / tag / push](#5-方案-apull--tag--push)
- [6. 方案 B：buildx imagetools](#6-方案-bbuildx-imagetools)
- [7. 两方案差异对比](#7-两方案差异对比)
- [8. 常见问题排查](#8-常见问题排查)
- [9. 明确无效的做法（别再试）](#9-明确无效的做法别再试)
- [10. 小结与维护记录](#10-小结与维护记录)

---

## 1. 背景：为什么不用 maximize-build-space

早期工作流使用 `easimon/maximize-build-space@master` 想「扩容」，结果反复把根分区写满失败。原因已查实：

- GitHub 托管 `ubuntu-latest` 只有**一块 150G NVMe**，根分区即唯一数据盘：

  ```text
  nvme0n1        150G disk
  ├─nvme0n1p1  148.9G ext4   /          ← 唯一数据盘 = 根分区
  ├─nvme0n1p13  1023M ext4   /boot
  ├─nvme0n1p15   106M vfat   /boot/efi
  ```

  ```text
  /dev/root  ext4  145G  59G  86G  41%  /
  ```

- 该 action 的做法是在**根分区上创建 loop 文件**（`/pv.img` 105G + `/mnt/tmp-pv.img` 4G），再基于它建 LVM 挂到 `/var/lib/docker`。因为机器没有第二块盘、`/mnt` 也在根分区上，这 109G 文件实际写在 `/` 里：

  ```text
  -rw-r--r-- 1 root root  4.0G  /mnt/tmp-pv.img
  -rw-r--r-- 1 root root  105G  /pv.img
  /dev/root  145G  145G  100M  100%  /
  ```

- `/var/lib/docker` 上那个 106G 的 `buildvg-buildlv` 是**loop 文件伪装出来的**，不是真实扩容盘。

**结论：该 action 在单盘 runner 上只会加速爆盘，已从两套方案中彻底移除。**

其他已确认的环境事实：

- `Storage Driver: overlayfs`、`Docker Root Dir: /var/lib/docker` → 不走 containerd image store，无需给 `/var/lib/containerd` 做 bind mount。
- runner 版本 `2.338.2`，自带 `docker buildx` 插件。
- 根分区 inode 充裕（6%），爆盘问题与 inode 无关。

---

## 2. images.txt 格式

每行一个镜像，空行忽略，`#` 开头为注释。可选带 `--platform`。

```text
# 普通镜像
xiongli870110/mediawall:nas20261129
nginx:1.27-alpine

# 指定平台（会体现在 tag 前缀上）
mcr.microsoft.com/mssql/server:2022-latest --platform linux/amd64
linuxserver/plex:latest --platform linux/arm64

# 注释掉的行不会处理
# redis:7.4

# 也兼容 digest 形式
# ghcr.io/foo/bar@sha256:xxxxx
```

- `--platform` 可写在镜像名前面或后面，脚本用 `sed` 剥离后再取第一个 token 作为镜像名。
- digest 形式会去掉 `@sha256:...` 部分再取名字和 tag。

---

## 3. 必填 Secrets

在 `Settings → Secrets and variables → Actions` 里配置：

| Secret | 说明 | 示例 |
|---|---|---|
| `ALIYUN_REGISTRY` | 仓库域名 | `registry.cn-hangzhou.aliyuncs.com` |
| `ALIYUN_NAME_SPACE` | 命名空间 | `my-namespace` |
| `ALIYUN_REGISTRY_USER` | 账号 | `xxx@yyy` |
| `ALIYUN_REGISTRY_PASSWORD` | 密码 / AccessKey 密码 | — |

最终目标地址为 `$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/<tag>`。

> 方案 B 只 `docker login` 阿里云。**如果源仓库私有**（ghcr 私有包等），需要额外登录源仓库，见 [8.5](#85-私有源-401--429)。

---

## 4. Tag 命名规则（两方案共用）

```bash
new_image="$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/$platform_prefix$name_space_prefix$image_name_tag"
```

两条规则，都是**前缀**形式、可叠加：

1. **重名检测**：不同 namespace 下出现**同名镜像**（比较镜像名，不含 tag）时，给所有同名镜像加 `namespace_` 前缀。
   - `foo/redis:7` 与 `bar/redis:7` 同时存在 → `foo_redis:7`、`bar_redis:7`
   - 只有一处出现 `redis` 时不加前缀，保持 `redis:7`
2. **平台前缀**：行内写了 `--platform linux/arm64` → 前缀 `linux_arm64_`（`/` 换成 `_`）。
   - `linuxserver/plex:latest --platform linux/arm64` → `<ns>/linux_arm64_plex:latest`

示例：

| images.txt 行 | 目标 tag |
|---|---|
| `nginx:1.27-alpine` | `<ns>/nginx:1.27-alpine` |
| `nginx:1.27-alpine --platform linux/amd64` | `<ns>/linux_amd64_nginx:1.27-alpine` |
| `foo/redis:7` + `bar/redis:7` | `<ns>/foo_redis:7`、`<ns>/bar_redis:7` |

⚠️ 前缀是**拼在 tag 名之前**的，所以 `name` 部分会变；消费端拉取时要按这个规则写。

---

## 5. 方案 A：pull / tag / push

### 5.1 原理

老老实实拉镜像到本地 Docker，改 tag 后推走，**每处理完一个立即 `rmi` + prune**，保证同一时刻只占一个镜像的空间。根分区 145G，删完预装工具链后可用约 109G，够绝大多数镜像。

### 5.2 步骤顺序

```text
1. Report disk before prep            # 打印 df -hT / 和 inode
2. Remove unused preinstalled toolchains
   ├─ 删 /usr/share/dotnet、/usr/local/lib/android、/opt/ghc
   ├─ 删 /usr/local/swift、/usr/local/share/boost、/opt/hostedtoolcache/CodeQL
   └─ apt clean                          # 实测释放 ≈23G（59G → 36G）
3. Guard root disk usage              # 起始使用率 ≥90% 直接 fail
4. Prepare docker workspace           # docker system prune -af --volumes
5. Checkout Code
6. Build and push image Aliyun
   ├─ 第 1 轮：扫 images.txt，检测同名不同 namespace
   └─ 第 2 轮：逐行 pull → tag → push → rmi → 打印 df / docker system df
7. Check root disk usage at the end
8. Final disk report
```

### 5.3 关键环境变量

| 变量 | 默认 | 作用 |
|---|---|---|
| `DISK_LOW_WATER_MARK_GB` | `10` | 每个镜像处理前检查 `/` 剩余；低于该值先 prune 再拉 |
| `ROOT_DISK_USAGE_GUARD` | `90` | 开始前的根分区使用率上限，超了直接 abort |
| `ROOT_DISK_USAGE_THRESHOLD` | `90` | 结束时的检查阈值 |
| `ROOT_DISK_USAGE_ACTION` | `fail` | 结束时超阈值的行为（`fail` / `warn`） |

> 监控对象是 **`/`**，不是 `/var/lib/docker`。后者在旧方案里是假扩容盘，已无意义。

### 5.4 push 的平台处理（重点）

```bash
push_platform=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$new_image")
docker image push --platform "$push_platform" "$new_image"
```

**为什么要加 `--platform`**：上游多用 buildx 构建，index 里带 `application/vnd.oci.empty.v1+json` 的 attestation manifest，阿里云会直接拒收。显式指定单一平台后只推那一个 manifest，绕开该错误。

**代价**：**多架构镜像只剩本地那一个架构（通常 `linux/amd64`）**，arm64 丢失。这是方案 A 的已知取舍，需要全平台就换方案 B。

### 5.5 实测参考（2026-12）

```text
开始            /dev/root  145G  59G  86G  41% /
删工具链后      /dev/root  145G  36G 109G  25% /
单镜像跑完      /dev/root  145G  33G 113G  23% /
inode          1072483 → 552494
```

单镜像 `xiongli870110/mediawall:nas20261129` 全程无压力，`All images processed successfully.`。

---

## 6. 方案 B：buildx imagetools

### 6.1 原理

`docker buildx imagetools` 是**纯 registry 操作**，不需要 buildkit builder、不需要 `docker pull`。它读源仓库的 manifest，直接把 manifest 和 blob 转发到目标仓库，层数据只在内存里流过，**不进本地 Docker 存储**。

```text
源 registry --(manifest/blobs 流式)--> runner 内存 --> 目标 registry
                                    ↑
                              不落盘、不进 /var/lib/docker
```

因此：

- 磁盘占用 MB 级，**不需要删工具链、不需要低水位 prune**；
- **默认保留全部平台**，比方案 A 更完整；
- 大镜像耗时与 A 接近（同样受带宽约束），但不会爆盘。

### 6.2 步骤顺序

```text
1. Checkout Code
2. Guard root disk usage              # 形式上的保护，防止环境异常
3. Build and push image Aliyun
   ├─ 安装 jq（缺失时）、确认 docker buildx 可用
   ├─ docker login 阿里云
   ├─ 第 1 轮：重名检测（逻辑与 A 完全相同）
   └─ 第 2 轮：逐行 imagetools create，处理完打印目标 manifest 摘要
4. Final disk report（always）
```

### 6.3 COPY_MODE 三档

| 值 | 行为 | 何时用 |
|---|---|---|
| `auto`（默认） | 先整体复制 index；被目标仓库拒绝时，自动退化为「只复制真实平台」重建 index | **推荐**，兼容性和完整性兼顾 |
| `index` | 只做整体 index 复制，一步 `imagetools create -t dst src` | 想最快、且确认 ACR 接受 OCI index |
| `platforms` | 逐个平台复制 + `--append` 重建 index，剔除 `unknown` / attestation 条目 | 目标仓库对 index 挑剔时 |

`platforms` 模式的实现要点：先用 jq 从 `imagetools inspect --raw` 里挑出真实平台

```bash
docker buildx imagetools inspect --raw "$src" \
  | jq -r '.manifests[]?
      | select(.platform != null and .platform.os != "unknown")
      | select((.annotations["vnd.docker.reference.type"] // "") != "attestation-manifest")
      | [ (.platform.os + "/" + .platform.architecture), .digest ] | @tsv'
```

再对每个 digest 执行 `create -t dst src@<digest>`（第一个）和 `create --append -t dst src@<digest>`（后续），得到一个**不含 attestation、不含 empty descriptor** 的干净 index。

### 6.4 `--platform` 行的处理

与方案 A 语义等价、结果等价，但**不落盘**：

| | 方案 A | 方案 B |
|---|---|---|
| 做法 | `docker pull --platform` → `tag` → `push --platform` | 从 index 里取出该平台的 manifest digest → `imagetools create -t dst src@<digest>` |
| 结果 | 单平台 tag | 单平台 tag |

判断平台命中用精确匹配 + variant 前缀匹配（`linux/arm64` 能命中 `linux/arm64/v8`）。

### 6.5 单人跑的注意点

- **不需要** `docker pull`，但源仓库必须能匿名访问，或已额外 `docker login`。
- tag 命名、重名检测与 A 完全一致，**两套可以混用、随时切换**。
- 需要 `docker buildx` ≥ 0.9（用到 `--append`）；runner 自带版本远高于此。
- **目标 tag 之前被 A 推过单平台镜像**时，现在改推 index 一般可覆盖；若 ACR 报冲突，删掉旧 tag 再跑。

---

## 7. 两方案差异对比

| 维度 | 方案 A（pull/tag/push） | 方案 B（imagetools） |
|---|---|---|
| 本地磁盘 | 峰值≈单镜像解压后大小 | MB 级，层不落盘 |
| 根分区依赖 | 需 ~109G 可用 | 几乎不依赖 |
| 多架构镜像 | ❌ 只剩 `linux/amd64` | ✅ 默认保留全部平台 |
| attestation 处理 | 靠 `push --platform` 规避 | `auto` 自动降级剔除 |
| 预装工具链 | 必须删（省 ~23G） | 不需要 |
| 低水位 prune | 有（`DISK_LOW_WATER_MARK_GB`） | 不需要 |
| 依赖 | docker daemon | docker buildx + jq |
| 速度 | pull + push 两遍 | 单向转发，通常更快 |
| 失败恢复 | 中途爆盘要先清空间 | 几乎没有空间相关失败 |
| 单镜像上限 | ~100G（可用空间硬上限） | 无实际限制 |
| tag 产出 | 见 [第 4 节](#4-tag-命名规则两方案共用) | **完全相同** |
| 适用场景 | 单架构为主、需精确控制单平台 | 多架构、大镜像、追求零磁盘风险 |

**共同点**：`images.txt` 格式、重名检测、tag 命名、Secrets、`/` 作为监控对象、`All images processed successfully.` 结束标志。

---

## 8. 常见问题排查

### 8.1 根分区 100%，或出现 `/pv.img`

说明又有东西在根分区写大文件。先确认 YAML 里**没有** `maximize-build-space`：

```bash
grep -rn "maximize-build-space" .github/workflows/   # 应该没有输出
```

### 8.2 `Guard root disk usage` 直接 abort（使用率 ≥90%）

理论上每台 runner 都是干净环境，出现这个说明环境异常或有残留。先手动清一次再重跑：

```bash
docker system prune -af --volumes
df -hT /
```

### 8.3 A 方案报 `no space left on device`

- 单镜像解压后接近或超过 ~100G → 分批跑 `images.txt`，或**改用方案 B**。
- 也可能是同一镜像多行重复拉取 → 检查 `images.txt` 是否重复。

### 8.4 阿里云报 `application/vnd.oci.empty.v1+json` / `manifest invalid`

- 方案 A：确认 push 用了 `--platform`（[5.4](#54-push-的平台处理重点)）。
- 方案 B：把 `COPY_MODE` 从 `index` 改成 `platforms`（或保持 `auto`）。
- 还不行：给该行加 `--platform linux/amd64`，强制走单平台复制路径。

### 8.5 私有源 401 / Docker Hub 429

脚本只登录了阿里云。私有源需额外登录：

```yaml
- name: Login source registry (optional)
  run: echo "${{ secrets.GHCR_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
```

Docker Hub 匿名拉取有速率限制，遇到 429 同理加一次 `docker login docker.io`。

### 8.6 `Platform 'xxx' not found in <image>`

上游确实没这个架构。先确认：

```bash
docker buildx imagetools inspect nginx:1.27-alpine
```

看输出的 `Platform:` 列表里有没有你要的那个（注意 `arm64` 常带 `/v8` 后缀，脚本已做前缀匹配）。

### 8.7 推上去发现只有 amd64，缺 arm64

方案 A 的固有限制（`push --platform` 单平台）。改用方案 B。

### 8.8 校验结果

查看目标镜像的实际平台：

```bash
docker buildx imagetools inspect registry.cn-hangzhou.aliyuncs.com/<ns>/<repo>:<tag>
```

工作流日志里也会在每个镜像后打印这一段摘要。

---

## 9. 明确无效的做法（别再试）

以下手段在本仓库的历史排查中**已验证无效**，不要再作为解决方案：

| ❌ 做法 | 原因 |
|---|---|
| 清理 `/tmp`、`/var/log`、`/home/runner/work` | 这几处合计只有几百 MB，与爆盘无关 |
| 清 journal、apt cache、调 workspace 保留策略 | 同上，收益可忽略 |
| 给 `/var/lib/containerd` 做 bind mount | Storage Driver 是 `overlayfs`，不走 containerd image store |
| `easimon/maximize-build-space` | 单盘环境会写 105G loop 文件，是爆盘根因 |
| 限制 runner 并发 / 申请专用 runner | 托管 runner 每次都是干净环境，问题不在这里 |
| 怀疑多人共用同一台 runner | 无证据；`/home/runner/work` 只有 2.4M~3MB |

---

## 10. 小结与维护记录

- 爆盘根因：单块 150G 盘 + `maximize-build-space` 的 loop 文件。
- 方案 A：删工具链腾 23G，逐镜像 pull/tag/push/rmi，单平台。
- 方案 B：imagetools 直接搬 manifest，零磁盘压力，保留全平台。
- 两者共用 `images.txt` 与 tag 规则，可随时切换。

```text
2026-12  定位根因（单盘 + loop 文件），方案 A 跑通：41% → 25% → 23%
2026-12  补充方案 B（buildx imagetools）作为零磁盘备选
```

临时诊断用的 `check_disk.yml`（只打印 `lsblk` / `df` / `docker info`）已无用，可以删除。
