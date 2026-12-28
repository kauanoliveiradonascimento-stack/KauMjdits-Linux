<div align="center">

<img src="imagens/capa-en.webp" alt="BlueStacks on Linux: unofficial port by KauMjdits">

# BlueStacks for Linux: Android emulator for gaming

**Unofficial Linux port of BlueStacks 5.** Android games and apps on your PC, with keyboard and mouse, no Windows and no Wine.

<a href="https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest"><img src="imagens/baixar-en.svg" width="260" alt="Download the Android emulator for Linux"></a>

[Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits) · [Português](README.md)

<img src="imagens/inicio.webp" width="800" alt="BlueStacks home screen on Linux, with Play Store and Chrome">

</div>

## What you get

- **Key mapping:** keyboard, mouse and gamepad, with a profile for each game.
- **Play Store** and **APK, XAPK, APKS and APKM** files.
- **Multiple instances:** more than one Android, each with its own apps.
- **Performance your way:** cores, memory, and FPS with or without a limit.
- **OpenGL and Vulkan**, with KVM acceleration.
- **Microphone** with noise reduction and echo cancellation.

The interface is mostly in Portuguese for now.

## Screenshots

<img src="imagens/mapeador.webp" alt="Key mapping editor of the Android emulator on Linux">

<sub>Key mapping editor, open over a test game.</sub>

<table>
<tr>
<td width="50%" valign="top"><img src="imagens/desempenho.webp" alt="Performance settings: processor, memory and FPS"><br><b>Performance</b><br>Processor, memory and FPS limit.</td>
<td width="50%" valign="top"><img src="imagens/graficos.webp" alt="Graphics settings: resolution, OpenGL and Vulkan"><br><b>Graphics</b><br>Resolution, graphics card and texture quality.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/controles.webp" alt="Mouse, DPI and cursor settings"><br><b>Controls</b><br>Mouse DPI, cursor and gamepad.</td>
<td width="50%" valign="top"><img src="imagens/audio.webp" alt="Sound and microphone settings"><br><b>Audio</b><br>Sound and microphone, with voice processing.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/instancias.webp" alt="Android instance manager"><br><b>Instances</b><br>Create, copy and open more than one Android.</td>
<td width="50%" valign="top"><img src="imagens/sistema.webp" alt="Storage and privacy settings"><br><b>System</b><br>Disk space, backup and privacy.</td>
</tr>
</table>

<sub>Real screenshots of the program, version of 28 December 2026.</sub>

## How to install on Linux

1. Download the `.run` file. It is the same for Ubuntu, Linux Mint, Debian, Fedora, Arch and the others.
2. Double-click it. If it does not open, allow it to run as a program in the file properties.
3. Follow the installer. Do not use `sudo`.

| | To open | To play well |
|---|---|---|
| System | 64-bit Linux | the same |
| Memory | 8 GB | 16 GB |
| Disk | 5 GB free | SSD |
| Graphics card | AMD or Intel | AMD RX 6600, the one tested |
| Virtualization in the BIOS | optional, but slow without it | enabled |

**To remove:** Configurações → Desinstalar (Settings → Uninstall).

## Frequently asked questions

<details>
<summary><b>Is there a BlueStacks for Linux?</b></summary>
<br>

The BlueStacks company does not offer a Linux version. This project is an **unofficial** port, made by KauMjdits from BlueStacks 5.22: the window, key mapper and engine were rebuilt for Linux, without Wine.

</details>

<details>
<summary><b>Does it work on Ubuntu, Linux Mint, Debian, Fedora and Arch?</b></summary>
<br>

It passed in virtual machines on 23 systems: Debian 11, 12 and 13, Ubuntu 22.04 and 24.04, Linux Mint 27, Zorin OS 18.2, MX Linux 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky Linux 9, AlmaLinux 10, openSUSE, Arch Linux, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware and NixOS 26.11.

| Environment | Status |
|---|---|
| KDE Plasma with AMD RX 6600 | daily use on a real PC |
| GNOME, XFCE and Sway | tested in virtual machines |
| Hyprland | only the window was tested, not the installer |
| NVIDIA and Intel graphics | not tested on a real PC yet |
| ARM64 | experimental, not suitable for games |
| 32-bit Linux | does not work |

To check your PC without installing: `sh BlueStacks-KauMjdits-Linux.run --diagnostico`

</details>

<details>
<summary><b>Can I play Free Fire on Linux?</b></summary>
<br>

Free Fire opens, with keyboard and mouse, and is played on the author's PC. Garena decides whether to accept emulators, and that can change. The port does not hide that it is an emulator, has no cheats and **does not guarantee protection against account bans**.

</details>

<details>
<summary><b>How is it different from Waydroid, Genymotion, LDPlayer and Nox?</b></summary>
<br>

- **Waydroid:** runs Android in a container, directly on the Linux kernel. Here Android runs in a virtual machine and key mapping is built in.
- **Genymotion:** aimed at people who develop and test apps.
- **LDPlayer and Nox:** made for Windows.

</details>

<details>
<summary><b>The emulator is slow. What can I do?</b></summary>
<br>

Enable virtualization in the BIOS (SVM on AMD, VT-x on Intel). Without it, only light games work. Then open Configurações → Desempenho (Settings → Performance) and apply the recommended settings.

</details>

<details>
<summary><b>Is it free? Is it safe?</b></summary>
<br>

It is free. The port itself has no ads and no tracking. Download only from here and, if you like, check the file:

```bash
sha256sum -c SHA256SUMS
sh BlueStacks-KauMjdits-Linux.run --verificar
```

Key fingerprint: `8B7A 8CDB 3697 100D 3E78 D101 1F26 9167`

The Android 9 it uses has security fixes up to August 2019: avoid opening your bank in it.

</details>

Another question? Ask on [Discord](https://discord.gg/X2QV6Q5AfA).

## Support

The project is free. If you want to help, use Pix (Brazil):

<img src="imagens/pix.png" width="150" alt="Pix QR code">

`5073c44d-f5f8-4adc-bf4d-fd35872fce85`

---

<div align="center">

<img src="imagens/icone.png" width="72" alt="KauMjdits">

<sub>Unofficial, independent port, not affiliated with BlueStacks, Garena or Google. Trademarks belong to their owners. [Licences](LICENCAS.md) · [Security](SECURITY.md)</sub>

</div>
