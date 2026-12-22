# Data snapshot 2026-12-22 10:16 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.846 | 12-22 10:16 | **LIVE (~0 min old)** | -0.60 bp | -0.10 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.011 | 12-22 10:16 | **LIVE (~0 min old)** | +0.20 bp | 0.04 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.165 | 12-22 10:16 | **LIVE (~0 min old)** | +0.80 bp | 0.31 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.840 | 12-18 close | official value for 2026-12-18 (not live) | -2.00 bp (vs 2026-12-17) | -0.44 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 12-21 close | official value for 2026-12-21 (not live) | +1.00 bp (vs 2026-12-18) | 0.44 |  | fred:T10YIE |
| SOFR | 4.170 | 12-21 close | official value for 2026-12-21 (not live) | -1.00 bp (vs 2026-12-18) | -0.19 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.0s) |
| US dollar index (DXY) | 106.034 | 12-22 10:06 | **LIVE (~11 min old)** | -0.12 % (vs 2026-12-21) | -0.30 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.535 | 12-22 10:16 | **LIVE (~1 min old)** | -0.10 % (vs 2026-12-21) | -0.35 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-22 10:16 | **LIVE (~1 min old)** | +0.31 % (vs 2026-12-21) | 0.69 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,361.250 | 12-22 10:06 | **LIVE (~11 min old)** | -0.72 % (vs 2026-12-21) | -0.42 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,705.250 | 12-22 10:06 | **LIVE (~11 min old)** | -1.68 % (vs 2026-12-21) | -0.72 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,696.000 | 12-22 10:06 | **LIVE (~11 min old)** | -0.78 % (vs 2026-12-21) | -0.52 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,312.710 | 12-22 10:16 | **LIVE (~1 min old)** | -0.50 % (vs 2026-12-21) | -0.31 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,476.957 | 12-22 10:16 | **LIVE (~1 min old)** | -1.51 % (vs 2026-12-21) | -0.67 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,680.437 | 12-22 10:01 | **LIVE (~16 min old)** | -0.56 % (vs 2026-12-21) | -0.40 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.830 | 12-22 10:01 | **LIVE (~16 min old)** | +0.83 pts (vs 2026-12-21) | 0.28 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s) |
| WTI crude | 84.160 | 12-22 10:06 | **LIVE (~11 min old)** | +2.71 % (vs 2026-12-21) | 1.03 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.940 | 12-22 10:06 | **LIVE (~11 min old)** | +0.36 % (vs 2026-12-21) | 0.14 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,629.500 | 12-22 10:06 | **LIVE (~11 min old)** | -0.18 % (vs 2026-12-21) | -0.10 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.453 | 12-22 10:06 | **LIVE (~11 min old)** | +0.68 % (vs 2026-12-21) | 0.36 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,472.16, 24h 0.75%, z 0.19
- kraken: funding (raw, units unverified) 0.5049518693024848, OI 2504.0108, OI change vs prior snapshot -0.37%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46671.91464, OI change vs prior snapshot -0.20%

**ETH**: price 1,470.10, 24h -0.68%, z -0.17
- kraken: funding (raw, units unverified) 0.000624344688833824, OI 24282.789, OI change vs prior snapshot -0.31%
- hyperliquid: funding (raw, units unverified) 0.0000082026, OI 695577.5913999996, OI change vs prior snapshot -0.11%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (6.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s)
