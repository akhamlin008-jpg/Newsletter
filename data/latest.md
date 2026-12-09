# Data snapshot 2026-12-09 18:22 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.803 | 12-09 17:05 | not trading now; last trade 12-09 17:05 ET | +2.30 bp | 0.37 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.963 | 12-09 17:05 | not trading now; last trade 12-09 17:05 ET | +2.60 bp | 0.45 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.160 | 12-09 17:05 | not trading now; last trade 12-09 17:05 ET | +0.30 bp | 0.10 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.880 | 12-08 close | official value for 2026-12-08 (not live) | -1.00 bp (vs 2026-12-07) | -0.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.110 | 12-09 close | official value for 2026-12-09 (not live) | -2.00 bp (vs 2026-12-08) | -0.92 |  | fred:T10YIE |
| SOFR | 3.910 | 12-08 close | official value for 2026-12-08 (not live) | +0.00 bp (vs 2026-12-07) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.300 | 12-09 18:06 | **LIVE (~16 min old)** | +0.00 bp (vs 2026-12-09) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 104.583 | 12-09 18:04 | **LIVE (~18 min old)** | -0.15 % (vs 2026-12-08) | -0.49 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.090 | 12-09 18:22 | **LIVE (~0 min old)** | +0.47 % (vs 2026-12-08) | 1.52 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.089 | 12-09 18:22 | **LIVE (~0 min old)** | +0.21 % (vs 2026-12-08) | 0.65 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,283.000 | 12-09 18:12 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-09) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,963.750 | 12-09 18:12 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-09) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,740.600 | 12-09 18:12 | **LIVE (~10 min old)** | -0.01 % (vs 2026-12-09) | -0.01 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,258.070 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.01 % (vs 2026-12-08) | 0.01 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,852.439 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.60 % (vs 2026-12-08) | 0.26 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,734.855 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.68 % (vs 2026-12-08) | 0.48 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.730 | 12-09 16:15 | not trading now; last trade 12-09 16:15 ET | -1.10 pts (vs 2026-12-08) | -0.34 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.0s) |
| WTI crude | 82.280 | 12-09 18:12 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-09) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.130 | 12-09 18:08 | **LIVE (~14 min old)** | +0.00 % (vs 2026-12-09) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,842.500 | 12-09 18:12 | **LIVE (~10 min old)** | -0.00 % (vs 2026-12-09) | -0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.660 | 12-09 18:12 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-09) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: yahoo:2YY=F -> no prior close before the current session (12.5s)
- **US 10-year yield**: fell back after: yahoo:10Y=F -> no prior close before the current session (12.9s)
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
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

**BTC**: price 50,344.39, 24h 6.47%, z 1.39
- kraken: funding (raw, units unverified) -0.8805425724329832, OI 2505.922, OI change vs prior snapshot 1.24%
- hyperliquid: funding (raw, units unverified) -0.0000028668, OI 43979.28048, OI change vs prior snapshot 1.43%

**ETH**: price 1,507.71, 24h 5.59%, z 1.34
- kraken: funding (raw, units unverified) -0.002969709185625, OI 29144.678, OI change vs prior snapshot 10.29%
- hyperliquid: funding (raw, units unverified) -0.0000122788, OI 751133.6938, OI change vs prior snapshot 0.52%


## Source errors

- yahoo:2YY=F -> no prior close before the current session (12.5s)
- yahoo:10Y=F -> no prior close before the current session (12.9s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.0s)
