English | [简体中文](README.zh-cn.md)

# HBuilderX Green Theme

A light green color theme for Visual Studio Code named `HBuilderX Green`.

## Local Preview

1. Open this project in HBuilderV or VS Code.
2. Press `F5` to launch the Extension Development Host.
3. In the new window, open the command palette and run `Preferences: Color Theme`.
4. Select `HBuilderX Green`.

After installing the extension, you can also select `HBuilderX Green` from the color theme picker in the current window.

In HBuilderV, if the editor is already beige but the title bar is also beige and the active tab is grey, open Settings, search for `workbench.experimental.modernUI` and turn it off to get the soft near-white title bar and green tabs. [Workbench comparison](docs/workbench-comparison.png) · [Syntax comparison of the same .uvue](docs/uvue-comparison.png)

## Project Structure

- `package.json` defines the extension metadata and theme contribution.
- `themes/hbuilderx-green-color-theme.json` defines workbench colors and syntax highlighting colors.
- `.vscode/launch.json` provides local debugging configurations for the theme extension.

## Packaging

After installing dependencies, generate the VSIX package with:

```bash
npm install
npm run package
```

Before publishing to the Visual Studio Marketplace, set your own `publisher` in `package.json` and finish the corresponding publishing configuration.
