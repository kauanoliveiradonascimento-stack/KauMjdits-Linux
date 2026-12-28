<div align="center">

<img src="imagens/capa.webp" alt="BlueStacks no Linux: port não oficial por KauMjdits">

# BlueStacks para Linux: emulador Android para jogos

**Port não oficial do BlueStacks 5 para Linux.** Jogos e apps de Android no PC, com teclado e mouse, sem Windows e sem Wine.

<a href="https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest/download/BlueStacks-KauMjdits-Linux.run"><img src="imagens/baixar-pt.svg" width="260" alt="Baixar o emulador Android para Linux"></a>

[Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits) · [English](README.en.md)

<img src="imagens/inicio.webp" width="800" alt="Tela inicial do BlueStacks no Linux, com Play Store e Chrome">

</div>

## O que tem

- **Mapeador de teclas:** teclado, mouse e controle, com um perfil para cada jogo.
- **Play Store** e arquivos **APK, XAPK, APKS e APKM**.
- **Várias instâncias:** mais de um Android, cada um com seus apps.
- **Desempenho do seu jeito:** núcleos, memória e FPS com ou sem limite.
- **OpenGL e Vulkan**, com aceleração por KVM.
- **Microfone** com redução de ruído e cancelamento de eco.

## Fotos

<img src="imagens/mapeador.webp" alt="Mapeador de teclas do emulador Android no Linux">

<sub>Mapeador de teclas, aberto sobre um jogo de teste.</sub>

<table>
<tr>
<td width="50%" valign="top"><img src="imagens/desempenho.webp" alt="Configurações de desempenho: processador, memória e FPS"><br><b>Desempenho</b><br>Processador, memória e limite de FPS.</td>
<td width="50%" valign="top"><img src="imagens/graficos.webp" alt="Configurações de gráficos: resolução, OpenGL e Vulkan"><br><b>Gráficos</b><br>Resolução, placa de vídeo e qualidade das texturas.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/controles.webp" alt="Configurações de mouse, DPI e cursor"><br><b>Controles</b><br>DPI do mouse, cursor e controle de videogame.</td>
<td width="50%" valign="top"><img src="imagens/audio.webp" alt="Configurações de som e microfone"><br><b>Áudio</b><br>Som e microfone, com tratamento de voz.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="imagens/instancias.webp" alt="Gerenciador de instâncias do Android"><br><b>Instâncias</b><br>Crie, copie e abra mais de um Android.</td>
<td width="50%" valign="top"><img src="imagens/sistema.webp" alt="Configurações de armazenamento e privacidade"><br><b>Sistema</b><br>Espaço em disco, backup e privacidade.</td>
</tr>
</table>

<sub>Fotos reais do programa, versão de 28/12/2026.</sub>

## Como instalar no Linux

1. Baixe o arquivo `.run`. É o mesmo para Ubuntu, Linux Mint, Debian, Fedora, Arch e os outros.
2. Dê dois cliques nele. Se não abrir, permita executar como programa nas propriedades do arquivo.
3. Siga o instalador. Não use `sudo`.

| | Para abrir | Para jogar bem |
|---|---|---|
| Sistema | Linux de 64 bits | o mesmo |
| Memória | 8 GB | 16 GB |
| Disco | 5 GB livres | SSD |
| Placa de vídeo | AMD ou Intel | AMD RX 6600, a que foi testada |
| Virtualização na BIOS | opcional, mas fica lento | ligada |

**Para remover:** Configurações → Desinstalar.

## Perguntas frequentes

<details>
<summary><b>Existe BlueStacks para Linux?</b></summary>
<br>

A empresa BlueStacks não oferece uma versão para Linux. Este projeto é uma port **não oficial**, feita por KauMjdits a partir do BlueStacks 5.22: janela, mapeador e motor foram refeitos para o Linux, sem Wine.

</details>

<details>
<summary><b>Funciona no Ubuntu, Linux Mint, Debian, Fedora e Arch?</b></summary>
<br>

Passou em máquina virtual em 23 sistemas: Debian 11, 12 e 13, Ubuntu 22.04 e 24.04, Linux Mint 27, Zorin OS 18.2, MX Linux 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky Linux 9, AlmaLinux 10, openSUSE, Arch Linux, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware e NixOS 26.11.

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
<summary><b>Dá para jogar Free Fire no Linux?</b></summary>
<br>

O Free Fire abre, com teclado e mouse, e é jogado no PC do autor. Quem decide se aceita emulador é a Garena, e isso pode mudar. A port não esconde que é um emulador, não tem trapaça e **não garante proteção contra bloqueio de conta**.

</details>

<details>
<summary><b>Qual a diferença para Waydroid, Genymotion, LDPlayer e Nox?</b></summary>
<br>

- **Waydroid:** roda o Android em contêiner, direto no kernel do Linux. Aqui o Android roda numa máquina virtual e já vem com mapeador de teclas.
- **Genymotion:** voltado a quem desenvolve e testa aplicativos.
- **LDPlayer e Nox:** feitos para Windows.

</details>

<details>
<summary><b>O emulador está lento. O que faço?</b></summary>
<br>

Ligue a virtualização na BIOS (SVM no AMD, VT-x no Intel). Sem ela, só jogos leves funcionam. Depois, abra Configurações → Desempenho e aplique as configurações recomendadas.

</details>

<details>
<summary><b>É grátis? É seguro?</b></summary>
<br>

É grátis. Não há anúncios nem rastreamento feito pela port. Baixe só daqui e, se quiser, confira o arquivo:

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

<sub>Port não oficial e independente, sem ligação com BlueStacks, Garena ou Google. As marcas são dos seus donos. [Licenças](LICENCAS.md) · [Segurança](SECURITY.md)</sub>

</div>
