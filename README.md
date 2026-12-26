# BSL

[Português](README.pt-BR.md)

An experimental lossless compressor. The current version, BSL5, predicts each bit from what it has already read and stores only the surprise. It also opens ZIP, PNG and JPEG from the inside and then rebuilds them byte for byte.

**It came out 22.5% smaller than XZ on 86 files never opened during development. In exchange, it extracts tens of times more slowly.**

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/figures/bsl5-en-dark.svg"><img src="docs/figures/bsl5-en-light.svg" alt="Total size of 86 files: BSL5 2,236,278 bytes, BSL4 2,854,477, XZ 9e 2,884,556, Zstandard 22 3,088,673, BSL3 3,420,128, BSL2 3,553,629"></picture>

## Use it

Requires 64-bit Windows, [Python](https://www.python.org/downloads/) 3.12 or newer and NumPy.

```bash
python -m pip install -r requirements.txt
python bsl/bsl5.py compactar input.bin file.bsl5
python bsl/bsl5.py extrair file.bsl5 restored.bin
```

`compactar` compresses and `extrair` extracts. In File Explorer, you can simply drag a file onto `BSL5.cmd`. The command extracts and compares before it writes the result, and it never overwrites.

| Profile | Compress | Extract | When to use it |
|---|---:|---:|---|
| `--perfil leve` (light) | 2.0 MB/s | 3.3 MB/s | Large files |
| `--perfil padrao` (standard) | 1.3 MB/s | 1.6 MB/s | Normal use |
| `--perfil maximo` (maximum) | 0.14 MB/s | 0.67 MB/s | Archiving once |

Measured on six files, 33.7 MB in all, with 8 threads on a Ryzen 9 5900XT. There is also a `rapido` (fast) profile, which writes the BSL4 format. Large files need 1.2 to 2 GB of memory.

> [!WARNING]
> The format is experimental and has had no security review. Keep the original of anything that matters.

## Results

Totals in bytes. The code was frozen before each proof, and each one was opened only once.

| Proof | Files | Original | XZ 9e | BSL5 `padrao` | Against XZ |
|---|---:|---:|---:|---:|---:|
| Loose files | 86 | 10,542,757 | 2,884,556 | **2,236,278** | −22.5% |
| Folders and packages | 28 | 29,909,431 | 10,488,204 | **4,784,748** | −54.4% |
| Programs and sound folders | 20 | 8,725,794 | 3,835,624 | **2,195,794** | −42.8% |

The first row is the closest to an ordinary file. The others hold many ZIP and PNG files, which XZ does not open. The files came from programs installed on a single machine, not from a standard collection, and there was no comparison with PAQ, cmix or other compressors of the same family as BSL5.

The [BSL5 report](docs/BSL5.md) explains the method and gives every number, including what did not work.

## Versions

| Version | Idea | Code | Report |
|---|---|---|---|
| **BSL5** | Predicts each bit and opens ZIP, PNG and JPEG | [bsl5.py](bsl/bsl5.py), [Rust core](bsl/bsl5_nucleo/src/lib.rs) | [BSL5](docs/BSL5.md) |
| BSL4 | More transforms and compressors, keeping the smallest output of each block | [bsl_max.py](bsl/bsl_max.py) | Measured in the BSL5 report |
| BSL3 | 1 MiB blocks, streaming, with second and third order differences | [bsl3.py](bsl/bsl3.py) | [BSL3](docs/BSL3.md) |
| BSA2 and BSA3 | 16-bit PCM audio: predicts the sample and keeps the error | [bsl_audio.py](bsl/bsl_audio.py), [bsl_audio_final.py](bsl/bsl_audio_final.py) | [BSA](docs/BSA.md) |
| BSL2 | 24 reversible transforms per 64 KiB block, then Zstandard | [bsl_v2.py](bsl/bsl_v2.py) | [BSL2](docs/BSL2.md) |

BSL5 reads BSL2, BSL3 and BSL4. The older formats do not change. BSA is separate, and BSL5 has not been compared with it yet.

### Earlier versions

BSL2, BSL3, BSL4 and BSA use Python 3, NumPy and the libzstd library. On Debian and Ubuntu, install `libzstd1`. On Windows, the Zstandard DLL must be on the `PATH`, or use WSL.

```bash
python bsl/bsl3.py encode input.bin output.bsl3
python bsl/bsl3.py decode output.bsl3 restored.bin
```

## Check it

```bash
python -B -X utf8 tests/test_bsl5.py
python -B -X utf8 tests/stress_bsl5.py 1 60
python -B -X utf8 benchmarks/check_bsl5.py
python tests/test_bsl.py
python tests/test_bsl3.py
```

The tests also need [libzstd](#earlier-versions). The second command builds random inputs for 60 seconds, checks the way back and damages the files on purpose. The third redoes the totals and percentages from the measured sizes. To rebuild the native library with an installed Rust, run `bsl\build_bsl5.cmd`: the same compiler produces the same DLL, byte for byte.

## Folders

- `bsl/`: the compressors of every version and the native library
- `tests/`: tests and stress runs
- `benchmarks/`: measuring programs and the measurements of each file
- `docs/`: reports in English and Portuguese

The code and its comments are in Portuguese.

## Author

Made by [@Neckermen](https://github.com/Neckermen). No software license has been selected yet. What changed in each version is in the [changelog](CHANGELOG.md).
