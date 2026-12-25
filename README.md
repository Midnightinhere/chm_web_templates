# 5echm_web_templates

DND5e 不全书 WebHelp 模板。模板保留 WinCHM / `wcp2web` 占位符，输出纯静态 HTML5 站点。

传统Chm的模板请查看 chm_templates 分支留档。

## 结构

- `index.htm`：现代 WebHelp Shell；顶部工具栏、响应式侧栏和单个正文 iframe。
- `webhelpcontents.htm`：保留 `($NAVIGATION$)` 的目录树、即时目录过滤和展开状态。
- `webhelpindex.htm`、`webhelpbookmark.htm`：索引与本地书签。
- `webhelpsearch.htm`：未配置搜索仓库时使用的本地 `data.js` 搜索回退。
- `assets/`：Shell、导航、正文注入样式及原生 JavaScript。

`wcp2web` 生产构建会用 `5echmweb_search/webhelpsearch.htm` 覆盖本仓库的本地搜索回退页。WebHelp 模板仅用于网页壳；CHM 正文源与 CHM 输出不依赖这些现代样式。

用 WinCHM 时，将本仓库文件复制到 WinCHM 的 `webhelp` 模板目录。自动构建方式见 `5echm_web_build` 与 `DND5e_chm/.github/workflows/build-web.yml`。

## 正文颜色对比度修复

现代 Shell 会在正文 iframe 中加载 `assets/webhelp-contrast.js`。工具按 WCAG 对比度计算实际渲染后的文字和背景，只对低于阈值的文字临时提高前景色，不修改生成的 topic 文件；半透明背景、渐变背景和不可见节点会跳过。可在正文 iframe 控制台使用 `WebHelpContrast.audit()` 查看报告，使用 `WebHelpContrast.restore()` 恢复原色，或 `WebHelpContrast.setMode("off")` 关闭自动修复。单页可在根元素设置 `data-webhelp-contrast-threshold="3"` 调整阈值；确需保留装饰性低对比度文字时，可给节点加 `data-webhelp-contrast-ignore`。

## 审判庭主题

- 颜色：各样式表顶部的变量块（`webhelp-shell.css`、`webhelp-nav.css`、`webhelp-topic.css`、`content-enhance.css`、`webhelp-compat.css`）。
- 版式：`assets/inquisition-shell.css`（外壳）、`inquisition-nav.css`（目录与搜索）、`inquisition-topic.css`（正文），与上游样式分开存放，便于合并上游更新。
- 图片：`assets/dh-inquisition-i.png`（顶栏徽记）、`assets/dh-aquila.png`（文末鹰徽），均为单色遮罩，由 CSS 上色；`assets/dh-favicon.png`（标签页图标）。
- 目录图标：可展开的目录项统一用 `assets/dh-icon-codex.png`（单色遮罩），单独的页面不带图标，规则在 `assets/inquisition-nav.css`。
- 数据板模式：`assets/inquisition-dataslate.css`，以深色主题为底，另加 `data-theme="dataslate"`（外壳）与 `data-webhelp-flavor="dataslate"`（目录、正文）。
- 默认主题为深色；如需改回浅色，修改 `index.htm`、`assets/webhelp-prepaint.js` 与 `assets/webhelp-shell.js` 中的默认值。
