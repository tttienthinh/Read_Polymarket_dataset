# Read Polymarket Dataset

A practical guide to working with the [Full Market Data from Polymarket](https://www.kaggle.com/datasets/sandeepkumarfromin/full-market-data-from-polymarket) Kaggle dataset — a 4.9 GB snapshot of all Polymarket binary prediction markets in 2025 (3,385 markets).

This repository shows how to:
1. Parse the raw dataset into a compact market index
2. Enrich it with full metadata from the Gamma API
3. Filter and analyse specific markets (example: Nvidia)

The pre-built output files (`data_processed/`) are included so you can run the analysis notebook without downloading the full dataset.

---

## Repository structure

```
Read_Polymarket_dataset/
├── 01-build_market_index.py      # Parse raw dataset → markets_index.json
├── 02-enrich_with_gamma_api.py   # Gamma API enrichment → markets_enriched.json
├── 03-analysis_nvidia.ipynb      # Example analysis: all Nvidia markets
├── data_processed/
│   ├── markets_index.json        # 3,385 markets · {conditionId, market_id, capture_ts_ms}
│   └── markets_enriched.json     # 3,385 markets · ~75 fields + tags per market (18 MB)
└── .gitignore
```

---

## Dataset structure

Download the dataset from Kaggle and place it at `data/Polymarket_dataset/Polymarket_dataset/`.

Each market folder follows this layout:

```
market=0x{conditionId}/
├── book/
│   ├── token={token_id_0}.ndjson   # outcome 0 — identity metadata
│   └── token={token_id_1}.ndjson   # outcome 1 — identity metadata
├── holder/
│   └── market=0x{conditionId}.ndjson  # top holders per token (snapshot)
├── price/
│   ├── token={token_id_0}.ndjson   # price time series: {t, p, outcome_index, ...}
│   └── token={token_id_1}.ndjson
└── trade/
    └── market=0x{conditionId}.ndjson  # all trades: {timestamp, side, price, size, outcome, ...}
```

> **Important — file format:** The `.ndjson` files in this dataset are **not** standard newline-delimited JSON. Each file contains multiple JSON objects separated by whitespace on a single line. Use `json.JSONDecoder().raw_decode()` to parse them — `json.loads()` will raise `"Extra data"`.

---

## Scripts

### `01-build_market_index.py`

Reads the `book/` metadata files for all 3,385 market folders, validates consistency (conditionId, market_id, timestamp tolerance), and saves a compact index.

**Requires:** raw dataset at `data/Polymarket_dataset/Polymarket_dataset/`  
**Output:** `data_processed/markets_index.json` (546 KB)

```json
[
  {"conditionId": "0x0a1b...", "market_id": "565754", "capture_ts_ms": 1755699113838},
  ...
]
```

### `02-enrich_with_gamma_api.py`

For each `market_id` in `markets_index.json`, calls the [Gamma API](https://gamma-api.polymarket.com) to fetch full market metadata and tags. Idempotent — resumes from where it left off, checkpoints every 100 markets.

**Requires:** internet access, `data_processed/markets_index.json`  
**Output:** `data_processed/markets_enriched.json` (18 MB, ~75 fields per market)

Key fields added per market:

| field | description |
|---|---|
| `question` | Market question text |
| `slug` | URL-friendly identifier |
| `startDate` / `endDate` | Market open / resolution date |
| `outcomes` | `["Yes", "No"]` |
| `outcomePrices` | Final probabilities at resolution |
| `volume` | Total traded volume (USD) |
| `active` / `closed` | Market lifecycle flags |
| `clobTokenIds` | `[yes_token_id, no_token_id]` |
| `lastTradePrice` / `bestAsk` | Snapshot prices |
| `tags` | List of topic tags |

### `03-analysis_nvidia.ipynb`

Example analysis notebook covering all Nvidia-related markets in the dataset.

**Section 1** — Filters all 16 Nvidia markets (case-insensitive), groups them by event type, and displays summary tables:
- 2× "Will NVIDIA be the largest company in the world by market cap on [date]?" (~$9.15M volume)
- 14× "Will anyone say [keyword] during the Q2 2025 Nvidia earnings call?"

**Section 2** — Deep dive into the December 31 "largest company" market (market_id 516818, $9.15M volume, resolved Yes). Explores each subfolder file by file:
- `book/` — token identity metadata
- `price/` — P(Yes)/P(No) time series with chart
- `trade/` — full trade history with buy/sell breakdown
- `holder/` — top holders at snapshot date

Section 1 runs on `data_processed/markets_enriched.json` alone. Section 2 requires the raw dataset.

---

## Setup

```bash
pip install pandas requests tqdm matplotlib
```

Python 3.9+ required (uses `str.removeprefix`).

---

## Data sources

| Source | Description |
|---|---|
| [Kaggle dataset](https://www.kaggle.com/datasets/sandeepkumarfromin/full-market-data-from-polymarket) | Raw market snapshots (4.9 GB, 2025-08-20) |
| [Gamma API](https://gamma-api.polymarket.com) | Market metadata, tags, resolution status |
| [CLOB API](https://clob.polymarket.com) | Order book, price history (used by notebook 01 in parent repo) |
