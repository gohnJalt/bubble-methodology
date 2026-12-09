# Bubble Methodology

Rolling statistical test for whether an equity index trades above what its own
history implies, across New York, London, Asia and Turkey.

Verified data series: **SERIES.md**.

## Run

```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env          # add keys for Asia + Turkey
.venv/bin/python build.py     # runs the model, writes site/data.json
python3 -m http.server -d site 8000   # http://localhost:8000
```

New York and London need no credentials. Asia needs `ESTAT_APP_ID`, Turkey needs
`EVDS_API_KEY`. A market whose key is missing shows an error card; the rest of the
site works normally.

The valuation lens needs no `FRED_API_KEY` (FRED's CSV endpoint is public); the fair value lens uses the FRED API and needs one.

## Deploy

Static site on **Cloudflare** (Workers static assets, `wrangler.jsonc`). Live at **https://marketpanel.breezeblocks.workers.dev** (Worker `marketpanel`; renamed from `bubble-methodology` on 2026-09-30). `.github/workflows/deploy.yml` runs daily, on
every push to `main` and on demand: it rebuilds `site/data.json` from the live
feeds and runs `wrangler deploy`. The parquet cache carries over between
runs, so a feed that fails is served stale and flagged on the page.

Repository secrets it needs: `CLOUDFLARE_API_TOKEN` (template "Edit Cloudflare
Workers", or a custom token with *Workers Scripts: Edit*), `CLOUDFLARE_ACCOUNT_ID`,
`EVDS_API_KEY`, `ESTAT_APP_ID`, `FRED_API_KEY` and `TIINGO_API_KEY` (the last two for the fair value lens).
A push to `fx-fair-value` does not redeploy: its changes go live on the next daily run or a manual dispatch.

## Files

| File | What |
|---|---|
| `bubble.py` | the model: `price_index`, `zcrit`, `trend_z`, `score` |
| `overlay.py` | macro overlay score — a separate signal, never mixed into z |
| `data.py` | market registry + fetch/parquet cache (yfinance, FRED, ONS, e-Stat, EVDS) |
| `build.py` | runs every market × window, writes `site/data.json` |
| `site/index.html` | the whole UI (Market Readings): static HTML + Plotly.js, reads `data.json` (valuation lens) and `risk.json` (risk lens) |
| `site/fx.json` | EURUSD fair value readings, **not committed**: built in CI by `fx/site_export.py` from [gohnJalt/fx-fair-value](https://github.com/gohnJalt/fx-fair-value) |
| `site/risk.json` | XU100/lira risk readings, **committed**: pushed from the jump-model machine after each daily run (`jump-model/src/site_export.py`), because its USDTRY source is a local Bloomberg file CI cannot fetch |
| `PRODUCT.md` | product truth for the combined site |
| `evaluate.py` | window study — regenerates every table in `results/` |
| `filters.py` | filter study (one-sided HP, moving averages) |
| `draft/` | the original notebook this was ported from |

## Findings
Raw tables for both window and filter studies are in `results/`.

Every module runs its own self-check: `.venv/bin/python <bubble|overlay|data|evaluate|filters>.py`.

## Not built yet

- Turkey's USD-converted context series.
