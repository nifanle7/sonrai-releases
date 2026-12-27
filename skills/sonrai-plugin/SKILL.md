---
name: sonrai-plugin
description: Develop, modify, debug, build, publish or review Sonrai player-style plugins (external plugins under plugin-repos/, e.g. galaxy-xmas-tree, forest-concert). Use when the user asks to create a new player style plugin, change an existing plugin's visuals/behavior/layout, fix car-head-unit white flash / flicker / lyric panel / mobile layout issues, package or publish a plugin, sync the official plugin index, or review plugin code against the two official plugins. Triggers include plugin id like official.galaxy-xmas-tree / official.forest-concert, manifest.json, dist/entry.js, WebGL particle tree, lyrics overlay, album/queue layout, mobile centering, car browser degradation.
---

# Sonrai 播放样式插件开发 Skill

## 适用范围

Sonrai 的**外部播放样式插件**：独立仓库（`plugin-repos/<name>/`），
`manifest.json` + `src/entry.ts` + `style.css`，编译出 `dist/entry.js`，打 tag 由 CI 发 Release。
宿主运行时：`apps/web/src/plugins/runtime.ts` / `types.ts`；宿主播放页：`apps/web/src/components/FullScreenPlayer.tsx`。

两个官方参照插件：
- `plugin-repos/galaxy-xmas-tree-sonrai-plugin`（星河圣诞树，WebGL2 程序化粒子 + HDR 泛光）
- `plugin-repos/forest-concert-sonrai-plugin`（森林音乐会，Three.js + GLB 模型 + 音频驱动）

## 先读文档

按顺序读（都在仓库根）：
1. `docs/PLUGIN-PITFALLS.md` —— **必读**，两个官方插件的实战踩坑清单（本文是其操作化摘要）
2. `docs/PLUGIN-DEV-GUIDE.md` —— SDK API 与目录结构基础
3. `docs/DESIGN-PLAYER-PLUGIN.md` —— 设计背景（需要时）

## 任务路由

| 用户意图 | 去做 |
| --- | --- |
| 新建插件 | 复制插件仓库模板；按 `PLUGIN-DEV-GUIDE.md` §1 建 manifest/src/style/scripts；实现 `create` 工厂 |
| 改视觉 / 布局 | 优先改 `style.css` 与 `src/entry.ts` 的渲染参数；布局只用 `transform`，不要改 canvas 尺寸 |
| 专辑 / 队列布局异常 | 见「CSS 作用域」：插件 CSS 可能误伤了宿主通用类 |
| 移动端布局错乱 | 见「移动端布局」：桌面左移规则必须限定 `[data-tier='desktop']` |
| 按钮高亮看不清 / 配色不对 | 见「配色与主题」：全局播放栏按钮走宿主 token，插件别打补丁 |
| 白屏 / 闪烁 / 车机问题 | 走下面「白屏排查」流程 |
| 歌词面板问题 | 走下面「歌词排查」流程 |
| 打包 / 发布 | 走下面「发布流程」；**不要漏掉官方索引同步** |
| 代码审查 | 对照下面「必检清单」逐项检查 |

## 白屏排查（最重要）

车机浏览器切视图 / 切歌偶发白屏，逐个确认：

1. **宿主是否复用插件实例**：检查 `FullScreenPlayer.tsx` 中 play/lyrics 是否合并为单个
   `<PluginStage key={manifest.id}>`。若两个视图各写一个在不同 JSX 位置 → 切换会卸载重建 →
   新建 WebGL 首帧前露白。这是最深层的根因，插件内部修复无效。
2. **所有 `canvas.width/height` 赋值路径**是否先比对后备缓冲尺寸；ResizeObserver 空转回调
   必须跳过（赋值同值也会清空 WebGL 缓冲区）。
3. 是否有 ±2px 滞后忽略微抖。
4. WebGL 是否 `preserveDrawingBuffer:true`；canvas 是否 `background:#000` 兜底。
5. FBO 是否 attach 后检查完整性、RGBA16F 是否回退 RGBA8。
6. `destroy()` 是否释放全部资源并 `loseContext()`。

验证方法：车机 UA + 1280×720 触摸视口，给 canvas 埋点记录 `width` setter 调用次数与元素身份；
高频切换视图 / 切歌，要求赋值为 0、canvas 为同一元素。

## 歌词排查

- **点歌词不显示、点播放才显示**：`update()` 必须响应 `changed.has('view')`，
  从 `_ctx.getState().view` **现取**并同步 `this.view`（宿主 view 变化不走 `subscribe`）；
  `applyState()` 里也要同步。
- **歌词文字看不见**：`mask-image` / `backdrop-filter` 不能加在面板本身，要放到 `::before`
  伪层（`z-index:-1`），文字层不受遮罩。
- **歌名位置随视图变**：歌词面板做绝对定位浮层（`position:absolute`），舞台保持整宽，
  不要改成 grid 两列。
- **歌词区宽度抖动**：面板宽度由内容撑开时，高亮行只改颜色 / `text-shadow` / `transform:scale`；
  面板宽度固定（浮层/绝对定位）时，**可以**改字号，对齐宿主黑胶高亮 `clamp(21px, 2.8vw, 30px)` +
  字重 800（P1 v1.5.2）。
- **高亮行滚动定位偏差**：字号变大后行高重排，`scrollTo` 用 `requestAnimationFrame` 延后一帧；
  切回歌词视图时重置 `lyricIndex = -1` 强制重定位。
- **歌词显示 `[mm:ss.xxx]` 时间戳**：服务端 LRC 解析不认负数时间戳，插件按行剥掉行首
  `[..]`（同步歌词和纯文本两条分支都处理，P1 v1.4.8）。

## CSS 作用域（专辑 / 队列布局异常）

- 插件 CSS 选择器必须限定在**插件专属类**（`.srp-xmas*`、`.plugin-stage-host`、`data-tier`/`data-view`）。
- 别覆盖宿主通用类（如 `.fls-stage-inner`）：它是播放/歌词/**专辑/队列**共用的。P1 曾用
  `.fls-style-xxx .fls-stage-inner { max-width:none; width:100% }` 让 canvas 铺满，结果专辑/队列
  也变通栏（v1.5.1 修复）。正确做法：只覆盖 `.fls-stage-inner.plugin-stage-host`。

## 移动端布局

- 桌面歌词视图左移居中（`translateX(-14%)`）**必须限定 `[data-tier='desktop']`**；移动端/低配
  `transform:none`，否则继承左移导致树不居中（P1 v1.4.8）。
- 移动端是上下布局：歌词面板 `left:8px; right:8px; bottom:8px; max-height:34vh`；歌名/歌手
  （`.srp-xmas-info`）上移到浮层上方 `bottom: calc(34vh + 18px)` 并加大字号，否则被盖住。
- 移动端歌词文字居中 `text-align:center`。

## 配色与主题

- 插件作用域内重映射 `--accent`/`--on-accent` 只影响 `.fls` 内的宿主控件。
- **宿主全局播放栏（`.player-bar`，如心动模式按钮 `.heartbeat-btn`）不在 `.fls` 内**，
  用宿主主题变量；插件**不要**用根标记（`html.sonrai-xmas-active`）覆盖全局按钮。
  高亮按钮前景色应为 `var(--on-accent)`（写死 `#fff` 在 `--on-accent` 为黑的主题上看不清）。

## 降级与车机

- 档位判断用 `window.innerWidth`，**不要**用 canvas 宽（歌词布局会压缩 canvas）。
- 车机大屏（≥900×380 横屏）恢复 `full`，不要降级为静态；检测 UA + 宽横屏 + coarse + noHover。
- 省电 / `prefers-reduced-motion` 才降级；粒子数分级（P1 58000/32000/14000）。

## 发布流程（每次完成都做三件事）

1. **截图效果**：桌面 / 车机 / 移动端，播放视图 + 歌词视图。
2. **`dist` 下生成插件包**：
   ```bash
   cd plugin-repos/<plugin>
   npm run build          # src/entry.ts → dist/entry.js
   npm run validate       # manifest 校验
   npm run package        # dist/<id>-<version>.zip，打印 sha256
   ```
3. **安装到主库并运行验证**：
   ```bash
   # 登录拿 cookie
   curl -c /tmp/c.txt -X POST http://localhost:4535/api/v1/auth/login \
     -H 'Content-Type: application/json' -d '{"username":"admin","password":"sonrai-demo"}'
   # 上传安装（替换）
   curl -b /tmp/c.txt -X POST 'http://localhost:4535/api/v1/player-plugins/install?conflict=replace' \
     -F 'file=@dist/<id>-<version>.zip'
   # 确认 version/enabled，跑运行截图
   ```
4. 发布 GitHub：先在 `CHANGELOG.md` 写好版本内容，再
   `git add -A && git commit && git push origin main && git tag -a vX.Y.Z -m "..." && git push origin vX.Y.Z`
   → CI 自动打包发 Release。P1 的 release.yml 会从 CHANGELOG 提取正文。
5. **同步官方索引（漏了会被旧版覆盖）**：
   - 更新 `plugins-index/official.json` 与 `apps/server/internal/plugins/official_index.json`
     两处的 version / url / sha256；
   - **重建服务端二进制**（`//go:embed`，`cd apps/server && CGO_ENABLED=0 go build ... -o ../../bin/sonrai ./cmd/sonrai`）；
   - 重启服务；再次安装验证版本稳定。
6. 跑回归：`cd apps/web && node player-regression.mjs`。

## 必检清单（提交前逐项确认）

- [ ] 每个 `canvas.width/height` 赋值前都有尺寸比对（含 ResizeObserver）
- [ ] ±2px 滞后；`preserveDrawingBuffer:true` + 黑色背景兜底
- [ ] FBO attach 后检查完整性 + HDR 回退；`destroy()` 彻底释放 + loseContext
- [ ] `update()` 与 `applyState()` 都同步 `view`；布局只用 transform
- [ ] 歌词 mask 在 `::before`；高亮字号只在面板宽度固定时可改
- [ ] 插件 CSS 只覆盖插件专属类（`.srp-xmas*` / `.plugin-stage-host`），不动 `.fls-stage-inner` 等宿主通用类
- [ ] 桌面左移/居中规则限定 `[data-tier='desktop']`，移动端 `transform:none` 且 info 不被歌词浮层遮挡
- [ ] 全局播放栏按钮配色走宿主主题 token，插件不用根标记覆盖
- [ ] 歌词文本剥残留 LRC 时间戳；滚动定位 rAF 延后、切视图重置索引
- [ ] 档位用 `window.innerWidth`；车机大屏不降级
- [ ] 资源包内 assets + `?v=` 缓存 busting，打包剥离查询串
- [ ] manifest `sdk:^1.x`、`slots` 含 `stage`、能力白名单
- [ ] CHANGELOG 已写；dist 包 sha256 与索引两处一致；服务端已重建
- [ ] 主库安装验证 + 三端截图；回归通过

## 常见误区

- ❌ 只改插件、不改宿主：宿主卸载重建实例导致的白屏，插件层修不掉。
- ❌ 只跑 `npm run build` 不重建主库：Web 资源通过 `cp -R apps/web/dist/. apps/server/web/dist/` 内嵌进二进制，必须同步 + 重建 + 重启。
- ❌ 装完插件就发布：服务重启时官方索引会把插件覆盖回旧版。
- ❌ 把 mask 加在歌词面板上：文字会被一起淡掉。
- ❌ 用 `width` 做布局位移：改变 canvas 尺寸 → 缓冲区重建 → 闪白。
- ❌ 覆盖 `.fls-stage-inner` 等宿主通用类：会误伤专辑/队列布局，只改 `.plugin-stage-host`。
- ❌ 让移动端继承桌面 `translateX` 左移：树会偏出屏幕，移动端布局要单独写。
- ❌ 在插件里给全局播放栏按钮打补丁：应改宿主主题 token（`--on-accent`）。
