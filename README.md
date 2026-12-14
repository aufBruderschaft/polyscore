# polyscore 🎯

#### Video Demo: https://youtu.be/pPpxsPvYUvA

#### Description:

Is Polymarket actually right? I pulled every big crypto market that ever closed on Polymarket and checked 

**Dashboard:** [bruderschaft.eu.pythonanywhere.com](https://bruderschaft.eu.pythonanywhere.com)

## TLDR;

- 📉 **A month out, the crowd overpays for YES.** Crypto markets traded at **20.0%** on average 30 days before close, but only **13.8%** resolved YES
- 🎯 **It gets sharp at the end.** Brier score drops from **0.082** (30d) to **0.013** (1d), the gap basically disappears a week out
- 🔬 **Not just noise.** At 30d, in **7 of 10** price buckets the 95% Wilson CI doesn't even touch the diagonal
- 🚀 **Token launches look worse, but they're harder.** TGE markets have a higher Brier, but they're much closer to a coin flip (difficulty **79/100** vs **47/100**)

| Segment | Markets | Resolved YES | Avg price 30d / 7d / 1d | Brier 30d / 7d / 1d |
| --- | --- | --- | --- | --- |
| All crypto | 1,228 | 13.8% | 20.0% / 13.3% / 12.7% | 0.082 / 0.035 / 0.013 |
| Token launches (TGE) | 306 | 27.1% | 29.7% / 26.7% / 27.4% | 0.107 / 0.059 / 0.018 |

## ❓ Why

Prediction markets get called the best forecasting tool we have. I've been in crypto for two years and traded these markets myself, so I wanted to check that on real data instead of taking it on faith. When a market says 30%, does it actually happen 30% of the time?

## ⚙️ How it works

Two halves. A Jupyter notebook does all the heavy lifting once and writes the results into SQLite. The Flask site only reads from that db.

```mermaid
flowchart LR
    A["Gamma API<br/>closed crypto markets<br/>volume > $100k"] --> B["Filter<br/>valid dates, open 30+ days"]
    B --> C["CLOB API<br/>YES price 30d / 7d / 1d<br/>before close"]
    C --> D["pandas<br/>Brier, calibration buckets,<br/>Wilson CI, difficulty, TGE tags"]
    D --> E[("poly.db<br/>SQLite")]
    E --> F["Flask + Jinja"]
    F --> G["Browser<br/>Plotly + vanilla JS"]
```

**The funnel:**

- 🗂️ **38,171** closed crypto markets with $100k+ volume, pulled from `gamma-api.polymarket.com` with cursor pagination
- 📅 **38,130** with valid open and close dates
- ⏳ **1,238** that stayed open for 30+ days
- ✅ **1,228** with prices at all 3 horizons and a clean YES/NO outcome (390 events, closed between Sep 2023 and Nov 2026)
- 🪙 **306** of them are token-launch (TGE) markets

For each market I hit `clob.polymarket.com/prices-history` for the YES token and keep the last trade at or before each cut-off (30, 7 and 1 day before close). That price = the crowd's forecast.

**What happens on a page load:**

```mermaid
flowchart TD
    R["Request: / or /tge"] --> Q["query(): pandas.read_sql on poly.db"]
    Q --> G1["groups: n, YES rate, Brier, avg prices, difficulty"]
    Q --> G2["big_table: 10 buckets x 3 horizons"]
    Q --> G3["markets: top 5 by volume"]
    G1 --> D["build_dashboard(): one dictionary"]
    G2 --> D
    G3 --> D
    D --> T["index.html renders the 30d view"]
    T --> J["JSON via tojson, handed to scripts.js"]
    J --> H["30d / 7d / 1d switch redraws chart,<br/>table and headline, no reload"]
```

## 🧮 Methodology

- **Brier score:** mean of `(price - outcome)²`, outcome is 1 if YES won and 0 if not. 0 = perfect forecaster, 0.25 = someone who always says 50%
- **Calibration:** markets split into 10 price buckets (0-10%, 10-20%, ...). If prices are calibrated, the YES rate in each bucket matches its average price and the dots sit on the diagonal
- **Wilson 95% CI:** per bucket, via `statsmodels`. If the interval misses the diagonal, the miss is unlikely to be luck. Matters a lot because some buckets hold only a few markets
- **Difficulty index:** `rate x (1 - rate) / 0.25 x 100`, i.e. the Brier score of someone who always quotes the base rate, scaled to 0-100. Shows how close a group is to a coin flip, so groups with different base rates can be compared fairly
- **TGE tagging:** keywords in the question (FDV, airdrop, launch, public sale, token sale, IDO, ICO, presale, TGE), then split into FDV / Launch / Airdrop / Sale

## 📁 Files

**Analysis**

- `polyscore.ipynb`: the whole analysis. Fetching markets with pagination and rate limiting, cleaning dates, filtering by lifetime, tagging TGE markets, pulling price history, Brier, calibration tables, Wilson CI, difficulty, and writing everything to SQLite. API calls are commented out so it re-runs from the saved JSON
- `prices.json`: saved YES prices at 30d, 7d and 1d for every market, so the slow download never has to be repeated (the raw 200+ MB `markets.json` is gitignored)
- `poly.db`: the SQLite db the site reads. 4 tables: `markets` (one row per market), `groups` (metrics per segment), `big_table` (calibration buckets + CI per segment and horizon), `meta` (funnel counts)

**Web app**

- `app.py`: Flask app. `query()` reads SQL into pandas, `build_dashboard()` builds one dictionary with every number a page needs, including the plain-English verdict for each horizon. Routes: `/` (all crypto), `/tge` (token launches), `/info` (methodology, numbers pulled from the db, not hardcoded), `/contacts`. One error handler turns every HTTP error into a "market" that resolved NO
- `templates/layout.html`: shared layout, header with tabs, theme toggle, fonts, footer
- `templates/index.html`: the dashboard. Full-screen headline, calibration chart, bucket table, Brier by group, top 5 markets by volume. Data goes to JS through Jinja's `tojson`
- `templates/info.html`: methodology. The funnel drawn to scale, Brier, Wilson CI, difficulty, and the limits of the analysis
- `templates/contacts.html`: contacts + a colophon with project facts
- `templates/error.html`, `templates/ascii_logo.html`: the error page and the ASCII logo in the footer
- `static/scripts.js`: dashboard logic. Draws the Plotly calibration chart, fills the bucket table, finds the biggest miss with n ≥ 10, animates the headline number, switches 30d / 7d / 1d without a reload
- `static/theme.js`: light/dark toggle, saved in `localStorage`


## ⚠️ Limitations

1. Markets aren't independent: 1,228 markets come from 390 events, and one event can hold many near-identical questions. The Wilson CIs treat every market as separate, so they're too narrow
2. Price = last YES trade before the cut-off, not the full order book. In thin markets it can be stale
3. Only liquid ($100k+) markets that lived 30+ days. The results describe that slice, not all of Polymarket
4. TGE markets are tagged by keywords, not by hand, so a few may be misclassified

## 🪄 Run it yourself

```bash
pip install -r requirements.txt
python app.py
```

Open http://localhost:5001. To re-run the analysis, also install `requests`, `numpy` and `statsmodels` and open `polyscore.ipynb`.

## 🤖 Use of AI

As allowed for the CS50 final project, I used Claude: explaining concepts, reviewing code and helping with parts of the front-end. Data collection, the analysis and the overall design are mine.

## 👋 Author

**bruderschaft**

[GitHub](https://github.com/aufBruderschaft) · Telegram @aufBruderschaft · bruderschaft26@gmail.com
DMs open 👀
