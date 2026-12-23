# forex-ai-desk
trade aid
# XAUUSD & EURUSD AI Trade Desk

A lightweight, single-page web app for **XAU/USD (Gold)** and **EUR/USD (Euro)** demo-trade preparation. It connects to **Twelve Data** for live quotes, calculates safe **MT5 demo lot sizes** using **ATR and risk percentage**, and builds a structured JSON payload (technical, fundamental, news blackout, and crypto spillover context) ready to paste into **Google AI Studio**.

> **Disclaimer:** Educational and demo-trading decision support only—not financial or investment advice. Always verify quotes and contract specifications inside your MetaTrader 5 (MT5) demo terminal before placing any order.

---

## Features

- **Asset Switcher (`XAU/USD` & `EUR/USD`)** — Automatically updates price decimal precision (2 decimals for Gold, 5 decimals for Euro), default contract sizes (`100 oz` for XAUUSD, `100,000 units` for EURUSD), and spread/ATR fields.
- **Live Market Quote & Freshness Badge** — Fetches live quotes from Twelve Data and displays `Live (Fresh)`, `Fetching...`, or `Disconnected / Error`.
- **MT5 Demo Risk & Lot-Size Calculator** — Computes dollar risk, ATR-based Stop Loss distance, and conservative lot size (always **rounded down** to the nearest `0.01`).
- **Multi-Pillar Context Builder** — Captures session, spread, high-impact USD/EUR news blackout flag, fundamental/macro notes, and crypto-to-forex spillover notes.
- **Google AI Studio JSON Payload** — One-click **Copy JSON** button to paste straight into your AI Studio prompt alongside H4/H1/M15 chart screenshots.

---

## Live Demo Setup (GitHub Pages)

1. Create a new public or private repository on GitHub.
2. Upload both **`index.html`** and **`README.md`** to the root of the repository.
3. Go to **Settings** → **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select **`main`** (or `master`) and **`/ (root)`**, then click **Save**.
6. Wait 1–2 minutes and open your live site URL:
   `https://<your-username>.github.io/<your-repo-name>/`

---

## How to Use

1. Open your GitHub Pages site.
2. Select **`XAU/USD (Gold)`** or **`EUR/USD (Euro)`**.
3. Get a free API key from **[twelvedata.com](https://twelvedata.com/)** and paste it into the **Twelve Data API Key** field in the app.
4. Click **Fetch Live Quote** and confirm the badge turns **Live (Fresh)**.
5. Enter your **MT5 demo account balance**, **risk %**, **H1 ATR (14)**, and **SL multiplier** to see your safe lot size.
6. Add your **macro/news** and **crypto spillover** notes, click **Copy JSON**, and paste it into **[aistudio.google.com](https://aistudio.google.com/)** with your chart screenshots.

---

## Security Note

- **Never hardcode or commit real API keys** into `index.html` or any public GitHub file.
- Keep your API key entered only in your browser session (or move the fetch call behind a server/proxy if you later upgrade to a paid plan).

---

## License

MIT — free to modify for personal and educational demo-testing workflows.
