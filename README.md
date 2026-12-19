# SUS Download Manager — Releases

Aplicativo desktop portátil para Windows x64 que centraliza a descoberta e o download dos arquivos públicos dos sistemas DATASUS (SIHD2, CNES, SIA, BPA, FPO, CIHA02, RAAS, CIHA01 e SISAIH01).

## Download

[Baixar a última versão](https://github.com/diegosamuel1/susmanager-releases/releases/latest) — executável único, sem instalação.

Os dados ficam em `dados/` ao lado do EXE. O código-fonte não é distribuído neste repositório.

## Atualização automática

O aplicativo consulta `atualizacoes/versao.json` deste repositório e baixa o executável indicado para `dados/atualizacoes/` sem substituir o arquivo em uso; a troca é manual.
