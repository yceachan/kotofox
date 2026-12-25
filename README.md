# Kotofox

Kotofox 把 Musicfox 播放器、tmux 后台会话和 Kotonoha 桌面歌词整合到一个 KDE 应用入口。关闭播放器窗口后，音乐继续播放，托盘仍可控制播放和歌词。

当前版本是 Fedora 44 x86_64、KDE Wayland 和 Qt 6.11 环境下的本机原型。跨机器安装与回滚脚本留待功能审阅后处理。

## 构建与首次试用

在仓库根目录执行 [`./build-local.sh`](build-local.sh)。脚本在 `/tmp` 中编译依赖并解包开发用 RPM，不安装系统软件包。构建产物位于 `.packages/kotofox-0.1.0-fedora44-x86_64.tar.gz`。

> 歌词库构建依赖脚本中指定版本的 Qt 和 LayerShellQt 开发包。Fedora 44 软件源更新后，先核对这些版本是否仍可下载。

构建需要 Go、Rust、C/C++ 工具链和本机安装的 Kotonoha 0.2.3。试用包内含 Musicfox、Kotonoha、按 Qt 6.11 重编译的歌词库和 UniDesktop 托盘库。运行时使用系统的 Python、PyQt6、qasync、aiohttp、dbus-fast、Ghostty 和 tmux。

首次试用时，在仓库根目录执行以下命令。[`try-local.sh`](try-local.sh) 遇到已有的 `~/.local/lib/kotofox` 目录会停止，保留原安装。

```sh
tar -xzf .packages/kotofox-0.1.0-fedora44-x86_64.tar.gz -C /tmp
/tmp/kotofox-0.1.0/try-local.sh
~/.local/bin/kotofox open
```

## 播放与桌面歌词

从 KDE 应用菜单打开 Kotofox，可将入口固定到任务栏。重复打开会恢复同一个 Ghostty 窗口。执行 `~/.local/bin/kotofox manage` 可打开管理窗口。

- **后台播放**　Kotofox 复用默认 tmux 服务中的 `musicfox` 会话，沿用现有 tmux 和 Ghostty 配置。关闭窗口或按 `Ctrl+Z` 后会话继续运行。
- **托盘控制**　右键托盘可切歌、暂停、显示或隐藏播放器窗口和桌面歌词、切换歌词穿透并打开歌词设置。“退出 Kotofox，保留播放”关闭管理进程和歌词。“退出并停止播放器”还会关闭 `musicfox` 会话。
- **桌面歌词**　Kotonoha 通过 MPRIS 跟随 Musicfox，沿用原有歌词来源与缓存。首次启动时将外观配置复制到 `~/.config/kotofox/lyrics.json`，之后独立保存。Kotofox 只注册一个托盘，与独立运行的 Kotonoha 共用实例锁，两者不能同时启动。

## 上游依赖

**UniDesktop SDK** 使用官方 [v0.2.1](https://github.com/UniDesktop/SDK/releases/tag/v0.2.1)，构建脚本固定到发布提交 [`a74bd2c`](https://github.com/UniDesktop/SDK/commit/a74bd2cf372efad2407d6be4b57739e682cf1d9a)。该版本已包含 [Linux 托盘菜单修复 #3](https://github.com/UniDesktop/SDK/pull/3)。KDE 通过 `Menu` 属性取得对象路径，再调用 `GetLayout` 读取菜单。构建时直接从官方源码编译 `libuda_ffi.so`，无需额外托盘补丁。

**Musicfox 5.1.1** 仍应用[本地播放补丁](musicfox-playback.patch)。升级时可分两部分核对上游实现。

- [Beep 播放与切歌 #774](https://github.com/go-musicfox/go-musicfox/pull/774) 处理 FLAC 元数据分批到达、正常读到文件末尾和启动失败后的队列推进。连续失败次数受 `maxPlayErrCount` 限制。
- [媒体键恢复播放 #710](https://github.com/go-musicfox/go-musicfox/pull/710) 已合入上游。重启后首次按托盘播放键会加载上次保存的曲目。

包内 `manifest.json` 记录各组件来源和文件校验值。核对托盘库时查看 `uda_source`、`uda_tag`、`uda_commit` 和 `sha256["lib/libuda_ffi.so"]`。

## 代码与验证

[`src/main.py`](src/main.py) 管理进程和窗口，[`src/player.py`](src/player.py) 管理 tmux 会话，[`src/tray.py`](src/tray.py) 通过 UniDesktop C 接口创建托盘并分发菜单事件，[`src/lyrics.py`](src/lyrics.py) 对接 Kotonoha。

| 用途 | 命令 |
| --- | --- |
| 测试隔离 tmux 会话的生命周期 | `python3 -m unittest discover -s tests -v` |
| 检查本机运行状态 | `~/.local/bin/kotofox status` |
| 查看服务日志 | `journalctl --user -u kotofox.service` |

[2026 年 10 月 5 日的实机记录](review.html) 由当时的 [evidence.json](evidence.json) 生成，保留了官方发布前验证托盘修复时使用的 fork 提交。
