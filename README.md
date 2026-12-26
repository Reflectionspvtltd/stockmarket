# Stock market tools

## Share analyzer (`share-analyzer/index.html`)

A single-page stock research tool that runs as a Claude artifact.

- Type a company name: live price, news moving it, analyst targets, and a buy / hold / sell position with buy zone, stop-loss and targets.
- Extra inputs: your notes, whether you hold it (shares, average price), budget, and a Trading 212 chart screenshot that Claude reads.
- Candle chart (5-minute and daily) from the Alpha Vantage connector. Trading 212's public API has no price history, so it can't supply candles.
- Editable watchlist with volume spike alerts (a candle at 2x/3x/5x the 20-candle average) while the page is open.
- Most volatile US stocks today, with an intraday indication for each.

Uses the artifact runtime's `sample` (Claude with web search and images) and `mcp` (Alpha Vantage) capabilities, so it only works inside Claude.

Not financial advice.
