# LongTail Lens

**Solana long-tail token survival & narrative tracker, powered by the CoinGecko API.**

Built for the Superteam **Long Tail** hackathon (1–15 Dec 2026) — **Analytics, Data & Media track**.
Live app: https://ridwanlawala.github.io/longtail-lens/
Repo: https://github.com/Ridwanlawala/longtail-lens

> Demo video (≤ 3 minutes): **to be added here after the user reviews the repo and live app** — see `DEMO_SCRIPT.md`. Do not submit on Superteam until the user confirms the repo and demo.

## What it does

Most Solana tokens die quietly: price falls, volume dries up, nobody notices. LongTail Lens answers one question for a reader, researcher or trader:

**Which Solana long-tail tokens still have real liquidity — and which narratives are rotating?**

- **Live Solana-ecosystem table** — top 100 tokens by market cap, with price, 24h change, market cap, 24h volume and volume/market-cap.
- **Survival score (0–100)** — a transparent heuristic: `min(100, 24h volume / market cap × 1000)`. Higher = more trading relative to size. It is a liquidity signal, not investment advice.
- **Long-tail filter** — tokens under $100M market cap, plus top gainers / losers (24h) and a personal watchlist (saved in the browser).
- **Trending strip** — the tokens CoinGecko users are searching for right now.
- **Token detail** — click any row for a 7-day price chart, ATH, and Solana onchain pools for that token's mint address (onchain needs a key — see below).
- **Mint-address lookup** — paste any Solana mint address to look it up onchain via CoinGecko (needs a key — see below).
- **Daily recap generator** — one click turns today's live data into a short, copyable recap (SOL move, biggest gainer/loser, how many sub-$100M tokens traded >5% of their market cap in 24h).
- **Solana wallet connect** — connect Phantom (or another injected Solana wallet) to show your address; the watchlist works with or without a wallet. No transaction is ever requested.

## How CoinGecko API is used

No API key is needed for the public markets/trending/chart endpoints, and **no key is committed to this repo** (see `.env.example`).

| Feature | CoinGecko API endpoint | Key? |
|---|---|---|
| Solana token table, SOL price, stats | `GET /api/v3/coins/markets?vs_currency=usd&category=solana-ecosystem&order=market_cap_desc&per_page=100&price_change_percentage=24h` | No |
| Trending tokens | `GET /api/v3/search/trending` | No |
| 7-day chart | `GET /api/v3/coins/{id}/market_chart?vs_currency=usd&days=7` | No |
| Solana mint address for a token | `GET /api/v3/coins/{id}` (`platforms.solana`) | No |
| Onchain token + pools (Solana) | `GET /api/v3/onchain/networks/solana/tokens/{mint_address}` | **Yes — Demo/Analyst key** |

**Onchain key:** the CoinGecko Onchain API returns 401 without a key. In the app, paste your CoinGecko Demo/Analyst API key in the box above the table — it is sent only to api.coingecko.com as the `x-cg-demo-api-key` header and stored only in your browser (localStorage). The hackathon offers an Analyst plan key via its access form (deadline 12 Dec 2026). Until a key is entered, the app says so clearly instead of pretending the lookup worked.

Data is fetched in the browser, cached in `localStorage` so a rate-limit (429) shows the last good data with a clear notice, and attributed on the page (see Attribution).

## Solana integration

- All data is Solana-ecosystem / Solana-network data via CoinGecko (category `solana-ecosystem`, network `solana`).
- Onchain token and pool lookups use the CoinGecko Onchain API for the Solana network (key required, see above).
- Optional wallet connect via the injected Solana provider (`window.solana`, e.g. Phantom) — address display only, no signing or transactions.

## Run it

No build step, no dependencies, no server.

```bash
# Option 1 — just open it
open index.html

# Option 2 — serve it locally (any static server)
python3 -m http.server 8000
# then open http://localhost:8000
```

### GitHub Pages (live demo)

Repo → **Settings → Pages** → Build and deployment → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save. Live URL: `https://ridwanlawala.github.io/longtail-lens/` (already enabled).

## Configuration

Copy `.env.example` if you later add a server-side component that needs a key:

```bash
cp .env.example .env
# COINGECKO_API_KEY=   # optional, Analyst plan key from the hackathon access form — never commit .env
```

The static app in `index.html` does **not** read `.env` and does **not** send a key unless you paste one in the app itself. If the public rate limit is hit, it shows cached data and asks you to retry.

## Demo script

See `DEMO_SCRIPT.md` — a 2.5-minute walkthrough: problem → live table → long-tail filter → token detail/chart → mint lookup → daily recap.

## Attribution

Data by [CoinGecko](https://www.coingecko.com/) — CoinGecko API, docs at https://docs.coingecko.com/. Prices are indicative, not investment advice.

## Hackathon

- Hackathon: Long Tail — a CoinGecko API hackathon on Solana, by CoinGecko API and Superteam. Submissions 1–15 Dec 2026, winners announced 22 Dec 2026.
- Track: Analytics, Data & Media (1st: $3,000 USDC + 1-year CoinGecko API Lite plan; total track pool $27,310 including plans). Note: the overall hackathon prize pool is $125,000+ across five tracks; the assignment's "$25,000" figure does not match the listing page.
- Built during the hackathon, 4 Dec 2026, by Ridwan Lawal (GitHub: Ridwanlawala, rlawal914@gmail.com).
