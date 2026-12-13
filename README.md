# Configuração e organização de jogos

Este repositório reúne documentação e alguns scripts para organizar jogos e registrar configurações de consoles. Cada pasta de plataforma mantém seu próprio README; somente PS1, PS2 e PSP incluem scripts. Wii e PS Vita são registros documentais e não possuem automações neste repositório.

## Conteúdo

| Pasta                | Conteúdo                                                                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [PS1](PS1/README.md) | Instruções e scripts PowerShell para converter BIN/CUE em PBP e organizar arquivos PBP para uso no Adrenaline. |
| [PS2](PS2/README.md) | Instruções e scripts Python para inventariar ISOs, identificar Game IDs e renomear arquivos para o Open PS2 Loader (OPL). |
| [PSP](PSP/README.md) | Instruções e script PowerShell para converter ISO em CSO com o MaxCSO. |
| [PSVITA](PSVITA/README.md) | Registro documental de desbloqueio, configuração e aplicativos do PS Vita; não há scripts nesta pasta. |
| [WII](WII/README.md) | Registro documental de desbloqueio, conversão de região e preparação de jogos do Wii/GameCube; não há scripts nesta pasta. |

## Antes de executar

- Consulte o README da plataforma correspondente: ele descreve os requisitos, a configuração e o modo de execução de cada script.
- Os scripts estão em `PS1/`, `PS2/` e `PSP/`. Ajuste neles os caminhos de origem, destino e das ferramentas externas para o seu ambiente antes de executar.
- Os READMEs de `PSVITA/` e `WII/` documentam procedimentos realizados e referências; as ferramentas citadas são externas e não estão incluídas no repositório.
- Mantenha cópias de segurança dos arquivos originais. As conversões geram arquivos em outro formato; o fluxo de PS2 também pode renomear ISOs após confirmação.
