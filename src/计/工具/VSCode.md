# VS Code

> [官网](https://code.visualstudio.com/)；[下载](https://code.visualstudio.com/download)；

## 快捷操作

| 快捷键              | 说明                          |
| ------------------- | ----------------------------- |
| `Ctrl P`            | 按文件名快速打开文件          |
| `Ctrl Shift P`      | 打开命令面板（`F1` 同效）     |
| `Ctrl Shift F`      | 在全工作区搜索                |
| `Ctrl F` / `Ctrl H` | 当前文件查找 / 替换           |
| `Ctrl G`            | 跳转到指定行号                |
| `Ctrl Shift O`      | 按符号（函数、类等）跳转      |
| `Ctrl /`            | 行注释 / 取消注释             |
| `Alt ↑` / `Alt ↓`   | 上移 / 下移当前行             |
| `Shift Alt ↑ / ↓`   | 向上 / 向下复制当前行         |
| `Shift Alt F`       | 格式化代码                    |
| `F2`                | 重命名符号（全项目同步修改）  |
| `F12` / `Alt F12`   | 跳转定义 / 预览定义           |

新建 HTML 文件后输入 `!` 再按 `Enter`，可快速生成 HTML 骨架。

命令面板中常用：`Trim Trailing Whitespace`（裁剪行尾空白）、`Toggle Word Wrap`（自动换行）、`Preferences: Open Settings (JSON)`。

终端中可用 `code .` 打开当前目录，`code --extensions-dir "D:\vscode-ext"` 指定插件目录启动。

## 设置

settings.json 位置：Windows `%APPDATA%\Code\User\settings.json`，macOS `~/Library/Application Support/Code/User/settings.json`，Linux `~/.config/Code/User/settings.json`。

### 字体 JetBrainsMono

安装字体：下载 [JetBrains Mono](https://www.jetbrains.com/lp/mono/#support-languages) 字体，进入 `fonts\ttf` 目录，全选-右键-安装。

设置 VS Code：文件->首选项->设置，搜索 `Editor: font family`，修改 `Consolas, 'Courier New', monospace` 为 `JetBrains Mono, 'Courier New', monospace`，`Ctrl S` 保存即可生效，未生效重启 VS Code。

### 其他常用设置

- 目录缩进值：搜索 `Tree: Indent`（`workbench.tree.indent`）
- 空文件夹折叠：搜索 `Explorer: Compact Folders`（`explorer.compactFolders`）
- 插件安装路径修改：启动参数加 `--extensions-dir`，参考 [插件安装路径修改](https://www.zhihu.com/question/57671963)

### 常用 settings.json

```json
{
  "editor.fontFamily": "JetBrains Mono, 'Courier New', monospace",
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "editor.trimAutoWhitespace": true,
  "files.autoSave": "afterDelay",
  "workbench.tree.indent": 16,
  "explorer.compactFolders": false
}
```

## 插件

Git 源代码管理为原生自带，无需安装。

| 插件                                                                | 说明               |
| ------------------------------------------------------------------- | ------------------ |
| Chinese (Simplified) (简体中文) Language Pack for Visual Studio Code | 中文界面           |
| Code Runner                                                         | 显示运行按钮       |
| Code Debugger                                                       | 显示调试按钮       |
| VS Code Counter                                                     | 代码行数统计       |
| Remote - SSH                                                        | 远程连接服务器开发 |
| WSL                                                                 | 连接 WSL 开发      |
| Prettier                                                            | 代码格式化         |
| ESLint                                                              | JS/TS 代码检查     |
| GitLens                                                             | 行级 Git 提交历史  |
| Markdown All in One                                                 | Markdown 编辑增强  |
| Error Lens                                                          | 行内显示错误警告   |
| Live Server                                                         | 静态页面热更新预览 |

> [Get started with Docker remote containers on WSL 2](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)；
