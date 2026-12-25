# Macorca

macOS 屏幕共享的 Windows 客户端：在 Windows 上查看和控制 Mac。

这个仓库只放安装包。请在 [Releases](../../releases/latest) 下载 `Macorca-<版本>-setup.exe`。各版本的变化见 [更新记录](CHANGELOG.md)。

- 需要 64 位 Windows 10（1809）或更新的系统，Mac 上要打开“系统设置 → 通用 → 共享 → 屏幕共享”。
- 只为当前用户安装，不需要管理员权限。
- 安装包没有代码签名证书，Windows 第一次运行时可能会提示“未知发布者”。
- 0.1.1 起，程序会检查新版本，点“更新”后才下载安装。检查时只发送程序的版本号，可以在设置里关闭。

每个版本都附有所用 FFmpeg（LGPL）和 nv-codec-headers 的源码压缩包，许可声明在安装目录的 `licenses` 文件夹里。`latest.json` 供程序检查更新，不用下载。

---

A Windows client for macOS Screen Sharing: see and control a Mac from Windows.

This repository holds only the installers. Download `Macorca-<version>-setup.exe` from [Releases](../../releases/latest). What changed in each version is in the [changelog](CHANGELOG.md).

- Needs 64-bit Windows 10 (1809) or later. On the Mac, turn on System Settings → General → Sharing → Screen Sharing.
- Installs for the current user, without administrator rights.
- The installer has no code signing certificate, so Windows may warn about an unknown publisher the first time.
- From 0.1.1 on, the program looks for new versions and installs one only after you click Update. The check sends nothing but the version of the program and can be turned off in the settings.

Every release includes the source archives of the FFmpeg (LGPL) and nv-codec-headers versions it uses; the licenses are in the `licenses` folder of the installation. `latest.json` is for the program's update check; you do not need it.
