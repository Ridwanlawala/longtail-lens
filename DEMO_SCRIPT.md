# LongTail Lens — Demo video script (max 3 minutes)

Record a screen recording with voiceover. Keep it under 3:00. Upload to YouTube (unlisted is fine) or Loom, and add the link to the README and the Superteam submission.

## 0:00–0:20 — The problem

"Thousands of tokens launch on Solana. Most of them die quietly — price falls, volume dries up, and nobody notices. LongTail Lens shows which long-tail tokens still have real liquidity, using live CoinGecko data."

Show the live app at https://ridwanlawala.github.io/longtail-lens/

## 0:20–1:00 — Live table

- Point to the SOL price card and the stats (tokens tracked, 24h volume, median long-tail change).
- Scroll the table: price, 24h change, market cap, 24h volume, volume/market-cap.
- Explain the Survival score in one sentence: "Volume divided by market cap — how much a token trades relative to its size."

## 1:00–1:40 — Long tail + token detail

- Switch the filter to "Long tail only (market cap under $100M)" and sort by Survival score.
- Click a token row: show the 7-day chart and the Solana onchain pools for its mint address.
- Mention the Trending strip at the top.

## 1:40–2:20 — Mint lookup + recap

- Paste a Solana mint address (e.g. wrapped SOL: So11111111111111111111111111111111111111112) into the lookup box and show the onchain result.
- Click "Generate daily recap" and read the first two lines aloud — this is the shareable output for X / a newsletter.

## 2:20–2:50 — How it is built

- "One static file, no build step, no API key in the repo. It calls the CoinGecko API — markets, trending, market chart, and the Onchain API for Solana — and the README lists every endpoint."
- Show the README's "How CoinGecko API is used" table briefly.
- Mention the wallet button: "Connect a Solana wallet to show your address; no transaction is ever requested."

## 2:50–3:00 — Close

"LongTail Lens — live at ridwanlawala.github.io/longtail-lens, code at github.com/Ridwanlawala/longtail-lens. Built for the Superteam Long Tail hackathon, Analytics, Data & Media track."

## Recording checklist

- [ ] Record at 1080p, app in full screen, data visibly live (check the "Live data updated" timestamp).
- [ ] Keep the whole video ≤ 3:00.
- [ ] Upload as Unlisted YouTube or Loom, viewable by anyone with the link.
- [ ] Paste the link into README.md and the Superteam submission — only after the user has reviewed the repo and the video.
