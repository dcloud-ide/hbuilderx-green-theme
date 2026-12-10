# 更新日志

## 1.0.5 — 2026-12-09

- 文案：插件描述统一为「提供 HBuilderX 绿柔浅色主题」（中 / 英）

## 1.0.4 — 2026-12-09

- 国际化：默认显示语言与 README 改为简体中文（无匹配语言兜底）；英文环境使用 package.nls.en.json 与 README.en.md
- 打包：发布包排除开发文档（AGENTS.md、HBUILDERX_GREEN_THEME.md、THEME_ISSUES.md）

## 1.0.3 — 2026-12-09

- 文档：README 移除界面预览对比图引用；发布包不再包含 docs/ 素材目录

## 1.0.2 — 2026-12-09

- 元数据：补充 author、license、repository、bugs、homepage、keywords；publisher 统一为 dcloud-ide；打包脚本移除多余参数
- 文档：README 重写（简介 / 使用方式 / 配色理念 / 兼容性 / 开发）；新增本更新日志

## 1.0.1 — 2026-12-09

- 图标：重绘为 256x256 矢量版本，消除原 128 提取版放大后的锯齿
- 活动栏：新增右侧细分隔线（`activityBar.border`）

## 1.0.0 — 2026-12-09

- 初始正式版本：将 HBuilderX 绿柔浅色主题移植到 VS Code / HBuilderV，工作台颜色与语法高亮对齐 HBuilderX 内置绿柔主题
- 工作台配色：活动标签与背景同色、以底部绿线标识；文本超链接为绿色；编辑器、标签栏、面包屑统一 `#FEFCF2`
- 图标：新增插件图标 `icons/icon.png`（HBuilderX 绿盾 H，官方绿 `#1BA035`）
- 国际化：显示名 / 描述使用 package.nls（默认英文 + 简体中文）；README 拆分为英文主文档（README.md）与中文文档（README.zh-cn.md），互相链接
- 打包：新增 npm run package 脚本（vsce），打包产物输出到 dist/
- 文档：HBUILDERX_GREEN_THEME.md 记录主题制作过程，THEME_ISSUES.md 记录宿主固定样式的现状与限制
