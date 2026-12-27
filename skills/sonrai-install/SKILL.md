---
name: sonrai-install
description: Install, deploy, upgrade, back up, migrate or troubleshoot Sonrai (self-hosted music + audiobook server). Use when the user asks to install Sonrai on NAS (Synology / Zspace / QNAP) or Linux/Mac/Windows host, set up Docker Compose, pull GHCR / Docker Hub images, import an offline tar, mount /music and /books, configure WebDAV libraries, create the admin account, fix "cannot pull image" / "container unhealthy" / "scan stuck" / "port conflict" / "no cover or lyrics", upgrade or roll back, or back up DATA_DIR. Triggers include docker-compose.yml, ghcr.io/nifanle7/sonrai, uncoverman/sonrai, port 4535, SONRAI_DATA_DIR, and first-run wizard.
---

# Sonrai 安装部署 Skill

## 适用范围

Sonrai 的自托管部署：Docker Compose（推荐）、NAS 图形界面、SSH `docker run`、单二进制、离线 tar 导入，以及升级/回滚/备份/排障。

核心约束（来自产品定位）：
- **单容器 + 单数据卷**，内置 FFmpeg，无需外部数据库
- **媒体目录只读挂载**（`/music:ro`、`/books:ro`），程序绝不写回用户音频文件
- **`DATA_DIR`（容器内 `/data`）必须读写挂载**：DB、封面缓存、章节映射、进度、日志、备份全在这里
- 默认零外部请求（刮削、在线歌词、艺人头像抓取均默认关闭）
- 端口默认 **4535**，多架构 `linux/amd64` + `linux/arm64`

## 任务路由

| 用户意图 | 去做 |
| --- | --- |
| 首次安装（本机 / NAS / Docker） | 走「安装方式」选一种，完成后走「首启检查」 |
| 镜像拉不下来 / 国内加速 | 走「镜像源与离线导入」 |
| 加曲库 / 挂载目录 / WebDAV | 走「曲库挂载」 |
| 升级 / 回滚 | 走「升级与回滚」 |
| 备份 / 迁移 / 换机 | 走「备份与迁移」 |
| 容器非正常 / 端口冲突 / 扫不出歌 / 无封面歌词 | 走「排障清单」 |
| 配置环境变量 | 走「环境变量速查」 |

## 安装方式

### A. Docker Compose（推荐）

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
      SONRAI_SCAN_POLL_INTERVAL: 5m      # NFS/SMB 收不到事件时自动轮询降级
    volumes:
      - ./data:/data                     # ★ 必须读写：DB + 进度 + 封面 + 日志
      - /path/to/music:/music:ro         # 音乐（只读即可运行）
      - /path/to/audiobooks:/books:ro    # 有声书（可省略；只挂书也能跑）
    read_only: true                      # 仅 /data 可写（容器安全）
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

保存为 `docker-compose.yml` 后执行 `docker compose up -d`。
NAS 上把 `./data` 改成宿主机绝对路径（如群晖 `/volume1/docker/sonrai/data`），媒体路径改成实际共享目录。

### B. NAS 图形界面（群晖 Container Manager / 极空间 / 威联通）

1. 拉取镜像 `ghcr.io/nifanle7/sonrai:latest`
2. 映射端口 `4535:4535`
3. 挂载三条卷（权限严格按表）：

   | 宿主机路径 | 容器路径 | 权限 |
   |---|---|---|
   | `<数据目录>` | `/data` | **读写** |
   | `<音乐目录>` | `/music` | 只读 |
   | `<有声书目录>` | `/books` | 只读（可选） |

4. 环境变量：`TZ=Asia/Shanghai`、`SONRAI_SCAN_POLL_INTERVAL=5m`
5. 勾选「自动重启」，启动

### C. SSH 单行命令

```bash
docker run -d --name sonrai --restart unless-stopped \
  -p 4535:4535 -e TZ=Asia/Shanghai -e SONRAI_SCAN_POLL_INTERVAL=5m \
  -v /volume1/docker/sonrai/data:/data \
  -v /volume1/music:/music:ro \
  -v /volume1/audiobooks:/books:ro \
  ghcr.io/nifanle7/sonrai:latest
```

### D. 单二进制（无 Docker）

```bash
./sonrai serve    # 默认 :4535，数据目录 ./data（SONRAI_DATA_DIR 可改）
```

### E. 离线 tar 导入（网络受限时）

从 Release 下载 `sonrai-<版本>-amd64-synology.tar`（或构建产物 `sonrai-amd64.tar`）：
- 群晖 Container Manager → 镜像 → 导入 → 上传该 tar
- 或命令行 `docker load -i sonrai-amd64.tar`
- 导入后按 A/B 方式创建容器，**镜像名以 `docker images` 显示的为准**

## 首启检查

1. 浏览器打开 `http://<NAS_IP>:4535`
2. 按首启向导创建管理员账号（密码 ≥8 位；Argon2id 单向散列）
3. 已挂载的 `/music`、`/books`、`/audiobooks` 自动识别并扫描，无需手填路径
4. 在 **设置 → 曲库** 可新增/编辑目录；WebDAV 来源选「WebDAV」，填目录 URL 与只读账号/应用密码
5. 验证健康检查：`curl http://<NAS_IP>:4535/health` 返回 `"status":"ok"`

## 镜像源与离线导入

| 镜像 | 说明 |
|---|---|
| `ghcr.io/nifanle7/sonrai:latest` | **主发布渠道**，国内通常可达，推荐 |
| `uncoverman/sonrai:latest` | Docker Hub 备份源，国内需配合镜像加速器 |
| 固定版本 tag | 主库发布 tag **不带 `v` 前缀**（如 `0.6.1`），与镜像 tag 一致；生产建议固定版本，避免 `latest` 意外升级；预发布 `-rc` 不会更新 `latest` |

国内加速示例（Docker Hub 源）：
```bash
docker pull docker.m.daocloud.io/uncoverman/sonrai:latest
```
若 GHCR 与 Docker Hub 均不通，用离线 tar（见 E）。

## 曲库挂载

- 媒体目录只读（`:ro`）即可，不要求写权限
- 目录内支持同名 `.lrc` / `.txt` 歌词、`cover.jpg` / `folder.jpg` 等目录封面，以及文件内嵌封面/歌词
- NAS 的 NFS/SMB/FUSE 挂载常收不到 inotify 事件，保留 `SONRAI_SCAN_POLL_INTERVAL=5m` 实现轮询降级
- 容器看到的路径必须是**容器内路径**（`/music`），不是宿主机路径（`/volume1/music`）
- 可在设置页点路径复制到剪贴板核对；不确定时进容器 `ls /music` 验证

## 环境变量速查

| 变量 | 默认 | 说明 |
|---|---|---|
| `TZ` | `Asia/Shanghai` | 时区 |
| `SONRAI_DATA_DIR` | `./data`（容器 `/data`） | 数据目录 |
| `SONRAI_PORT` / `SONRAI_HOST` | `4535` / `0.0.0.0` | 监听 |
| `SONRAI_BASE_URL` | 空 | 反代子路径，如 `/sonrai` |
| `SONRAI_LOG_LEVEL` | `info` | debug/info/warn/error |
| `SONRAI_SCAN_POLL_INTERVAL` | `5m` | 轮询降级周期 |
| `SONRAI_TRANSCODE_MAX_CONCURRENCY` | `0`（自动） | 转码并发槽，多人同听可设 4 |
| `SONRAI_LYRICS_FETCH_ONLINE` | `0` | 本地无歌词时联网匹配（LRCLIB），缓存到 `DATA_DIR/lyrics` |
| `SONRAI_ENRICH_ENABLED` | `false` | 元数据刮削，默认零外呼 |
| `SONRAI_PLUGIN_OFFICIAL_INDEX_URL` | 内置 | 官方插件索引探查 URL；留空用内置索引 |
| `SONRAI_PLUGIN_COMMUNITY_INDEX_URL` | 空 | 社区插件索引 URL；留空不显示社区分区 |
| `SONRAI_PLUGINS_ALLOWED_HOSTS` | 空 | URL 拉取域名白名单（逗号分隔） |

完整配置见主库 `apps/server/internal/config/config.go` 与 `deploy/.env.example`。

## 升级与回滚

- **升级**：改 compose 的镜像 tag（或 `docker compose pull`）→ `docker compose up -d`；启动前自动做 schema 迁移，首次迁移前落 `sonrai.db.pre-migration.*` 备份
- **回滚**：改回旧 tag 再起；生产建议固定版本 tag 而非 `latest`
- **升级后检查**：`curl /health` 的 `version` 与预期一致；日志无 ERROR；曲库数量未异常减少

## 备份与迁移

- **最简单**：停止容器后完整拷贝 `DATA_DIR`；恢复时原样放回并启动
- **一致性快照**：`sonrai backup`（可在容器内执行 `docker exec sonrai sonrai backup`）
- 迁移到新机：拷贝 `DATA_DIR` + 保持相同的媒体挂载路径（或在设置里重新添加曲库）
- 进度、书签、收藏、评分、播放历史、插件与配置全在 `DATA_DIR` 中

## 排障清单

| 症状 | 排查 |
| --- | --- |
| 镜像拉不下来 / `connection reset` | 换 GHCR 或国内加速前缀；仍不通则导入离线 tar（见 E） |
| `docker ps` 显示容器反复重启 | 查 `docker logs sonrai`；常见原因：`/data` 没读写权限、端口 4535 被占用、媒体路径不存在 |
| 网页打不开 | 确认端口映射 `4535:4535`、防火墙放行；`curl localhost:4535/health` 验证服务本身 |
| 扫不出歌曲 / 书 | 确认挂载的是容器内路径且容器可读；设置 → 曲库检查路径；增量扫描未变文件时用「重新扫描」（full） |
| 收不到文件变更 | NFS/SMB 无 inotify，保留 `SONRAI_SCAN_POLL_INTERVAL=5m` 轮询降级 |
| 无封面 / 无歌词 | 支持同名 `.lrc`/`.txt` 与内嵌 USLT；联网匹配默认关闭，可在设置开启 `SONRAI_LYRICS_FETCH_ONLINE=1` |
| 插件页显示索引探查失败 | 只是在线索引探查失败，已回退内置索引，不影响安装与播放；可配置 `SONRAI_PLUGIN_OFFICIAL_INDEX_URL` 指向公开可达的索引 |
| 首次进入是英文或主题不对 | 新用户默认网易云主题；语言/主题在设置中可改 |
| 容器 OOM / 异常退出 | 弱 NAS 可限制转码并发 `SONRAI_TRANSCODE_MAX_CONCURRENCY=1`；检查 `dmesg` 是否 OOMKilled |

## 常用命令速查

```bash
docker logs -f sonrai                       # 跟日志
docker exec sonrai sonrai health            # 健康检查
docker exec sonrai sonrai doctor --report   # 脱敏诊断包
docker exec sonrai sonrai backup            # 一致性备份
docker exec sonrai sonrai scan --mode full  # 手动全量扫描
docker inspect sonrai --format '{{.State.Status}} {{.State.ExitCode}}'  # 容器状态
```

## 相关文档

- 主库 README：`https://github.com/nifanle7/sonrai#readme`
- 插件开发：`skills/sonrai-plugin/SKILL.md` 与 `plugins/docs/`
- 二开说明：`dev/FORK-GUIDE.md`（含 AGPL-3.0 与署名合规要求）
