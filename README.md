# Sonrai

> 自托管音乐 + 有声书服务 —— 跑在自己硬件上的 Apple Music + Audible，为车机浏览器专门优化。不用担心音乐突然消失，掌握自己的收听数据。

零云依赖、单容器、单数据卷。

---


## 这是什么软件

Sonrai 是一款在 NAS 或电脑上管理自己收藏的**音乐**和**有声书**的免费软件。电脑、手机、平板、车机 —— 浏览器打开就用。它是「跑在自己硬件上的 Apple Music + Audible」，**重点针对新能源车机浏览器进行优化**。

**几个关键特征：**

- 🧩 **书乐同库**：同时支持音乐和有声书，共用同一套账号、权限、主题、播放器与曲库扫描。
- 🐳 **Docker 部署**：官方多架构镜像、单容器 + 单数据卷、内置 FFmpeg。
- 🎧 **体验优先**：全屏沉浸播放页、逐行滚动歌词、车机方向盘实体键控制 —— 目标是像商业流媒体。
- 🔌 **开放生态**：兼容 Subsonic / OpenSubsonic API，Symfonium、DSub 等既有客户端可直接连。
- ☁️ **WebDAV 曲库**：支持直接挂载 NAS / Nextcloud / Alist 的 WebDAV 目录作为只读曲库，无需绑定挂载媒体卷。

**适合谁：** NAS 机主 / 自托管玩家、想给家人开独立账号的家庭、通勤与自驾族、喜欢听书的用户。

## 软件截图

![首页](image/demo1.jpg)

![播放器](image/demo2.jpg)


## 功能一览

### 🎵 音乐

- **曲库扫描**：递归导入多目录、多内容类型。
- **WebDAV 来源**：设置 → 曲库 → 新增 → 选择「WebDAV」，填入目录 URL 与只读账号/应用密码即可扫描、增量同步与 Range 串流；凭据加密存储，绝不写回远端。
- **串流与转码**：能直出就直出原文件，否则按配置用 FFmpeg 转 Opus/MP3；支持无缝播放。
- **浏览与发现**：首页模块可自定义，支持心动模式。
- **歌单**：支持歌单管理和智能歌单。
- **歌词**：支持歌词滚动展示，包括车机端天际屏。

### 📚 有声书

- **断点续听**：服务端存储用户进度，刷新页面、换浏览器、换设备，都从同一秒继续。
- **倍速播放**：支持 0.5–3.5x 倍速播放。
- **睡眠定时**：分钟档 / 本章结束；到点淡出 3 秒再暂停并保存真实位置。
- **书签与书架**：任意时刻打点命名、跳转、导出；书架/系列/作者视图，未开始 / 进行中 / 已听完状态与进度环。

### 📱 多端体验

- **三种布局一套代码**：桌面浏览器、移动浏览器、车机浏览器自适应。
- **全屏沉浸播放页**：专辑墙/歌词/队列可全屏。


### 🔌 生态与 API

- **Subsonic / OpenSubsonic**：支持开放协议。第三方客户端音流 / Symfonium / DSub / musicCP / Audiobook Shell 用 `用户名 + 密码` 或个人 API Key 直连 `http://<NAS>:4535`。

## 快速开始

按使用场景选择：**本机部署**（电脑 / 小主机 / 服务器）或 **NAS 部署**（群晖 / 极空间 / 威联通等）。

### 本机部署（电脑 / 服务器）

适合个人电脑、Mac mini、Linux 小主机，或想先快速体验的用户。

**方式 A：Docker Compose**

```bash
mkdir -p sonrai && cd sonrai
curl -O https://raw.githubusercontent.com/nifanle7/sonrai/main/deploy/docker-compose.yml
# 修改 compose 里的 /path/to/music、/path/to/audiobooks 为你自己的媒体目录
docker compose up -d
```

或直接保存下面的 `docker-compose.yml` 后执行 `docker compose up -d`：

```yaml
services:
  sonrai:
    image: ghcr.io/nifanle7/sonrai:latest   # 多架构：amd64 / arm64
    container_name: sonrai
    restart: unless-stopped
    ports:
      - "4535:4535"
    environment:
      TZ: Asia/Shanghai
      SONRAI_LOG_LEVEL: info
      SONRAI_SCAN_POLL_INTERVAL: 5m
    volumes:
      - /path/to/music:/music:ro          # 改成你的音乐目录
      - /path/to/audiobooks:/books:ro     # 改成你的有声书目录（可省略）
      - ./data:/data                      # 数据库、封面、进度、日志
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD", "sonrai", "health"]
      interval: 30s
      timeout: 5s
      start_period: 20s
      retries: 3
```

**方式 B：本地一键脚本（开发 / 试用）**

```bash
./scripts/dev.sh            # 构建、启动并挂载 fixture 示例曲库
./scripts/dev.sh --fresh    # 清空数据重新初始化
./scripts/stop.sh           # 停止服务
```

访问 `http://localhost:4535`，演示账号 `admin / sonrai-demo`（仅本地演示）。可用 `PORT`、`MUSIC_DIR`、`BOOK_DIR` 覆盖默认值。

**方式 C：单二进制**

```bash
./sonrai serve    # 默认 :4535，数据目录 ./data（SONRAI_DATA_DIR 可改）
```

启动后打开 `http://localhost:4535`，按首启向导创建管理员即可；已挂载的 `/music`、`/books`、`/audiobooks` 会自动识别并扫描，其他目录可稍后在 **设置 → 曲库** 添加。

### NAS 部署（群晖 / 极空间 / 威联通等）

Sonrai 专为 NAS 常驻运行设计：单容器 + 单数据卷，无需额外数据库。

**方式 A：Docker Compose（推荐）**

NAS 支持Docker Compose 编排时，可直接把下面 YAML 粘贴进去。


```yaml
services:
  sonrai:
    image: ghcr.io/nifanle7/sonrai:latest
    container_name: sonrai
    restart: unless-stopped
    ports:
      - "4535:4535"
    environment:
      TZ: Asia/Shanghai
      SONRAI_SCAN_POLL_INTERVAL: 5m      # NFS/SMB 收不到事件时自动轮询
    volumes:
      - /volume1/docker/sonrai/data:/data     # 数据目录，必须可写
      - /volume1/music:/music:ro              # 音乐（只读）
      - /volume1/audiobooks:/books:ro         # 有声书（只读，可省略）
    healthcheck:
      test: ["CMD", "sonrai", "health"]
      interval: 30s
      timeout: 5s
      start_period: 20s
      retries: 3
```


**方式 B：NAS 图形界面**

1. 在 NAS 的 Docker 应用（群晖 Container Manager / 极空间 Docker / 威联通 Container Station）中拉取镜像 `ghcr.io/nifanle7/sonrai:latest`。
2. 创建容器，映射端口 `4535:4535`，挂载：
   | 宿主机路径 | 容器路径 | 权限 |
   |---|---|---|
   | `/volume1/docker/sonrai/data` | `/data` | 读写 |
   | `/volume1/music` | `/music` | 只读 |
   | `/volume1/audiobooks` | `/books` | 只读（可选） |

3. 环境变量加 `TZ=Asia/Shanghai`、`SONRAI_SCAN_POLL_INTERVAL=5m`。
4. 勾选「自动重启 / restart unless-stopped」后启动。

**方式 C：SSH 命令**

```bash
docker run -d --name sonrai --restart unless-stopped \
  -p 4535:4535 -e TZ=Asia/Shanghai \
  -e SONRAI_SCAN_POLL_INTERVAL=5m \
  -v /volume1/docker/sonrai/data:/data \
  -v /volume1/music:/music:ro \
  -v /volume1/audiobooks:/books:ro \
  ghcr.io/nifanle7/sonrai:latest
```

**完成后**：浏览器打开 `http://<NAS_IP>:4535`，创建管理员即可开始；已挂载的 `/music`、`/books` 会自动识别并扫描（无需手动填写路径）。

> - 镜像同时发布在 GHCR (`ghcr.io/nifanle7/sonrai`) 与 Docker Hub (`uncoverman/sonrai`)，支持 amd64 / arm64，拉取时自动匹配架构。
> - **国内默认用 GHCR**：Docker Hub 官方源 `registry-1.docker.io` 在中国大陆可达性很差，
>   直连常出现 `Client.Timeout exceeded while waiting for headers`。
>   GHCR 直连通常正常；若你的网络连 GHCR 也慢，可在 NAS 配置镜像加速器，
>   或改用 Docker Hub 源并配合加速前缀（如 `docker.m.daocloud.io/uncoverman/sonrai:latest`）。
> - 两者皆不可用时，可下载 Release 的离线 tar 用「导入镜像 / `docker load`」。
> - 备用方案：若 GHCR 也不通，可用国内公共加速前缀直连 Docker Hub，例如
>   `docker pull docker.m.daocloud.io/uncoverman/sonrai:latest`（该前缀有白名单，镜像需在允许列表内）。
> - 常见坑：`/data` 必须是读写挂载；曲库目录需容器可读；NFS/SMB 挂载收不到文件事件时默认每 5 分钟轮询扫描。

## 日常使用

- **跨设备听书**：进度存服务端，手机 / 电脑 / 车机随时续听。
- **第三方客户端**：音流 / Symfonium / DSub / musicCP / Audiobook Shell 填 `http://<NAS>:4535` + 账号密码或 API Key（支持 token+salt 登录）。

常用命令：

```bash
sonrai scan --mode full      # 手动全量扫描
sonrai doctor --report       # 一键诊断
sonrai backup                # 备份 DB / 配置 / 进度
sonrai import --from navidrome <db>          # 从 Navidrome 迁移
sonrai import --from audiobookshelf <目录>   # 从 Audiobookshelf 迁移
```

## 配置参考

优先级：命令行参数 > `SONRAI_*` 环境变量 > `$DATA_DIR/sonrai.toml` > 默认值。

| 配置项 | 环境变量 | 默认 | 说明 |
|---|---|---|---|
| 数据目录 | `SONRAI_DATA_DIR` | 可执行文件同级 `data` | DB、封面缓存、日志、备份 |
| 端口 / 监听 | `SONRAI_PORT` / `SONRAI_HOST` | `4535` / `0.0.0.0` | |
| 子路径 | `SONRAI_BASE_URL` | 空 | 反代子路径部署 |
| 日志级别 | `SONRAI_LOG_LEVEL` | `info` | |
| 扫描 | `SONRAI_SCAN_ON_START` / `SONRAI_SCAN_INTERVAL` | `true` / 关闭 | 启动扫描 / 定时全量 |
| 轮询降级 | `SONRAI_SCAN_POLL_INTERVAL` | `5m` | NFS/SMB 收不到事件时 |
| 文件监听 | `SONRAI_WATCH_ENABLED` | `true` | |
| 转码并发 | `SONRAI_TRANSCODE_MAX_CONCURRENCY` | `0` | 0=自动（按 CPU 核数），多人同听可调到 4 |
| FFmpeg / FFprobe | `SONRAI_FFMPEG_PATH` / `SONRAI_FFPROBE_PATH` | `ffmpeg` / `ffprobe` | 镜像已内置（静态二进制，含 MP3/Opus/AAC/FLAC 编码与倍速/章节能力） |
| 元数据富化 | `SONRAI_ENRICH_ENABLED` | `false` | 默认零外呼 |
| WebDAV 全局默认 | `SONRAI_WEBDAV_TIMEOUT` / `SONRAI_WEBDAV_MAX_CONCURRENCY` / `SONRAI_WEBDAV_POLL_INTERVAL` | `30s` / `4` / `5m` | 单库超时/并发/轮询周期 |
| WebDAV TLS / 密钥 | `SONRAI_WEBDAV_INSECURE_TLS` / `SONRAI_WEBDAV_SECRET_KEY` | `false` / 自动生成 | 默认严格校验证书；密钥落 `DATA_DIR/webdav.key`（`sonrai backup` 包含） |
| WebDAV 代理 / 响应上限 | `SONRAI_WEBDAV_PROXY` / `SONRAI_WEBDAV_MAX_RESPONSE_BYTES` | 空 / `8MB` | PROPFIND XML 上限 |

### WebDAV 曲库示例

常见目录 URL：群晖 `https://<NAS>:5006/music`（HTTP 用 `http://<NAS>:5005/music`）、Nextcloud `https://<host>/remote.php/dav/files/<user>/Music`、nginx `http://<host>/music/`。建议使用只读账号或应用密码；公网访问请配合反代 + HTTPS 或 Tailscale/WireGuard，**不要直接把 WebDAV 端口暴露到公网**。WebDAV 为只读来源，进度、书签仍由 Sonrai 服务端存储；删除库只删本地索引，不影响远端文件。详见 `docs/REQUIREMENTS-WEBDAV.md`。

完整配置见 `apps/server/internal/config/config.go` 与 `deploy/.env.example`。

## 升级 / 回滚 / 备份

- **升级**：改 compose 里的镜像 tag → `docker compose up -d`；迁移前自动落 `.pre-migration` 备份。
- **回滚**：改回旧 tag 再起；生产环境建议固定版本 tag。
- **备份**：拷贝 `DATA_DIR` 即等价备份，或用 `sonrai backup` 生成一致性快照。
  - 使用 WebDAV 曲库时须包含 `DATA_DIR/webdav.key`（`sonrai backup` 已自动包含）；丢失密钥需重新填写各库密码/令牌。
- **迁移**：支持从 Navidrome / Audiobookshelf 一次性导入进度、收藏与书签。

## 开发

```bash
make build        # 前端 → 内嵌 → 后端单二进制（bin/sonrai）
make dev-web      # 前端热更新（:5173 代理到 :4535 后端）
make run          # 本机跑（数据目录 ./data）
make docker       # 当前架构镜像
make multiarch    # linux/amd64,arm64（需 buildx）
```

测试曲库：`fixture/make-fixture.sh` 生成，`fixture/smoke.sh` 冒烟测试。

**播放样式插件开发**：先读 `.agents/skills/sonrai-plugin/SKILL.md`（可执行清单，
含车机闪白屏 / 歌词面板 / 发布索引同步等实战注意事项）与 `docs/PLUGIN-DEV-GUIDE.md`（SDK 基础）。
两个官方插件在 `plugin-repos/`，独立仓库发布。


## 常见问题

**Q：必须挂两个目录（音乐 + 有声书）吗？**
不用。只挂音乐或只挂有声书都能开箱运行，首启向导会自动识别已挂载的目录；未挂载的目录可在设置里添加。

**Q：`.aax` / Audible 加密书能听吗？**
不能，请在购买平台合法导出为无 DRM 的 MP3/M4B 后再入库。

**Q：换设备/重装后进度会丢吗？**
不会。进度与书签存在 `DATA_DIR` 的数据库中，拷贝整个 `DATA_DIR` 即等价备份。也可以用 `sonrai progress export/import` 按用户迁移。

**Q：元数据会被写回我的文件吗？**
不会。歌词校正、进度、书签一律存服务端；富化结果只写服务端库，默认零外部请求。

**Q：很多音乐文件没有专辑封面、歌词怎么办？**
推荐使用 Music Tag Web 进行刮削。

## 版权声明

- 欢迎大家体验和使用本项目！如果喜欢这个项目，欢迎点一个 Star ⭐ 支持一下！
- 原创声明：本项目代码与视觉/交互设计均为个人倾心打造。如需基于本项目进行二次创作、转载、视频展示或用于其他场景，请务必明确标注原创来源与作者信息（本 GitHub 仓库和夜航船夫站点 [https://www.uncoverman.com](https://www.uncoverman.com)）；未经授权严禁抹除署名、倒卖或违规商用，侵权必究。

## 更新日志

每个版本的变更记录见 [`CHANGELOG.md`](./CHANGELOG.md)。

## 联系方式

如有问题、建议或需要安装服务，欢迎提 issue、pull request 或者邮件联系 sonrai@uncoverman.com。
