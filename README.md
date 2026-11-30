# Daily Crypto — Shorts live overlay

Vertical (1080x1920) OBS Browser Source for the **Daily Crypto By Legacy Earn** YouTube Shorts live stream.

**Page:** https://deveeeeesh.github.io/daily-crypto-shorts-live/

## OBS (vertical 1080x1920 canvas)
1. **Browser Source** (top layer): the page URL, Width 1080, Height 1920, Position 0,0.
2. **Display Capture** under it: position `24, 376`, size `1032 x 581` (16:9, the whole screen with both charts).
3. **Webcam** under it: position `24, 1121`, size `896 x 504`. Or use the VDO.Ninja cam via URL params (below).

## URL options
- `?layout=b` — BTC + ETH charts in two separate slots (default `a` = one 16:9 display)
- `?vdo=ID&vdopw=PASSWORD&vdoroom=ROOM` (+ `&vdomute=1`) — VDO.Ninja face cam in the cam slot. Keep these only in the OBS URL, never in this repo.
- `?preview=1` labelled slots · `?demo=1` sample data · `?safe=1` rough YouTube UI zones · `?still=1` no animation
- `?price=0` `?news=0` `?ticker=0` turn parts off

Live prices: Binance → Coinbase → CoinGecko. News: `news.json` from the `daily-crypto-live-ticker` repo.
