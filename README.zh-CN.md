<img src="icon.png" width="96" alt="">

# Macorca

[English](README.md)

在 Windows 电脑上查看和控制你的 Mac。Macorca 连接的是 macOS 自带的“屏幕共享”，Mac 上不用安装任何东西。

**[下载最新版本](../../releases/latest)** · [更新记录](CHANGELOG.zh-CN.md)

## 功能

### 连接

- 自动找到局域网和 Tailscale 网络里的 Mac，也可以按地址手动添加。
- 连接过的 Mac 显示为卡片，带上次断开时的画面；保存了密码的，点一下就连接。
- 密码保存在 Windows 凭据管理器里。
- 意外断线后，点一下就能在原窗口重新连接。

### 画面

- 清晰的 HEVC 全彩（4:4:4）视频，由 NVIDIA 显卡解码，其他电脑用处理器解码。也可以关闭视频，改用无损画面，但动态内容会变慢。
- Mac 的分辨率跟随窗口大小，也可以选固定分辨率或 Mac 自己的显示器；可以统一设置，也可以每台 Mac 单独设置。
- 画面可以适合窗口或按原始大小显示，支持窗口、全屏和高分屏。

### 键盘和鼠标

- Win、Alt+F4 等系统快捷键也能发给 Mac。键盘和鼠标随时可以留给 Windows。
- 可以选择 Alt 和 Win 键怎样对应 Command 和 Option。
- 常用操作都在浮动工具栏上，可以拖到窗口左边或右边，并记住位置。

### 剪贴板和文件

- 在一台电脑上复制文字或图片，到另一台上粘贴。
- 把 Windows 上的文件和文件夹拖进窗口，就会复制到 Mac。

### 程序

- 支持英文和简体中文，浅色和深色主题跟随 Windows。
- 有新版本时会提示，点“更新”后才安装。

## 系统要求

- 64 位 Windows 10（1809）或更新的系统
- 一台打开了“屏幕共享”的 Mac，以及它上面一个账户的用户名和密码

## 开始使用

1. 在 Mac 上打开**系统设置 → 通用 → 共享**，打开**屏幕共享**。
2. 在 Windows 电脑上，从[最新版本](../../releases/latest)下载 `Macorca-<版本>-setup.exe` 并运行，不需要管理员权限。安装包没有代码签名，Windows 可能会提示“未知发布者”。
3. 打开 Macorca，点你的 Mac 或**添加**，用 Mac 账户登录。

## 快捷键

| 按键 | 作用 |
|---|---|
| Ctrl+Alt+Shift+F | 进入或退出全屏 |
| Ctrl+Alt+Shift+G | 键盘交给 Mac 或留给 Windows |
| Ctrl+Alt+Shift+M | 用键盘操作工具栏：Tab 和方向键移动，回车或空格执行，Esc 退出 |

在窗口里，Alt+Tab 切换 Windows 的程序；全屏时，它会发给 Mac。

## 暂不支持

- 播放 Mac 的声音
- 从 Mac 往 Windows 复制文件

## 隐私

密码和上次的画面只保存在你的电脑上，画面可以在设置里关闭。检查更新时只发送 Macorca 的版本号，也可以关闭。

## 许可

Macorca 所用开源软件的许可声明在安装目录的 `licenses` 文件夹里。每个版本都附有 FFmpeg（LGPL）和 nv-codec-headers 的源码。
