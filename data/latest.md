# Data snapshot 2026-12-30 10:31 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.858 | 12-30 10:30 | **LIVE (~0 min old)** | -0.60 bp | -0.12 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.066 | 12-30 10:31 | **LIVE (~0 min old)** | +0.20 bp | 0.04 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.208 | 12-30 10:30 | **LIVE (~0 min old)** | +0.80 bp | 0.33 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.180 | 12-29 close | official value for 2026-12-29 (not live) | +1.00 bp (vs 2026-12-28) | 0.50 |  | fred:T10YIE |
| SOFR | 4.210 | 12-29 close | official value for 2026-12-29 (not live) | -1.00 bp (vs 2026-12-28) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (8.2s) |
| US dollar index (DXY) | 106.880 | 12-30 10:21 | **LIVE (~10 min old)** | +0.07 % (vs 2026-12-29) | 0.18 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.245 | 12-30 10:31 | **LIVE (~0 min old)** | -0.21 % (vs 2026-12-29) | -0.79 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.062 | 12-30 10:30 | **LIVE (~1 min old)** | -0.54 % (vs 2026-12-29) | -1.36 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,455.000 | 12-30 10:21 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-29) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,090.750 | 12-30 10:21 | **LIVE (~10 min old)** | +0.25 % (vs 2026-12-29) | 0.12 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,687.900 | 12-30 10:21 | **LIVE (~10 min old)** | -0.63 % (vs 2026-12-29) | -0.48 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,379.310 | 12-30 10:31 | **LIVE (~0 min old)** | -0.19 % (vs 2026-12-29) | -0.14 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,744.314 | 12-30 10:31 | **LIVE (~0 min old)** | -0.04 % (vs 2026-12-29) | -0.02 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,670.849 | 12-30 10:16 | **LIVE (~15 min old)** | -0.58 % (vs 2026-12-29) | -0.47 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.400 | 12-30 10:16 | **LIVE (~15 min old)** | -0.15 pts (vs 2026-12-29) | -0.06 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.4s) |
| WTI crude | 76.870 | 12-30 10:21 | **LIVE (~10 min old)** | -2.61 % (vs 2026-12-29) | -1.04 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.990 | 12-30 10:21 | **LIVE (~10 min old)** | -4.90 % (vs 2026-12-29) | -1.91 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,561.900 | 12-30 10:21 | **LIVE (~10 min old)** | -0.06 % (vs 2026-12-29) | -0.04 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.527 | 12-30 10:21 | **LIVE (~10 min old)** | +2.78 % (vs 2026-12-29) | 1.68 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,843.10, 24h 1.27%, z 0.36
- kraken: funding (raw, units unverified) 0.44427514993925, OI 2669.8139, OI change vs prior snapshot -0.54%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 53912.60416, OI change vs prior snapshot -0.50%

**ETH**: price 1,579.97, 24h 2.39%, z 0.73
- kraken: funding (raw, units unverified) 0.019632945307417195, OI 23452.833, OI change vs prior snapshot 0.80%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 649519.3648000003, OI change vs prior snapshot 0.75%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (8.2s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.4s)
