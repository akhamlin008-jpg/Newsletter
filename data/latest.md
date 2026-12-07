# Data snapshot 2026-12-07 16:46 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.796 | 12-07 16:44 | **LIVE (~2 min old)** | -1.00 bp | -0.15 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.000 | 12-07 16:46 | **LIVE (~0 min old)** | -2.20 bp | -0.35 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.204 | 12-07 16:44 | **LIVE (~2 min old)** | -1.20 bp | -0.39 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.900 | 12-04 close | official value for 2026-12-04 (not live) | -5.00 bp (vs 2026-12-03) | -0.96 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.110 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.87 |  | fred:T10YIE |
| SOFR | 3.910 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.74 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.8s) |
| US dollar index (DXY) | 104.668 | 12-07 16:36 | **LIVE (~10 min old)** | -0.22 % (vs 2026-12-04) | -0.70 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.353 | 12-07 16:46 | **LIVE (~0 min old)** | -0.36 % (vs 2026-12-04) | -1.12 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.087 | 12-07 16:46 | **LIVE (~0 min old)** | +0.57 % (vs 2026-12-04) | 1.73 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,228.500 | 12-07 16:36 | **LIVE (~10 min old)** | -1.05 % (vs 2026-12-04) | -0.67 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,477.750 | 12-07 16:36 | **LIVE (~10 min old)** | -1.71 % (vs 2026-12-04) | -0.71 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,727.100 | 12-07 16:36 | **LIVE (~10 min old)** | -1.67 % (vs 2026-12-04) | -1.16 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,222.540 | 12-07 16:00 | **LIVE (~46 min old)** | -1.02 % (vs 2026-12-04) | -0.64 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,454.184 | 12-07 16:00 | **LIVE (~46 min old)** | -1.64 % (vs 2026-12-04) | -0.67 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,725.256 | 12-07 16:00 | **LIVE (~46 min old)** | -1.72 % (vs 2026-12-04) | -1.19 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 23.260 | 12-07 16:15 | **LIVE (~31 min old)** | +1.59 pts (vs 2026-12-04) | 0.47 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (9.1s) |
| WTI crude | 81.310 | 12-07 16:36 | **LIVE (~10 min old)** | -2.21 % (vs 2026-12-04) | -0.80 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.550 | 12-07 16:36 | **LIVE (~10 min old)** | -2.27 % (vs 2026-12-04) | -0.83 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,803.300 | 12-07 16:36 | **LIVE (~10 min old)** | +0.53 % (vs 2026-12-04) | 0.27 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.577 | 12-07 16:36 | **LIVE (~10 min old)** | -0.03 % (vs 2026-12-04) | -0.01 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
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

**BTC**: price 47,533.42, 24h 2.24%, z 0.45
- kraken: funding (raw, units unverified) 0.788947878916, OI 2414.8478, OI change vs prior snapshot -0.10%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46938.08456, OI change vs prior snapshot -1.44%

**ETH**: price 1,448.41, 24h 0.60%, z 0.14
- kraken: funding (raw, units unverified) -0.025408504591125, OI 26228.204, OI change vs prior snapshot 0.16%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 748014.1627999998, OI change vs prior snapshot -0.58%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.8s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (9.1s)
