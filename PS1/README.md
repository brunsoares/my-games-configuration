# Conversão de Jogos PS1 — BIN/CUE para PBP

## Objetivo

Documentar os processos de conversão de jogos de PlayStation 1 do formato BIN/CUE para EBOOT.PBP, utilizado pelo Adrenaline no PS Vita.

O repositório disponibiliza dois fluxos de conversão:

- **PSXPackager:** conversão automatizada por meio de script PowerShell.
- **PSX2PSP:** conversão manual, utilizada como alternativa para jogos que precisam de tratamento específico ou apresentam problemas de compatibilidade.

Também é utilizado o **CDMage** para consolidar imagens de disco que possuem múltiplos arquivos BIN.

## Estrutura de Diretórios

```text
PS1/
├── README.md
├── convert_to_pbp_psxpackager.ps1
└── create_structure_folders.ps1
```

Os diretórios com jogos de origem e convertidos são definidos diretamente nas configurações dos scripts e não fazem parte do conteúdo versionado deste repositório.

- **`convert_to_pbp_psxpackager.ps1`:** converte os CUEs encontrados nas subpastas do diretório de origem e cria uma pasta correspondente no destino.
- **`create_structure_folders.ps1`:** organiza arquivos PBP que estejam diretamente no diretório indicado, criando uma pasta individual para cada jogo e movendo o arquivo para ela como `EBOOT.PBP`.

## Requisitos

- Windows com PowerShell.
- PSXPackager CLI instalado.
- Runtime .NET 10 para o PSXPackager.
- PSX2PSP 1.4.2 para conversões manuais.
- CDMage 1.02.5 para consolidação de imagens BIN/CUE.
- Jogos de PS1 organizados em pastas individuais.

## 1. Conversão automatizada com PSXPackager

O PSXPackager é utilizado para automatizar a conversão de imagens BIN/CUE para EBOOT.PBP.

O script PowerShell percorre as pastas de jogos, identifica os arquivos CUE e executa a conversão utilizando o PSXPackager CLI.

### Configuração

Antes de executar, configure os caminhos no início do arquivo `convert_to_pbp_psxpackager.ps1`:

```powershell
$PsxPackager = "B:\<diretorio_instalacao_psxpackager>\psxpackager.exe"
$Origem = "B:\<diretorio_dos_arquivos_bin_cue>\jogos_bruto"
$Destino = "B:\<diretorio_de_saida>\jogos_convertidos"
$Compressao = 5
```

Substitua os caminhos de exemplo por caminhos existentes no computador.

O nível de compressão pode variar de 0 a 9.

### Execução

Abra o PowerShell na pasta do script e execute:

```powershell
.\convert_to_pbp_psxpackager.ps1
```

O script realiza automaticamente:

1. Identificação das subpastas de jogos na origem.
2. Localização dos arquivos CUE diretamente dentro de cada subpasta.
3. Criação das respectivas pastas no destino.
4. Conversão dos arquivos para PBP.
5. Exibição do progresso e identificação de erros.

### Regras de conversão

- Cada jogo deve estar em uma pasta individual.
- A conversão utiliza o arquivo CUE como entrada, permitindo identificar corretamente as faixas BIN associadas.
- Jogos com múltiplos arquivos BIN podem ser processados quando a estrutura CUE está correta e todos os arquivos referenciados estão disponíveis.
- Jogos já convertidos são ignorados, evitando processamento duplicado.
- Os arquivos originais não são modificados ou excluídos.
- A estrutura de diretórios dos jogos é preservada no destino.

**Observação:** o PSXPackager permanece disponível como fluxo automatizado. Para jogos que apresentarem problemas na conversão ou execução, utilizar o fluxo manual com PSX2PSP descrito a seguir.

## 2. Conversão manual com PSX2PSP

O PSX2PSP 1.4.2 é utilizado para conversões manuais de jogos para EBOOT.PBP.

Esse fluxo foi validado com jogos executados posteriormente no Adrenaline do PS Vita.

### Configuração e conversão

1. Abra o PSX2PSP 1.4.2.
2. Utilize o modo Classic.
3. Selecione a imagem do jogo no campo ISO/PBP File.
4. Configure o nome e os metadados do jogo.
5. Configure a compressão desejada.
6. Defina o diretório de saída.
7. Inicie a conversão.
8. Aguarde a mensagem de conclusão antes de considerar o arquivo pronto.

Durante a conversão, podem aparecer informações como:

- **Converting ISO:** progresso do processamento da imagem.
- **Average Compression:** percentual médio de compressão obtido durante o processamento.

Não interrompa a conversão apenas porque o processamento da ISO chegou a 100%. Aguarde a indicação final de conclusão.

### Jogos com múltiplos discos

O PSX2PSP permite selecionar até cinco imagens de disco na mesma conversão.

Esse recurso deve ser utilizado quando um jogo possui dois ou mais CDs.

Exemplo: Driver 2 (dois discos).

1. Selecione a imagem do Disco 1 no primeiro campo.
2. Selecione a imagem do Disco 2 no segundo campo.
3. Configure os metadados do jogo.
4. Inicie a conversão.

O resultado será um único EBOOT.PBP contendo os discos selecionados.

O nome pode apresentar uma identificação semelhante a:

```text
Driver 2 [Disc1of2]
```

Essa identificação indica que o EBOOT contém um conjunto de dois discos, com o primeiro identificado como disco inicial.

Não é necessário converter cada disco separadamente quando ambos foram selecionados na mesma operação.

### Limitação com arquivos CUE

O PSX2PSP não utiliza diretamente o arquivo CUE no fluxo de conversão utilizado neste projeto.

Quando o jogo possui vários BINs associados a um único CUE, é necessário consolidar as faixas antes de selecionar a imagem no PSX2PSP.

Esse procedimento está documentado na próxima seção.

## 3. Consolidação de múltiplos BINs com CDMage

Alguns jogos possuem vários arquivos BIN que representam diferentes faixas de um mesmo disco.

O arquivo CUE contém as referências aos BINs, a sequência das faixas e suas respectivas informações.

Como o PSX2PSP não aceita diretamente o CUE nesse fluxo, utilizamos o CDMage 1.01.5 para consolidar as faixas em uma única imagem BIN.

### Procedimento

1. Faça uma cópia da pasta original do jogo.
2. Abra o CDMage 1.01.5.
3. Utilize `File → Open` e selecione o arquivo CUE.
4. Verifique se todas as faixas e arquivos BIN foram carregados corretamente.
5. Utilize o recurso de salvamento/exportação de imagem do CDMage para gerar uma imagem RAW em BIN único.
6. Salve o resultado em outro diretório, preservando os arquivos originais.
7. Utilize o CUE correspondente à nova imagem consolidada para conferir a estrutura das faixas.

O resultado esperado é:

```text
Jogo/
├── jogo_original.cue
├── jogo_track01.bin
├── jogo_track02.bin
├── jogo_track03.bin
└── consolidado/
    ├── jogo.bin
    └── jogo.cue
```

A imagem consolidada deve conter todas as faixas do disco, e o novo CUE deve referenciar corretamente o BIN gerado.

### Jogos com múltiplos discos e múltiplos BINs

Quando um jogo possui vários discos e cada disco possui múltiplos BINs, a consolidação deve ser realizada individualmente para cada disco.

Exemplo:

```text
Resident Evil 2/
├── Disc 1/
│   ├── original.cue
│   ├── track01.bin
│   ├── track02.bin
│   └── consolidado/
│       ├── disc1.bin
│       └── disc1.cue
│
└── Disc 2/
    ├── original.cue
    ├── track01.bin
    ├── track02.bin
    └── consolidado/
        ├── disc2.bin
        └── disc2.cue
```

Depois de consolidar os discos:

1. Abra o PSX2PSP.
2. Selecione a imagem consolidada do Disco 1 no primeiro campo.
3. Selecione a imagem consolidada do Disco 2 no segundo campo.
4. Configure os metadados do jogo.
5. Gere um único EBOOT.PBP.

**Importante:**
- Nunca misture faixas pertencentes a discos diferentes.
- Não junte os BINs manualmente utilizando comandos de concatenação.
- Não descarte os arquivos originais antes de testar o resultado.
- A consolidação deve preservar as faixas de dados e áudio.

## 4. Organizar arquivos PBP para o Adrenaline

O script `create_structure_folders.ps1` organiza os arquivos `.PBP` que estão diretamente na pasta configurada em `$SourcePath`.

Ele não procura recursivamente em subpastas.

Para cada arquivo encontrado, cria uma subpasta com o nome do jogo e move o arquivo para ela como `EBOOT.PBP`.

Exemplo:

**Antes:**

```text
jogos_convertidos/
├── Crash Bandicoot.pbp
├── Driver 2.pbp
└── Resident Evil 2.pbp
```

**Depois:**

```text
jogos_convertidos/
├── Crash Bandicoot/
│   └── EBOOT.PBP
├── Driver 2/
│   └── EBOOT.PBP
└── Resident Evil 2/
    └── EBOOT.PBP
```

### Configuração

Ajuste `$SourcePath` no início do script para apontar para a pasta que contém diretamente os arquivos PBP.

### Execução

Abra o PowerShell na pasta `PS1` e execute:

```powershell
.\create_structure_folders.ps1
```

### Regras

- Apenas arquivos PBP diretamente no diretório configurado são processados.
- Cada jogo recebe uma pasta individual.
- O arquivo é renomeado para `EBOOT.PBP`.
- Se a pasta de destino já existir, o jogo é ignorado.
- O script move os arquivos; portanto, mantenha uma cópia caso queira preservar os originais.

## 5. Resultado final

Após a conversão e organização, os jogos estarão estruturados individualmente, prontos para transferência ao PS Vita.

Estrutura utilizada no Adrenaline:

```text
ux0:/
└── pspemu/
    └── PSP/
        └── GAME/
            ├── Crash Bandicoot/
            │   └── EBOOT.PBP
            ├── Driver 2/
            │   └── EBOOT.PBP
            └── Resident Evil 2/
                └── EBOOT.PBP
```

Após transferir os jogos:

1. Atualize a biblioteca do aplicativo de organização utilizado, se necessário.
2. Verifique se os jogos aparecem corretamente.
3. Execute cada jogo no Adrenaline.
4. Teste especialmente os jogos com múltiplos discos e aqueles que passaram pela consolidação de BINs.

## Referências

### Ferramentas de conversão e organização

- [PSXPackager — GitHub](https://github.com/RupertAvery/PSXPackager)
- [PSX2PSP 1.4.2 — GameBrew](https://www.gamebrew.org/wiki/PSX2PSP)
- [PSX2PSP 1.4.2 — PSX-Place](https://www.psx-place.com/resources/psx2psp.586/)
- [CDMage — Site oficial](https://cdmage.com/)
- [CDMage — Consolidação de múltiplos BINs](https://cdmage.com/merge-multi-bin-to-single-bin/)

### Dependências

- [.NET 10 — Download oficial](https://dotnet.microsoft.com/pt-br/download/dotnet/10.0)

### PS Vita e Adrenaline

- [Adrenaline — Documentação](https://adrenaline.sarcasticat.com/docs)