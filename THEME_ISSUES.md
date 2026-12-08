# 主题问题记录

记录无法通过主题文件的 `colors` 和 `tokenColors` 单独解决、需要宿主补丁的问题。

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

## 标题栏 uni-agent AI 图标

### 定位

标题栏右侧的 AI 按钮，图形为机器人头加 AI 字样，尺寸 42×20。DOM 结构为 `.monaco-workbench .open-uni-agent-titlebar-item>.open-uni-agent-titlebar-icon`。

### 实现来源

- 宿主 CSS 位于 `resources/app/out/vs/workbench/workbench.desktop.main.css`。`.open-uni-agent-titlebar-icon` 通过 `background: url("../../media/ai-button-icon-light.svg") center / contain no-repeat` 渲染。
- 浅色主题使用 `resources/app/out/media/ai-button-icon-light.svg`，深色主题（`.vs-dark`、`.hc-black`）切换为 `ai-button-icon-dark.svg`。
- SVG 内的 `fill` 和 `stroke` 全部写死：浅色版为 `#424242`，深色版为 `#CCCCCC`。它不是 `currentColor`，也不经过任何主题颜色变量，所以主题扩展的颜色键无法改变图标颜色。
- 按钮容器本身已主题化：悬停背景用 `toolbar.hoverBackground`，按下背景用 `toolbar.activeBackground`，悬停轮廓用 `toolbar.hoverOutline`，这些在主题中已有对应值。

### 单点染色补丁

只能改宿主文件，两种等效做法：

1. 直接改 SVG（推荐）。把 `resources/app/out/media/ai-button-icon-light.svg` 中所有 `#424242` 替换为 `#41A863`；需要深色主题一致时，把 `ai-button-icon-dark.svg` 中所有 `#CCCCCC` 替换为 `#41A863`。
2. 在宿主 CSS 中把 `.open-uni-agent-titlebar-icon` 的 `background-image` 覆盖为绿色 data URI 版本的 SVG。

HBuilderV 升级或重装后宿主文件会被覆盖，补丁需要重新应用。

### 验证方式

1. 应用补丁后重新加载 HBuilderV 窗口。
2. 标题栏 AI 图标（机器人头加 AI 字样）显示为 `#41A863`。
3. 悬停背景保持 `toolbar.hoverBackground` 的 `#FFFAE8`。
