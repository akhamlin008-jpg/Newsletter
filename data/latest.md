# Data snapshot 2026-12-09 17:43 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.803 | 12-09 17:05 | **LIVE (~39 min old)** | -2.10 bp | -0.34 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.963 | 12-09 17:05 | **LIVE (~39 min old)** | -4.50 bp | -0.77 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.160 | 12-09 17:05 | **LIVE (~39 min old)** | -2.40 bp | -0.77 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.880 | 12-08 close | official value for 2026-12-08 (not live) | -1.00 bp (vs 2026-12-07) | -0.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.110 | 12-09 close | official value for 2026-12-09 (not live) | -2.00 bp (vs 2026-12-08) | -0.92 |  | fred:T10YIE |
| SOFR | 3.910 | 12-08 close | official value for 2026-12-08 (not live) | +0.00 bp (vs 2026-12-07) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (13.1s) |
| US dollar index (DXY) | 104.574 | 12-09 17:33 | **LIVE (~11 min old)** | -0.16 % (vs 2026-12-08) | -0.52 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.966 | 12-09 17:43 | **LIVE (~1 min old)** | +0.40 % (vs 2026-12-08) | 1.27 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.089 | 12-09 17:43 | **LIVE (~1 min old)** | +0.21 % (vs 2026-12-08) | 0.65 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,275.000 | 12-09 16:59 | **LIVE (~45 min old)** | +0.19 % (vs 2026-12-08) | 0.12 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,928.000 | 12-09 16:59 | **LIVE (~45 min old)** | +0.80 % (vs 2026-12-08) | 0.35 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,739.900 | 12-09 16:59 | **LIVE (~45 min old)** | +0.76 % (vs 2026-12-08) | 0.53 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,258.070 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.01 % (vs 2026-12-08) | 0.01 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,852.439 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.60 % (vs 2026-12-08) | 0.26 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,734.855 | 12-09 16:00 | not trading now; last trade 12-09 16:00 ET | +0.68 % (vs 2026-12-08) | 0.48 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.730 | 12-09 16:15 | not trading now; last trade 12-09 16:15 ET | -1.10 pts (vs 2026-12-08) | -0.34 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.6s) |
| WTI crude | 82.350 | 12-09 16:59 | **LIVE (~45 min old)** | +0.07 % (vs 2026-12-08) | 0.03 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.130 | 12-09 16:54 | **LIVE (~50 min old)** | -2.89 % (vs 2026-12-08) | -1.10 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,858.800 | 12-09 16:59 | **LIVE (~45 min old)** | +1.62 % (vs 2026-12-08) | 0.88 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.691 | 12-09 16:59 | **LIVE (~45 min old)** | +3.42 % (vs 2026-12-08) | 1.77 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 50,233.90, 24h 5.70%, z 1.23
- kraken: funding (raw, units unverified) -0.292427862723, OI 2475.1168, OI change vs prior snapshot 0.02%
- hyperliquid: funding (raw, units unverified) 0.0000112802, OI 43361.1319800001, OI change vs prior snapshot -0.22%

**ETH**: price 1,507.43, 24h 5.13%, z 1.23
- kraken: funding (raw, units unverified) 0.005653132195749499, OI 26424.687, OI change vs prior snapshot -0.22%
- hyperliquid: funding (raw, units unverified) -0.0000123115, OI 747249.9546000005, OI change vs prior snapshot -0.22%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (13.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.6s)
