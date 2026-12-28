<div align="center">

<img src="imagens/logo.png" width="120" alt="KauMjdits port logo">

# BlueStacks KauMjdits for Linux

**Independent, unofficial port with a window, key mapper and engine built for Linux.**

[Português](README.md) · **English**

### [⬇️ Download the latest version](https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest)

[Install](#install) · [Compatibility](#compatibility) · [Common problems](#common-problems) · [Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits)

</div>

> [!IMPORTANT]
> Independent project. Not affiliated with, sponsored or endorsed by BlueStacks (now.gg), Garena or Google. Trademarks belong to their owners.

![Home screen](imagens/inicio.png)

## What it does

- **Android in a virtual machine (KVM)**, with Android's SELinux active.
- **Keyboard and mouse mapper** with an editor, per-game profiles and user-controlled suspension.
- **Graphics settings:** resolution, FPS limit and texture quality.
- **Multiple instances**, with their own manager.
- **Installs APK, XAPK, APKS and APKM** files you choose.
- **Rest mode for idle apps**, chosen per app.
- **Sound and microphone**, with voice processing.
- **Uninstall in plain sight**, inside the settings.

The interface is in Portuguese.

| Graphics | Controls |
|---|---|
| ![Graphics tab](imagens/graficos.png) | ![Controls tab](imagens/controles.png) |

## Requirements

| | Minimum | Recommended |
|---|---|---|
| System | 64-bit Linux | Up-to-date 64-bit Linux |
| Processor | 64-bit Intel or AMD with `cx16` | 6 cores or more, virtualization enabled in the BIOS |
| Memory | 8 GB | 16 GB |
| Storage | 5 GB free, plus your games | SSD |
| Graphics | AMD or Intel with OpenGL | AMD with Vulkan |

Without virtualization (SVM or VT-x) the program uses a much slower compatible mode, suitable only for light games.

## Compatibility

**The installer passed in virtual machines on:** Debian 11, 12 and 13, Ubuntu 22.04 and 24.04, Linux Mint 27, Zorin OS 18.2, MX Linux 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky 9, AlmaLinux 10, openSUSE, Arch, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware and NixOS 26.11. The test opens Android, uses the internet, updates in place and uninstalls.

| Item | Status |
|---|---|
| CachyOS with KDE Plasma and an AMD RX 6600 | daily use on a real computer |
| GNOME, KDE, XFCE and Sway | tested in virtual machines |
| Hyprland | only the emulator window was tested, not the installer |
| Intel graphics | **not tested** on real hardware |
| NVIDIA graphics | **not tested** |
| ARM64 | **experimental**, tested only on emulated ARM64; not suitable for games |
| 32-bit Linux | does not work |

## Install

1. Download `BlueStacks-KauMjdits-Linux.run` from [Releases](https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest).
2. Check the file (optional, recommended):
   ```bash
   sha256sum -c SHA256SUMS
   ```
3. Double-click it. If it does not open, allow it to run as a program in the file properties, or use a terminal:
   ```bash
   sh BlueStacks-KauMjdits-Linux.run
   ```

Do not use `sudo`. Everything stays in your home folder and no system library is replaced.

To check your computer first, without installing anything:

```bash
sh BlueStacks-KauMjdits-Linux.run --diagnostico
```

## Uninstall

Open **Configurações → Desinstalar** (Settings → Uninstall).

## Common problems

| Problem | What to do |
|---|---|
| Double-click does nothing | Browsers remove the run permission. See step 3 above. |
| Very slow to open | Enable virtualization in the BIOS (SVM on AMD, VT-x on Intel). |
| The game rejects emulators | That is the game's decision. This program does not hide that it is an emulator. |
| Stuck key or odd camera | Suspend and resume the mapper with your profile's shortcut. |
| Something else | Run `--diagnostico` and ask on [Discord](https://discord.gg/X2QV6Q5AfA). |

## Security and privacy

- Every version ships `SHA256SUMS`, and the installer is signed. Official key fingerprint: `8B7A 8CDB 3697 100D 3E78 D101 1F26 9167`.
- To check the signature: `sh BlueStacks-KauMjdits-Linux.run --verificar`.
- Download only from this page.
- The program shows no ads and does not track you. Apps you install follow their own rules.
- The Android 9 it uses has security fixes up to August 2019. Avoid it for banking and sensitive accounts.
- No cheats, automatic macros, emulator hiding, or promises against account bans.

Found a vulnerability? See [SECURITY.md](SECURITY.md).

## Community and support

[KAU LABS Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok @kaumjdits](https://www.tiktok.com/@kaumjdits)

The project is free. Voluntary support is possible through Pix (Brazil), with nothing given in return:

<img src="imagens/pix.png" width="180" alt="Pix QR code">

Random key: `5073c44d-f5f8-4adc-bf4d-fd35872fce85`

## Licences

See [LICENCAS.md](LICENCAS.md).
