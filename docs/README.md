# 📈 Portfolio Tracker

A self-contained, mobile-first daily portfolio dashboard you can open on your
iPhone. It pulls **live quotes** (no API key, no signup), shows today's change,
total gain/loss, per-position intraday sparklines, allocation, and your top/worst
movers — and **auto-refreshes every 20 minutes** (and whenever you reopen it).

Works over **cellular** (it's just a web page — no home server needed) and keeps
an **offline cache** so opening it with no signal still shows your last values.

## Open it on your iPhone (GitHub Pages)

1. In this repo on GitHub go to **Settings → Pages**.
2. Under **Build and deployment → Source**, pick **Deploy from a branch**.
3. Select branch **`claude/portfolio-daily-tracker-mvnzcc`** (or `main` after you
   merge) and folder **`/docs`**, then **Save**.
4. Wait ~1 minute. Your URL will be:
   `https://<your-username>.github.io/<repo>/`
5. Open that URL in **Safari** on your iPhone, then tap
   **Share → Add to Home Screen** for an app icon that opens full-screen.

## Editing your holdings

- Tap the **⚙︎ gear** to add/edit/remove holdings on your phone (saved on the
  device only — nothing leaves your phone).
- Use **`CASH`** as the ticker for cash / money-market (cost stays `1`).
- Or edit the `DEFAULT_HOLDINGS` array near the top of the `<script>` in
  `index.html` to change the built-in defaults for everyone.

## How quotes work

The page fetches each ticker's intraday chart from Yahoo Finance through a
keyless public CORS proxy (with two fallbacks). Your phone makes these requests
directly, so nothing depends on a private server staying online.

> Prices are delayed and for personal tracking only — not investment advice.
