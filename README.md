<div align="center">

<h1>Alternative Macro &amp; Economic Indices API</h1>

<p><strong>15 leading alternative macroeconomic indicators, point-in-time regime signals, and 4-crisis cosine similarity via REST API — engineered by <a href="https://stalter.work/">stalter</a>.</strong></p>

<p>
  <a href="https://rapidapi.com/stalter-stalter-default/api/alternative-macro-economic-indices">
    <img src="https://img.shields.io/badge/RapidAPI-Subscribe%20on%20Hub-0055DA?style=for-the-badge&logo=rapidapi&logoColor=white" alt="Subscribe on RapidAPI Hub" />
  </a>
  &nbsp;
  <a href="https://stalter.work/index">
    <img src="https://img.shields.io/badge/Live%20Dashboard-stalter.work%2Findex-F59E0B?style=for-the-badge" alt="Live Dashboard at stalter.work/index" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/version-v1.2.0-brightgreen.svg" alt="Version v1.2.0" />
  <a href="docs/openapi-1.2.0.json"><img src="https://img.shields.io/badge/OpenAPI-1.2.0-3B82F6.svg" alt="OpenAPI 1.2.0" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg" alt="Python 3.10+" />
  <a href="docs/data-governance-and-licensing.md"><img src="https://img.shields.io/badge/Policy-Zero%20Synthetic%20Data-10B981.svg" alt="Zero Synthetic Data" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY%204.0-FBBF24.svg" alt="License MIT / CC BY 4.0" /></a>
</p>

[Previews](#live-previews) · [15 Indices](#15-alternative-indices) · [Endpoints &amp; Plans](#endpoints--plans) · [Quickstart](#quickstart) · [Notebooks](#interactive-notebooks) · [Governance](#governance--license)

</div>

---

## Why This API

Turn 15 unconventional physical, behavioral, and credit series into standardized `0–100` cyclical scores, `Z-Scores`, macro regime classifications, Big Mac PPP valuations, and historical crisis cosine similarity—ready for quant backtests and AI agents. Explore the full interactive platform at **[stalter.work](https://stalter.work/)**.

- **Zero Synthetic Data**: Built strictly from official public feeds (`FRED®`, Fed H.10 FX, BLS/JOLTS, BEA, Census, EIA, DOT, SEC EDGAR XBRL) plus CC BY 4.0 datasets (*The Economist* Big Mac Index, World Bank Pink Sheet).
- **No Look-Ahead Bias**: `month=YYYY-MM` enforces exact calendar matches (never silent carry-forward), while `asOf=YYYY-MM` returns point-in-time snapshots (`dataMonth <= YYYY-MM`).
- **Free Sandbox + Graceful Previews**: Free `BASIC` includes up to **6 recent months** per index, and gated endpoints return non-breaking `HTTP 200` (`previewMode: true`) so you can validate schemas before upgrading.

---

## Live Previews

Generated directly from sanitized gateway captures in [`examples/responses/`](examples/responses/):

![Manufacturing Regime and Cardboard Box Timeseries](assets/manufacturing_timeseries_preview.png)

![Historical Crisis Similarity Radar](assets/crisis_similarity_preview.png)

---

## 15 Alternative Indices

| Dim & Category | Slug | Index Name | Primary Upstream Feeds |
|---|---|---|---|
| **1** · `consumer` | `lipstick` | Lipstick Index | SEC EDGAR XBRL (`EL`, `COTY`, `ULTA`), FRED `CPIAUCSL`, `GDPC1` |
| **1** · `consumer` | `underwear` | Men's Underwear Index | FRED `MRTSSM4481USS`, `CUSR0000SAA1` |
| **1** · `consumer` | `rv-leisure` | RV & Leisure Durable Index | FRED `RSMVPD`, `CUSR0000SAD`, `TERMCBAUTO48NS` |
| **1** · `consumer` | `alcohol-scissors` | Champagne Index & US Alcohol Trading-Down | FRED `MRTSSM4453USN`, `MRTSSM722USN`, `CUSR0000SAF116` |
| **2** · `manufacturing` | `cardboard` | Cardboard Box Index | FRED `IPN32221S`, `PCU322211322211` |
| **2** · `manufacturing` | `heavy-truck` | Heavy Truck & Freight Index | FRED `HTRUCKSSAAR`, `TSIFRGHT`, `GASDESW` |
| **2** · `manufacturing` | `electricity-pulse` | US Industrial Electricity & AI Grid Load | FRED `IPG2211S`, `CAPUTLG2211S`, `IPMAN` |
| **2** · `manufacturing` | `skyscraper` | Skyscraper & Commercial Construction Index | FRED `TLCOMCONS`, `TTLCONS`, `DRCRELEXFACBS` |
| **3** · `commodities` | `bigmac` | Big Mac Index | *The Economist* Big Mac CSV (`CC BY 4.0`), Fed H.10 FX (14 pairs) |
| **3** · `commodities` | `copper-gold` | Copper-to-Gold Ratio | FRED `PCOPPUSDM`, World Bank Pink Sheet Gold, `DGS10` *(spot redacted)* |
| **3** · `commodities` | `gold-oil` | Gold-to-Oil Ratio & Stagflation Radar | FRED `DCOILWTICO`, World Bank Pink Sheet Gold, `T10YIE` *(spot redacted)* |
| **3** · `commodities` | `breakfast-inflation` | US Egg & Coffee Inflation (Breakfast Index) | FRED/BLS `APU0000708111`, `APU0000717311`, `APU0000704111` |
| **4** · `labor-credit` | `quits-confidence` | JOLTS Quits vs. Layoffs Confidence Index | FRED/BLS JOLTS `JTSQUR`, `JTSLDR`, `JTSJOR` |
| **4** · `labor-credit` | `vegas-credit` | US Credit Card Delinquency & Revolving Debt | FRED `LASV832LEIH`, `DRCCLACBS`, `REVOLSL` |
| **4** · `labor-credit` | `comfort-food` | Global Cocoa Price & Chocolate Shrinkflation | FRED `PCOCOUSDM`, `CUSR0000SEFR`, `IPG311S` *(spot redacted)* |

> Full source URLs, license classes, and raw spot-quote redaction details: [`docs/data-governance-and-licensing.md`](docs/data-governance-and-licensing.md).

---

## Endpoints & Plans

Base URL: `https://alternative-macro-economic-indices.p.rapidapi.com` · Spec: [`docs/openapi-1.2.0.json`](docs/openapi-1.2.0.json)

| Endpoint | Purpose | Filters | Full Access |
|---|---|---|---|
| `GET /v1/health` | Gateway readiness, L1 cache & active tier | — | All (`BASIC+`) |
| `GET /v1/catalog` | 15-index registry, categories & attributions | `dimension`, `category` | All (`BASIC+`) |
| `GET /v1/indices/{slug}` | Single index snapshot & historical series | `limit`, `month`, `asOf`, `fromMonth`, `toMonth` | `BASIC` (6m) · `PRO` (36m) · `ULTRA` (120m) |
| `GET /v1/categories/{category}` | All member series in 1 category (`1`–`4`) | `limit`, `month`, `asOf`, `fromMonth`, `toMonth` | `PRO+` (`BASIC` gets `previewMode`) |
| `GET /v1/regime-summary` | 4-dim macro regime, breadth & Big Mac PPP | `dimension`, `category`, `month`, `asOf` | `PRO+` (`BASIC` gets `previewMode`) |
| `GET /v1/crisis-similarity` | 2001/2008/2020/2022 cosine similarity matrix | `window`, `month`, `asOf` | `ULTRA` (`BASIC/PRO` get `previewMode`) |
| `GET /v1/batch` | Multi-index filtered matrix (up to 15 slugs) | `slugs`, `dimension`, `category`, `limit`, time filters | `ULTRA` (`BASIC/PRO` get `previewMode`) |

| Plan | Price | Quota & Rate Limit | Key Unlocks |
|---|---|---|---|
| **BASIC** | `$0 / mo` | `50 req/mo` · `5 rpm` | `/v1/health`, `/v1/catalog`, up to **6 recent months** per index + `HTTP 200 previewMode` |
| **PRO** | `$14.99 / mo` | `3,000 req/mo` · `30 rpm` | Up to **36 months**, `/v1/categories/{category}`, `/v1/regime-summary`, `month`/`asOf`/range filters |
| **ULTRA** | `$39.99 / mo` | `20,000 req/mo` · `120 rpm` | Up to **120 months**, full `/v1/crisis-similarity` backtests & `/v1/batch` matrix export |

Subscribe on **[RapidAPI Hub](https://rapidapi.com/stalter-stalter-default/api/alternative-macro-economic-indices)**.

---

## Quickstart

```bash
git clone https://github.com/nkcDuck/altmacro-quant-api.git
cd altmacro-quant-api
pip install -r requirements.txt

# Works immediately without a key (auto-falls back to examples/responses/*.json)
python examples/quickstart.py
python examples/ai_agent_tool.py

# Or run live with your RapidAPI key
export RAPIDAPI_KEY="your_rapidapi_key"
python examples/quickstart.py
```

```python
import os, requests

HOST = "alternative-macro-economic-indices.p.rapidapi.com"
headers = {"X-RapidAPI-Key": os.environ["RAPIDAPI_KEY"], "X-RapidAPI-Host": HOST}

# Works on FREE BASIC (up to 6 recent months; Pro=36, Ultra=120)
r = requests.get(f"https://{HOST}/v1/indices/cardboard", params={"limit": 6}, headers=headers, timeout=20)
r.raise_for_status()
print(r.json()["data"]["latest"])
```

---

## Interactive Notebooks

Pre-executed notebooks with built-in offline `DEMO_MODE` support:

| Notebook | Focus | Launch |
|---|---|---|
| [`01_quickstart_and_category_explorer.ipynb`](notebooks/01_quickstart_and_category_explorer.ipynb) | 7 endpoints, `previewMode`, category series & `month` vs. `asOf` filters | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nkcDuck/altmacro-quant-api/blob/main/notebooks/01_quickstart_and_category_explorer.ipynb) |
| [`02_crisis_similarity_and_macro_backtest.ipynb`](notebooks/02_crisis_similarity_and_macro_backtest.ipynb) | 4-crisis cosine similarity radar, Z-score drivers & point-in-time backtest | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nkcDuck/altmacro-quant-api/blob/main/notebooks/02_crisis_similarity_and_macro_backtest.ipynb) |

---

## Repository Layout

```text
altmacro-quant-api/
├── assets/          # Preview charts generated from sanitized captures
├── docs/            # OpenAPI 1.2.0 spec & full data governance matrix
├── examples/        # CLI quickstart, OpenAI agent tool wrapper & 7 JSON captures
└── notebooks/       # 2 Colab-ready Jupyter notebooks
```

---

## Governance & License

- **Upstream Attributions**: *Uses the FRED® API (not endorsed/certified by the Federal Reserve Bank of St. Louis). Incorporates data adapted from The Economist Big Mac Index (CC BY 4.0), World Bank Commodity Price Data — The Pink Sheet (CC BY 4.0), IMF Primary Commodity Price System via FRED (IMF does not endorse this product), and U.S. SEC EDGAR XBRL filings.*
- **Disclaimer**: *For macroeconomic, statistical, and quantitative research purposes only. Does not constitute investment advice.*
- **License**: Dual-licensed under [`LICENSE`](LICENSE) — **MIT** (repository code & notebooks) and **CC BY 4.0** (derived API outputs).

### Changelog
- **v1.2.0 (2026-12-07)**: Updated all 15 official index names, synced free `BASIC` tier to up to 6 recent months, aligned release version with OpenAPI 1.2.0, and streamlined documentation.
- **v1.0.0 (2026-11-25)**: Initial public release with OpenAPI 1.2.0, governance matrix, 7 sanitized response captures, Python/AI agent examples, and 2 Colab notebooks.
