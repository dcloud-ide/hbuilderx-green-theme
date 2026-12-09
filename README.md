# HBuilderX Green Theme

English | [中文](README.zh-cn.md)

The HBuilderX "Green" light theme for VS Code / HBuilderV. Workbench colors and syntax highlighting are aligned with the built-in HBuilderX green theme: a beige editor, a green accent, and a near-white workbench frame.

## Usage

- After installing, select `HBuilderX Green` in the color theme picker (run `Preferences: Color Theme` from the command palette)
- In HBuilderV, turning off `workbench.experimental.modernUI` is recommended: with it off, the title bar is the soft near-white and active tabs use the green style; with it on, the title bar and status bar show the editor background instead, which does not match HBuilderX
- Color-only theme: it changes no editor behavior or settings; disabling it immediately restores your previous colors

## Color Philosophy

- A beige editor with dark slate text for long, comfortable sessions
- One green accent: buttons, the active activity bar item, text links, and the active tab's bottom indicator
- A near-white workbench frame: title bar and status bar, layered subtly against the editor
- Syntax highlighting matches the HBuilderX green theme across template, script, and CSS (see comparisons below)

## Preview

Workbench comparison (left to right: HBuilderX, HBuilderV with Modern UI on / off):

![Workbench comparison](docs/workbench-comparison.png)

The same `index.uvue` across syntax colors (left to right: HBuilderX, HBuilderV before / after):

![Syntax comparison](docs/uvue-comparison.png)

## Compatibility

- VS Code `^1.85.0`, including HBuilderV
- HBuilderV: turning off `workbench.experimental.modernUI` is recommended (see Usage)
- A few host-fixed styles (tab close button, status bar account item, title bar AI icon) are not controlled by theme color keys; current status and options are documented in `THEME_ISSUES.md`

## Development

- Local preview: open this project in HBuilderV / VS Code, press `F5` to launch the Extension Development Host, and select `HBuilderX Green`
- Packaging: after `npm install`, run `npm run package`; the VSIX is written to `dist/`
- Before publishing to the marketplace, set your own `publisher` in `package.json` and complete the publishing setup
