[Início](README.pt-BR.md) · [English](CHANGELOG.md)

# Histórico

## BSL5, 25 de dezembro de 2026

- Novo formato: um modelo prevê cada bit, e um codificador aritmético grava a surpresa.
- Abre fluxos deflate (ZIP, PNG, gzip, PDF) e JPEG e os refaz bit a bit.
- Lê BSL2, BSL3 e BSL4, que não mudaram.
- Biblioteca nativa em Rust, compilada para Windows de 64 bits.

## BSL4, dezembro de 2026

- Mais transformações numéricas e outros compressores, com a menor saída de cada bloco.
- Publicado junto com o BSL5, que depende dele.

## BSL3, dezembro de 2026

- Blocos de 1 MiB, processamento em fluxo e diferenças de segunda e terceira ordem.

## BSA2 e BSA3, dezembro de 2026

- Formatos separados para WAV PCM de 16 bits, com previsão linear e periódica.

## BSL2, dezembro de 2026

- Primeira versão publicada: 24 transformações reversíveis por bloco, seguidas de Zstandard.
