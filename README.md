# Pharma Forecasting & Planning System

Interactive web prototype connecting **Sales Report** (`MTD Sales Nov 26.xlsx`), **Sales Forecast** (Kyle's commercial workflow), and **Production Forecast** (Khiloni's vessel & MOS scheduling workflow).

## Files

- `index.html` — Single-page application UI, business logic, and interactive modals/drawers
- `data.js` — Unified product catalog, commercial forecasting rules, and production planning baselines
- `sales_data.js` — Aggregated sales data (230,382 rows across 15 months, 17 customers, 234 SKU-channels)
- `start_server.ps1` — Local PowerShell HTTP server (`http://localhost:5050/`)

## Running Locally

```powershell
powershell -ExecutionPolicy Bypass -File ".\start_server.ps1" -Port 5050
```

Then open [http://localhost:5050/](http://localhost:5050/) in your browser.
