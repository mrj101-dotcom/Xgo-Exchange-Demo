# Xgo Exchange — Demo App

## Try it free in 30 seconds — no sign-up, no real money

**Want to see what trading feels like, without risking a cent?** Open the live demo, get A$10,000 in virtual funds, and place your first demo trade in under a minute. No account, no card, no KYC — just tap Trade Up or Trade Down and watch your demo portfolio move.

- **Try it now:** https://mrj101-dotcom.github.io/Xgo-Exchange-Demo/
- **What you get:** 32 AU spot pairs + 6 commodities in AUD, a live-style chart, order book, watchlist, top movers, AI signals, automated demo bots and backtesting — all with virtual funds
- **Who it's for:** anyone curious about crypto trading who wants to practise first, learn the buttons, and build confidence before ever touching real money
- **Honest promise:** demo only. No real money, no real trading, no guaranteed returns, not financial advice. If you love it, share it — and watch this space for the full Xgo app.

**Version v11.0 — Modern 2026 exchange upgrade (13 Dec 2026): scrolling market ticker tape under the header (demo prices, tap a coin to trade it), Home market-overview card (advancers vs decliners, demo 24h volume, best/worst coin, demo sentiment bar), Markets sorting (24h %, price, name A–Z, volume) and Gainers / Losers / All filters, 5M chart range, volume bars under the chart, a live on-screen Demo Log panel (timestamped demo trades, price moves, alerts and market events, clearly labelled simulated), cleaner modern spacing and typography (rounder cards, tighter header). Home dashboard, Portfolio, Desktop layout, MA (20), light mode, neat SVG icons all kept. Demo only — A$10,000 virtual funds, no real money.**

**Version v10.2 — Trade Up / Trade Down buttons smaller again (13 Dec 2026): Trade Up/Down buttons reduced from 48px tall / 16px text / 16px chevrons to 36px tall / 14px text / 14px chevrons with tighter padding (6px 10px), tighter gap (4px) and slimmer corners — still tappable on phone, but much neater. Applies to all 6 Trade Up/Down buttons (Trade, Home and Desktop). v10.1, v10.0 Portfolio, alerts, desktop layout, v3.1 Home, v2.9 icons all kept. Demo only — A$10,000 virtual funds, no real money.**

**Version v10.0 — Multi-coin Portfolio view, alert notifications, desktop layout, faster ticking (13 Dec 2026): proper Portfolio tab — every coin held with qty, average buy price, current price, value, P/L $ and P/L %, total return vs cost, sortable by value / P/L $ / P/L % / name / qty; price alerts now notify in-app with a banner + sound + vibration (sound on/off saved on the phone, Test alert sound button, notification log with a red badge count on the Alerts tab, Clear notifications); desktop layout on wide screens (≥1024px) — left sidebar nav, Home in two columns, and a Desktop tab with a three-column view (portfolio left, chart + quick trade centre, order book + top movers + markets right), while phones stay single-column; faster feel — heavy lists (Markets, Wallet, Reports, AI, Portfolio, Desktop) now re-render every 5 seconds instead of every 1-second tick, prices still tick every second. v3.1 Home dashboard, MA (20), saved layouts, light mode, v2.9 icons and v2.8 clean-up all kept. Demo only — A$10,000 virtual funds, no real money. Tested 38/38, 0 JS errors.**

- **v11.0 (13 Dec 2026)** — Modern 2026 exchange upgrade: market ticker tape, Home market-overview card, Markets sort/filter, 5M chart range, volume bars, live on-screen Demo Log panel, cleaner modern spacing. Demo only — A$10,000 virtual funds, no real money.

- **v10.2 (13 Dec 2026)** — Trade Up/Down buttons smaller again (36px, 14px text, 14px chevrons). Demo only — A$10,000 virtual funds, no real money.

- **v10.1 (13 Dec 2026)** — Smaller Trade Up/Down buttons (48px, 16px chevrons). Demo only — A$10,000 virtual funds, no real money.

- **v10.0 (13 Dec 2026)** — Portfolio view, alert notifications, desktop layout, tick throttle. Tested 38/38, 0 JS errors. Demo only — A$10,000 virtual funds, no real money.

**Version v3.1 — Home dashboard, MA toggle, Simple/Pro saved, light mode (13 Dec 2026): Home / Portfolio dashboard is now the first screen (total demo value, P/L vs A$10,000, holdings breakdown, top movers, quick Trade Up/Down), chart gains an MA (20) moving-average toggle (15M and 30D timeframes were already there), Simple/Pro layout choice is saved on the phone and remembered on reopen (also on Home), and a proper light mode toggle (header + Home) is saved on the phone too. Faster loading feel: still one file, no new dependencies, preconnect to CoinGecko. v2.9 icons and v2.8 clean-up kept. Demo only — A$10,000 virtual funds, no real money.**

- **v3.1 (13 Dec 2026)** — Home / Portfolio dashboard first (total demo value, P/L vs the A$10,000 start, holdings breakdown with % bars, top 3 gainers / top 3 losers, quick Trade Up/Down for the selected pair, layout + theme controls; Home tab added to the bottom nav, 10 buttons); charts: 15M and 30D timeframes were already present alongside LIVE/1H/8H/24H/1D/7D/1W/1M, so v3.1 adds the MA (20) moving-average toggle (dashed amber line on the chart, saved locally, survives chart-type switches); Simple/Expert renamed Simple/Pro, layout choice saved in `localStorage` (`garland_uimode_v1`) and remembered on reopen, chooser on both Trade and Home; proper light mode (clean light colours, readable text, good contrast, chart axis labels adapt) saved in `localStorage` (`garland_theme_v1`), applied before first paint so the page never flashes dark; faster loading: still a single file with no new external dependencies or heavy assets, plus a preconnect to CoinGecko. Tested 56/56, 0 JS errors. Demo only — A$10,000 virtual funds, no real money.

- **v2.9 (13 Dec 2026)** — Icons only, on top of v2.8: all 13 nav/quick-action symbols redrawn on the same 24x24 grid with one stroke weight (Short = lightning, Long = rising trend line, Markets = bars, Wallet, Alerts bell, Reports, Pool droplet, AI sparkle, Bots, Learn, Deposit, Orders, Star) plus new Up/Down chevron symbols; Trade Up/Down and Top movers now use SVG chevrons, watchlist stars are SVG (gold fill when starred), coin discs are one size (40px, 36px small) with a 2-letter mark, thin inner ring and the same gloss. No copied logos, no emoji icons. Demo only — A$10,000 virtual funds, no real money.
- **v2.8 (13 Dec 2026)** — Clean-up on top of v2.7 (kept as the base — old version not brought back): header now shows one short note only — "● Demo A$ prices" (or "● Live AUD prices" when CoinGecko is available); the big blue "Prices unavailable" banner, the "Live AUD prices: CoinGecko unavailable" line and the clock are gone; the full price explanation lives in the Info tab. Hero is one line — "Demo crypto in AUD · A$10,000 virtual funds" — with the duplicate Bitcoin price / mini-chart preview removed. Trade Up / Down buttons enlarged to 72px tall, 20px text. Demo only — A$10,000 virtual funds, no real money.
- **v2.7 (13 Dec 2026)** — Info tab at the top (v2.6: footer writing moved into a scrollable Info tab, bottom nav clean); v2.7 realism: smoother simulated ticks (max 0.15% per tick), 24h High/Low/Volume strip, 8-ask/8-bid order book with depth bars and spread, simulated recent market trades feed, mini sparklines on market rows, green/red price flash. Demo only — A$10,000 virtual funds, no real money; CoinGecko-unavailable demo-price note kept.
- **v2.7 polish pass (13 Dec 2026, version unchanged)** — CSS-only polish, no new features, no trading-logic changes: header now wraps so the demo balance drops to its own line instead of being cut off on phone width, bottom-nav labels shrink to 9px on narrow screens, quick-amount buttons reflowed to an even 3-column grid, 24h stats cells can no longer overflow, market/feed rows wrap cleanly, quick-action tiles and Trade Up/Down buttons tightened on small screens. Tested 27/27, 0 JS errors.
- **v2.4 (13 Dec 2026)** — version bump v2.3 → v2.4; footer now shows the new live demo URL https://mrj101-dotcom.github.io/Xgo-Exchange-Demo/ . No trading, pricing or demo-balance changes; `localStorage` keys unchanged so the demo balance carries over.
- **v2.3 (13 Dec 2026)** — Watchlist in Markets, Portfolio target in Wallet (default A$11,000 demo goal), Compare coins in Markets.
- **v2.2 (11 Dec 2026)** — New blue 3D X logo + ad poster.

> **Renamed 11 Dec 2026:** formerly **Garland Exchange**, renamed to **Xgo Exchange** at Joel's request. Demo only, not a licensed exchange. Name availability / ASIC / trademark check still needed before any real launch — no real money, no real trading, no KYC or custody.

Phone-first Progressive Web App version of the Xgo Exchange demo (formerly Garland Exchange).
**Demo only. No real money, no real trading, no KYC, no custody.**

- AUD spot only — no futures, no leverage, no tokenised stocks, no privacy coins
- Live AUD prices from CoinGecko (45s refresh, 1-second ticking between), clearly labelled demo prices if CoinGecko is unavailable
- A$10,000 virtual funds, shared with the web demo (`localStorage` key `garland_exchange_v1`) — balances carry over between the demo site and the app
- A$5,000,000 daily demo withdrawal / deposit limit (demo only — the starting balance is still A$10,000 virtual)
- 32 AU spot pairs + 6 commodities, AUD only — **not** 350+ crypto, **not** USD/EUR/25+ currencies, **not** real trading

## Full specs — v2.4 (everything we've talked about)

- **Buy & Sell hero** — big "BUY & SELL" heading on a blue gradient, with a phone-mockup demo chart inside the app. Honest wording: "Buy & sell demo crypto in AUD. 32 AU spot pairs + commodities — demo only." No 350+ / USD / EUR claims.
- **Home / Portfolio dashboard (v3.1)** — first screen on load: total demo value, P/L vs the A$10,000 start (amount + %), cash vs holdings, per-coin holdings breakdown with % bars, top 3 gainers / top 3 losers, and quick Trade Up / Trade Down for the selected pair, plus layout and theme controls. Home tab in the bottom nav.
- **Simple / Pro mode** — Simple (default): big ▲ Trade Up / ▼ Trade Down, amount, price, P/L, Close. Pro: full pro layout — charts, Buy/Sell form, Market/Limit demo orders, order-book depth, Short/Long, Pool, Commodities. The choice is saved on the phone (`localStorage`) and remembered when you reopen the app; the chooser is on Trade and on Home.
- **Light mode (v3.1)** — header toggle (and a switch on Home) flips to a clean light theme with readable text and good contrast; saved on the phone (`localStorage`) and applied before first paint, so the page never flashes dark.
- **Up / Down trading** — ▲ Trade Up (green, demo long, price goes up) and ▼ Trade Down (red, demo short, price goes down), A$25/$50/$100/$500 quick amounts, P/L and Close button. Positions carry UP / DOWN tags.
- **Short-term / Long-term** — toggle at the top of Trade, **and** ⚡ Short / 🌱 Long icons on the bottom nav (9 icons total: Short, Long, Markets, Wallet, Alerts, Reports, Pool, AI, Bots). Short-term: 1H chart by default, holding time, quick P/L. Long-term: 7D chart by default, days held, total P/L, "Hold" badge, DCA is long-term by default. Portfolio splits P/L into Short-term / Long-term; Markets shows 24h (short) and 7d (long) hints; alerts can be tagged Short/Long; reports tag every trade and total by horizon; CSV includes a horizon column.
- **Liquidity Pool** — Pool tab: 4 demo pools — BTC/AUD (4.2% demo APY), ETH/AUD (5.8%), SOL/AUD (7.1%), USDT/AUD (3.0%). Deposit virtual AUD, demo rewards accrue slowly at the demo APY (not real income, not real yield, not real staking), Withdraw returns deposit + demo rewards as virtual AUD.
- **Commodities (demo)** — Gold (XAU/AUD, per oz), Silver (XAG/AUD, per oz), Brent Oil (per barrel), Copper (per kg), Wheat (per tonne), Natural Gas (per MMBtu) at clearly labelled **demo AUD prices**, not live commodity-exchange prices. Trade like any other pair: Buy/Sell, Short/Long, chart, Portfolio, order history (tagged as commodities). No futures, no leverage.
- **AI page** — separate 🤖 AI tab: demo AI signals for 8 coins (Trade Up / Trade Down / Hold, confidence %, reason from the demo chart trend) with a Follow AI button per coin, plus an AI trade history list (all AI trades tagged AI). AI trades both Up and Down. Simulation only, calculated locally from demo price history — no external AI, no real predictions, not financial advice. An AI Trade toggle is also on the Trade tab.
- **Automated Bots & Backtesting (demo)** — separate 🦾 Bots tab: **Spot Grid bot** (set upper/lower price, grids, demo amount — buys as the price falls through grid lines, sells as it rises, virtual funds only, start/stop any time), **DCA bot** (linked in from Reports), and **Backtesting** (Spot Grid / DCA / Buy & Hold on the coin's demo 7-day price history — shows backtested APR, total demo return, trades and win rate, all labelled demo backtest, simulated, not real returns, not financial advice; past demo performance does not predict real results). No real bots, no real money, no guaranteed APR.
- **NFTs (demo)** — original demo gallery only: Xgo Gold X, Outback Sun, Iron Helmet, Desert Bloom, Wave Rider, Starlight Roo (simple original shape art, no real artists/collections/copied images, no Ivy/Astiin images). Buy / Sell with virtual funds, no real NFTs, no real blockchain, no real money.
- **Xgo Trail (unique to Xgo)** — your demo trades leave numbered dots on the chart, joined in order with a dashed gold line (trade 1, 2, 3…), plus a Trail list showing each trade in order with entry price and whether it is up or down now.
- **Buy / Sell markers + High / Low dots** — green ▲ Buy and red ▼ Sell markers on the chart at the exact trade price/time, plus a marker list; gold ● High dot on your highest demo trade and blue ● Low dot on your lowest, with a High/Low summary under the chart.
- **Charts — 3D stairway, transparent** — the chart is a 3D stairway: price climbs and falls as see-through glass steps, each step with a glowing top face (the tread), a translucent front face and a darker side face, extruded up-right, over a faint 3D floor grid — so the electric-blue Xgo background shows through behind the chart. Green step = price up from the previous step, red step = price down. Candles mode draws the same glass steps as 3D candle blocks with depth-offset wicks. Glowing electric-blue current-price line, price axis on the right, dashed current-price line and current-price dot. Ranges: **● LIVE, 15M, 1H, 8H, 24H, 1D, 7D, 1W, 30D, 1M**. Chart types: **Line / Candles** (demo candles). Plus an **MA (20)** moving-average toggle (dashed amber line, saved on the phone). Tap the chart to see the price at that point. Buy/Sell markers, High/Low dots and Xgo Trail dots stay aligned to the steps.
- **Market / Limit + order book** — Expert mode: Buy/Sell tabs, Market / Limit demo order types (limit orders sit pending and auto-fill when the price reaches the limit), and an order-book-style demo depth list (5 asks / 5 bids around the current price, clearly labelled demo depth, not a real order book).
- **DCA** — dollar-cost averaging, Long-term by default: pick a coin, amount and frequency (daily / weekly / monthly, demo), due buys run when the app opens, with a "Run due DCA buys now" button.
- **Price alerts** — set a price alert (tagged Short/Long), checked against the live 1-second price; triggering shows a banner, plays a beep and vibrates the phone. Active / Triggered lists.
- **Portfolio** — total demo value, P/L vs the A$10,000 start (amount + %), cash vs holdings split, per-coin holdings breakdown bar, and Short-term / Long-term P/L split.
- **A$5,000,000 daily demo limit** — withdrawals and deposits, demo only; starting balance stays A$10,000 virtual.
- **A$10,000 virtual funds** — simulated trading with a 0.30% demo fee per trade; Quick Trade A$25 / $50 / $100 / $500; withdrawal simulation (AUD PayID/BSB or crypto to a demo address, pending → completed in a few seconds).
- **3D electric-blue Xgo background screensaver** — CSS only, no libraries/images: a large transparent gold 3D ✕ logo, slowly rotating in 3D and drifting across the background like a screensaver (72s), with a futuristic grid + particles and an electric-blue (#00e5ff / #0099ff) lightning glow flickering around it. Opacity ~11%, behind all content, never blocks taps, text stays readable. `prefers-reduced-motion` disables the animation.
- **Top Performers & round coin icons (v2.2)** — Markets has a Top Performers card with Trending / New / Gainers / Losers tabs (top 5 each, coin icon + pair + name + AUD price + 24h % in green/red, tap a row to trade it). Every coin has an original round coloured CSS icon — a coloured disc with the coin's symbol letter (e.g. Bitcoin orange, Ethereum blue, Dogecoin gold) — no copied logos, no external images. AUD only, demo only.
- **Xgo branding v2.2** — new logo: a glowing electric-blue 3D X floating above a glowing pedestal (original design, in the style of a glowing 3D emblem on a lit platform — an X, not a copied logo), as an inline SVG in the header and as the blue X app icons (192/512/maskable). Manifest name "Xgo Exchange", DEMO · VIRTUAL FUNDS label throughout, dark theme, phone-first 100dvh layout, bottom nav, 44px+ touch buttons, "Check for update" button in the footer. Ad poster `xgo-ad-poster.png` (portrait, 1120×2240) uses the same blue 3D X on a pedestal with "XGO EXCHANGE" and "Fast, Simple and Reliable." — demo only, A$10,000 virtual funds, no real money, no licensed/registered claims.

## Short-term vs Long-term (demo)

Trade has a **Short-term / Long-term** toggle at the top, and the choice is carried through the whole app — Portfolio, Markets, Alerts, Reports, positions, DCA. Both modes are demo only, AUD spot only, virtual funds only — no real money, no real trading, no futures, no leverage.

## Files

- `index.html` — the whole app (single file, no build step)
- `manifest.json` — PWA manifest (name Xgo Exchange, short name Xgo)
- `sw.js` — service worker, caches the app shell for offline opening (v4, network-first for index.html)
- `icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-512-maskable.png` — app icons (gold X on dark)

## Install on Joel's Galaxy A17 (Android / Chrome)

1. Open the app URL in Chrome (once it is hosted, e.g. GitHub Pages at `…/Xgo-Exchange-Demo/` — or serve this folder locally: `python3 -m http.server` in `app/` and open `http://localhost:8000/` on the phone).
2. Tap **＋ Install app** in the app header if it appears, or Chrome menu (⋮) → **Add to Home screen** / **Install app**.
3. The Xgo icon appears on the home screen and opens full-screen, like a real app. It needs HTTPS (or localhost) to install — a plain `file://` open will not offer install.

Note: the app must be served over HTTP(S) for the service worker and install prompt to work. Opening `index.html` directly from a file will still run the trading demo, but without install/offline support.

## Seeing an old version? (cache fix, v1.3+)

The old service worker (v1) cached the app shell, so an installed / previously-opened copy kept showing the old version. v1.3+ fixes this: the service worker always fetches `index.html` from the network first, falling back to cache only when offline. If you still see an old version (no "v2.4" tag in the header, no Buy & Sell hero):

1. In the app, tap **Check for update** in the footer, then reload.
2. Or close the app fully (swipe it away from recent apps) and reopen it from the link — use the `?v=1.8` link to force a fresh copy.
3. Or, in Chrome: ⋮ → Settings → Site settings → clear the site data for the app link, then reopen it.
4. If it was added to the Home screen before v1.3, remove the old Home-screen icon and re-add it from the live link — that clears the old cached shell.

The live link is https://mrj101-dotcom.github.io/Xgo-Exchange-Demo/ — the version tag in the header/footer tells you at a glance which version you are on.
