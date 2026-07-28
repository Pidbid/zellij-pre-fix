# zellij-pre-fix

## 中文

Zellij 的正式版本更新节奏较慢，一些已经合并或确认有效的修复往往需要等待较长时间才能进入正式 Release。

`zellij-pre-fix` 因此而创建：在上游正式发布前，提供提前包含这些修复的预构建版本。

### 当前版本包含的修复

`0.44.3_fix_5324_5335_5357` 包含以下已合并到 Zellij 上游的 PR：

| PR | 功能 |
| --- | --- |
| [#5324](https://github.com/zellij-org/zellij/pull/5324) | 优化前台 Pane 命令探测，不再扫描主机上的全部进程。解决进程数量很多时新建 Pane/Tab 卡顿数十秒的问题。 |
| [#5335](https://github.com/zellij-org/zellij/pull/5335) | Windows Terminal 自动使用 VT 输入路径，修复 WSL、Vim、Claude CLI 等场景的多行粘贴，并改善 Kitty 键盘协议、Emoji 和鼠标输入支持。 |
| [#5357](https://github.com/zellij-org/zellij/pull/5357) | 修复长行在滚动区域底部自动换行后破坏回滚缓冲区的问题，解决 Codex 等 TUI 在窄 Pane/分屏中运行一段时间后无法向上滚动或历史输出丢失。 |

本项目不是 Zellij 官方项目，并继续使用 Zellij 的 MIT License。

## English

Zellij's official release cycle can be slow, so fixes that have already been merged or confirmed may take a long time to reach an official release.

`zellij-pre-fix` exists to provide prebuilt versions containing those fixes before the next upstream release.

### Included fixes

`0.44.3_fix_5324_5335_5357` includes the following PRs already merged upstream:

| PR | What it does |
| --- | --- |
| [#5324](https://github.com/zellij-org/zellij/pull/5324) | Avoids scanning the entire host process table when discovering foreground pane commands, preventing new Pane/Tab creation from stalling on hosts with many processes. |
| [#5335](https://github.com/zellij-org/zellij/pull/5335) | Routes Windows Terminal through the VT input path, fixing multiline paste in WSL, Vim, Claude CLI, and similar applications while improving Kitty keyboard, emoji, and mouse input support. |
| [#5357](https://github.com/zellij-org/zellij/pull/5357) | Fixes scrollback corruption after a long line wraps at the bottom of a scroll region, preventing lost history or broken scrolling in Codex and other TUIs running in narrow or split panes. |

This is not an official Zellij project and remains under Zellij's MIT License.
