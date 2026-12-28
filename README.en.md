<div align="center">

<img src="imagens/capa.webp" alt="Port Linux by KauMjdits">

### Android on Linux, with keyboard and mouse.

<a href="https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest"><img src="imagens/baixar-en.svg" width="260" alt="Download for Linux"></a>

[Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits) · [Português](README.md)

</div>

## What you get

<table>
<tr>
<td width="50%" valign="top"><img src="imagens/editor.webp" alt="Mapper"><br><b>Mapper</b><br>Keyboard, mouse and per-game profiles.</td>
<td width="50%" valign="top"><img src="imagens/desempenho.webp" alt="Performance"><br><b>Performance</b><br>Processor, memory and FPS limit your way.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/graficos.webp" alt="Graphics"><br><b>Graphics</b><br>Resolution and texture quality.</td>
<td width="50%" valign="top"><img src="imagens/controles.webp" alt="Controls"><br><b>Controls</b><br>DPI, cursor and gamepad.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/audio.webp" alt="Audio"><br><b>Audio</b><br>Sound and microphone, with voice processing.</td>
<td width="50%" valign="top"><img src="imagens/instancias.webp" alt="Instances"><br><b>Instances</b><br>More than one Android, each with its own apps.</td>
</tr>
</table>

Opens APK, XAPK, APKS and APKM files. The interface is in Portuguese.

<sub>Preview of the new look, in development. The current version has the same areas with a different appearance.</sub>

## Install

1. Download the `.run` file.
2. Double-click it. If it does not open, allow it to run as a program in the file properties.
3. Follow the installer. Do not use `sudo`.

**You need:** 64-bit Linux, 8 GB of memory, 5 GB free and AMD or Intel graphics. **To play well:** 16 GB, an SSD and virtualization enabled in the BIOS.

**To remove:** Configurações → Desinstalar (Settings → Uninstall).

## Questions

<details>
<summary><b>Does it work on my Linux?</b></summary>
<br>

It passed in virtual machines on 23 systems: Debian 11, 12 and 13, Ubuntu 22.04 and 24.04, Mint 27, Zorin 18.2, MX 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky 9, AlmaLinux 10, openSUSE, Arch, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware and NixOS 26.11.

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
<summary><b>It is slow</b></summary>
<br>

Enable virtualization in the BIOS (SVM on AMD, VT-x on Intel). Without it, only light games work.

</details>

<details>
<summary><b>Does my game accept it?</b></summary>
<br>

Each game decides whether to accept emulators. The port does not hide that it is an emulator, has no cheats and does not promise protection against account bans.

</details>

<details>
<summary><b>Is it safe?</b></summary>
<br>

The port itself has no ads and no tracking. Download only from here and, if you like, check the file:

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

<sub>Independent project, not affiliated with BlueStacks, Garena or Google. Trademarks belong to their owners. [Licences](LICENCAS.md) · [Security](SECURITY.md)</sub>

</div>
