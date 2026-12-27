# Sonrai Skills

面向 AI Agent 的可执行工作指引，用于 Sonrai 的安装部署、插件开发与版本发布。

| Skill | 用途 |
|---|---|
| [`sonrai-install`](./sonrai-install/SKILL.md) | Sonrai 安装、部署、升级、回滚、备份与排障（Docker Compose / NAS / 二进制 / 离线 tar） |
| [`sonrai-plugin`](./sonrai-plugin/SKILL.md) | 播放样式插件开发、调试、车机白屏排查、打包发布与官方索引同步 |
| [`sonrai-release`](./sonrai-release/SKILL.md) | 主库版本发布：版本号同步、CHANGELOG、tag 规范（**不带 `v`**）、CI 与验证 |

## 安装方式

将需要的 skill 目录复制到 Agent 的 skills 目录即可，例如：

```bash
# Claude Code
cp -R skills/sonrai-install ~/.claude/skills/
cp -R skills/sonrai-plugin  ~/.claude/skills/
cp -R skills/sonrai-release ~/.claude/skills/
```

## 约定

- **主库发布 tag 不带 `v`**（如 `0.6.1-rc.2`），详见 `sonrai-release` skill
- **插件仓库 tag 带 `v`**（如 `v1.5.2`），详见 `sonrai-plugin` skill
- Release 统一发布在公开仓库 [`nifanle7/sonrai-releases`](https://github.com/nifanle7/sonrai-releases)
