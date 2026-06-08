# XAUUSD Smart Money Machine V1.0 — Gold Build

This is the XAUUSD version of the BTC Smart Money Machine V2.8 engine. It keeps the same trader workflow but is tuned for gold.

## Included

- M1 / M5 / M15 / M30 / H1 / H4 multi-timeframe agreement
- M5 trader verdict
- Closed-candle decision logic
- Locked M5 Trading Zones To Plot
- Live Smart Money Zone Book
- Liquidity sweep detection
- BOS / CHoCH structure read
- Institutional confidence score
- Tradable Smart Money Target logic
- M5 decision price and live reference price separation
- Historical zone performance tracking
- Server-side Netlify scanning so it works with the laptop closed

## Gold-specific tuning

The BTC version used BTC-sized dollar floors. This XAUUSD build uses smaller gold-specific defaults:

- `XAU_SYMBOL` default: `XAU/USD`
- `XAU_MIN_TARGET_ROOM` default: `3`
- `XAU_ZONE_BUFFER` default: `1.5`
- `XAU_ZONE_ATR_FLOOR` default: `2.5`
- `XAU_ZONE_BUCKET` default: `5`

You can adjust these in Netlify environment variables later.

## Deploy

Netlify build settings:

Build command:
`npm run build`

Publish directory:
`.`

Functions directory:
`netlify/functions`

Environment variables needed:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `TWELVE_DATA_API_KEY`

Optional:

- `XAU_SYMBOL` — default is `XAU/USD`
- `XAU_MIN_TARGET_ROOM` — default is `3`
- `XAU_ZONE_BUFFER` — default is `1.5`

## Supabase

Run:

`supabase/schema.sql`

This creates separate XAUUSD tables:

- `xau_smart_money_scans`
- `xau_smart_money_zones`
- `xau_smart_money_zone_performance`
- `xau_smart_money_trading_zones`

So it will not mix with the BTC machine tables.


## V1.4 Dollar Pressure Visual Add-On

- Adds a simple **Dollar Pressure Dollar Pressure** card beside the main dashboard cards.
- Uses the existing Twelve Data key. No extra required environment variable.
- Dollar Pressure is **visual only**. It does not create trades, cancel trades, block trades, change zones, change targets, change confidence, or alter the Gold Smart Money Machine verdict.
- Display wording stays dumb-proof:
  - `Dollar Pressure: WITH GOLD BUY` — Dollar weakness supports the gold bullish read.
  - `Dollar Pressure: AGAINST GOLD BUY` — Dollar strength is fighting the gold bullish read.
  - `Dollar Pressure: WITH GOLD SELL` — Dollar strength supports the gold bearish read.
  - `Dollar Pressure: AGAINST GOLD SELL` — Dollar weakness is fighting the gold bearish read.
  - `Dollar Pressure: NEUTRAL` — Dollar pressure is not giving a clear visual clue.
