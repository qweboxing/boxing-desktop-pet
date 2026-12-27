# 拳击桌宠 · Boxing Desktop Pets

五个 Q 版拳击伙伴，支持 **Windows** 与 **macOS**。轻点互动，连点触发摇闪和反击。倒地后继续点击，推进读秒和起身。

Five chibi boxing companions for **Windows** and **macOS**. Tap to interact, trigger dodges and counters, or help your companion get back up after a knockdown.

[从 Releases 下载 / Download from Releases](https://github.com/qweboxing/boxing-desktop-pet/releases)

| 角色 · Character | 版本 · Version | 桌宠预览 · Preview |
| --- | --- | --- |
| 重云 · Chongyun | V5.0.3 | <img src="chongyun.png" alt="Chongyun" width="150"> |
| 温迪 · Venti | V0.2.3 | <img src="venti.png" alt="Venti" width="150"> |
| 空 · Aether | V0.1.4 | <img src="aether.png" alt="Aether" width="150"> |
| 枫原万叶 · Kazuha | V0.2.4 | <img src="kazuha.png" alt="Kazuha" width="150"> |
| 鹿野院平藏 · Heizou | V0.1.0 | <img src="heizou.png" alt="Heizou" width="150"> |

## Windows 与 Codex · Windows and Codex

从 [Releases](https://github.com/qweboxing/boxing-desktop-pet/releases) 的 **Assets** 下载对应角色的 `.exe`。打开后可拖动角色，从右键菜单预览动作、调整大小、切换简体中文、English 或日本語。选择「添加到 Codex 智能伙伴」后，可在支持本地伙伴的 Codex 客户端中选中角色。

> Windows 首次运行提示：EXE 为未签名构建，若浏览器提示「不常见下载」请选择**保留**；若 Windows 弹出蓝色保护提示，点击**更多信息 → 仍要运行**。

Download your character's `.exe` from **Assets**. Right-click the desktop companion for size, languages, action previews, custom dialogue, and local Codex companion installation. (Unsigned preview build: click **More info → Run anyway** on SmartScreen if prompted.)

## macOS 使用说明 · macOS Guide

从 [Releases](https://github.com/qweboxing/boxing-desktop-pet/releases) 的 **Assets** 按芯片下载对应压缩包：
- **Apple Silicon（M1 / M2 / M3 / M4）**：选择 `*-macOS-arm64.zip`
- **Intel Mac**：选择 `*-macOS-x64.zip`

解压到**本机非 iCloud 目录**后，将 `.app` 拖入「应用程序（Applications）」。由于目前未包含 Apple 付费公证，若通过浏览器下载后首次双击提示「无法打开」或「已损坏」，打开「终端（Terminal）」执行一次清除隔离标记即可（把应用名换成对应角色）：

```zsh
xattr -cr "/Applications/Aether Pet.app"
open "/Applications/Aether Pet.app"
```

Choose `*-macOS-arm64.zip` (Apple Silicon) or `*-macOS-x64.zip` (Intel), unzip to a local non-iCloud folder, and drag the `.app` to `/Applications`. The bundles are ad-hoc signed on macOS (not notarized); if macOS blocks the browser download, run `xattr -cr "/Applications/<Character> Pet.app"` once in Terminal and reopen.

同人作品 / Unofficial fan project.
