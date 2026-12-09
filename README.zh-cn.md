# HBuilderX Green Theme（HBuilderX 绿柔主题）

[English](README.md) | 中文

为 VS Code / HBuilderV 提供 HBuilderX 的「绿柔」浅色主题。界面颜色与语法高亮对齐 HBuilderX 内置绿柔主题：米色编辑区、绿色主调、近白工作台框架。

## 使用方式

- 安装后在颜色主题选择器中选择 `HBuilderX Green`（命令面板执行 `Preferences: Color Theme`）
- HBuilderV 中建议关闭 `workbench.experimental.modernUI`：关闭后标题栏为近白、活动标签为绿柔样式；开启时标题栏和状态栏会透出编辑区底色，与 HBuilderX 观感不一致
- 纯颜色主题，不修改任何编辑器行为与配置；禁用后立即恢复原有配色

## 配色理念

- 编辑区米色配深灰蓝正文，长时间书写更柔和
- 统一绿色主调：按钮、活动栏选中项、文本超链接、活动标签底部指示线
- 工作台框架近白：标题栏、状态栏与编辑区形成轻微层次
- 语法高亮对齐 HBuilderX 绿柔：模板、脚本、CSS 取色一致（见下方对比）

## 界面预览

工作台对比（从左到右：HBuilderX 绿柔、HBuilderV Modern UI 开 / 关）：

![工作台对比](docs/workbench-comparison.png)

同一份 `index.uvue` 的语法配色对比（从左到右：HBuilderX 绿柔、HBuilderV 修改前 / 修改后）：

![语法配色对比](docs/uvue-comparison.png)

## 兼容性

- VS Code `^1.85.0`，含 HBuilderV
- HBuilderV 建议关闭 `workbench.experimental.modernUI`（见「使用方式」）
- 少数宿主固定样式（标签关闭按钮、状态栏账户区、标题栏 AI 图标等）不受主题颜色键控制，现状与可选方案见仓库 `THEME_ISSUES.md`

## 开发

- 本地预览：用 HBuilderV / VS Code 打开本项目，按 `F5` 启动 Extension Development Host，在其中选择 `HBuilderX Green`
- 打包：安装依赖后执行 `npm run package`，VSIX 输出到 `dist/`
- 发布到市场前，在 `package.json` 中设置自己的 `publisher` 并完成发布配置
