# flipfinder

**Live deals page: https://mully25.github.io/ebay/** (updated by the scheduled workflow; works on your phone).

Finds listings priced well below what comparable items sell for, then shows the profit after fees and shipping.

## Run
```
export EBAY_CLIENT_ID=... EBAY_CLIENT_SECRET=...   # free at developer.ebay.com
python3 -m flipfinder -q "sony wh-1000xm5" --min-profit 40
python3 -m flipfinder -w watchlist.example.json --csv deals.csv
# demo with no API keys:
python3 -m flipfinder -q "nintendo switch oled console" --no-ebay --file flipfinder/sample_listings.csv
python3 -m unittest discover -s flipfinder/tests -t .
```

## Features
- **eBay** via official API: comps from best-match results (not just the cheapest), plus cheapest listings and soonest-ending auctions as candidates.
- **Strict comps**: every query word must be in the title (so "OLED" won't match "Lite"); junk/parts listings dropped; new vs used compared separately when enough data.
- **Max buy price** per deal: the most you can pay and still hit your min profit *and* min ROI.
- **Best Offer** listings get a suggested offer; **auctions** get a "don't bid above" cap (assumes the bid rises 15%) and are only shown if ending within 24h.
- **Resell platform fee models** (`--sell-on ebay|depop|mercari|poshmark|facebook|local`). Fees are approximate, so check `FEES` in `valuation.py`.
- **Filters**: budget (`--max-price`), seller feedback (`--min-seller-pct`), per-watch exclude words, overrides in the watchlist.
- **History** (`--history flip.db`): logs estimates and deals; warns when the market is 15%+ below your 30-day median.
- **Output**: terminal, CSV (`--csv`), HTML report (`--html`), deduped alerts (below).

## How it values things
Resale estimate = trimmed median of comparable *fixed-price* listings x 0.90 haircut (asking prices run above sell prices). Listings with "for parts", "broken", "box only", etc. are dropped. Profit = resale - fees (13.25% + $0.30) - outbound shipping - your total cost. Confidence is low under 10 comps. Tune per watch in the watchlist JSON.

## Sources
- **eBay**: official Browse API. Built in.
- **Depop, Facebook Marketplace, Mercari, OfferUp, Poshmark**: no public search APIs, and their terms prohibit scraping (accounts get banned). Feed them in through `--file` (CSV/JSON export, alert emails, etc.). Adding a new API-backed source means one class with `search(query)` returning `Listing`s.

## Caveats
- Active asking prices are only a proxy for sold prices. eBay's sold-data API is restricted; check sold comps by hand before buying anything big.
- Authenticity, condition and shipping damage are on you. Very deep discounts are flagged as possible scams.
- Not yet run against live eBay (the build sandbox blocks it); the OAuth/response parsing follows the documented API.

## Setup
1. Add repo secrets (Settings → Secrets and variables → Actions): `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET` (free at developer.ebay.com, Production keyset), and `FLIP_NTFY` (an ntfy.sh topic) or `FLIP_WEBHOOK` (Discord/Slack).
2. Edit `watchlist.json` to choose what to watch.
3. Turn on GitHub Pages (see below), then Actions → Flipfinder deal alerts → Run workflow.

## Alerts
New deals (never announced before) can be pushed to Discord/Slack (`--notify-webhook URL`), your phone via ntfy.sh (`--notify-ntfy my-topic`), or email (`--notify-email`, needs `SMTP_HOST/SMTP_USER/SMTP_PASS`). Announced deals are remembered in `--state` so you only hear about each once; a failed send is retried next scan.

- **Local/server:** `python3 -m flipfinder -w watchlist.json --notify-ntfy my-topic --loop 30`
- **GitHub Actions (no server):** `.github/workflows/flipfinder.yml` scans every 30 min. Add repo secrets `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET`, and `FLIP_WEBHOOK` or `FLIP_NTFY`. GitHub only runs scheduled workflows from the default branch, so merge this branch first. Edit `watchlist.json` to choose what to watch.

## Deals web page
The scheduled workflow writes `docs/index.html`, which GitHub Pages serves at https://mully25.github.io/ebay/. It's committed only when the deals change (or every 6 hours, so "Updated" stays current). It shows each deal's profit, buy / max-buy / resell prices, warnings and a link to the listing, plus a banner if a search failed (e.g. missing eBay keys). Filter by search and sort by profit, ROI or discount. GitHub Pages must be turned on once: Settings → Pages → Deploy from a branch → `main` / `/docs`. Pages on a private repo needs a paid GitHub plan, and the page itself is public either way (search engines are asked not to index it). Locally: `python3 -m flipfinder -w watchlist.json --html deals.html`.
