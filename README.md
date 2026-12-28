<div align="center">

<img src="imagens/capa.webp" alt="Port Linux por KauMjdits">

### Android no Linux, com teclado e mouse.

<a href="https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest"><img src="imagens/baixar-pt.svg" width="260" alt="Baixar para Linux"></a>

[Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits) · [English](README.en.md)

</div>

## O que tem

<table>
<tr>
<td width="50%" valign="top"><img src="imagens/editor.webp" alt="Mapeador"><br><b>Mapeador</b><br>Teclado, mouse e perfis por jogo.</td>
<td width="50%" valign="top"><img src="imagens/desempenho.webp" alt="Desempenho"><br><b>Desempenho</b><br>Processador, memória e limite de FPS ao seu gosto.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/graficos.webp" alt="Gráficos"><br><b>Gráficos</b><br>Resolução e qualidade das texturas.</td>
<td width="50%" valign="top"><img src="imagens/controles.webp" alt="Controles"><br><b>Controles</b><br>DPI, cursor e controle de videogame.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/audio.webp" alt="Áudio"><br><b>Áudio</b><br>Som e microfone, com tratamento de voz.</td>
<td width="50%" valign="top"><img src="imagens/instancias.webp" alt="Instâncias"><br><b>Instâncias</b><br>Mais de um Android, cada um com seus apps.</td>
</tr>
</table>

Abre arquivos APK, XAPK, APKS e APKM.

<sub>Imagens de referência do visual. No programa, valores, jogos e alguns detalhes podem ser diferentes.</sub>

## Instalar

1. Baixe o arquivo `.run`.
2. Dê dois cliques nele. Se não abrir, permita executar como programa nas propriedades do arquivo.
3. Siga o instalador. Não use `sudo`.

**Precisa de:** Linux de 64 bits, 8 GB de memória, 5 GB livres e placa AMD ou Intel. **Para jogar bem:** 16 GB, SSD e virtualização ligada na BIOS.

**Para remover:** Configurações → Desinstalar.

## Dúvidas

<details>
<summary><b>Funciona no meu Linux?</b></summary>
<br>

Passou em máquina virtual em 23 sistemas: Debian 11, 12 e 13, Ubuntu 22.04 e 24.04, Mint 27, Zorin 18.2, MX 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky 9, AlmaLinux 10, openSUSE, Arch, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware e NixOS 26.11.

| Ambiente | Situação |
|---|---|
| KDE Plasma com AMD RX 6600 | uso diário em PC real |
| GNOME, XFCE e Sway | testados em máquina virtual |
| Hyprland | testada só a janela, sem o instalador |
| Placas NVIDIA e Intel | ainda não testadas em PC real |
| ARM64 | experimental, não serve para jogos |
| Linux de 32 bits | não funciona |

Para testar o seu PC sem instalar: `sh BlueStacks-KauMjdits-Linux.run --diagnostico`

</details>

<details>
<summary><b>Está lento</b></summary>
<br>

Ligue a virtualização na BIOS (SVM no AMD, VT-x no Intel). Sem ela, só jogos leves funcionam.

</details>

<details>
<summary><b>Meu jogo aceita?</b></summary>
<br>

Cada jogo decide se aceita emuladores. A port não esconde que é um emulador, não tem trapaça e não promete proteção contra bloqueio de conta.

</details>

<details>
<summary><b>É seguro?</b></summary>
<br>

Não há anúncios nem rastreamento feito pela port. Baixe só daqui e, se quiser, confira o arquivo:

```bash
sha256sum -c SHA256SUMS
sh BlueStacks-KauMjdits-Linux.run --verificar
```

Impressão digital da chave: `8B7A 8CDB 3697 100D 3E78 D101 1F26 9167`

O Android 9 usado tem correções de segurança até agosto de 2019: evite abrir banco nele.

</details>

Outra dúvida? Pergunte no [Discord](https://discord.gg/X2QV6Q5AfA).

## Apoie

O projeto é gratuito. Se quiser ajudar, use o Pix:

<img src="imagens/pix.png" width="150" alt="QR code do Pix">

`5073c44d-f5f8-4adc-bf4d-fd35872fce85`

---

<div align="center">

<img src="imagens/icone.png" width="72" alt="KauMjdits">

<sub>Projeto independente, sem ligação com BlueStacks, Garena ou Google. As marcas são dos seus donos. [Licenças](LICENCAS.md) · [Segurança](SECURITY.md)</sub>

</div>
