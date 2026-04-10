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
├── analysis_nvidia.ipynb         # Example analysis: all Nvidia markets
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
│   ├── token={token_id_0}.ndjson   # outcome 0 — order book snapshots
│   └── token={token_id_1}.ndjson   # outcome 1 — order book snapshots
│       fields: token_id, conditionId, market_id, capture_ts_ms,
│               best_bid, best_ask, mid, spread_bps,
│               bid_depth, ask_depth, imbalance, timestamp_ms
├── holder/
│   └── market=0x{conditionId}.ndjson  # 2 records (one per token)
│       fields: conditionId, token_id, holders (array), capture_ts_ms
├── price/
│   └── token={token_id}.ndjson     # price time series (0–2 files depending on market)
│       fields: t (unix secs), p (0–1), outcome_index, token_id, conditionId, market_id
└── trade/
    └── market=0x{conditionId}.ndjson  # all trades (both tokens combined)
        fields: conditionId, market_id, asset (token_id), timestamp,
                side (BUY/SELL), price, size, outcome (Yes/No), outcomeIndex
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

### `analysis_nvidia.ipynb`

Example analysis notebook covering all Nvidia-related markets in the dataset.

**Section 1** — Filters all 16 Nvidia markets (case-insensitive), groups them by event type, and displays summary tables:
- 2× "Will NVIDIA be the largest company in the world by market cap on [date]?" ($419K and $9.15M volume, both resolved Yes)
- 14× "Will anyone say [keyword] during the Q2 2025 Nvidia earnings call?" (keywords: Datacenter, Inference, China, Networking, Enterprise, Gaming, Automotive, Robotic, Sovereign, Omniverse, Professional, Cosmos, Production, Hopper)

**Section 2** — Deep dive into the December 31 "largest company" market (market_id 516818, $9.15M volume, resolved Yes). Explores each subfolder file by file, with actual observed data:

- **`book/`** — 2 files (one per token). Each first object contains: `token_id`, `conditionId`, `market_id`, `capture_ts_ms`, plus order book snapshot fields: `best_bid`, `best_ask`, `mid`, `spread_bps`, `bid_depth`, `ask_depth`, `imbalance`, `timestamp_ms`

- **`price/`** — 1 file in this market (only the No token had price data in the snapshot). 249 records covering 2025-07-20 → 2025-08-20. Fields: `t` (Unix seconds), `p` (probability 0–1), `outcome_index`, `token_id`

- **`trade/`** — 1 file, 1,500 trades from 2025-08-01 → 2025-08-20. Fields: `conditionId`, `market_id`, `asset` (token_id), `timestamp`, `side` (BUY/SELL), `price`, `size`, `outcome` (Yes/No), `outcomeIndex`

- **`holder/`** — 1 file, 2 records (one per token). Fields: `conditionId`, `token_id`, `holders` (array of `{proxyWallet, ...}` objects), `capture_ts_ms`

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
