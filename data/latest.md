# Data snapshot 2026-12-30 10:59 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.854 | 12-30 10:57 | **LIVE (~2 min old)** | -1.00 bp | -0.20 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.068 | 12-30 10:57 | **LIVE (~1 min old)** | +0.40 bp | 0.08 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.214 | 12-30 10:57 | **LIVE (~2 min old)** | +1.40 bp | 0.58 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.180 | 12-29 close | official value for 2026-12-29 (not live) | +1.00 bp (vs 2026-12-28) | 0.50 |  | fred:T10YIE |
| SOFR | 4.210 | 12-29 close | official value for 2026-12-29 (not live) | -1.00 bp (vs 2026-12-28) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.3s) |
| US dollar index (DXY) | 106.771 | 12-30 10:49 | **LIVE (~10 min old)** | -0.04 % (vs 2026-12-29) | -0.10 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.300 | 12-30 10:59 | **LIVE (~0 min old)** | -0.17 % (vs 2026-12-29) | -0.66 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.062 | 12-30 10:58 | **LIVE (~1 min old)** | -0.51 % (vs 2026-12-29) | -1.28 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,428.250 | 12-30 10:49 | **LIVE (~10 min old)** | -0.36 % (vs 2026-12-29) | -0.25 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,954.750 | 12-30 10:49 | **LIVE (~10 min old)** | -0.24 % (vs 2026-12-29) | -0.11 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,678.000 | 12-30 10:49 | **LIVE (~10 min old)** | -0.99 % (vs 2026-12-29) | -0.76 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,364.820 | 12-30 10:59 | **LIVE (~0 min old)** | -0.39 % (vs 2026-12-29) | -0.28 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,665.170 | 12-30 10:59 | **LIVE (~0 min old)** | -0.33 % (vs 2026-12-29) | -0.16 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,659.895 | 12-30 10:44 | **LIVE (~15 min old)** | -0.98 % (vs 2026-12-29) | -0.80 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 16.210 | 12-30 10:44 | **LIVE (~15 min old)** | +0.66 pts (vs 2026-12-29) | 0.26 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.2s) |
| WTI crude | 76.930 | 12-30 10:49 | **LIVE (~10 min old)** | -2.53 % (vs 2026-12-29) | -1.01 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 85.020 | 12-30 10:48 | **LIVE (~11 min old)** | -4.87 % (vs 2026-12-29) | -1.90 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,550.600 | 12-30 10:49 | **LIVE (~10 min old)** | -0.38 % (vs 2026-12-29) | -0.23 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.511 | 12-30 10:49 | **LIVE (~10 min old)** | +2.48 % (vs 2026-12-29) | 1.50 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 48,873.13, 24h 1.33%, z 0.38
- kraken: funding (raw, units unverified) 0.44427514993925, OI 2669.31, OI change vs prior snapshot -0.02%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 53149.7736600001, OI change vs prior snapshot -1.41%

**ETH**: price 1,576.94, 24h 2.19%, z 0.67
- kraken: funding (raw, units unverified) 0.019632945307417195, OI 23200.98, OI change vs prior snapshot -1.07%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 646491.1718000004, OI change vs prior snapshot -0.47%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (6.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.2s)
