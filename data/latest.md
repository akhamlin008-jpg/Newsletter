# Data snapshot 2026-12-08 14:44 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.813 | 12-08 14:43 | **LIVE (~1 min old)** | +1.70 bp | 0.26 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.994 | 12-08 14:43 | **LIVE (~0 min old)** | -1.00 bp | -0.16 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.181 | 12-08 14:43 | **LIVE (~1 min old)** | -2.70 bp | -0.90 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.900 | 12-04 close | official value for 2026-12-04 (not live) | -5.00 bp (vs 2026-12-03) | -0.96 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.120 | 12-07 close | official value for 2026-12-07 (not live) | +1.00 bp (vs 2026-12-04) | 0.44 |  | fred:T10YIE |
| SOFR | 3.910 | 12-07 close | official value for 2026-12-07 (not live) | +0.00 bp (vs 2026-12-04) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.0s) |
| US dollar index (DXY) | 104.731 | 12-08 14:34 | **LIVE (~10 min old)** | +0.09 % (vs 2026-12-07) | 0.28 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.762 | 12-08 14:44 | **LIVE (~0 min old)** | +0.01 % (vs 2026-12-07) | 0.04 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.087 | 12-08 14:44 | **LIVE (~0 min old)** | +0.43 % (vs 2026-12-07) | 1.36 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,252.000 | 12-08 14:34 | **LIVE (~10 min old)** | +0.29 % (vs 2026-12-07) | 0.19 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,650.500 | 12-08 14:34 | **LIVE (~10 min old)** | +0.60 % (vs 2026-12-07) | 0.25 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,716.700 | 12-08 14:34 | **LIVE (~10 min old)** | -0.45 % (vs 2026-12-07) | -0.31 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,251.730 | 12-08 14:44 | **LIVE (~0 min old)** | +0.40 % (vs 2026-12-07) | 0.26 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,657.975 | 12-08 14:44 | **LIVE (~0 min old)** | +0.77 % (vs 2026-12-07) | 0.32 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,715.548 | 12-08 14:29 | **LIVE (~15 min old)** | -0.36 % (vs 2026-12-07) | -0.24 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 21.630 | 12-08 14:29 | **LIVE (~15 min old)** | -1.63 pts (vs 2026-12-07) | -0.50 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.3s) |
| WTI crude | 82.330 | 12-08 14:34 | **LIVE (~10 min old)** | +0.91 % (vs 2026-12-07) | 0.33 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.790 | 12-08 14:34 | **LIVE (~10 min old)** | +1.00 % (vs 2026-12-07) | 0.37 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,794.300 | 12-08 14:34 | **LIVE (~10 min old)** | +0.25 % (vs 2026-12-07) | 0.13 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.579 | 12-08 14:34 | **LIVE (~10 min old)** | +2.00 % (vs 2026-12-07) | 1.01 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **US 10-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 47,628.87, 24h -0.03%, z -0.01
- kraken: funding (raw, units unverified) 0.29138891663698413, OI 2249.2546, OI change vs prior snapshot 0.24%
- hyperliquid: funding (raw, units unverified) 0.0000045656, OI 46627.67506, OI change vs prior snapshot -0.12%

**ETH**: price 1,437.97, 24h -1.11%, z -0.26
- kraken: funding (raw, units unverified) -0.004972409985832854, OI 25461.173, OI change vs prior snapshot 0.27%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 777784.7791999994, OI change vs prior snapshot -0.09%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.3s)
