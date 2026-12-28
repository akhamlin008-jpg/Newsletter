# Data snapshot 2026-12-28 13:54 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.07)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.862 | 12-28 13:52 | **LIVE (~2 min old)** | +0.40 bp | 0.07 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.036 | 12-28 13:54 | **LIVE (~1 min old)** | +0.40 bp | 0.07 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.174 | 12-28 13:52 | **LIVE (~2 min old)** | -0.00 bp | -0.00 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-24 close | official value for 2026-12-24 (not live) | +0.00 bp (vs 2026-12-23) | 0.00 |  | fred:T10YIE |
| SOFR | 4.220 | 12-24 close | official value for 2026-12-24 (not live) | +3.00 bp (vs 2026-12-23) | 0.61 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.8s) |
| US dollar index (DXY) | 106.462 | 12-28 13:45 | **LIVE (~10 min old)** | +0.38 % (vs 2026-12-24) | 1.02 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.670 | 12-28 13:55 | **LIVE (~0 min old)** | +0.53 % (vs 2026-12-24) | 2.07 | **YES** | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-28 13:54 | **LIVE (~1 min old)** | -0.03 % (vs 2026-12-24) | -0.08 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,479.000 | 12-28 13:45 | **LIVE (~10 min old)** | -0.20 % (vs 2026-12-24) | -0.13 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,153.750 | 12-28 13:45 | **LIVE (~10 min old)** | -0.42 % (vs 2026-12-24) | -0.19 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,709.700 | 12-28 13:45 | **LIVE (~10 min old)** | -0.36 % (vs 2026-12-24) | -0.26 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,413.390 | 12-28 13:55 | **LIVE (~0 min old)** | -0.24 % (vs 2026-12-24) | -0.16 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,861.658 | 12-28 13:55 | **LIVE (~0 min old)** | -0.51 % (vs 2026-12-24) | -0.24 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,688.832 | 12-28 13:40 | **LIVE (~15 min old)** | -0.47 % (vs 2026-12-24) | -0.36 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.670 | 12-28 13:40 | **LIVE (~15 min old)** | +0.85 pts (vs 2026-12-24) | 0.31 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.4s) |
| WTI crude | 80.050 | 12-28 13:45 | **LIVE (~10 min old)** | -1.09 % (vs 2026-12-24) | -0.41 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.020 | 12-28 13:45 | **LIVE (~10 min old)** | -3.06 % (vs 2026-12-24) | -1.13 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,599.700 | 12-28 13:44 | **LIVE (~11 min old)** | -1.29 % (vs 2026-12-24) | -0.77 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.466 | 12-28 13:44 | **LIVE (~11 min old)** | +0.20 % (vs 2026-12-24) | 0.12 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,399.83, 24h -3.52%, z -0.95
- kraken: funding (raw, units unverified) 0.083774761643625, OI 2747.6751, OI change vs prior snapshot -0.33%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 51462.46104, OI change vs prior snapshot 0.45%

**ETH**: price 1,538.79, 24h -4.21%, z -1.23
- kraken: funding (raw, units unverified) 0.011532448508, OI 27390.698, OI change vs prior snapshot 0.27%
- hyperliquid: funding (raw, units unverified) 0.0000097781, OI 665841.9674, OI change vs prior snapshot 0.06%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.8s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.4s)
