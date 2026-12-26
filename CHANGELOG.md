[Home](README.md) · [Português](CHANGELOG.pt-BR.md)

# Changelog

## BSL5, 25 December 2026

- New format: a model predicts each bit, and an arithmetic coder stores the surprise.
- Opens deflate streams (ZIP, PNG, gzip, PDF) and JPEG and rebuilds them bit by bit.
- Reads BSL2, BSL3 and BSL4, which are unchanged.
- Native library in Rust, built for 64-bit Windows.

## BSL4, December 2026

- More numeric transforms and other compressors, keeping the smallest output of each block.
- Published together with BSL5, which depends on it.

## BSL3, December 2026

- 1 MiB blocks, streaming, and second and third order differences.

## BSA2 and BSA3, December 2026

- Separate formats for 16-bit PCM WAV, with linear and periodic prediction.

## BSL2, December 2026

- First published version: 24 reversible transforms per block, followed by Zstandard.
