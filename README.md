<div align="center">

<img src="imagens/logo.png" width="120" alt="Logotipo da port KauMjdits">

# BlueStacks KauMjdits para Linux

**Port independente e não oficial, com janela, mapeador de teclas e motor feitos para Linux.**

**Português** · [English](README.en.md)

### [⬇️ Baixar a versão mais recente](https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest)

[Instalar](#instalar) · [Compatibilidade](#compatibilidade) · [Problemas comuns](#problemas-comuns) · [Discord](https://discord.gg/X2QV6Q5AfA) · [TikTok](https://www.tiktok.com/@kaumjdits)

</div>

> [!IMPORTANT]
> Projeto independente. Não tem ligação, patrocínio nem aprovação da BlueStacks (now.gg), da Garena ou do Google. As marcas pertencem aos seus donos.

![Tela inicial](imagens/inicio.png)

## O que ele faz

- **Android em máquina virtual (KVM)**, com o SELinux do Android ativo.
- **Mapeador de teclado e mouse** com editor, perfis por jogo e suspensão pelo próprio usuário.
- **Configurações gráficas:** resolução, limite de FPS e qualidade das texturas.
- **Várias instâncias**, com gerenciador próprio.
- **Instala APK, XAPK, APKS e APKM** escolhidos por você.
- **Repouso dos apps parados**, com escolha por app.
- **Som e microfone**, com tratamento de voz.
- **Desinstalar à vista**, dentro das configurações.

| Gráficos | Controles |
|---|---|
| ![Aba Gráficos](imagens/graficos.png) | ![Aba Controles](imagens/controles.png) |

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Sistema | Linux de 64 bits | Linux de 64 bits atualizado |
| Processador | Intel ou AMD de 64 bits com `cx16` | 6 núcleos ou mais, com virtualização ligada na BIOS |
| Memória | 8 GB | 16 GB |
| Espaço | 5 GB livres, mais os jogos | SSD |
| Vídeo | AMD ou Intel com OpenGL | AMD com Vulkan |

Sem virtualização (SVM ou VT-x) o programa usa um modo compatível, muito mais lento, que só serve para jogos leves.

## Compatibilidade

**O instalador passou em máquina virtual nestes sistemas:** Debian 11, 12 e 13, Ubuntu 22.04 e 24.04, Linux Mint 27, Zorin OS 18.2, MX Linux 25.4, antiX, Devuan 6, Fedora 45, Bazzite, Rocky 9, AlmaLinux 10, openSUSE, Arch, Manjaro 26.1, SteamOS, Gentoo, Void, Alpine, Slackware e NixOS 26.11. O teste abre o Android, usa a internet, atualiza por cima e remove.

| Item | Situação |
|---|---|
| CachyOS com KDE Plasma e placa AMD RX 6600 | uso diário num computador real |
| GNOME, KDE, XFCE e Sway | testados em máquina virtual |
| Hyprland | só a janela do emulador foi testada, sem o instalador |
| Placas Intel | **não testadas** em aparelho real |
| Placas NVIDIA | **não testadas** |
| ARM64 | **experimental**, testado só em ARM64 emulado; não serve para jogos |
| Linux de 32 bits | não funciona |

## Instalar

1. Baixe `BlueStacks-KauMjdits-Linux.run` em [Releases](https://github.com/kauanoliveiradonascimento-stack/KauMjdits-Linux/releases/latest).
2. Confira o arquivo (opcional, recomendado):
   ```bash
   sha256sum -c SHA256SUMS
   ```
3. Dê dois cliques nele. Se não abrir, permita executar como programa nas propriedades do arquivo, ou use o terminal:
   ```bash
   sh BlueStacks-KauMjdits-Linux.run
   ```

Não use `sudo`. Tudo fica na sua pasta pessoal e nenhuma biblioteca do seu Linux é trocada.

Para saber antes se o computador serve, sem instalar nada:

```bash
sh BlueStacks-KauMjdits-Linux.run --diagnostico
```

## Desinstalar

Abra **Configurações → Desinstalar**.

## Problemas comuns

| Problema | O que fazer |
|---|---|
| Dois cliques não abrem | O navegador tira a permissão de executar. Veja o passo 3 acima. |
| Muito lento para abrir | Ligue a virtualização na BIOS (SVM no AMD, VT-x no Intel). |
| O jogo não aceita emulador | É decisão do jogo. Este programa não esconde que é um emulador. |
| Tecla presa ou câmera estranha | Suspenda e retome o mapeador pelo atalho do seu perfil. |
| Outro problema | Rode o `--diagnostico` e peça ajuda no [Discord](https://discord.gg/X2QV6Q5AfA). |

## Segurança e privacidade

- Cada versão traz `SHA256SUMS`, e o instalador é assinado. Impressão digital oficial da chave: `8B7A 8CDB 3697 100D 3E78 D101 1F26 9167`.
- Para conferir a assinatura: `sh BlueStacks-KauMjdits-Linux.run --verificar`.
- Baixe somente desta página.
- O programa não exibe anúncios nem rastreia você. Os apps que você instalar seguem as regras deles.
- O Android 9 usado tem correções de segurança até agosto de 2019. Evite usá-lo para banco e contas sensíveis.
- Não há trapaça, macro automática, disfarce de emulador nem promessa contra bloqueio de conta.

Achou uma falha? Veja [SECURITY.md](SECURITY.md).

## Comunidade e apoio

[Discord KAU LABS](https://discord.gg/X2QV6Q5AfA) · [TikTok @kaumjdits](https://www.tiktok.com/@kaumjdits)

O projeto é gratuito. Quem quiser pode apoiar por Pix, sem receber nada em troca:

<img src="imagens/pix.png" width="180" alt="QR code do Pix">

Chave aleatória: `5073c44d-f5f8-4adc-bf4d-fd35872fce85`

## Licenças

Veja [LICENCAS.md](LICENCAS.md).
