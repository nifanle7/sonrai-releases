---
name: sonrai-release
description: Release a new Sonrai version (formal or prerelease). Use when the user asks to publish/release a version, bump version +0.0.1, create a tag, write CHANGELOG, or trigger the release workflow. Covers version-file synchronization, changelog, tag naming (NO 'v' prefix for Sonrai main repo), CI behavior, and post-release verification. Triggers include "发布", "发版", "release", "版本号", "tag", "0.6.1-rc.2", "0.6.1".
---

# Sonrai 版本发布 Skill

## 适用范围

Sonrai **主库**（`nifanle7/sonrai`，私有仓库）的版本发布。
注意与**插件仓库**发布区分：插件仓库 tag 仍带 `v` 前缀（如 `v1.5.2`），本 skill 只管主库。

## 关键约定（务必遵守）

1. **主库 tag 不带 `v` 前缀**：例如 `0.6.1`、`0.6.1-rc.2`。
   `v0.6.1-rc.2` 是错的，会导致版本显示成 `v0.6.1-rc.2` 且与镜像/文档不一致。
2. **Release 发在公开仓库 `nifanle7/sonrai-releases`**（跨仓库发布，依赖 `RELEASES_TOKEN` secret），
   主库是私有的，未认证 GitHub API 访问主库返回 404 属正常，不代表发布失败。
3. **预发布带 `-rc` / `-beta` / `-alpha`**：
   - 不更新 `latest` 与 `major.minor` 镜像标签（仅正式版更新）
   - 跳过 5 平台裸二进制附件，只发 GHCR / Docker Hub 镜像
   - GitHub Release 标记 `prerelease: true`
4. **GHCR 为主发布渠道**（必须成功）；Docker Hub 为独立尽力而为备份（失败不影响发布）。
5. **发布流程不生成群晖 legacy 镜像 tar**（workflow 已移除 `synology-image` job）。

## 发布流程

### 1. 确认当前版本与工作区

```bash
grep -n "Version =" apps/server/cmd/sonrai/main.go apps/server/internal/httpapi/httpapi.go
grep -n "serverVersion" apps/server/internal/subsonic/subsonic.go | head -1
grep -n "VERSION  ?=" Makefile
grep -n "ARG VERSION" Dockerfile
grep -n '"version"' apps/web/package.json | head -1
git tag --list | tail -6
git status --short
```

按用户要求确定目标版本（如「+0.0.1」→ `0.6.1-rc.1` → `0.6.1-rc.2`）。

### 2. 统一 7 处版本号

| 文件 | 字段 |
|---|---|
| `apps/server/cmd/sonrai/main.go` | `var Version = "..."` |
| `apps/server/internal/httpapi/httpapi.go` | `var Version = "..."` |
| `apps/server/internal/subsonic/subsonic.go` | `const serverVersion = "..."` |
| `Makefile` | `VERSION  ?= ...` |
| `Dockerfile` | `ARG VERSION=...` |
| `apps/web/package.json` | `"version": "..."` |
| `apps/web/package-lock.json` | `"version": "..."`（2 处） |

版本号**不带 `v`**。

### 3. 编写 CHANGELOG

在 `CHANGELOG.md` 顶部插入 `## <版本> — <标题>`（不要带 `v`；workflow 的 `Extract release notes from CHANGELOG` 兼容 `## <VER>` 与 `## v<VER>`，但以不带 v 为准）。
汇总上次 tag 以来的提交与工作区改动，分「新功能 / 体验优化 / 修复」。

### 4. 发布前验证

```bash
cd apps/web && ./node_modules/.bin/tsc --noEmit && npm run build
cd apps/server && go build ./... && go test ./...
cd apps/web && node ../../.../player-regression.mjs   # 见下方回归脚本位置
```

- TypeScript 类型检查通过
- Go 全部包测试通过
- 播放器回归（puppeteer-core，`apps/web/player-regression.mjs`，在含 node_modules 的工作区运行）全绿
- 检查 `git status` 无 `data/`、`bin/`、`deploy/`、`*.db`、`dbg-*.mjs` 等敏感/调试文件

### 5. 提交、打 tag、推送

```bash
git add -A
git commit -m "Release <版本>: <简述>"
git tag -a <版本> -m "<版本> — <简述>"     # ★ 不带 v
git push origin main
git push origin <版本>
```

### 6. 验证发布结果

私有仓库下 GitHub API 访问主库会 404，改用：
- `git ls-remote origin refs/heads/main refs/tags/<版本>` 确认 tag 已推送
- GitHub Actions 页面（需登录）查看 `nifanle7/sonrai` 的 Release workflow 运行结果
- 公开仓库 `nifanle7/sonrai-releases` 的 Releases 页面查看 Release 与正文
- 镜像验证：`docker pull ghcr.io/nifanle7/sonrai:<版本>`，
  正式版再验证 `ghcr.io/nifanle7/sonrai:latest` 版本一致；预发布确认 `latest` **未**被更新

### 7. 交付本地离线 tar（按需）

```bash
docker pull --platform linux/amd64 ghcr.io/nifanle7/sonrai:<版本>
docker tag ghcr.io/nifanle7/sonrai:<版本> sonrai/sonrai:amd64
docker save sonrai/sonrai:amd64 -o deploy/sonrai-amd64.tar
```
（本地 Docker 构建可能遇加速器限流，从 GHCR 拉取导出更可靠。）

## 常见坑

| 坑 | 处理 |
|---|---|
| tag 误带 `v` | 删除远端与本地 tag：`git tag -d v<版本> && git push origin :refs/tags/v<版本>`，再重打不带 v 的 tag |
| 主库 API 返回 404 | 主库私有属正常；用 git ls-remote 与公开 releases 仓库验证 |
| 预发布更新了 `latest` | workflow 已用 `enable=${{ !contains(github.ref_name, '-') }}` 防护；若发生需重推上一个正式版 tag 恢复 |
| `RELEASES_TOKEN` 失效 | 跨仓库创建 Release 会失败，需在 Actions secrets 更新 fine-grained PAT（授权 `sonrai-releases` 的 Contents 读写） |
| 历史版本文件不一致 | 7 处逐一核对，Makefile 常被遗漏 |

## 相关

- 发布工作流：`.github/workflows/release.yml`
- 安装与版本说明：`sonrai-releases/skills/sonrai-install/SKILL.md`
- 插件开发：`sonrai-plugin/SKILL.md`（插件 tag **带 v**，与本 skill 不同）
