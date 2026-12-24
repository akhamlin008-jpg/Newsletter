# Data snapshot 2026-12-24 10:38 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.860 | 12-24 10:36 | **LIVE (~2 min old)** | -0.50 bp | -0.09 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.028 | 12-24 10:38 | **LIVE (~1 min old)** | +0.00 bp | 0.00 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.168 | 12-24 10:36 | **LIVE (~2 min old)** | +0.50 bp | 0.20 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-23 close | official value for 2026-12-23 (not live) | +1.00 bp (vs 2026-12-22) | 0.46 |  | fred:T10YIE |
| SOFR | 4.190 | 12-23 close | official value for 2026-12-23 (not live) | +2.00 bp (vs 2026-12-22) | 0.40 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.1s) |
| US dollar index (DXY) | 106.045 | 12-24 10:28 | **LIVE (~11 min old)** | -0.31 % (vs 2026-12-23) | -0.82 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.949 | 12-24 10:38 | **LIVE (~1 min old)** | +0.21 % (vs 2026-12-23) | 0.80 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-24 10:38 | **LIVE (~1 min old)** | +0.09 % (vs 2026-12-23) | 0.21 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,491.250 | 12-24 10:28 | **LIVE (~11 min old)** | +0.67 % (vs 2026-12-23) | 0.43 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,351.000 | 12-24 10:28 | **LIVE (~11 min old)** | +0.74 % (vs 2026-12-23) | 0.33 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,724.700 | 12-24 10:28 | **LIVE (~11 min old)** | +0.58 % (vs 2026-12-23) | 0.40 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,429.990 | 12-24 10:38 | **LIVE (~1 min old)** | +0.70 % (vs 2026-12-23) | 0.46 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 28,076.418 | 12-24 10:38 | **LIVE (~1 min old)** | +0.76 % (vs 2026-12-23) | 0.35 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,706.967 | 12-24 10:23 | **LIVE (~16 min old)** | +0.68 % (vs 2026-12-23) | 0.50 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.120 | 12-24 10:23 | **LIVE (~16 min old)** | -0.56 pts (vs 2026-12-23) | -0.20 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s) |
| WTI crude | 80.830 | 12-24 10:28 | **LIVE (~11 min old)** | -0.57 % (vs 2026-12-23) | -0.21 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.950 | 12-24 10:28 | **LIVE (~11 min old)** | -2.98 % (vs 2026-12-23) | -1.07 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,657.100 | 12-24 10:28 | **LIVE (~11 min old)** | +1.06 % (vs 2026-12-23) | 0.62 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.528 | 12-24 10:28 | **LIVE (~11 min old)** | +2.16 % (vs 2026-12-23) | 1.22 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 49,270.10, 24h 5.69%, z 1.42
- kraken: funding (raw, units unverified) 0.9588779258158496, OI 2377.1905, OI change vs prior snapshot 0.55%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49285.8450000001, OI change vs prior snapshot -1.10%

**ETH**: price 1,580.18, 24h 5.41%, z 1.43
- kraken: funding (raw, units unverified) 0.006246836505, OI 23377.591, OI change vs prior snapshot -2.41%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 681412.5114000009, OI change vs prior snapshot 0.43%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s)
