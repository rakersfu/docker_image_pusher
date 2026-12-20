# docker_image_pusher

把一批上游镜像拉下来、重新打 tag、推到阿里云镜像仓库（ACR）。

工作流：`.github/workflows/push_to_aliyun.yml`，名称 `push_to_aliyun`，仅支持手动触发
（`workflow_dispatch`，`push:` 分支入口保持注释状态）。

---

## 0. 验证状态总表

> **原则：没有实跑日志支撑的能力，不得写成"可用"。** 本表三档：
> ✅ 已实测通过 ｜ ⚠️ 代码支持但未实跑 ｜ ❌ 已实测不可行

| 能力 | 状态 | 证据 |
|---|---|---|
| 普通行（不带 `--platform`）单架构推送 | ✅ | 单镜像 mediawall 首轮成功，`All images processed successfully.` |
| 同一镜像多行 `--platform` 拿多架构 | ✅ | deno 双平台；amd64 `f3cb2ed6f6bc…`、arm64 `b88a56d443b9…`，与上游平台 digest 一致 |
| ACR 接受 arm64 单平台 manifest | ✅ | 同上，两次 push 均 200，无 403 |
| 平台前缀写在 tag、一个镜像一个仓库 | ✅ | 两次 push 均指向同一仓库 `deno`，tag 为 `linux_amd64_latest` / `linux_arm64_latest` |
| `--platform=X`（等号写法） | ⚠️ | 解析已兼容，仍未实跑 |
| 同名镜像跨 namespace 给仓库名加前缀 | ⚠️ | 分支存在，从未触发 |
| `images.txt` 里写 `@sha256:` digest | ⚠️ | 命名解析已处理，未实跑 |
| 固定版本 tag（非 `latest`） | ⚠️ | 只跑过 `latest` |
| 单 tag 同时含 amd64+arm64 | ⚠️ | 未验证；候选方案见 §8.2 |
| 方案 B：`docker buildx imagetools create` | ❌ | ACR 403，见 §7 |
| `easimon/maximize-build-space` 扩容 | ❌ | 直接写满根分区，见 §9 |

---

## 1. 背景与硬约束

### 1.1 为什么需要"重新 tag"这一层

上游镜像（docker.io / ghcr.io 等）在国内拉取不稳定，本仓库的作用是：
**在 GitHub 托管 runner 上把镜像拉到境外侧网络可访问的位置，再推到 ACR，供国内消费。**

### 1.2 磁盘：只有一块盘

GitHub 托管的 `ubuntu-latest` 只有一块 150G NVMe，**根分区就是唯一数据盘**：

```text
nvme0n1        150G disk
├─nvme0n1p1  148.9G ext4   /          ← 唯一数据盘，LVM 后表现为 /dev/root 或 /dev/mapper/cow-root
├─nvme0n1p13  1023M ext4   /boot
├─nvme0n1p14     4M part
└─nvme0n1p15   106M vfat   /boot/efi
```

根分区挂载点名字会变（`/dev/root`、`/dev/mapper/cow-root` 都见过），
**不要按设备名写死判断，一律用 `df /`。**

### 1.3 Docker 存储

```text
Docker Root Dir: /var/lib/docker
Storage Driver: overlayfs
```

即经典 overlayfs image store，**不是 containerd image store**。
因此任何"给 `/var/lib/containerd` 做 bind mount"的思路都不适用，已废弃。

---

## 2. `images.txt`

每行一个镜像，逐行处理：

```text
# 注释行，忽略
denoland/deno:latest --platform linux/amd64
denoland/deno:latest --platform linux/arm64
```

规则：

- 空行忽略，`#` 开头为注释。
- `--platform` 可写在镜像**前面或后面**，也支持 `--platform=linux/arm64`。
- 不带 `--platform` 时，按 runner 本机架构（amd64）处理。
- 兼容 `image@sha256:...` 形式（此时 tag 段缺失，默认按 `latest` 命名）。
- **同一个镜像写两行、各带一个 `--platform`，就是"多架构"的实现方式**（见 §8.1）。

行的解析顺序：先摘掉 `--platform` 参数 → 取剩余部分第一个 token 作为镜像引用。

---

## 3. Secrets

| Secret | 说明 |
|---|---|
| `ALIYUN_REGISTRY` | 如 `registry.cn-hangzhou.aliyuncs.com` |
| `ALIYUN_NAME_SPACE` | ACR 命名空间，如 `rakerjx` |
| `ALIYUN_REGISTRY_USER` | 登录用户名 |
| `ALIYUN_REGISTRY_PASSWORD` | 登录密码 / 访问凭证 |

工作流内以 `env` 注入，登录用 `--password-stdin`，不落盘、不出现在日志。

---

## 4. 工作流结构

| # | 步骤 | 作用 |
|---|---|---|
| 1 | `Report disk before prep` | 记录起始 `df -hT` / `df -i` |
| 2 | `Remove unused preinstalled toolchains` | 删 dotnet / android / ghc / swift / boost / CodeQL，释放 ~23G |
| 3 | `Guard root disk usage` | 根分区 ≥90% 直接失败，避免拉到一半爆盘 |
| 4 | `Prepare docker workspace` | `docker system prune -af --volumes`，打印 Docker Root Dir 与占用 |
| 5 | `Checkout Code` | `actions/checkout@v4` |
| 6 | `Build and push image Aliyun` | 两轮循环：重名检测 → 逐行 pull/tag/push/rmi |
| 7 | `Check root disk usage at the end` | 结束时再判一次阈值 |
| 8 | `Final disk report` | 最终 `df` / `docker system df` |

环境变量：

| 变量 | 默认 | 含义 |
|---|---|---|
| `DISK_LOW_WATER_MARK_GB` | `10` | 剩余空间低于此值就 prune |
| `ROOT_DISK_USAGE_GUARD` | `90` | 开始前上限，超过即失败 |
| `ROOT_DISK_USAGE_THRESHOLD` | `90` | 结束后上限 |
| `ROOT_DISK_USAGE_ACTION` | `fail` | 超过阈值的动作（`fail` / `warn`） |

---

## 5. 仓库与 Tag 命名规则

**一个镜像 = 一个仓库；架构差异体现在 tag 上。**

```text
仓库：<namespace>_<镜像名>            （仅同名冲突时加 namespace 前缀）
tag ：<平台>_<原 tag>                 （平台里的 / 换成 _）
```

完整形式：

```text
$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE[/<namespace>_]<镜像名>:<平台>_<tag>
```

实例：

```text
registry.cn-hangzhou.aliyuncs.com/rakerjx/deno:linux_amd64_latest
registry.cn-hangzhou.aliyuncs.com/rakerjx/deno:linux_arm64_latest
```

ACR 控制台里表现为**一个仓库 `deno`、两个 tag**。

### 5.1 为什么前缀在 tag 上，而不是仓库名上

早期规则是把平台前缀拼进仓库名，结果：

```text
linux_amd64_deno:latest
linux_arm64_deno:latest
```

一个镜像产生两个仓库，N 个镜像 × 2 平台 = 2N 个仓库。后果：

- 公开/私有、访问控制、清理策略（lifecycle）要按仓库逐个设一遍；
- 仓库列表里镜像名被架构前缀淹没，难检索。

移到 tag 上之后：N 个镜像 = N 个仓库，权限与策略只需配一次。

> ⚠️ 该命名规则自 2026-12-20 起生效。更早推上去的 `linux_amd64_xxx` / `linux_arm64_xxx`
> 仓库不会被再次更新，**建议手动删除**，避免误拉旧 tag。

### 5.2 重名处理（`name_space_prefix`）

若 `images.txt` 中不同 namespace 下出现**同名镜像**（如 `a/redis:7` 与 `b/redis:7`），
第 1 轮检测会被标记为重名，第 2 轮给仓库名加 `<namespace>_` 前缀：

```text
rakerjx/a_redis:linux_amd64_7
rakerjx/b_redis:linux_amd64_7
```

> ⚠️ 此分支尚未实跑验证。

### 5.3 生产建议：用固定版本 tag

`latest` 是浮动 tag。若一个镜像写了多行 `--platform`，**每行都会独立 pull 一次**，
两次 pull 之间上游若跨了构建，两个架构就可能来自不同版本。
正式同步请写死版本：

```text
denoland/deno:2.4.1 --platform linux/amd64
denoland/deno:2.4.1 --platform linux/arm64
```

---

## 6. 方案 A：`docker pull --platform` + `docker push --platform` ✅

### 6.1 核心逻辑

```bash
docker pull "$image" --platform "$platform"      # 只拉单平台 image manifest
docker tag "$image" "$new_image"
docker image push --platform "$platform" "$new_image"
```

`--platform` 让 docker 只针对**指定的单个平台 manifest** 操作，**不碰 index，也就不会带上
buildx 产生的 attestation**。这正是能过 ACR 的原因——moby 自己会把这点打印出来：

```text
Info -> Using --platform pushes only the specified platform manifest of a multi-platform image index.
        Other components, like attestations, will not be included.
```

**代价：一个 tag 只能落一个架构。** 多架构走 §8.1。

### 6.2 push 平台判定

非本机架构的镜像，`docker image inspect` 拿到的 `.Os` / `.Architecture` 可能是**两个空值**，
直接拼出来就是 `"/"`，拿去 push 会报 `Invalid platform`。因此判定顺序是：

1. 行内显式 `--platform` → **以它为准**；
2. 否则用本地镜像真实平台（`{{.Os}}/{{.Architecture}}`）；
3. 两者都拿不到 → 直接报错退出。

同时对"显式平台"做一致性校验：若 inspect 得到的平台与行内声明不符，报错退出，
**防止把 amd64 的内容静默推成 arm64 的 tag**。

```bash
detected=$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$new_image" 2>/dev/null || true)
if [ "$detected" = "/" ]; then
    detected=""
fi

if [ -n "$platform" ]; then
    want=$(echo "$platform" | cut -d/ -f1,2)
    if [ -n "$detected" ] && [ "$detected" != "$want" ]; then
        echo "Error: pulled image is $detected but line requests $platform"
        exit 1
    fi
    push_platform="$platform"
elif [ -n "$detected" ]; then
    push_platform="$detected"
else
    echo "Error: cannot determine platform for $new_image"
    exit 1
fi
```

> 若某天遇到 `does not match the specified platform`（moby 认为本地平台未知），
> 该分支可退化为不带 flag 的 `docker image push "$new_image"`——因为
> `pull --platform` 拉下来的本来就是单平台 manifest，不会牵扯 index/attestation。

### 6.3 每行的资源回收

push 完成后立即：

```bash
docker rmi "$image_ref"   # 上游引用
docker rmi "$new_image"   # 临时 tag
docker image prune -f
```

配合每行开头的低水位检查（`DISK_LOW_WATER_MARK_GB`），保证长时间批量不吃满磁盘。

---

## 7. 方案 B：`docker buildx imagetools` ❌ 已验证不可行

思路是直接用 `imagetools create` 把上游 index 整体复制到 ACR。**实测失败，不是参数问题。**

### 7.1 失败原文

```text
#1 copying sha256:0de27b0d…  ← 真实平台 manifest
#1 copying sha256:5436280…   ← attestation manifest
ERROR: failed commit on ref "manifest-sha256:5436280…"
       unexpected status from PUT … : 403 Forbidden
       denied: unknown manifest class for application/vnd.oci.empty.v1+json
```

降级为"只复制真实平台"后仍然失败于同一环节：

```text
Whole-index copy rejected, retrying with real platforms only...
ERROR: … 403 Forbidden
denied: unknown manifest class for application/vnd.oci.empty.v1+json
```

### 7.2 结论

- 上游镜像大量带 buildx attestation，其 config 的 mediaType 为
  `application/vnd.oci.empty.v1+json`，**ACR 见到这个类型直接 403**。
- `imagetools create` **没有**剔除 attestation 的开关。
- index 整体复制失败后 `auto` 降级为按平台 digest 逐个复制，**仍失败于同一个 ref**。

因此 **不要再对本 ACR 使用 `docker buildx imagetools create`**。

> `docker buildx imagetools inspect` 是只读查询，**不会**触发 403，仍可用于验证。

---

## 8. 多架构

### 8.1 路线 1（推荐）：同一个镜像写两行 `--platform` ✅

```text
denoland/deno:latest --platform linux/amd64
denoland/deno:latest --platform linux/arm64
```

产出两个独立 tag，住在同一个仓库：

```text
deno:linux_amd64_latest
deno:linux_arm64_latest
```

实测（2026-12-20）：

| 平台 | 目标 tag | digest | size |
|---|---|---|---|
| linux/amd64 | `deno:linux_amd64_latest` | `sha256:f3cb2ed6f6bc875e69399ae391530462a8ede04155d77231ffdca7715849997d` | 1429 |
| linux/arm64 | `deno:linux_arm64_latest` | `sha256:b88a56d443b954303f8986e4b1e5b06b50198dbcaad4ea1ece689e7097e5b8cf` | 1429 |

两个 digest 与上游对应平台 manifest **完全一致**，证明推上去的就是目标平台的清单本身，
不存在"arm64 的 tag 里装着 amd64 层"的错配。

**注意：这不是一个多架构镜像。** 消费端必须自己按架构选 tag：

```bash
docker pull registry.cn-hangzhou.aliyuncs.com/rakerjx/deno:linux_arm64_latest
```

### 8.2 路线 2（未验证）：`docker manifest create` 拼单 tag ⚠️

思路：两个平台 tag 已在 ACR 中存在（路线 1 的产物），引用这两个 digest 拼第三个 tag。

理论优势：`docker manifest create` 只引用已经存在的 manifest digest，
**不会把 attestation 带进来**，因此可能绕开 §7 的 403。

未验证的风险点：

- `docker manifest` 是客户端 experimental 功能，行为随 docker 版本漂移；
- ACR 是否接受 `application/vnd.docker.distribution.manifest.list.v2+json` 未测；
- 需要额外维护第三个 tag，且它与两个源 tag 的生命周期要同步。

**在实跑通过之前，本节只能作为候选方案，不得写进使用说明。**

---

## 9. 磁盘：为什么删掉了 `maximize-build-space` ❌

### 9.1 爆盘根因

早期使用 `easimon/maximize-build-space@master`，它在**根分区上创建 loop 文件**
（`/pv.img` 105G + `/mnt/tmp-pv.img` 4G）再叠 LVM。因为 `/mnt` 也在根分区，
这些文件本身就是根分区里的普通文件，于是：

- 直接写满 `/`；
- `docker info` 里那个 106G 的 `buildvg-buildlv` 是 loop 文件伪装的，**不是真扩容**。

**结论：彻底移除该 action，直接用根分区。** 空间靠删预装工具链腾出来。

### 9.2 实测空间曲线

| 阶段 | Used | Avail | Use% |
|---|---|---|---|
| 开始 | 59G | 86G | 41% |
| 删工具链后 | 36G | 109G | 25% |
| 单镜像跑完 | 33G | 113G | 23% |

inode 从 1072483 降到 552494（6% → 3%），**inode 从来不是瓶颈**。

deno 双平台（两行）跑完：29G used / 116G avail / 20%，仍有余量。
按此估算，普通镜像可安全批量处理**十余个**；超大镜像需观察 `DISK_LOW_WATER_MARK_GB` 是否频繁触发。

---

## 10. 排查手册

| 现象 | 原因 | 处理 |
|---|---|---|
| `Invalid platform "/" is an invalid OS component of "/"` | 非本机架构镜像 `inspect` 返回空值 | 已修：有 `--platform` 就用行内声明（§6.2） |
| `denied: unknown manifest class for application/vnd.oci.empty.v1+json` | 推了带 attestation 的 index | 不要用 `imagetools create`；`push` 必须带 `--platform` |
| `does not match the specified platform` | moby 认为本地平台未知 | 该分支退化为不带 flag 的 `docker image push` |
| 根分区写满 / `no space left on device` | 未删工具链，或单镜像过大 | 检查 §2 是否生效；调低 `DISK_LOW_WATER_MARK_GB` |
| push 成功但 ACR 里看不到 | 看错了仓库层级 | 新规则下仓库是镜像名，架构在 tag 里（§5） |
| `pull` 卡住或超时 | 上游网络抖动 | 重跑；必要时缩短单次批量 |

验证已推内容的架构（只读，不触发 403）：

```bash
docker buildx imagetools inspect registry.cn-hangzhou.aliyuncs.com/<namespace>/<repo>:<tag>
```

期望 `Platform: linux/<arch>`，且 `MediaType` 是 **image manifest**（不是 index）。

---

## 11. 已验证无效的做法

以下都已尝试并排除，**不要再建议**：

- 清理 `/tmp`、`/var/log`、`/home/runner/work` —— 占用可忽略；
- 清 journal 日志、清 apt cache —— 无实质收益；
- 给 `/var/lib/containerd` 做 bind mount —— 本环境用的是 `/var/lib/docker` + overlayfs；
- `easimon/maximize-build-space` —— 直接导致爆盘（§9）；
- 限制 runner 并发 / 申请专用 runner —— 与问题无关；
- 怀疑多人共用 runner —— 托管 runner 每次都是全新机器；
- `docker buildx imagetools create` —— ACR 403（§7）。

---

## 12. 维护记录

| 日期 | 事件 |
|---|---|
| — | 首次跑通单镜像（mediawall），push digest `sha256:0de27b0d…`，根分区峰值 41% |
| — | 移除 `maximize-build-space`，改为删预装工具链，空间 41% → 25% |
| — | 方案 B（`imagetools create`）实测 403，标记为不可行 |
| — | 修复跨架构 `push_platform="/"` 问题，arm64 首次推送成功 |
| 2026-12-20 | deno 双平台验证：amd64 `f3cb2ed6f6bc…` / arm64 `b88a56d443b9…`，digest 与上游一致 |
| 2026-12-20 | 命名规则改为"平台前缀入 tag、一个镜像一个仓库"，实跑通过：同仓库 `deno` 下 `linux_amd64_latest` / `linux_arm64_latest`，根分区 20% |

> 记录原则：只写有日志或 digest 支撑的事实；时间未记录的标 `—`，不臆造。
