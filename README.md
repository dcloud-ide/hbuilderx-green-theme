# HBuilderX Green Theme

这是一个 Visual Studio Code 深色主题插件的基础项目，主题名称为 `HBuilderX Green`。

## 本地预览

1. 使用 VS Code 打开当前项目目录。
2. 按 `F5` 启动 Extension Development Host。
3. 在新窗口中打开命令面板，执行 `Preferences: Color Theme`。
4. 选择 `HBuilderX Green`。

也可以直接在当前 VS Code 窗口中打开颜色主题选择器，搜索并选择 `HBuilderX Green`。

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
