# 主题问题记录

记录无法通过主题文件的 `colors` 和 `tokenColors` 单独解决、需要宿主补丁的问题。

**以下内容仅为记录，不在本项目中实施宿主补丁。** 本项目是主题插件，宿主文件（`resources/app/**`）不修改；这里保留现状分析和可选的宿主修改方案，供了解限制或向宿主团队反馈。

## 状态栏 DCloud 账户项

### 定位

状态栏左侧最前端显示一个账户项：人形图标加已登录账号名（未登录时显示“未登录”）。它的 DOM id 是 `status.dcloudAccount`，挂在 `.part.statusbar>.items-container>.statusbar-item` 上。

### 实现来源

- 该项由 HBuilderV 工作台内置的 `dcloudAccountStatusService` 创建，实现位于 `resources/app/out/vs/workbench/workbench.desktop.main.js`。
- 创建方式为 `statusbarService.addEntry(entry, "status.dcloudAccount", 0, {location: {id: "status.host", priority: Number.POSITIVE_INFINITY}, alignment: 0})`，`alignment: 0` 即状态栏左侧。
- `entry()` 返回 `{name: "DCloud 账号", text: "$(account) 账号名", ariaLabel, tooltip, command}`，**没有 `color` 字段**，因此图标与文字继承 `statusBar.foreground`。
- 工作台注册的 913 个颜色 ID 中没有 account 或 dcloud 专用键，主题扩展无法单独控制该项颜色。
- 宿主 `product.json` 的 `dcloudAccount` 配置启用了 DCloud 账户体系，同时隐藏了 VS Code 原生活动栏账户图标（`hideAccountsActivity: true`），所以界面上的账户入口只有这个状态栏项。

### 单点染色补丁

让账户项图标与文字显示主题绿 `#41A863`，且不影响状态栏其他项，可向宿主 `workbench.desktop.main.css` 末尾追加：

```css
.monaco-workbench .part.statusbar>.items-container>.statusbar-item#status\.dcloudAccount>.statusbar-item-label{color:#41A863!important}
```

宿主 CSS 路径为 `<HBuilderV安装目录>/resources/app/out/vs/workbench/workbench.desktop.main.css`。要点：

- id 含点号，选择器中写成 `#status\.dcloudAccount`。
- 图标是字体图标（codicon），颜色随 label 继承，无需单独规则。
- HBuilderV 升级或重装会覆盖宿主文件，补丁需要重新追加。

### 备选方案

- 修改工作台 JS，给 `entry()` 增加 `color` 字段并注册专用颜色键（如 `statusBarItem.dcloudAccountForeground`）。侵入更大，同样会被升级覆盖。
- 主题层面把 `statusBar.foreground` 整体改成绿色。会让行列、编码、CRLF 等所有状态栏文字一起变绿，不采用。

### 验证方式

1. 应用补丁后重新加载 HBuilderV 窗口。
2. 状态栏左侧账户项的图标和账号名显示为 `#41A863`。
3. 其他状态栏项颜色保持 `statusBar.foreground` 的 `#6B644D`。

## 标签关闭按钮

### 定位

编辑器标签卡右侧的关闭按钮（×），DOM 为 `.tabs-container>.tab>.tab-actions .action-label`。

### 实现来源

- × 图标颜色由 `.tab` 的 `color` 继承（`tab.activeForeground` / `tab.inactiveForeground`），VS Code 颜色注册表中没有独立的关闭按钮颜色键，主题无法单独改 × 的颜色，改 `tab.activeForeground` 会连标签文字一起改。
- 显示逻辑由宿主 CSS 的 `opacity` 控制：非活动标签默认 `opacity: 0`，活动标签、悬浮标签和脏文件为 `opacity: 1`。
- 悬浮到 × 时，宿主两条通用规则同时生效：`.monaco-workbench .monaco-action-bar:not(.vertical) .action-label:not(.disabled):hover` 垫一个圆角底块（颜色取自 `toolbar.hoverBackground`），`.monaco-action-bar:not(.vertical) .action-item .action-label:hover:not(.disabled)` 再叠加 1px 虚线框（颜色取自 `toolbar.hoverOutline`）。活动标签的绿底上底块原本为米色 `#FFFAE8`、与白色的 ×（`tab.activeForeground`）对比度接近 0，导致悬浮时看不清；本版本宿主 CSS 中 `tab.hoverBackground`（#DAEACE）没有任何使用。
- 主题侧现状：`toolbar.hoverBackground` 为半透明深色 `#0000001A`（曾试改全透明 `#00000000`，效果不佳已回退）。活动标签上悬浮块为深一档的绿色、白色 × 清晰可辨；该键是全局键，状态栏、工具栏、标题栏 AI 按钮等所有悬浮块会同步变化。

### 宿主 CSS 补丁

活动标签和非活动标签分开处理：× 默认与各自标签的背景同色（视觉不可见），只有悬浮到标签卡时变色显示，悬浮到 × 本身不额外改变样式：

```css
/* 活动标签：× 融入绿色背景，悬浮标签时变白 */
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab.active>.tab-actions .action-label{color:#41A863!important;opacity:1!important}
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab.active:hover>.tab-actions .action-label{color:#FFFFFF!important}
/* 非活动标签：× 融入米色背景，悬浮标签时显示绿色 */
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab:not(.active)>.tab-actions .action-label{color:#FFFAE8!important;opacity:1!important}
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab:not(.active):hover>.tab-actions .action-label{color:#41A863!important}
/* × 不显示额外底色和轮廓，只显示图标本身 */
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab>.tab-actions .action-label,
.monaco-workbench .part.editor>.content .editor-group-container>.title .tabs-container>.tab>.tab-actions .action-label:hover{background-color:transparent!important;outline:none!important}
```

HBuilderV 升级或重装后需要重新应用。

### 验证方式

1. 应用补丁后重新加载窗口。
2. 活动标签的 × 与绿色背景融为一体。
3. 非活动标签的 × 显示为绿色。
4. 悬浮到 × 上时颜色和背景都不变化。

## 标题栏 uni-agent AI 图标

### 定位

标题栏右侧的 AI 按钮，图形为机器人头加 AI 字样，尺寸 42×20。DOM 结构为 `.monaco-workbench .open-uni-agent-titlebar-item>.open-uni-agent-titlebar-icon`。

### 实现来源

- 宿主 CSS 位于 `resources/app/out/vs/workbench/workbench.desktop.main.css`。`.open-uni-agent-titlebar-icon` 通过 `background: url("../../media/ai-button-icon-light.svg") center / contain no-repeat` 渲染。
- 浅色主题使用 `resources/app/out/media/ai-button-icon-light.svg`，深色主题（`.vs-dark`、`.hc-black`）切换为 `ai-button-icon-dark.svg`。
- SVG 内的 `fill` 和 `stroke` 全部写死：浅色版为 `#424242`，深色版为 `#CCCCCC`。它不是 `currentColor`，也不经过任何主题颜色变量，所以主题扩展的颜色键无法改变图标颜色。
- 按钮容器本身已主题化：悬停背景用 `toolbar.hoverBackground`（当前为半透明深色 `#0000001A`），悬停轮廓用 `toolbar.hoverOutline`（1px 虚线），按下背景用 `toolbar.activeBackground`，这些在主题中已有对应值。

### 单点染色补丁

只能改宿主文件，两种等效做法：

1. 直接改 SVG（推荐）。把 `resources/app/out/media/ai-button-icon-light.svg` 中所有 `#424242` 替换为 `#41A863`；需要深色主题一致时，把 `ai-button-icon-dark.svg` 中所有 `#CCCCCC` 替换为 `#41A863`。
2. 在宿主 CSS 中把 `.open-uni-agent-titlebar-icon` 的 `background-image` 覆盖为绿色 data URI 版本的 SVG。

HBuilderV 升级或重装后宿主文件会被覆盖，补丁需要重新应用。

### 验证方式

1. 应用补丁后重新加载 HBuilderV 窗口。
2. 标题栏 AI 图标（机器人头加 AI 字样）显示为 `#41A863`。
3. 悬停背景跟随 `toolbar.hoverBackground`（当前为半透明深色 `#0000001A`）。

## Modern UI 标题栏与标签底色

### 定位

开启 `workbench.experimental.modernUI` 后，`.part.titlebar`、`.part.statusbar`、`.part.activitybar` 的底色，以及 `.tab.active` 活动标签的底色。

### 实现来源

- HBuilderV 5.39（VS Code 1.129.1）的 Modern UI 由宿主类名加固定 CSS 实现：
  - `.monaco-workbench.floating-panels>.monaco-grid-view{background-color:var(--vscode-editor-background)}` 提供工作台底层背景，标题栏透明后透出的就是它。
  - `.monaco-workbench.floating-panels .part.activitybar,.monaco-workbench.floating-panels .part.statusbar,.monaco-workbench.floating-panels .part.titlebar{background-color:transparent!important;border-color:transparent!important}` 强制三栏透明，带 `!important`，主题无法让其恢复不透明。
  - `.style-override .part.editor .tabs-container>.tab.active{background-color:color-mix(in srgb,var(--vscode-foreground) 18%,transparent)!important}` 绘制活动标签，浅色主题下由更具体的 `.style-override.monaco-workbench.vs` 变体取 10%。
- 该版本没有注册任何 Modern UI 专用颜色键（`modernUI.*`、`surface.*`、`modernTab.*`、`modernEditorTab.*`、`modernActivityBar.*`、`modernSideBar.*`、`statusBar.inactiveBackground` 等在 `workbench.desktop.main.js` 中均不存在）。
- 主题 `colors` 只生成 CSS 变量，无法覆盖带 `!important` 的宿主规则。

### 现状与方案

- 主题层无解：开启 Modern UI 后标题栏和状态栏显示 `editor.background` 米色 `#FFFAE8`，活动标签显示前景色叠加的 `#EBE9D8`，主题绿 `#41A863` 不生效，与 HBuilderX 绿柔的预期不符。
- 官方后续版本（vscode 仓库 `src/vs/workbench/contrib/modernUI/README.md` 的 "Modern UI theming"）已把这套实现改为标准颜色主题系统，注册了 `modernUI.shellBackground`（默认回退 `titleBar.activeBackground`）等键，主题可以用颜色键适配。等 HBuilderV 升级到这些版本后优先用颜色键，不再需要关闭该设置。
- 现在若要用宿主补丁修正（以下规则未在本项目实测，仅供了解），可向 `workbench.desktop.main.css` 末尾追加：

```css
.monaco-workbench.floating-panels>.monaco-grid-view{background-color:var(--vscode-titleBar-activeBackground)}
.style-override.monaco-workbench.vs .part.editor .tabs-container>.tab.active{background-color:#41A863!important;color:#FFFFFF!important}
```

  第一段把底层背景改为标题栏色，标题栏、状态栏随之一同取 `#FFFEFA`；第二段用同等特异性、后出现的方式覆盖浅色主题的活动标签 `color-mix` 规则。宿主升级或重装会覆盖补丁，需要重新追加。

### 验证方式

1. 应用补丁后重新加载 HBuilderV 窗口。
2. 标题栏拖拽区取色为 `#FFFEFA`，活动标签为 `#41A863`。
3. 关闭 `workbench.experimental.modernUI` 后行为不变。
