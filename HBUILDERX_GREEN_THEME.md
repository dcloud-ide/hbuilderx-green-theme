# HBuilderX 绿柔主题制作记录

## 目标

本项目的目标运行环境是 HBuilderV。HBuilderV 使用 VS Code 的 Monaco 工作台和主题颜色注册表，主题文件需要使用 HBuilderV 实际消费的颜色键。

HBuilderX 原生版本使用 Qt、Scintilla 和 QSS。HBuilderX 的颜色键可以作为颜色来源和视觉参考，不能直接作为 HBuilderV 的主题键使用。

## HBuilderX 颜色来源

HBuilderX 绿柔主题由以下资源共同组成。

- `<HBuilderX源码目录>/HBuilder/resources/themes/default.xml` 提供工作台基础颜色。
- `<HBuilderX源码目录>/Install/root/global/plugins/theme-default/themes/light_defaults.json` 提供默认主题颜色，并覆盖 `default.xml` 中的同名键。
- `<HBuilderX源码目录>/Install/root/global/plugins/theme-default/themes/default/Default.xml` 提供 Scintilla 语言语法颜色。
- `<HBuilderX源码目录>/HBuilder/resources/themes/default.qss` 和 `theme-frameless.qss` 消费 Qt 专用颜色键。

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

Windows 实测中，两次都选中了工作区里的 `HBuilderX Green`。开启 Modern UI 时，工作台带有 `floating-panels` 和 `style-override` 类。此时 `.part.titlebar` 和 `.part.statusbar` 背景透明，露出下层的 `editor.background`。活动标签则使用半透明前景色叠在标签栏上。即便 `--vscode-titleBar-activeBackground` 已经是 `#FFFEFA`，拖拽区的像素仍然是 `#FFFAE8`。在设置中关闭 `workbench.experimental.modernUI` 即可恢复主题底色。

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

项目树普通文字取 `list.foreground` 的 `#46433C`，在 HBuilderV 中写入 `sideBar.foreground`。Qt 的 `QTreeView::item:selected:!active` 仍使用绿色，因此失焦选中行也用 `#41A863`。侧栏分隔线为 `#D8CA9E`，标签栏与编辑区之间则同为米色。编辑器垂直滚动条在参考截图中的手柄底色为 `#F1E5C3`，HBuilderV 的 `scrollbarSlider.background` 同时影响其他滚动条。

标签悬停色取 `light_defaults.json` 的最终值 `#DAEACE`。Qt 的非活动编辑器组用 `#79C18A` 绘制该组的选中标签，对应 `tab.unfocusedActiveBackground`。HBuilderV 加载工作台颜色时需要十六进制字符串，原来的 `rgba(...)` 导致标签悬停色和终端选区色均被解析为 `#FF0000`。终端的 40% 不透明度用 `#BCD68D66` 表示。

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

## 验证方式

主题文件需要完成以下检查。

1. 使用 Node.js 解析 `themes/hbuilderx-green-color-theme.json`。
2. 确认 `titleBar.activeBackground`、`titleBar.inactiveBackground` 和 `titleBar.border` 都是 `#FFFEFA`。
3. 确认顶部菜单使用 `menubar.selectionBackground`、`menubar.selectionForeground` 和 `menubar.selectionBorder`。
4. 确认主题文件中不再使用文档中列出的 HBuilderX 专用键和未注册键。
5. 执行 `git diff --check`。
6. 在 HBuilderV Extension Development Host 中重新加载窗口，并重新选择 `HBuilderX Green`。
7. 在同一开发宿主切换 `workbench.experimental.modernUI`，分别检查 `.part.titlebar`、底层 `.monaco-grid-view`、`.tab.active` 和 `.part.statusbar` 的计算背景。对照截图时从空白处取色，避开图标、文字和抗锯齿边缘。
