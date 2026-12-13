# Conversão de Jogos PS1 — BIN/CUE para PBP

## Objetivo

Automatizar a conversão de jogos de PlayStation 1 do formato BIN/CUE para EBOOT.PBP, utilizando o **PSXPackager**.

O formato PBP permite executar jogos de PS1 através do Adrenaline no PS Vita.

## Estrutura de Diretórios

```text
PS1/
├── README.md
├── convert_to_pbp_psxpackager.ps1
└── create_structure_folders.ps1
```

Os diretórios com jogos de origem e convertidos são escolhidos por configuração nos scripts e não fazem parte do conteúdo versionado deste repositório.

- **`convert_to_pbp_psxpackager.ps1`:** converte os CUEs encontrados nas subpastas do diretório de origem e cria uma pasta correspondente no destino.
- **`create_structure_folders.ps1`:** organiza arquivos PBP que estejam diretamente no diretório indicado, movendo cada um para uma pasta própria como `EBOOT.PBP`.

## Requisitos

- Windows com PowerShell.
- PSXPackager CLI instalado.
- PSXPackager necessita de [runtime .NET 10](https://dotnet.microsoft.com/pt-br/download/dotnet/thank-you/runtime-10.0.15-windows-x64-installer?cid=getdotnetcore)
- Jogos de PS1 organizados em pastas individuais, contendo seus respectivos arquivos CUE e BIN.

## Configuração

Antes de executar, configure os caminhos no início do arquivo `convert_to_pbp_psxpackager.ps1`:

```powershell
$PsxPackager = "B:\<diretorio_instalacao_psxpackager>\psxpackager.exe"
$Origem = "B:\<diretorio_dos_arquivos_bin_cue>\jogos_bruto"
$Destino = "B:\<diretorio_de_saida>\jogos_convertidos"
$Compressao = 5
```

Substitua os caminhos de exemplo por caminhos existentes no seu computador. O nível de compressão pode variar de 0 a 9.

## Execução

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

## Regras de Conversão

- Cada jogo deve estar em uma pasta individual.
- A conversão utiliza o arquivo CUE como entrada, permitindo identificar corretamente as faixas BIN associadas.
- Jogos com múltiplos arquivos BIN são suportados.
- Jogos já convertidos são ignorados, evitando processamento duplicado.
- Os arquivos originais não são modificados ou excluídos.
- A estrutura de diretórios dos jogos é preservada no destino.

## Resultado

Ao finalizar, o diretório configurado em `$Destino` conterá os jogos no formato PBP, organizados individualmente e prontos para transferência ao PS Vita e utilização pelo Adrenaline.

## Organizar arquivos PBP para o Adrenaline

O script `create_structure_folders.ps1` organiza os arquivos `.PBP` que estão diretamente na pasta configurada em `$SourcePath`; ele não procura recursivamente em subpastas. Para cada arquivo, cria uma subpasta com o nome do jogo e move o arquivo para ela como `EBOOT.PBP`. Se a subpasta já existir, o jogo é ignorado.

Antes de executar, ajuste `$SourcePath` no início do script para apontar para a pasta que contém os arquivos PBP diretamente. O script move os arquivos, portanto faça uma cópia antes se quiser preservar os originais. Depois, abra o PowerShell na pasta `PS1` e execute:

```powershell
.\create_structure_folders.ps1
```

## Referências

- [PsxPackager - Github](https://github.com/RupertAvery/PSXPackager)
- [Roms - PS1](https://romsfun.com/roms/playstation/)
- [Roms](https://github.com/r-Roms/r-Roms.github.io)
- [Adrenaline - PSVita](https://adrenaline.sarcasticat.com/docs)
