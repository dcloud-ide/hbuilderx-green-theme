# HBuilderX 绿柔主题制作记录

## 目标

本项目的目标运行环境是 HBuilderV。HBuilderV 使用 VS Code 的 Monaco 工作台和主题颜色注册表，主题文件需要使用 HBuilderV 实际消费的颜色键。

HBuilderX 原生版本使用 Qt、Scintilla 和 QSS。HBuilderX 的颜色键可以作为颜色来源和视觉参考，不能直接作为 HBuilderV 的主题键使用。

## HBuilderX 颜色来源

HBuilderX 绿柔主题由以下资源共同组成。HBuilderX 5.x 的编辑器使用 Monaco 渲染，语法色以 `light_defaults.json` 的 `tokenColors` 为准（Markdown 标题为 `#154431` 等绿色系，已用安装版实测截图确认），旧版 Scintilla 的 `Default.xml` 不再参与编辑器渲染，仅保留作历史参考。

- `<HBuilderX安装目录>/plugins/theme-default/themes/default.xml` 提供工作台基础颜色。
- `<HBuilderX安装目录>/plugins/theme-default/themes/light_defaults.json` 提供编辑器语法色（`tokenColors`）。
- `<HBuilderX安装目录>/plugins/theme-default/themes/default/Default.xml` 是旧版 Scintilla 语言样式。
- `<HBuilderX安装目录>/plugins/theme-default/themes/default.qss` 和 `theme-frameless.qss` 消费 Qt 专用颜色键。

HBuilderX 的最终颜色合并顺序是先加载 `default.xml`，再用主题 JSON 的 `colors` 覆盖同名键。主题 JSON 中重复出现的颜色键以最终值为准。

## HBuilderV 顶部区域

HBuilderV 的自定义标题栏在关闭 `workbench.experimental.modernUI` 时使用以下颜色键。

- `titleBar.activeBackground` 控制活动窗口标题栏和 `titlebar-drag-region` 所在区域。
- `titleBar.inactiveBackground` 控制非活动窗口标题栏。
- `titleBar.border` 控制标题栏底部边界。
- `titleBar.activeForeground` 控制标题栏文字和顶部菜单文字。
- `menubar.selectionBackground` 控制顶部菜单项选中背景。
- `menubar.selectionForeground` 控制顶部菜单项选中文字。
- `menubar.selectionBorder` 控制顶部菜单项选中边框。

`titlebar-drag-region` 自身透明，通过父级显示背景。最小化、最大化和关闭按钮共用标题栏底色，悬停效果由宿主 CSS 绘制。

Windows 实测中，两次都选中了工作区里的 `HBuilderX Green`。开启 `workbench.experimental.modernUI` 时，工作台带有 `floating-panels` 和 `style-override` 类，宿主 CSS 强制 `.part.titlebar` 和 `.part.statusbar` 背景透明（`!important`），露出下层 `.monaco-grid-view` 上的 `editor.background`；活动标签由 `foreground` 的半透明叠加绘制。即便 `--vscode-titleBar-activeBackground` 已经是 `#FFFEFA`，拖拽区的像素仍然是 `#FFFAE8`。HBuilderV 5.39 的 Modern UI 没有注册专用颜色键，主题无法覆盖这些宿主规则，详见 [Modern UI 颜色键](#modern-ui-颜色键)。在设置中关闭 `workbench.experimental.modernUI` 即可恢复主题底色。

| 窗口取色位置 | HBuilderX 绿柔 | HBuilderV 开启 Modern UI | HBuilderV 关闭 Modern UI |
| --- | --- | --- | --- |
| 顶部菜单旁空白 | `#FFFEFA` | `#FFFAE8` | `#FFFEFA` |
| 活动文件标签底色 | `#41A863` | `#EBE9D8` | `#41A863` |
| 状态栏空白 | `#FFFDF4` | `#FFFAE8` | `#FFFDF4` |
| 普通编辑区 / 当前行 | `#FFFAE8` / `#E8DFC4` | `#FFFAE8` / `#E8DFC4` | `#FFFAE8` / `#E8DFC4` |

[工作台截图对比](docs/workbench-comparison.png)

本主题使用以下值。

```json
{
  "titleBar.activeBackground": "#FFFEFA",
  "titleBar.inactiveBackground": "#FFFEFA",
  "titleBar.border": "#FFFEFA",
  "menubar.selectionBackground": "#EBEBEB",
  "menubar.selectionForeground": "#000000",
  "menubar.selectionBorder": "#00000000"
}
```

## Modern UI 颜色键

HBuilderV 5.39 基于 VS Code 1.129.1。该版本的 Modern UI 只加类名和 CSS，没有注册专用颜色键（在 `workbench.desktop.main.js` 中搜索 `modernUI.shellBackground`、`surface.background`、`modernTab.activeBackground`、`modernEditorTab.activeBackground`、`modernPanel.border`、`modernActivityBar.background`、`modernSideBar.background`、`editorGroupHeader.connectedTabsBackground`、`statusBar.inactiveBackground` 均为 0 处）。标题栏、状态栏和标签的底色由宿主 CSS 固定：

```css
.monaco-workbench.floating-panels>.monaco-grid-view{background-color:var(--vscode-editor-background)}
.monaco-workbench.floating-panels .part.activitybar,.monaco-workbench.floating-panels .part.statusbar,.monaco-workbench.floating-panels .part.titlebar{background-color:transparent!important;border-color:transparent!important}
.style-override .part.editor .tabs-container>.tab.active{background-color:color-mix(in srgb,var(--vscode-foreground) 18%,transparent)!important}
```

其中活动标签在浅色主题下由更具体的 `.style-override.monaco-workbench.vs` 规则取 `foreground` 10% 的 `color-mix`，与实测的 `#EBE9D8` 吻合。这些规则带 `!important` 或写在宿主样式表内部，主题的 `colors` 只能生成 CSS 变量，无法覆盖。

VS Code 官方后来把这套实现改成了标准颜色主题系统，在 `src/vs/workbench/contrib/modernUI/README.md`（Modern UI theming）中列出了主题作者可用的键：

- `modernUI.shellBackground`（默认 `titleBar.activeBackground`）和 `modernUI.inactiveShellBackground`（默认 `titleBar.inactiveBackground`）控制浮动面板四周 shell 的背景；标题栏本身继续使用 `titleBar.*`。
- `surface.background` / `surface.foreground` / `surface.border` 提供面板框架的共享底色、前景和边框，`editor.border`、`modernPanel.border`、`modernActivityBar.border`、`modernSideBar.border` 分区域覆盖。
- `modernTab.*` / `modernEditorTab.*` 覆盖活动、悬停标签的底色、前景和操作按钮背景；`editorGroupHeader.connectedTabsBackground` 控制 connected 标签条底色（默认等于 `editorGroupHeader.tabsBackground`）。
- `modernActivityBar.*` / `modernActivityBarItem.*` 控制活动栏，`modernSideBar.background` / `.foreground` / `.border` 控制两侧侧栏。
- `statusBar.inactiveBackground` 控制非活动窗口状态栏，未设置时保持 `statusBar.background`。

在 5.39 上写入这些键不会报错，但会被宿主忽略。等 HBuilderV 升级到注册这些键的版本后，本主题可以添加 `modernUI.shellBackground` 等适配值，届时不再需要关闭该设置。

## 颜色映射

| HBuilderX 颜色键 | HBuilderV 颜色键 | 处理方式 |
| --- | --- | --- |
| `editor.background` | `editor.background` | 直接映射 |
| `editor.foreground` | `editor.foreground` | 直接映射 |
| `editor.selection` | `editor.selectionBackground` | 语义映射 |
| `editor.unactive_selection.background` | `editor.inactiveSelectionBackground` | 语义映射 |
| `editor.caretLine` | `editor.lineHighlightBackground` | 语义映射 |
| `editor.selectRegion` | `editor.findRangeHighlightBackground` | 行为近似 |
| `editorSuggestWidget.background` | `editorSuggestWidget.background` | 直接映射 |
| `editorSuggestWidget.foreground` | `editorSuggestWidget.foreground` | 直接映射 |
| `editorSuggestWidget.selectedBackground` | `editorSuggestWidget.selectedBackground` | 直接映射 |
| `editorSuggestWidget.border` | `editorSuggestWidget.border` | 直接映射 |
| `menubar.background` | `titleBar.activeBackground` | 结构映射 |
| `menubar.item.selected.background` | `menubar.selectionBackground` | 键名映射 |
| `menu.background` | `menu.background` | 直接映射 |
| `menu.item.selected.background` | `menu.selectionBackground` | 键名映射 |
| `editor.linenumber` | `editorLineNumber.foreground` | 键名映射 |
| `editor.indentguide` | `editorIndentGuide.background1` | 键名映射 |
| `editor.whitespace` | `editorWhitespace.foreground` | 键名映射 |
| `editor.hyperlink` | `editorLink.activeForeground` | 键名映射 |
| `editor.indicator.sameword` | `editor.wordHighlightBorder` | 视觉近似 |

项目树普通文字取 `list.foreground` 的 `#46433C`，在 HBuilderV 中写入 `sideBar.foreground`。Qt 的 `QTreeView::item:selected:!active` 仍使用绿色，因此失焦选中行也用 `#41A863`。侧栏分隔线为 `#D8CA9E`，标签栏与编辑区之间则同为米色。编辑器滚动条此前照搬参考截图的不透明手柄底色 `#F1E5C3`，HBuilderV 的 `scrollbarSlider.background` 同时影响其他滚动条和 minimap，实色会显示为实心块。改为 `#CFB56A` 加透明度：默认 40%（`#CFB56A66`），悬停与拖动 70%（`#CFB56AB3`）。`minimapSlider.*` 因金色在缩略图上偏深，改用中性灰，颜色取主题阴影灰 `#B4B4B4`：默认 40%（`#B4B4B466`），悬停与拖动 70%（`#B4B4B4B3`）。

标签悬停色取 `light_defaults.json` 的最终值 `#DAEACE`。Qt 的非活动编辑器组用 `#79C18A` 绘制该组的选中标签，对应 `tab.unfocusedActiveBackground`。HBuilderV 加载工作台颜色时需要十六进制字符串，原来的 `rgba(...)` 导致标签悬停色和终端选区色均被解析为 `#FF0000`。终端的 40% 不透明度用 `#BCD68D66` 表示。

拖放遮罩 `editorGroup.dropBackground` 照搬 HBuilderX 的不透明 `#41A863`，在 HBuilderV 中拖动文件或文件夹时会铺满整个编辑区、遮住全部内容。改为 `#41A8632E`（约 18% 不透明度，与 VS Code 浅色主题的拖放提示强度一致）。

编辑器悬浮与校验提示弹窗背景按实拍取色从 `#FFFFFF` 改为 `#FFFCF2`，与 HBuilderX 的米白弹窗一致；该键同时影响工作台 tooltip 的底色。

弹窗中"查看问题""快速修复"等操作链接的颜色由 `textLink.foreground` 控制（宿主 CSS 里 `.monaco-hover .hover-row.status-bar .actions .action-container a`、`.monaco-link`、`.monaco-hover a` 均绑定 `--vscode-textLink-foreground`）。原值 `#0D1171` 偏近黑蓝，改为标准链接蓝 `#006AB1`；`textLink.activeForeground` 由绿色 `#26A95E` 同步为同一蓝色，编辑器内链接 `editorLink.activeForeground` 也一并改为 `#006AB1`。

## Vue 编辑器实拍

两端打开同一份 `index.uvue`，从原版截图的文字笔画取色，再核对 HBuilderV 中 Monaco 实际渲染的词元。`<template>` 的尖括号和标签名同为 `#2467C7`。CSS 的 `height: 100px` 中，属性名、数字、单位分别为 `#3C7A03`、`#D33682`、`#859900`。规则按 Vue 和 CSS 作用域匹配，其他语言沿用各自的语法颜色。

图中保留了两端各自的字体、行高与编辑器装饰。原版的 `CRLF` 来自行尾符显示，Monaco 的蓝色括号来自括号对着色设置。[修改前后截图](docs/uvue-comparison.png)

## Markdown 语法 scope

HBuilderX 的 Markdown 高亮使用 `markup.heading.hN.markdown` 一类 scope，HBuilderV 内置语法（1.129）的标题 scope 是 `heading.N.markdown`，标题文字为 `entity.name.section.markdown`，`#` 号为 `punctuation.definition.heading.markdown`。直接照搬 HBuilderX 的标题规则在 HBuilderV 中不会生效。主题按 HBuilderV 的实际 scope 重写，并补齐 H5/H6、Setext 标题、粗体、斜体、删除线、列表符号、分隔线、表格和转义字符。颜色沿用 HBuilderX 浅色主题的值，H5/H6 按 H1-H4 的绿色渐变延伸为 `#1FAD86`、`#28C79B`。

## 条件编译 scope

HBuilderX 的条件编译高亮使用 `comment.conditional.*` scope，HBuilderV 由 `hbuilderx-language-basics` 的注入语法提供（`uni.conditional.line-comment.injection`、`uni.conditional.block-comment.injection`、`uni.conditional.html-comment.injection`），实际 scope 为 `meta.preprocessor.conditional.uni`、`keyword.control.directive.conditional.uni-conditional`、`variable.other.condition.uni-conditional`、`variable.other.constant.platform.uni-conditional`、`variable.language.version.uni-conditional`、`constant.numeric.version.uni-conditional`、`keyword.operator.comparison.uni-conditional`、`keyword.operator.logical.uni-conditional`、`punctuation.definition.group.uni-conditional` 等。原来的 `comment.conditional.*` 规则在 HBuilderV 中不生效。按实际 scope 重写后，指令关键字为 `#577909`，平台名为 `#268BD2` 粗体，版本号为 `#D33682`，运算符为 `#577909`，指令整体为注释灰 `#95A3AB` 斜体。

## 已清理的无效键

以下键来自 HBuilderX 主题资源，HBuilderV 没有对应的颜色注册项，因此没有继续写入主题文件。

- `menubar.background`
- `menubar.foreground`
- `menubar.item.selected.background`
- `editorLink.foreground`
- `editorSuggestWidget.link`
- `editorSuggestWidget.statusBarBackground`
- `statusBarItem.iconForeground`
- `statusBarItem.iconBackground`
- `list.foreground`
- `outline.background`
- `progressBar.chunkBackground`
- `settings.headerDescriptionForeground`
- `scrollbarSlider.contrastBackground`
- `scrollbarSlider.contrastHoverBackground`

## 无法由主题文件完全复现的部分

以下 HBuilderX 行为依赖 Qt QSS 或 Scintilla，HBuilderV 主题文件没有一一对应的控制点。

- `titlebar.sysmenu.hover.background` 无 HBuilderV 标准颜色键。
- HBuilderX 关闭按钮的悬停和按下颜色由 HBuilderV 宿主 CSS 控制。
- `editorSuggestWidget.statusBarBackground` 在 HBuilderX 中可以使用渐变，HBuilderV 主题颜色使用单一颜色值。
- `editor.selectRegion` 在 HBuilderX 中通过 Scintilla 行 marker 实现，HBuilderV 的 `editor.findRangeHighlightBackground` 具有不同的作用范围。
- HBuilderX `Default.xml` 使用 Scintilla lexer style，HBuilderV `tokenColors` 使用 TextMate scope。两者只有在 scope 语义一致时才能直接对应。

如果需要像素级复刻这些部分，需要修改 HBuilderV 工作台，增加颜色注册项并让窗口控件 CSS 使用这些变量。单独的主题扩展无法覆盖宿主中固定的 CSS。

状态栏 DCloud 账户项和标题栏 uni-agent AI 图标的宿主补丁方法见 [THEME_ISSUES.md](THEME_ISSUES.md)。

## 双端对比流程

使用同一测试项目，在 HBuilderX 原生版和 HBuilderV 沙盒扩展宿主中逐文件对比颜色。

### 测试项目

`<测试项目目录>/Uniappx-Theme` 是 uni-app x 测试项目，覆盖模板、UTS、样式和 Markdown 语法：`pages/index/index.uvue`、`components/theme-card/theme-card.uvue`、`utils/color-utils.uts`、`styles/global.css`、`styles/theme.scss`、`App.uvue`、`main.uts`、`pages.json`、`manifest.json`、`index.html`、`README.md`。

### 启动方式

HBuilderX 原生版直接打开测试项目：

```powershell
& "<HBuilderX安装目录>/HBuilderX.exe" "<测试项目目录>/Uniappx-Theme"
```

HBuilderV 使用独立 user-data-dir 启动沙盒扩展宿主，并预置主题：

```json
// <测试项目目录>/hbuilderv-theme-sandbox/User/settings.json
{
  "workbench.colorTheme": "HBuilderX Green",
  "workbench.startupEditor": "none",
  "window.restoreWindows": "none"
}
```

```powershell
& "<HBuilderV安装目录>/bin/cli.cmd" --extensionDevelopmentPath "<主题插件目录>" --user-data-dir "<测试项目目录>/hbuilderv-theme-sandbox" "<测试项目目录>/Uniappx-Theme"
```

### 对比方法

1. 两端分别打开同一文件，滚动到相同位置。
2. 截屏后从空白处取色，避开图标、文字和抗锯齿边缘，对比背景、前景、关键字、字符串、注释、数字、标签、属性等颜色值。
3. Scintilla 与 Monaco 的字体、行高、缩进不同，只能对比颜色值，不能逐像素对齐。
4. 差异项回写主题文件后重新加载宿主复查。

## 批量语法验证

使用 `vscode-textmate` 离线加载 HBuilderV 内置语法（`source.uts`、`text.html.vue`、`source.css`、`source.css.scss`、`text.html.markdown`、`source.json`）和本主题的 `tokenColors`，对 `Uniappx-Theme` 测试项目的 8 个文件逐行 tokenize 并匹配颜色，全程不操作 UI。验证文件：`main.uts`、`pages/index/index.uvue`、`components/theme-card/theme-card.uvue`、`App.uvue`、`styles/global.css`、`styles/theme.scss`、`README.md`、`pages.json`。

主题已按 HBuilderX 5.42 的 `light_defaults.json` 整体对齐：

| scope | 主题值 | 原值 |
| --- | --- | --- |
| `keyword` / `storage` / 运算符 | `#859900` | `#577909` |
| `constant.numeric` | `#D33682` | `#9B3AFF` |
| `string.regexp` | `#D30102` | `#CF5628` |
| `comment` | `#93A1A1` 斜体 | `#95A3AB` |
| `entity.name.class` / `entity.name.type` | `#268BD2` 非斜体 | `#364BC0` 斜体 |
| `support.type` / `support.class` | `#3C7A03` | `#364BC0` |
| `constant.language` / `boolean` | `#B58900` | `#9B1CEB` |
| `constant.other` | `#CB4B16` | `#9B1CEB` |
| `variable.language` | `#268BD2` | `#364BC0` |
| `entity.name.tag` / 标签括号 | `#2367C7` | `#2369B6` / `#808040` |
| `text.html.markdown` 正文 | `#373224` | `#3E4B53` |
| `punctuation` | 删除全局规则 | 标点回退默认 `#3E4B53`，Markdown `#` 号跟随标题级别色 |

UTS 专属规则：变量和属性名 `#3E4B53`，标点 `#3E4B53`，字符串引号 `#248C85`，`storage.type.ts` 为 `#859900`，函数名 `#AE7A00`，类型名 `#268BD2` 非斜体。

验证结果：README、pages.json、CSS、SCSS、uvue 的 token 颜色与 HBuilderX 5.42 截图一致（Markdown 标题绿色、行内代码洋红、引用粉紫斜体等）。

## 验证方式

主题文件需要完成以下检查。

1. 使用 Node.js 解析 `themes/hbuilderx-green-color-theme.json`。
2. 确认 `titleBar.activeBackground`、`titleBar.inactiveBackground` 和 `titleBar.border` 都是 `#FFFEFA`。
3. 确认顶部菜单使用 `menubar.selectionBackground`、`menubar.selectionForeground` 和 `menubar.selectionBorder`。
4. 确认主题文件中不再使用文档中列出的 HBuilderX 专用键和未注册键。
5. 执行 `git diff --check`。
6. 在 HBuilderV Extension Development Host 中重新加载窗口，并重新选择 `HBuilderX Green`。
7. 在同一开发宿主切换 `workbench.experimental.modernUI`，分别检查 `.part.titlebar`、底层 `.monaco-grid-view`、`.tab.active` 和 `.part.statusbar` 的计算背景。对照截图时从空白处取色，避开图标、文字和抗锯齿边缘。
