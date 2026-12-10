# AGENTS.md

## 项目边界

本项目是 **Visual Studio Code / HBuilderV 主题插件**（扩展）。交付物只有插件自身的文件：

- `package.json`（插件元数据与主题贡献点）
- `themes/hbuilderx-green-color-theme.json`（界面颜色与语法高亮）
- `package.nls.json`（默认中文）/ `package.nls.en.json`（英文）（manifest 本地化）
- `README.md`（默认中文）/ `README.en.md`（英文）
- 文档：`HBUILDERX_GREEN_THEME.md`（制作记录）、`THEME_ISSUES.md`（宿主侧问题记录）

## 禁止事项

- **禁止修改 HBuilderV / VS Code 的宿主文件**，包括安装目录下的 `resources/app/**`（如 `workbench.desktop.main.css`、`workbench.desktop.main.js`、`product.json` 等）。解决颜色问题只能通过插件文件。
- 不使用命令行参数、SendKeys 模拟输入等方式反复激活宿主窗口做自动化对比（会抢占焦点、干扰用户正常使用）。
- 不改用户设置（`settings.json`）来间接改变 UI 行为；这是用户自己的配置，不属于插件项目。

## 允许事项

- 修改插件自身的颜色定义和文档。
- 用 `vscode-textmate` 离线加载 HBuilderV 内置语法与主题 `tokenColors` 做颜色验证（纯 Node 进程，不启动 UI）。
- 只读方式分析宿主资源（`product.json`、内置语法、颜色注册表）以确定正确的主题键名；分析结论写入文档，不落到宿主补丁。

## 宿主限制的处理方式

主题颜色键无法控制的宿主固定样式（例如标签关闭按钮、状态栏 DCloud 账户项、标题栏 uni-agent AI 图标）：只在 `THEME_ISSUES.md` 中记录现状与可选方案，说明为什么插件做不到，不在本仓库实施宿主补丁。
