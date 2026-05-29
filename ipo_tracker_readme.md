# IPO First 12 Months — Tracker

An interactive tool to study how stock prices behave in the first year after an IPO or SPAC listing.

## What it does

- **Left panel** — browse ~40 notable IPOs since 2010, grouped by year. Filter by sector (AI, Fintech, Space, EV, Chips, etc.) or search by ticker/name.
- **Right panel** — build a personal watchlist by selecting tickers.
- **Bottom sheet** — click any watchlisted ticker to see:
  - Weekly price chart for the first 52 weeks post-IPO
  - Day 1 close vs. IPO/reference price
  - Returns at 1M, 3M, 6M, and 12M
  - 12-month high and low
  - Lock-up expiry marker (~week 26, ~180 days)

## Why it's useful

Most retail investors don't have a mental model for how newly public stocks actually trade. This tool makes the pattern visible: the post-IPO pop, the lock-up expiry selloff, and where prices stabilize. Use it to calibrate expectations before buying into a recent IPO.

## Tickers included

**By sector:**
- **Space / Defense** — RKLB, MNTS, RDW, LUNR, SPCE
- **AI / Data** — PLTR, AI, SNOW, DDOG
- **Chips** — NVTS, ARM, SMCI, CRDO
- **Fintech** — SOFI, HOOD, AFRM, COIN, UPST
- **EV** — RIVN, LCID, PSNY, NKLA, TSLA
- **Crypto / Mining** — IREN, APLD, MARA
- **Tech / Services** — ABNB, DASH, RBLX, U, APPSN, CFLT, GTLB, MNDY
- **Social** — SNAP, PINS, TWTR
- **E-Commerce** — ETSY, CVNA, WISH
- **Health** — TDOC, HIMS, ACCD

## Notes

- Price data is **approximate and historical** — sourced from known milestones and interpolated weekly. Not suitable for trading decisions.
- SPAC listings use **$10 as the reference price** (standard SPAC trust value).
- The lock-up expiry line is drawn at **week 26** (~180 days), the most common lock-up period. Actual dates vary by company.

## How to use on GitHub Pages

1. Copy `index.html` to the root of your GitHub repo (or a `/docs` folder).
2. Enable GitHub Pages in repo Settings → Pages → Source: `main` branch, `/root` or `/docs`.
3. Share the `https://yourusername.github.io/your-repo/` URL.

No build step, no dependencies to install — it's a single self-contained HTML file.
