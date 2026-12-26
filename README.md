# Stock market tools

## Public page (`index.html`)

A static page for GitHub Pages: search a ticker for a TradingView candle chart, technical buy/sell rating, news, company profile and financials; an editable watchlist with a rating per share; and today's most volatile US stocks. Claude's analysis and volume alerts are marked as not available there yet; they need a server with a Claude API key.

To publish: Settings, Pages, deploy from branch `main`, folder `/ (root)`.

## Share analyzer (`share-analyzer/index.html`)

A single-page stock research tool that runs as a Claude artifact.

- Type a company name: live price, news moving it, analyst targets, and a buy / hold / sell position with buy zone, stop-loss and targets.
- Extra inputs: your notes, whether you hold it (shares, average price), budget, and a Trading 212 chart screenshot that Claude reads.
- Live candle chart: a button opens the stock on TradingView (charts from other sites cannot be embedded in a Claude artifact). Upload a chart image and Claude assesses it. Optional 5-minute and daily candles drawn in the page from the Alpha Vantage connector. Trading 212's public API has no price history, so it can't supply candles.
- Watchlist news: latest headlines per share with an Invest / Wait / Avoid indication, refreshed every 30 minutes while open.
- Editable watchlist showing volume today and per 5-minute candle, with flashing alerts on huge buying or selling (2x/3x/5x the 20-candle average) while the page is open, plus a demo alert.
- Candle analysis tab: type a stock and timeframe and tap "Get the candles for me" (Alpha Vantage; US intraday and daily, Indian daily), or paste or upload a chart screenshot, circle the candles, and Claude explains the pattern and whether the share looks more likely to go up or down.
- Candle theory: every reading explains how to read the candles, the pattern rules, why it forms and what usually follows; plus a drawn guide of 12 common patterns (also on the public page as the Candle guide tab).
- Most volatile US stocks today, with an intraday indication for each.
- India (NSE/BSE) tab: analysis in rupees with Indian sources and market hours, its own watchlist with price, volume, news, an invest indication and flashing high-volume alerts, and the most volatile NSE shares today. The public page has an India tab with TradingView NSE charts, ratings, news, watchlist and NSE movers.

Uses the artifact runtime's `sample` (Claude with web search and images) and `mcp` (Alpha Vantage) capabilities, so it only works inside Claude.

Not financial advice.
