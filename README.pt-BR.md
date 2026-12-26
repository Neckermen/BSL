# BSL

[English](README.md)

Compressor experimental sem perdas. A versão atual, o BSL5, prevê cada bit a partir do que já leu e grava só a surpresa. Também abre por dentro ZIP, PNG e JPEG e depois os refaz byte a byte.

**Ficou 22,5% menor que o XZ em 86 arquivos nunca abertos durante o desenvolvimento. Em troca, extrai dezenas de vezes mais devagar.**

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/figures/bsl5-pt-dark.svg"><img src="docs/figures/bsl5-pt-light.svg" alt="Tamanho total de 86 arquivos: BSL5 2.236.278 bytes, BSL4 2.854.477, XZ 9e 2.884.556, Zstandard 22 3.088.673, BSL3 3.420.128, BSL2 3.553.629"></picture>

## Usar

Requer Windows de 64 bits, [Python](https://www.python.org/downloads/) 3.12 ou mais novo e NumPy.

```bash
python -m pip install -r requirements.txt
python bsl/bsl5.py compactar entrada.bin arquivo.bsl5
python bsl/bsl5.py extrair arquivo.bsl5 restaurado.bin
```

No Explorador de Arquivos, basta arrastar um arquivo para `BSL5.cmd`. O comando extrai e compara antes de gravar o resultado, e nunca sobrescreve.

| Perfil | Compactar | Extrair | Quando usar |
|---|---:|---:|---|
| `--perfil leve` | 2,0 MB/s | 3,3 MB/s | Arquivos grandes |
| `--perfil padrao` | 1,3 MB/s | 1,6 MB/s | Uso normal |
| `--perfil maximo` | 0,14 MB/s | 0,67 MB/s | Arquivar uma vez |

Medido em seis arquivos, 33,7 MB ao todo, com 8 linhas de execução em um Ryzen 9 5900XT. Há também o perfil `rapido`, que grava no formato BSL4. Arquivos grandes pedem de 1,2 a 2 GB de memória.

> [!WARNING]
> O formato é experimental e não passou por auditoria de segurança. Guarde o original do que importa.

## Resultados

Total em bytes. O código foi congelado antes de cada prova, e cada uma foi aberta uma única vez.

| Prova | Arquivos | Original | XZ 9e | BSL5 `padrao` | Contra o XZ |
|---|---:|---:|---:|---:|---:|
| Arquivos avulsos | 86 | 10.542.757 | 2.884.556 | **2.236.278** | −22,5% |
| Pastas e pacotes | 28 | 29.909.431 | 10.488.204 | **4.784.748** | −54,4% |
| Programas e pastas de sons | 20 | 8.725.794 | 3.835.624 | **2.195.794** | −42,8% |

A primeira linha é a mais parecida com um arquivo qualquer. As outras têm muito ZIP e PNG, que o XZ não abre. Os arquivos vieram de programas instalados em uma só máquina, não de uma coleção padrão, e não houve comparação com PAQ, cmix nem outros compressores da mesma família do BSL5.

O [relatório do BSL5](docs/BSL5.pt-BR.md) explica o método e traz todos os números, inclusive o que não deu certo.

## Versões

| Versão | Ideia | Código | Relatório |
|---|---|---|---|
| **BSL5** | Prevê cada bit e abre ZIP, PNG e JPEG | [bsl5.py](bsl/bsl5.py), [núcleo em Rust](bsl/bsl5_nucleo/src/lib.rs) | [BSL5](docs/BSL5.pt-BR.md) |
| BSL4 | Mais transformações e compressores, com a menor saída de cada bloco | [bsl_max.py](bsl/bsl_max.py) | Medido no relatório do BSL5 |
| BSL3 | Blocos de 1 MiB, em fluxo, com diferenças de segunda e terceira ordem | [bsl3.py](bsl/bsl3.py) | [BSL3](docs/BSL3.pt-BR.md) |
| BSA2 e BSA3 | Áudio PCM de 16 bits: prevê a amostra e guarda o erro | [bsl_audio.py](bsl/bsl_audio.py), [bsl_audio_final.py](bsl/bsl_audio_final.py) | [BSA](docs/BSA.pt-BR.md) |
| BSL2 | 24 transformações reversíveis por bloco de 64 KiB, depois Zstandard | [bsl_v2.py](bsl/bsl_v2.py) | [BSL2](docs/BSL2.pt-BR.md) |

O BSL5 lê BSL2, BSL3 e BSL4. Os formatos antigos não mudam. O BSA é separado, e o BSL5 ainda não foi comparado com ele.

### Versões anteriores

BSL2, BSL3, BSL4 e BSA usam Python 3, NumPy e a biblioteca libzstd. No Debian e no Ubuntu, instale `libzstd1`. No Windows, a DLL do Zstandard precisa estar no `PATH`, ou use o WSL.

```bash
python bsl/bsl3.py encode entrada.bin saida.bsl3
python bsl/bsl3.py decode saida.bsl3 restaurado.bin
```

## Conferir

```bash
python -B -X utf8 tests/test_bsl5.py
python -B -X utf8 tests/stress_bsl5.py 1 60
python -B -X utf8 benchmarks/check_bsl5.py
python tests/test_bsl.py
python tests/test_bsl3.py
```

Os testes pedem também a [libzstd](#versões-anteriores). O segundo comando monta entradas ao acaso por 60 segundos, confere a volta e estraga os arquivos de propósito. O terceiro refaz os totais e as porcentagens a partir dos tamanhos medidos. Para recompilar a biblioteca nativa, com o Rust já instalado, rode `bsl\build_bsl5.cmd`: o mesmo compilador gera a mesma DLL, byte a byte.

## Pastas

- `bsl/`: os compressores de todas as versões e a biblioteca nativa
- `tests/`: testes e estresse
- `benchmarks/`: programas de medição e as medidas de cada arquivo
- `docs/`: relatórios em português e inglês

## Autoria

Feito por [@Neckermen](https://github.com/Neckermen). O projeto ainda não tem licença de software definida. O que mudou em cada versão está no [histórico](CHANGELOG.pt-BR.md).
