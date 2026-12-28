TRADEDECODER AI v3

WHAT'S NEW
- Top menu: Analyst, Demo trade, Markets, News and a More menu (Market update, Watchlist, Trade journal, Analysis history, Community, Sign out). No sliding tabs, no bottom bar.
- Chart Analyst (replaces the old screenshot/OCR bot): choose ANY coin traded against USDT on Binance and a timeframe (1m to 1d). It reads real candles from Binance public data (Bybit as backup), no API key, and computes EMA 9/21/50/200, RSI, MACD, Bollinger Bands, ATR, ADX, support and resistance, market structure, RSI divergence, candlestick patterns, volume and a higher-timeframe check. It gives a signal with strength, a trade plan (entry, stop, two targets, reward:risk), the reasons in plain language, scenarios and risk notes. Chat commands: "analyze SOL 4h", "why this signal?", "where is support?", "stop loss?", "explain RSI", "trade this in demo".
- Demo trade v2: any Binance USDT coin (searchable picker), real candles with live price, market orders with amount in USD, leverage 1x to 20x, stop loss and take profit that close automatically, liquidation, open positions, history and stats. "Trade this in demo" from the analyst pre-fills the plan.
- Screenshot upload (new reader, no API key, runs in the browser): upload a candlestick chart image with green/red candles. The app finds the candles by colour, ignores the volume pane, price lines and price tag, rebuilds the open/high/low/close values, then runs the same analysis as live charts. Optional: drag to crop to the candle area, say whether up candles are green or red, and enter the highest and lowest prices on the chart so levels use real prices (otherwise levels are relative, last close = 100). The result shows how many candles were found and a detection confidence so users can verify the rebuilt chart. The old OCR/Tesseract scanner was removed because it could not read charts accurately.
- Screenshot limits: needs standard solid green/red candles (hollow or single-colour candles are not supported); no volume data; heavy indicators or drawings over the candles reduce accuracy; very small, blurry or heavily compressed images may be read less accurately.

HONEST LIMITS
- No analysis is perfect or guaranteed. Indicators describe the past; markets can move against any setup.
- Needs internet. If Binance is blocked in a region, the app falls back to Bybit for candles; the demo falls back to simulated prices if no data can be loaded.
- Only coins traded against USDT on Binance (or Bybit for candles) are available.

PUBLISH
Upload this whole folder to Netlify (index.html and all .js/.css files together).
Keep the Supabase publishable key in supabase-config.js; never put a service_role key in browser code.
All trading outputs are estimates, not financial advice.

COMMUNITY UPGRADE: run supabase/community_upgrade.sql once in Supabase (SQL Editor) to enable display names, tags, reports and editing.

LEARN VIDEOS: 20 videos are included in /videos. Edit learn-videos.js to swap any lesson for your own video link.

ACADEMY SYNC: run supabase/learning_upgrade.sql once to sync quiz progress across devices (progress is still saved on each device without it).

NEW: AI Signal Generator (More menu). Upload a chart screenshot or use a live coin; rule-based SMC/ICT analysis gives entry, stop loss and TP1-TP3. Educational only, not financial advice.

NEW: Trading Account (More menu): practice account with live prices, pending orders, open/closed lists. Virtual money only.

VIDEOS: the lesson videos are in the two separate video zips. Unzip all three zips into the same place so that the "videos" folder sits next to index.html, then deploy the whole folder (Netlify: drag the TradeDecoder_AI_Supabase_Fixed folder).
