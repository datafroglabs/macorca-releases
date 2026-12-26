<img src="icon.png" width="96" alt="">

# Macorca

[简体中文](README.zh-CN.md)

See and control your Mac from a Windows PC. Macorca connects to the Screen Sharing that is built into macOS, so there is nothing to install on the Mac.

**[Download the latest version](../../releases/latest)** · [Changelog](CHANGELOG.md)

## Features

### Connect

- Finds the Macs on your local network and in your Tailscale network. You can also add one by its address.
- Shows the Macs you have connected to as cards, each with the last picture of its screen. With a saved password, one click connects.
- Keeps passwords in Windows Credential Manager.
- If the connection is lost, one click reconnects in the same window.

### Picture

- Sharp HEVC video in full color (4:4:4), decoded by an NVIDIA graphics card, or by the processor on other PCs. Or turn video off for a lossless picture, with slower motion.
- The resolution of the Mac follows the size of the window. You can also choose a fixed resolution or the Mac's own displays, for all Macs or for each one.
- Fit the picture to the window or show it at its actual size, in a window or in full screen. High-DPI screens are supported.

### Keyboard and mouse

- Sends system shortcuts such as Win and Alt+F4 to the Mac. You can give the keyboard or the mouse back to Windows at any time.
- You choose how the Alt and Win keys map to Command and Option.
- Drag the toolbar by its grip anywhere in the window. Move the grip to the top for a horizontal row or to either side for a vertical column. The bottom edge keeps the current layout. Macorca remembers the position and orientation.

### Clipboard and files

- Copy text and images on one computer and paste them on the other.
- Drag files and folders from Windows into the window to copy them to the Mac.
- Drag files and folders from Finder to the Windows desktop or File Explorer. In full screen, drop them on the card inside the window and choose a folder.
- Keep the connection open until the copy finishes. Windows needs temporary disk space for the files. Symbolic links are unsupported. Mac resource forks and metadata are omitted.

### App

- English and Simplified Chinese, with a light and a dark theme that follow Windows.
- Tells you about new versions, and installs one only after you click Update. When the update finishes, you can see the installed version and choose to launch Macorca or close the installer.

## Requirements

- 64-bit Windows 10 (version 1809) or later
- A Mac with Screen Sharing turned on, and the username and password of an account on it

## Get started

1. On the Mac, open **System Settings → General → Sharing** and turn on **Screen Sharing**.
2. On the PC, download `Macorca-<version>-setup.exe` from the [latest release](../../releases/latest) and run it. It needs no administrator rights. The installer is not code-signed, so Windows may warn about an unknown publisher.
3. Open Macorca, click your Mac or **Add**, and sign in with your Mac account.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+Alt | Press and release both keys on their own to switch the keyboard between the Mac and Windows |
| Ctrl+Alt+Enter | Enter or leave full screen |

While Windows has the keyboard and the viewer has focus, press Tab to focus the toolbar. Use Tab or the arrow keys to move, Enter or Space to select, and Esc to leave.

Alt+Tab switches between Windows programs while Macorca is in a window, and goes to the Mac in full screen.

## Not supported yet

- Sound from the Mac

## Privacy

Passwords and the last pictures stay on your PC. You can turn the pictures off in the settings. The update check sends only the version of Macorca, and you can turn it off too.

## Licenses

The licenses of the open source software in Macorca are in the `licenses` folder of the installation. The source code of FFmpeg (LGPL) and nv-codec-headers is attached to every release.
