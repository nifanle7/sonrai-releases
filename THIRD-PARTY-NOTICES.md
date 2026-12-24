# Third-Party Notices / 第三方组件声明

**适用对象：Sonrai 的二进制发布物与容器镜像**
**最后更新：2026 年 12 月 24 日**

Sonrai 的编译产物中包含以下第三方开源组件。各组件继续适用其原有许可证；本文件中的声明用于满足相应许可证的署名与告知义务。许可证全文见本仓库 `LICENSES/` 目录。

---

## 1. FFmpeg（GPL v3）—— 重要

Sonrai 的官方容器镜像与部分发布物内置了 **FFmpeg** 与 **FFprobe** 静态二进制（仅音频转码与媒体探测用途）。

- **来源**：<https://github.com/shaka-project/static-ffmpeg-binaries>，发布标签 **`n7.1-2`**（FFmpeg n7.1）
- **许可证**：**GNU General Public License v3.0（GPL-3.0）**。该上游项目明确说明：其产物二进制使用 GPL 库构建，因此按 GPL 发布。Sonrai 使用的构建配置包含 `--enable-gpl --enable-version3` 以及 `libx264`、`libx265`、`libvpx`、`libmp3lame`、`libopus` 等组件，整体产物按 GPLv3 分发。
- **许可证全文**：见 `LICENSES/GPL-3.0.txt`
- **对应源码获取方式（GPLv3 义务）**：
  - FFmpeg 源码：<https://github.com/FFmpeg/FFmpeg>（标签 `n7.1`）
  - 该静态构建的构建脚本与工作流：<https://github.com/shaka-project/static-ffmpeg-binaries/tree/n7.1-2>
  - 如无法通过网络获取，可发邮件至 `sonrai@uncoverman.com`，许可方将按 GPLv3 要求免费提供对应源码或提供书面源码获取要约。
- **修改情况**：Sonrai 未修改 FFmpeg 二进制，仅将其作为独立进程调用（`exec`）执行转码与探测，并通过标准输入输出管道交换数据。

> 说明：GPLv3 仅适用于 FFmpeg 二进制文件本身。Sonrai 的其余代码与该二进制以独立进程方式协作，不构成 GPLv3 意义上的组合作品。若你仅下载不含内置 FFmpeg 的裸二进制，则不受本节约束（可使用系统自带的 ffmpeg）。

---

## 2. 后端（Go）依赖

| 组件 | 版本 | 许可证 |
|---|---|---|
| Go 标准库 | Go 1.23 | BSD-3-Clause |
| `github.com/BurntSushi/toml` | v1.4.0 | MIT |
| `golang.org/x/crypto` | v0.31.0 | BSD-3-Clause |
| `golang.org/x/sys` | v0.28.0 | BSD-3-Clause |
| `github.com/fsnotify/fsnotify` | v1.10.1 | BSD-3-Clause |
| `github.com/google/uuid` | v1.6.0 | BSD-3-Clause |
| `github.com/dustin/go-humanize` | v1.0.1 | MIT |
| `github.com/mattn/go-isatty` | v0.0.20 | MIT |
| `github.com/ncruces/go-strftime` | v0.1.9 | MIT |
| `github.com/remyoudompheng/bigfft` | v0.0.0-20230129092748-24d4a6f8daec | BSD-3-Clause |
| `modernc.org/sqlite` | v1.34.5 | BSD-3-Clause |
| `modernc.org/libc` | v1.55.3 | BSD-3-Clause |
| `modernc.org/mathutil` | v1.6.0 | BSD-3-Clause |
| `modernc.org/memory` | v1.8.0 | BSD-3-Clause |
| SQLite（经 modernc.org/sqlite 嵌入） | — | Public Domain |

> SQLite 版权声明：The author disclaims copyright to this source code. SQLite 代码已由作者贡献至公共领域（Public Domain）。

## 3. 前端（Web）依赖

Sonrai 前端打包产物包含以下运行时依赖（均为 MIT 许可证）：

| 组件 | 版本 | 许可证 |
|---|---|---|
| `react` | 18.3.1 | MIT |
| `react-dom` | 18.3.1 | MIT |
| `scheduler` | 0.23.2 | MIT |
| `zustand` | 5.1.0 | MIT |
| `loose-envify` | 1.4.0 | MIT |
| `js-tokens` | 4.0.0 | MIT |
| `@types/react` / `@types/prop-types` / `csstype`（构建期类型） | — | MIT |

构建工具（不随产品分发，仅列出以示完整）：Vite 5.4.21（MIT）、TypeScript 5.9.3（Apache-2.0）、esbuild 0.21.5（MIT）、Rollup 4.71.1（MIT）、@vitejs/plugin-react 4.7.0（MIT）、@babel/core 7.29.20（MIT）、puppeteer-core 26.3.0（Apache-2.0）。

## 4. 官方插件

随镜像分发的官方插件（如 `official.forest-concert`、`official.galaxy-xmas-tree`、`official.time-machine`）按 **MIT** 许可证分发，版权归 Sonrai 所有。

其中：

- **森林音乐会（forest-concert）** 打包了 **three.js r187**（MIT，Copyright © 2010-2026 Three.js Authors）。three.js 的 MIT 许可声明保留在打包文件的注释中。
- 插件内使用的 3D 模型、图片等素材归各自作者所有，已在插件 manifest 的 `license` 字段中声明。

## 5. 容器基础镜像与其他

- 运行镜像基于 **Alpine Linux 3.20**（MIT 及各自组件许可证，详见 Alpine 发行说明）。
- 镜像中安装的 `ca-certificates`、`tzdata`、`unzip` 由 Alpine 官方仓库提供，适用各自许可证。
- GitHub Actions 使用的 `actions/checkout`、`docker/build-push-action` 等仅用于构建，不随产品分发。

## 6. 获取源码与许可证文本

- 上述所有许可证全文见 `LICENSES/` 目录（`GPL-3.0.txt`、`Apache-2.0.txt`、`MIT.txt`、`BSD-3-Clause.txt`、`MPL-2.0.txt`）。
- 对 MIT / BSD / Apache-2.0 组件的版权声明，请以各组件上游仓库的 LICENSE 文件为准。
- 对 GPLv3 的 FFmpeg，如需对应源码或有疑问，请联系 `sonrai@uncoverman.com`。

---

*本声明仅覆盖 Sonrai 官方发布的产物。若你自行替换了内置的 FFmpeg 或第三方组件，相应责任由你自行承担。*
