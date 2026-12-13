# Nintendo Wii — Homebrew e Configuração

Documentação pessoal do processo de desbloqueio, conversão de região e preparação do Nintendo Wii para execução de jogos e homebrews.

> Esta pasta contém somente esta documentação; não há scripts de desbloqueio, conversão ou preparação de jogos do Wii neste repositório. Os programas citados são ferramentas externas e seus procedimentos devem ser consultados nas referências indicadas.

## 1. Informações do console

- **Modelo:** Nintendo Wii original
- **Região original:** Japão (JPN)
- **System Menu original:** 4.3J
- **Região atual:** Estados Unidos (USA)
- **System Menu atual:** 4.3U
- **Armazenamento:** Cartão SD + SSD externo

## 2. Desbloqueio e instalação do Homebrew

Ferramenta utilizada: **ModMii 8.0.6**

Etapas realizadas:

1. Preparação do cartão SD em FAT32.
2. Configuração do ModMii Wizard para Wii original com System Menu 4.3J.
3. Exploração do console utilizando LetterBomb.
4. Instalação do Homebrew Channel (HBC).
5. Instalação do BootMii como IOS.
6. Criação de backup da NAND (`nand.bin` e `keys.bin`).
7. Instalação e configuração do Priiloader.

### Hacks habilitados no Priiloader

- Block Disc Updates.
- Block Online Updates.
- Region Free EVERYTHING.

### cIOS instalados

| Slot | Base IOS | Versão |
|---|---|---|
| 248 | 38 | d2x-v11-beta3 |
| 249 | 56 | d2x-v11-beta3 |
| 250 | 57 | d2x-v11-beta3 |
| 251 | 58 | d2x-v11-beta3 |

Também foram instalados os IOS e componentes adicionais recomendados pelo ModMii Wizard.

## 3. Conversão de região: 4.3J → 4.3U

Objetivo: alterar a região japonesa para americana e disponibilizar o menu do sistema em inglês.

Ferramenta utilizada: **ModMii 8.0.6 — Region Change (RC)**.

### Etapas realizadas

1. Execução do assistente Region Change no ModMii.
2. Seleção da região de destino: USA.
3. Seleção do tema padrão do System Menu.
4. Download dos arquivos necessários.
5. Instalação dos 13 WADs recomendados pelo guia:
   - EULA v3 USA.
   - IOS11, IOS20, IOS30, IOS40, IOS50 e IOS52 modificados.
   - IOS56 v5662.
   - IOS60, IOS70 e IOS80 modificados.
   - Region Select USA.
   - System Menu 4.3U.
6. Instalação utilizando YAWM ModMii Edition.
7. Retenção do Priiloader durante a instalação.
8. Execução do Any Region Changer ModMii Edition (ARCME).
9. Utilização da opção `Auto Fix Settings` para corrigir a incompatibilidade AREA/SysMenu.

**Observação:** a etapa KoreanKii foi ignorada, pois o console era originalmente japonês, não coreano.

### Resultado

- Região alterada para USA.
- System Menu atualizado para 4.3U.
- Idioma do menu em inglês.
- Console inicializado normalmente após a conversão.

Foi realizado um novo backup NAND após a conversão.

## 4. Preparação dos jogos

### Ferramentas utilizadas

- **Dolphin Emulator:** conversão de arquivos RVZ para ISO.
- **Wii Backup Manager:** conversão de ISO para WBFS.

### Fluxo de conversão

**Nintendo Wii:**

`RVZ → ISO → WBFS`

O formato WBFS é utilizado para armazenar os jogos de Wii no SSD.

**Nintendo GameCube:**

`RVZ → ISO`

O formato ISO é utilizado pelo Nintendont para carregar os jogos de GameCube.

### Estrutura de armazenamento

Estrutura utilizada no SSD:

```text
SSD:/
│
├── wbfs/
│   └── Nome do Jogo [ID]/
│       └── ID.wbfs
│
└── games/
    └── Nome do Jogo [ID]/
        └── game.iso
```

Os arquivos RVZ originais devem ser preservados como cópias de referência, quando houver armazenamento disponível.

## 5. Configuração e aquisição dos jogos

Jogos de Nintendo Wii na extensão `.WBFS` e jogos de Nintendo GameCube na extensão `.ISO`.
- [Games - Nintendo Wii](https://r-roms.github.io/Nintendo/nintendo-wii)
- [Games - Nintendo GameCube](https://r-roms.github.io/Nintendo/nintendo-gamecube)

## 6. Backups e manutenção

Backups NAND realizados:

- Backup inicial, antes da instalação dos WADs adicionais.
- Backup após a instalação dos componentes do softmod.
- Backup após a conversão de região para 4.3U.

Arquivos importantes:

- `nand.bin`
- `keys.bin`
- Pasta `bootmii`

Manter os backups armazenados em local seguro no computador ou em outro dispositivo.

## 7. Referências

### Guias e documentação

- [Wii Hacks Guide](https://wii.hacks.guide/)
- [ModMii — Documentação](https://wii.hacks.guide/modmii)
- [Homebrew Channel e BootMii](https://wii.hacks.guide/hbc)
- [Priiloader — Documentação](https://wii.hacks.guide/priiloader-usage)
- [Configuração de USB Loaders](https://wii.hacks.guide/wii-loaders)
- [Gerenciamento de backups Wii e GameCube](https://wii.hacks.guide/backups)

### Aplicativos e projetos

- [ModMii — GitHub](https://github.com/modmii)
- [Homebrew Channel — WiiBrew](https://wiibrew.org/wiki/Homebrew_Channel)
- [BootMii — WiiBrew](https://wiibrew.org/wiki/BootMii)
- [Priiloader — GitHub](https://github.com/DacoTaco/priiloader)
- [YAWM ModMii Edition — GitHub](https://github.com/modmii/YAWM-ModMii-Edition)
- [Any Region Changer ModMii Edition — GitHub](https://github.com/modmii/Any-Region-Changer-ModMii-Edition)
- [Wii Backup Manager — Guia](https://wii.hacks.guide/wiibackupmanager)
- [Dolphin Emulator — GitHub](https://github.com/dolphin-emu/dolphin)
- [Dolphin Emulator — Documentação](https://dolphin-emu.org/docs/)

