# Data snapshot 2026-12-24 10:04 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.858 | 12-24 10:03 | **LIVE (~1 min old)** | -0.70 bp | -0.13 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.024 | 12-24 10:03 | **LIVE (~0 min old)** | -0.40 bp | -0.07 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.166 | 12-24 10:03 | **LIVE (~1 min old)** | +0.30 bp | 0.12 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-23 close | official value for 2026-12-23 (not live) | +1.00 bp (vs 2026-12-22) | 0.46 |  | fred:T10YIE |
| SOFR | 4.190 | 12-23 close | official value for 2026-12-23 (not live) | +2.00 bp (vs 2026-12-22) | 0.40 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (7.0s) |
| US dollar index (DXY) | 106.077 | 12-24 09:54 | **LIVE (~10 min old)** | -0.28 % (vs 2026-12-23) | -0.74 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.879 | 12-24 10:04 | **LIVE (~0 min old)** | +0.17 % (vs 2026-12-23) | 0.64 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.072 | 12-24 10:04 | **LIVE (~0 min old)** | +0.12 % (vs 2026-12-23) | 0.28 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,481.250 | 12-24 09:54 | **LIVE (~10 min old)** | +0.53 % (vs 2026-12-23) | 0.34 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,341.250 | 12-24 09:54 | **LIVE (~10 min old)** | +0.71 % (vs 2026-12-23) | 0.32 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,720.000 | 12-24 09:54 | **LIVE (~10 min old)** | +0.40 % (vs 2026-12-23) | 0.28 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,424.570 | 12-24 10:04 | **LIVE (~0 min old)** | +0.63 % (vs 2026-12-23) | 0.41 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 28,074.617 | 12-24 10:04 | **LIVE (~0 min old)** | +0.75 % (vs 2026-12-23) | 0.35 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,700.385 | 12-24 09:49 | **LIVE (~15 min old)** | +0.43 % (vs 2026-12-23) | 0.32 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.310 | 12-24 09:49 | **LIVE (~15 min old)** | -0.37 pts (vs 2026-12-23) | -0.13 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.7s) |
| WTI crude | 80.680 | 12-24 09:54 | **LIVE (~10 min old)** | -0.75 % (vs 2026-12-23) | -0.28 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.820 | 12-24 09:53 | **LIVE (~11 min old)** | -3.12 % (vs 2026-12-23) | -1.12 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,649.400 | 12-24 09:54 | **LIVE (~10 min old)** | +0.85 % (vs 2026-12-23) | 0.49 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.531 | 12-24 09:54 | **LIVE (~10 min old)** | +2.22 % (vs 2026-12-23) | 1.25 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 49,246.27, 24h 5.64%, z 1.41
- kraken: funding (raw, units unverified) 0.9588779258158496, OI 2364.1966, OI change vs prior snapshot -1.12%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49833.5255400001, OI change vs prior snapshot 1.22%

**ETH**: price 1,582.56, 24h 5.57%, z 1.47
- kraken: funding (raw, units unverified) 0.006246836505, OI 23954.687, OI change vs prior snapshot -0.43%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 678477.279799999, OI change vs prior snapshot 0.32%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (7.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.7s)
