# Data snapshot 2026-12-15 22:08 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.694 | 12-15 22:06 | **LIVE (~2 min old)** | +0.30 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.851 | 12-15 22:06 | **LIVE (~2 min old)** | +1.20 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.157 | 12-15 22:06 | **LIVE (~2 min old)** | +0.90 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 4.140 | 12-14 close | official value for 2026-12-14 (not live) | +1.00 bp (vs 2026-12-11) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.585 | 12-15 21:54 | **LIVE (~14 min old)** | +0.00 bp (vs 2026-12-15) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.960 | 12-15 21:58 | **LIVE (~10 min old)** | +0.04 % (vs 2026-12-14) | 0.10 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.924 | 12-15 22:08 | **LIVE (~0 min old)** | +0.32 % (vs 2026-12-14) | 1.08 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.075 | 12-15 22:07 | **LIVE (~1 min old)** | -0.35 % (vs 2026-12-14) | -0.85 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 6,976.750 | 12-15 21:58 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,121.000 | 12-15 21:58 | **LIVE (~10 min old)** | -0.01 % (vs 2026-12-15) | -0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,610.100 | 12-15 21:58 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,893.460 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -1.30 % (vs 2026-12-14) | -0.85 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,728.479 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -0.86 % (vs 2026-12-14) | -0.38 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,585.552 | 12-15 16:00 | not trading now; last trade 12-15 16:00 ET | -1.34 % (vs 2026-12-14) | -0.92 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 25.400 | 12-15 16:15 | not trading now; last trade 12-15 16:15 ET | +0.79 pts (vs 2026-12-14) | 0.25 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.1s) |
| WTI crude | 76.620 | 12-15 21:58 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 82.500 | 12-15 21:54 | **LIVE (~14 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,705.200 | 12-15 21:58 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.332 | 12-15 21:58 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-15) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (17.0s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-15)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.1s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s); fred:VIXCLS -> TimeoutError: The read operation timed out (38.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 44,657.20, 24h -1.07%, z -0.24
- kraken: funding (raw, units unverified) -0.604222312175, OI 3021.9994, OI change vs prior snapshot 0.04%
- hyperliquid: funding (raw, units unverified) -0.0000067157, OI 44846.38752, OI change vs prior snapshot 0.40%

**ETH**: price 1,394.32, 24h 1.05%, z 0.27
- kraken: funding (raw, units unverified) 0.0230160110247912, OI 30268.919, OI change vs prior snapshot -0.17%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 766789.0875999979, OI change vs prior snapshot 1.39%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (38.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.1s)
