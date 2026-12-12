🛡️ Micro-Account Risk Management

Engineered specifically to protect small balances ($10 – $100 capital roadmap) against high-volatility gold swings:
Position Sizing: Fixed minimum 0.01 micro-lots (or 0.001 cent-lots), where 10 pips ($1.00 gold move) = $1.00 USD.
Hard Daily Risk Cap: Strict -$0.80 to -$1.50 maximum risk per setup/session.
Trade Management: Partial profit booking at TP1 (0.382–0.50 Fib / opposing liquidity shelf) paired with automatic Stop Loss to Breakeven before targeting TP2 (-0.272 to -0.618 Fib extensions).
Macro News Cooldown: Pauses blind market entries during the opening candle of major economic releases, waiting for post-news RTO structure to form.

⚙️ Quick Setup & Deployment

1. TradingView Indicator (Pine Script v5)
Open TradingView on the XAUUSD 15m chart.

Paste Falcon_XAUUSD_SMC_RSI50.pine into the Pine Editor and click Add to chart.

Configure indicator parameters (RSI Length: 14, RSI Midline: 50, Fast MA: SMMA 5, Slow MA: WMA 144, and WEBHOOK_SECRET).

⚠️ Disclaimer
This software is built for educational and algorithmic research purposes. Leveraged spot gold (XAUUSD) and forex trading carry substantial risk of loss. Always test and validate strategies thoroughly on a demo account before deploying live capital.
