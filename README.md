# QMQ · 本地音乐播放器

QMQ 支持搜索 QQ 音乐、浏览榜单和歌单、播放音乐、查看同步歌词和下载歌曲。本仓库提供 Android 安装包、Windows 桌面版和单文件 HTML 演示。

[下载最新版](https://github.com/tlxxxx/QMQ-releases/releases/latest) · [查看历史版本和更新记录](https://github.com/tlxxxx/QMQ-releases/releases)

## 选择适合你的版本

| 版本 | 下载文件 | 系统要求与启动方式 |
| --- | --- | --- |
| Android | `QMQ-版本号-arm64.apk` | Android 7.0 或更新版本，ARM64 设备。下载 APK 后安装，升级时可直接覆盖安装。 |
| Windows x64 安装版 | `QMQ-版本号-windows-x64-setup.exe` | 运行安装程序，再从开始菜单打开 QMQ。 |
| Windows x64 免安装版 | `QMQ-版本号-windows-x64-portable.exe` | 下载后直接双击，在独立的 QMQ 窗口中运行。 |
| Windows x64 浏览器版 | `QMQ-版本号-windows-x64.zip` | 内置 Node.js。解压后双击 `Start-QMQ.bat`，在浏览器中运行。 |
| Windows（需 Node.js） | `QMQ-版本号-desktop.zip` | 安装 Node.js 22.18 或更新版本，解压后运行 `Start-QMQ.bat`。 |
| 单文件 HTML | `QMQ-版本号.html` | 用浏览器打开即可体验离线演示。在线播放和下载需要启动本地 QMQ 服务。 |

请在发布页底部的 **Assets** 中选择上表对应的文件。

Windows 安装版和免安装版都自带运行环境，无需额外安装 Node.js。

## 主要功能

- **音乐发现**：搜索歌曲，浏览榜单、导入歌单，并查看个人歌单和收藏。
- **播放与歌词**：切换播放队列，查看同步歌词和翻译，设置歌词字体与背景。
- **下载与整理**：按账号权益选择可用音质，可同时保存歌词和封面。

## 常见问题

**下载文件在哪里？** Windows 默认使用系统下载目录，Android 默认使用公共 `Download`。打开「设置 → 下载设置」可以选择其他目录或恢复默认。Android 7–9 使用公共 `Download` 时需要授予存储权限。更改目录后，新下载使用新位置，已有文件留在原处。

**为什么有的歌曲只能试听或无法下载？** 完整播放、下载和可选音质取决于 QQ 音乐账号的权益。账号登录状态保存在本机。

**Windows 浏览器版启动后没有打开页面？** 保持启动窗口运行，用浏览器访问 <http://127.0.0.1:3188>。如果启动窗口显示了不同的端口，以窗口中的地址为准。
