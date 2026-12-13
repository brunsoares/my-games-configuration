# PS Vita — registro de desbloqueio e configuração

Este arquivo registra a configuração do console e os passos realizados no PC, para consulta em caso de manutenção ou reinstalação.

> Esta pasta contém somente esta documentação; não há scripts de instalação ou configuração do PS Vita neste repositório. Os aplicativos e guias mencionados são ferramentas e referências externas.

## Dados do console

| Item | Informação |
|---|---|
| Modelo | PS Vita PCH-2000 |
| Firmware de fábrica | 3.70 |
| Firmware atual | 3.74 |

## Componentes instalados ou configurados

| Componente | Para que serve | Registro / referência |
|---|---|---|
| **HENlo** | Exploit iniciado pelo navegador que permite habilitar homebrew e instalar HENkaku e VitaDeploy. Não é um aplicativo permanente; sem Ensō, é necessário reativar o desbloqueio após reiniciar. | [Guia oficial: Using HENlo](https://vita.hacks.guide/using-henlo) |
| **HENkaku** | Ambiente de homebrew e custom firmware usado para executar ferramentas não oficiais no Vita. | Instalado. O guia de HENlo acima também descreve sua instalação. |
| **VitaDeploy** | Caixa de ferramentas para instalar aplicativos e gerenciar recursos do Vita, incluindo opções de armazenamento e firmware. | [Projeto e versões](https://github.com/SKGleba/VitaDeploy) |
| **VitaShell** | Gerenciador de arquivos; também permite transferir arquivos entre o Vita e o PC por USB ou FTP. | Importante instalar a parte e evitar usar o do VitaDeploy [Projeto oficial](https://github.com/TheOfficialFloW/VitaShell) |
| **NoNpDrm** | Plugin relacionado a conteúdo e backups do PS Vita. Use apenas com conteúdo para o qual você possui licença. | Primeiro link relacionado ao fork do projet inicial, voltado para versão 3.74: [release v1.4](https://github.com/L4Ph/NoNpDrm/releases/tag/v1.4). O [projeto original](https://github.com/TheOfficialFloW/NoNpDrm) lista compatibilidade com firmware 3.60–3.68 |
| **Adrenaline** | Permite usar o ambiente PSP dentro do emulador PSP integrado ao PS Vita, incluindo o menu do PSP. | [Guia de instalação](https://vita.hacks.guide/adrenaline) e [versões oficiais](https://github.com/TheOfficialFloW/Adrenaline/releases/latest) |
| **SD2Vita** | Adaptador que usa um cartão microSD no slot de jogo do Vita para ampliar o armazenamento. | [Guia StorageMgr](https://vita.hacks.guide/storagemgr) |

## Ensō e persistência do desbloqueio

O Ensō não está instalado. A anotação inicial dizia que ele não foi usado porque o firmware de fábrica 3.70 estaria acima do limite de downgrade e que tentar poderia bloquear o console. O guia oficial informa que o Ensō é compatível com firmware 3.65 ou inferior e que versões superiores podem ser rebaixadas para 3.65. Downgrade e modificações têm riscos e bloqueio de console. Consulte o [guia oficial do PS Vita](https://vita.hacks.guide/) e confirme o procedimento e a compatibilidade antes de qualquer alteração.

Como o firmware atual é 3.74 e o HENlo não é persistente, pode ser necessário executar o exploit novamente depois de cada reinicialização.

## Configurações realizadas no PC

- Foram baixados os arquivos de instalação do Adrenaline e do NoNpDrm. O NoNpDrm é um **plugin**, não um aplicativo comum; o formato e a versão exatos do arquivo usado devem ser confirmados.
- O microSD do SD2Vita foi preparado com tabela de partição **MBR** e sistema de arquivos **exFAT**.
- Os arquivos foram transferidos entre o PC e o console usando **USB ou FTP pelo VitaShell**.
- Formatação do MicroSD pelas ferramentas do Windows normalmente, partição como **MBR** e configurado para **EXFAT**.

## Observações sobre o SD2Vita

- O guia oficial do **YAMT** informa compatibilidade apenas com firmware 3.60 ou 3.65 em HENkaku Ensō; portanto, não presuma que essa seja a configuração deste console com firmware 3.74.
- O guia de **StorageMgr** descreve outra opção de plugin para montar o microSD. Como o plugin instalado e o mapeamento (`ux0:`, `uma0:` etc.) não foram registrados, confira a configuração atual antes de instalar, remover ou trocar plugins.
- Antes de mexer no cartão ou nos plugins de armazenamento, faça uma cópia dos dados importantes.

Referências: [guia YAMT](https://vita.hacks.guide/yamt) e [guia StorageMgr](https://vita.hacks.guide/storagemgr).

## Jogos e backups

As anotações originais também citavam ROMs e NoPayStation. Esses itens dizem respeito a conteúdo de jogos, não são necessários para instalar HENlo, VitaShell, VitaDeploy ou Adrenaline. Para preparar arquivos de PS1 e PSP para uso no Adrenaline, consulte os scripts documentados em [PS1](../PS1/README.md) e [PSP](../PSP/README.md); eles não instalam nem configuram o desbloqueio do Vita.

## RetroFlow — visualização personalizada dos jogos

O RetroFlow é um launcher com visualização em estilo *cover flow* 3D. Ele reúne jogos em categorias, coleções e listas de favoritos/recém-jogados, e pode exibir capas. Ele organiza e inicia os jogos, mas não substitui os emuladores necessários para executá-los. A versão anotada para instalação é a **8.5.0**.

### Instalação

1. No PC, baixe o arquivo VPK na [release 8.5.0 do RetroFlow](https://github.com/jimbob4000/RetroFlow-Launcher/releases/tag/v8.5.0).
2. Transfira o VPK para o Vita por USB ou FTP usando o VitaShell.
3. No VitaShell, localize e instale o VPK.
4. Abra o RetroFlow. Na primeira execução, ele pode instalar arquivos auxiliares do Adrenaline e o Adrenaline Bubble Booter; reinicie o console se solicitado.
5. Mantenha instalado o **RetroFlow Adrenaline Launcher** criado pelo instalador: ele é usado para iniciar jogos PSP/PS1 pelo Adrenaline.
6. Coloque os backups legais nas pastas reconhecidas pelo RetroFlow ou configure os diretórios pelo navegador de arquivos do próprio launcher. Depois, use **Rescan** para atualizar a biblioteca e, se desejar, baixe as capas.

O Adrenaline é necessário para jogos PSP/PS1. Outros sistemas podem exigir emuladores próprios, que devem ser instalados separadamente. Consulte o [guia completo de instalação e configuração](https://github.com/jimbob4000/RetroFlow-Launcher#installation--setup) para pastas, emuladores compatíveis e solução de problemas.
