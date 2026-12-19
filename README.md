# 终端配置与工具手册

这份手册介绍如何调整终端里的中英文显示、用 Zsh 切换项目和查找历史命令，以及用 Git 审查代码改动。各节可以独立使用。

想快速找到文件或搜索代码，可以从[工具手册](#工具手册)开始。[阅读与配色](#阅读与配色)以 macOS 上的 Rex 为例，其他终端可参考字体和色值。通过 SSH 连接 Linux 时，字体和配色在本地终端设置，命令行工具装在执行命令的主机上。换机时可参考[用 AI 恢复终端配置](#用-ai-恢复终端配置)。

## 阅读与配色

Atlas Slate 使用不透明的灰蓝背景，正文用浅灰色，注释和历史建议用稍暗的灰色。调整字号和行高时，可以对照一段带中文注释的代码，检查中英文是否对齐、上下两行是否容易分辨。不同终端的行高单位可能不同。

| 项目 | 参考设置 |
| --- | --- |
| 西文与代码 | JetBrains Mono Regular，14 pt，字重 400，粗体用 Bold |
| 中文 | macOS 使用 PingFang SC（苹方简体），其他系统可选本机已有的中文等宽字体。Emoji 由系统显示 |
| 排版 | 在字体自然行高上增加 5%，字距调整 0，关闭编程连字 |
| 颜色 | 深色，sRGB，不透明。背景 `#303642`，正文 `#E6E9EF`，次要文字 `#AAB4C1` |
| Rex | 保持 Classic，开启 Improve text contrast，关闭 Force theme palette for text 和 Display P3。保留原生工具栏与窗格布局 |

### Atlas Slate 调色板

将下方内容保存为 Ghostty 格式的主题文件 `Atlas Slate`。在 Rex 中，打开 Settings → Themes → Import Theme 导入。已安装同一主题时可直接选用。Zsh 的历史建议颜色需单独设置。

```ini
background = #303642
foreground = #E6E9EF
palette = 0=#232831
palette = 1=#FF928F
palette = 2=#8BDBAF
palette = 3=#EDCB86
palette = 4=#91C4FF
palette = 5=#CFAEF4
palette = 6=#81DAD8
palette = 7=#D3DAE5
palette = 8=#99A5B8
palette = 9=#FFAFA5
palette = 10=#A1EAC4
palette = 11=#F6D796
palette = 12=#AFD7FF
palette = 13=#E2C1FF
palette = 14=#A0ECE8
palette = 15=#F7F9FB
```

## 输入与项目切换

- 以下按键以配置了补全、历史搜索和自动建议的 Zsh 为例。使用标准编辑模式和 Oh My Zsh 的 Git 插件。Starship 单行提示符显示路径和 Git 分支，例如 `~/work/atlas (main) >`。上一条命令成功时箭头为绿色，失败时为红色。SSH 会话中额外显示主机名。
- Tab 正常补全，Shift+Tab 反向选择，右方向键接受灰色历史建议。上下键按当前输入前缀查历史，Ctrl+R 模糊查找。保留共享历史与去重，启用语法高亮。
- Ctrl+A / Ctrl+E 跳到行首或行尾，Ctrl+U 清整行，Ctrl+W 删前一个词，Ctrl+L 重绘屏幕。保留 `ll`、`la`、`l`。
- 在支持 Shift+Enter 的 AI 命令行工具中，可用它换行。保留各程序原生的快捷键和通知，避免全局改键影响其他程序。使用 Rex 时，可把长任务放在单独的会话中运行。

## 工具手册

装好 `fd` 和 `fzf` 后，在项目目录里试试 `fd -t f | fzf`。输入文件名中的几个字母，按回车打印选中的路径，按 Esc 取消。表里的 `y` 和 `lg` 分别是自定义的 Zsh 函数和别名。未配置时可以直接用 `yazi` 浏览文件、用 `lazygit` 查看改动。

| 想做什么 | 工具与入口 | 怎么用 |
| --- | --- | --- |
| 从一个项目跳到另一个 | [zoxide](https://github.com/ajeetdsouza/zoxide) · `z` / `zi` | 先用 `cd` 去过一次项目目录，之后用 `z atlas` 匹配访问记录。记不清名字时用 `zi` 交互选择。保留原来的 `cd`。 |
| 浏览目录、预览文件 | [Yazi](https://yazi-rs.github.io/docs/quick-start/) · `y` | ↑ ↓ 选择，→ 进入，← 返回。用 `y` 启动后按 `q` 退出，Shell 跟到最后一个目录。只想查看、不想切换目录时直接运行 `yazi`。 |
| 找回以前执行过的命令 | [fzf](https://github.com/junegunn/fzf) · Ctrl+R | 输入几个片段，例如 `git stat`。回车把命令放回编辑行，确认后再回车执行。Esc 取消。 |
| 按名字找文件 | [fd](https://github.com/sharkdp/fd) · `fd` | `fd -i search` 搜名字，`fd -e tsx` 列出 TSX 文件，`fd -t d components` 只找目录。 |
| 在文件内容里找代码 | [ripgrep](https://github.com/BurntSushi/ripgrep) · `rg` | `rg -n 'useSearch' src` 显示文件和行号，`rg -l 'useSearch' src` 只列文件名。默认尊重 Git 忽略规则。 |
| 审查 AI 修改了什么 | [Lazygit](https://github.com/jesseduffield/lazygit) · `lg` | 在 Git 仓库内打开，切到 Files，用 ↑ ↓ 看差异。空格会真实暂存或取消暂存，提交前先看清文件。按 `?` 查帮助，`q` 退出。 |
| 看清具体改动 | [Delta](https://dandavison.github.io/delta/) · `git diff` | 直接运行 `git diff` 看未暂存改动，`git diff --staged` 看已暂存改动，`git show` 看最近提交。进入分页器时按 `q` 退出。 |

### 一次典型的代码审查

1. 用 `zi` 选择已经访问过的项目，或用 `cd` 打开项目。
2. 用 `fd -t f | fzf` 模糊找文件，或用 `rg -n 'TODO' .` 查找代码里的待办事项。
3. 用 `y` 预览相关文件。回到项目根目录后，运行 `git status --short` 和 `git diff`。
4. 用 `lg` 逐个文件检查，确认要提交的内容后再暂存。最后用 `git diff --staged` 复查。新建且未跟踪的文件要单独查看。

## 已验证的配置细节

以下配置于 2026-12-18 在 macOS 上验证。版本号用于区分配置语法和菜单位置，无需安装相同版本。

- **Rex 1.0.0** 使用 Settings → Terminal → Typography。行高输入 `5`，表示额外增加 5%。Advanced Font Settings 中把 PingFang SC 放在后备字体首位。字号可从 14 pt 开始，按屏幕缩放比例调整。
- **Zsh** 使用 `zoxide init zsh`，`lg` 是 `lazygit` 的别名。`y` 使用临时文件接收 Yazi 的 `--cwd-file`，正常退出后才进入有效目录。Ctrl+R 加载 fzf 的历史组件，不接管 Tab。Starship 仅在 SSH 会话显示主机名。
- **Yazi 25.4.8** 使用 `[manager]`、目录比例 `[3, 3, 10]`，保留 e / o 打开、Enter 进入目录。选中行用 `#91C4FF` 底和 `#232831` 字，当前路径用 `#81DAD8`。升级时检查新版的 `[mgr]` 和文件打开参数。
- **Delta 0.18.2** 用 Git 的 `pager.diff`、`pager.show`、`pager.log` 指向 `delta`。使用 Nord 语法主题、单栏、深色与行号。删除行底色 `#503940`，强调 `#78434D`。新增行底色 `#27443F`，强调 `#2F6250`。临时查看原始差异可用 `git --no-pager diff`。
- **Lazygit 0.50.0** 使用 [该版本的分页配置](https://github.com/jesseduffield/lazygit/blob/v0.50.0/docs/Custom_Pagers.md)，将 `git.paging.colorArg` 设为 `always`，`git.paging.pager` 设为 `delta --dark --paging=never`，避免界面内嵌套分页。选中行底色 `#45556A`。

## 用 AI 恢复终端配置

1. 先确认本次目标主机和范围。只讨论时保持只读。实施前检查工具版本、现有同名命令和快捷键，备份将要修改的设置。保留原开发环境、凭据和项目配置。
2. 在 Mac 上按需补齐 JetBrains Mono、Zsh 插件、Starship 以及上表工具。使用 Rex 时，用 `rex client ls` 和 `rex -C <客户端 ID> actions` 检查当前能力。优先使用 Rex 的设置界面或受支持的客户端操作，不为配置额外打开远程控制。参考 [Mac 设置文档](https://www.superlogical.com/rex/docs/reference/mac-settings)。
3. Zsh 只初始化一次 zoxide 和 fzf。用 Yazi 的 `--cwd-file` 实现 `y`，`lg` 指向 `lazygit`。保留 Tab 和右方向键分工。真彩色环境使用目标次要文字色，低色环境回退到可读的灰色。Yazi 跟随深色调色板，保留原文件管理快捷键。
4. Git 和 Lazygit 只在交互查看时分页，脚本、重定向和管道保留原始输出。用普通交互终端验证，AI 运行命令的环境可能自带 `NO_COLOR` 和 `GIT_PAGER=cat`，不要为测试而全局覆盖它们。
5. 通过 SSH 连接 Linux 时，在远端按需配置 Shell 和工具，在本地终端设置字体。不要直接套用 Mac 的 Homebrew 路径。普通 SSH 与远程 Rex Server 的持久会话不同，只有明确指定的开发机才配置服务。不要默认在生产机安装软件。
6. 用新交互 Shell 检查补全、目录跳转、历史搜索，再用临时 Git 仓库验证中文、操作符 `!= => ->`、文件预览、增删行和暂存区。对照实际显示核实字体和颜色。报告已完成的项目与差异。
7. 如需更新这份手册，只修改 README，记录已验证的设置。示例使用占位符，不提交真实主机地址、用户名、凭据、历史命令、私有项目路径、偏好设置数据库或备份。
