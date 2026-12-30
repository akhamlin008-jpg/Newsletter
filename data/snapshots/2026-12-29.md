# Data snapshot 2026-12-29 19:15 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.1)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.856 | 12-29 19:14 | **LIVE (~0 min old)** | -0.80 bp | -0.16 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.060 | 12-29 19:14 | **LIVE (~1 min old)** | -0.40 bp | -0.08 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.204 | 12-29 19:14 | **LIVE (~0 min old)** | +0.40 bp | 0.17 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.180 | 12-29 close | official value for 2026-12-29 (not live) | +1.00 bp (vs 2026-12-28) | 0.50 |  | fred:T10YIE |
| SOFR | 4.220 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.630 | 12-29 18:15 | not trading now; last trade 12-29 18:15 ET | +0.00 bp (vs 2026-12-29) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 106.772 | 12-29 18:04 | not trading now; last trade 12-29 18:04 ET | +0.35 % (vs 2026-12-28) | 0.95 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.753 | 12-29 19:15 | **LIVE (~0 min old)** | +0.52 % (vs 2026-12-28) | 2.10 | **YES** | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.063 | 12-29 19:14 | **LIVE (~1 min old)** | -0.66 % (vs 2026-12-28) | -1.62 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,449.250 | 12-29 19:05 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,986.750 | 12-29 19:05 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,704.800 | 12-29 19:05 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,393.400 | 12-29 16:00 | not trading now; last trade 12-29 16:00 ET | -0.34 % (vs 2026-12-28) | -0.24 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,755.770 | 12-29 16:00 | not trading now; last trade 12-29 16:00 ET | -0.60 % (vs 2026-12-28) | -0.30 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,686.330 | 12-29 16:00 | not trading now; last trade 12-29 16:00 ET | -0.22 % (vs 2026-12-28) | -0.17 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.550 | 12-29 16:15 | not trading now; last trade 12-29 16:15 ET | +0.12 pts (vs 2026-12-28) | 0.05 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.8s) |
| WTI crude | 78.630 | 12-29 19:05 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 86.830 | 12-29 19:04 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,554.000 | 12-29 19:05 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.431 | 12-29 19:03 | **LIVE (~12 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **US 10-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: fell back after: yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (6.3s)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,036.52, 24h -1.74%, z -0.49
- kraken: funding (raw, units unverified) 0.09239039881, OI 2763.8362, OI change vs prior snapshot -1.04%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 55492.36062, OI change vs prior snapshot 1.36%

**ETH**: price 1,536.42, 24h -2.00%, z -0.61
- kraken: funding (raw, units unverified) 0.006790979916875512, OI 25345.453, OI change vs prior snapshot 1.72%
- hyperliquid: funding (raw, units unverified) 0.0000036822, OI 662106.403, OI change vs prior snapshot -1.84%


## Source errors

- yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (6.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.8s)
