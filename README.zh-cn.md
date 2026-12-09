[English](README.md) | 简体中文

# HBuilderX Green Theme

这是一个 Visual Studio Code 浅色主题插件的基础项目，主题名称为 `HBuilderX Green`。

## 本地预览

1. 使用 HBuilderV 或 VS Code 打开当前项目目录。
2. 按 `F5` 启动 Extension Development Host。
3. 在新窗口中打开命令面板，执行 `Preferences: Color Theme`。
4. 选择 `HBuilderX Green`。

安装插件后，也可以在当前窗口的颜色主题选择器中选择 `HBuilderX Green`。

在 HBuilderV 中，如果编辑区已经是米色，但标题栏也是米色、活动标签偏灰，打开设置，搜索 `workbench.experimental.modernUI` 并关闭，即可显示绿柔的近白标题栏和绿色标签。[工作台截图对比](docs/workbench-comparison.png) · [同一份 .uvue 的语法配色对比](docs/uvue-comparison.png)

## 项目结构

- `package.json` 定义插件元数据和主题贡献点。
- `themes/hbuilderx-green-color-theme.json` 定义界面颜色与语法高亮颜色。
- `.vscode/launch.json` 提供主题插件的本地调试配置。

## 打包

安装依赖后，可以使用以下命令生成 VSIX 安装包。

```bash
npm install
npm run package
```

发布到 Visual Studio Marketplace 前，需要在 `package.json` 中设置自己的 `publisher`，并完成对应的发布配置。
