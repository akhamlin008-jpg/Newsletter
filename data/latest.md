# Data snapshot 2026-12-15 22:40 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.700 | 12-15 22:39 | **LIVE (~1 min old)** | +0.90 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.855 | 12-15 22:40 | **LIVE (~0 min old)** | +1.60 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.155 | 12-15 22:39 | **LIVE (~1 min old)** | +0.70 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.140 | 12-14 close | official value for 2026-12-14 (not live) | +1.00 bp (vs 2026-12-11) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.585 | 12-15 21:54 | **LIVE (~46 min old)** | +0.00 bp (vs 2026-12-15) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.977 | 12-15 22:30 | **LIVE (~10 min old)** | +0.05 % (vs 2026-12-14) | 0.15 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.956 | 12-15 22:40 | **LIVE (~0 min old)** | +0.34 % (vs 2026-12-14) | 1.15 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.074 | 12-15 22:39 | **LIVE (~1 min old)** | -0.38 % (vs 2026-12-14) | -0.93 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 6,987.250 | 12-15 22:30 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,199.250 | 12-15 22:30 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,613.600 | 12-15 22:30 | **LIVE (~10 min old)** | +0.01 % (vs 2026-12-15) | 0.01 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,893.460 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -1.30 % (vs 2026-12-14) | -0.85 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,728.479 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -0.86 % (vs 2026-12-14) | -0.38 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,585.552 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -1.34 % (vs 2026-12-14) | -0.92 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 25.400 | 12-15 16:15 | not trading now; last trade 12-15 16:15 ET | +0.79 pts (vs 2026-12-14) | 0.25 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (0.9s) |
| WTI crude | 76.630 | 12-15 22:30 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 82.490 | 12-15 22:29 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,700.600 | 12-15 22:30 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.341 | 12-15 22:30 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (34.0s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (24.1s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (24.0s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s); fred:VIXCLS -> TimeoutError: The read operation timed out (39.3s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 44,765.78, 24h -0.83%, z -0.19
- kraken: funding (raw, units unverified) -0.604222312175, OI 3028.9238, OI change vs prior snapshot 0.23%
- hyperliquid: funding (raw, units unverified) -0.0000061461, OI 45022.15518, OI change vs prior snapshot 0.39%

**ETH**: price 1,400.44, 24h 1.49%, z 0.38
- kraken: funding (raw, units unverified) 0.0230160110247912, OI 30232.052, OI change vs prior snapshot -0.12%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 767780.4572000001, OI change vs prior snapshot 0.13%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (34.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (24.1s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (24.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (39.3s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (0.9s)
