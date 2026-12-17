# World Folk Tales & Traditional Narratives Text Corpus

> Structured multilingual and translated traditional folk tales for literary NLP and narrative modeling — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-3,073-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`3,073` total rows, `12.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/world-folk-tales-text-corpus/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `folk_tales_deduplicated.parquet` | 3,073 | 12.58 MB | [Download Parquet](https://github.com/open-data-benchmarks/world-folk-tales-text-corpus/re |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `folk_tales_deduplicated.parquet` | 3,073 | 12.58 MB | source, nation, title, text, column0004 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/world-folk-tales-text-corpus/releases/download/v2026.12/folk_tales_deduplicated.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("folk_tales_deduplicated.parquet")
```

## Schema Preview (`folk_tales_deduplicated.parquet`)

| Column | Parquet Type |
| --- | --- |
| `source` | `VARCHAR` |
| `nation` | `VARCHAR` |
| `title` | `VARCHAR` |
| `text` | `VARCHAR` |
| `column0004` | `VARCHAR` |
| `column0005` | `VARCHAR` |
| `column0006` | `VARCHAR` |
| `column0007` | `VARCHAR` |
| `column0008` | `VARCHAR` |
| `column0009` | `VARCHAR` |
| `column0010` | `VARCHAR` |
| `column0011` | `VARCHAR` |
| `column0012` | `VARCHAR` |
| `column0013` | `VARCHAR` |
| `column0014` | `VARCHAR` |
| `column0015` | `VARCHAR` |
| `column0016` | `VARCHAR` |
| `column0017` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-folktale-d&utm_source=github&utm_medium=dataset&utm_campaign=world-folk-tales-text-corpus) for structured `reddit` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset andrzejpanczenko/folk-tales-dataset and original public platform records) and enriched with reproducible refresh tooling._
