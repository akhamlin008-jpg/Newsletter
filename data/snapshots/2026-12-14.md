# Data snapshot 2026-12-14 23:57 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.719 | 12-14 23:55 | **LIVE (~2 min old)** | -1.70 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.859 | 12-14 23:55 | **LIVE (~2 min old)** | +0.00 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.140 | 12-14 23:55 | **LIVE (~2 min old)** | +1.70 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.3s) |
| SOFR | 4.130 | 12-11 close | official value for 2026-12-11 (not live) | -2.00 bp (vs 2026-12-10) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.590 | 12-14 23:44 | **LIVE (~14 min old)** | +0.00 bp (vs 2026-12-14) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.962 | 12-14 23:47 | **LIVE (~11 min old)** | +0.43 % (vs 2026-12-11) | 1.18 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.804 | 12-14 23:57 | **LIVE (~1 min old)** | +0.15 % (vs 2026-12-11) | 0.50 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.074 | 12-14 23:57 | **LIVE (~1 min old)** | -0.21 % (vs 2026-12-11) | -0.51 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,103.250 | 12-14 23:47 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,383.500 | 12-14 23:47 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,654.200 | 12-14 23:47 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,984.580 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -1.15 % (vs 2026-12-11) | -0.75 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,951.631 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -1.37 % (vs 2026-12-11) | -0.60 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,620.578 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -0.97 % (vs 2026-12-11) | -0.65 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 24.610 | 12-14 16:15 | not trading now; last trade 12-14 16:15 ET | +1.36 pts (vs 2026-12-11) | 0.41 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s) |
| WTI crude | 77.770 | 12-14 23:48 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.990 | 12-14 23:43 | **LIVE (~15 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,718.000 | 12-14 23:48 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.294 | 12-14 23:47 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (33.9s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.1s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s); fred:VIXCLS -> TimeoutError: The read operation timed out (37.9s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 44,745.63, 24h -5.33%, z -1.18
- kraken: funding (raw, units unverified) 0.07460604859, OI 2973.5576, OI change vs prior snapshot 4.17%
- hyperliquid: funding (raw, units unverified) -0.0000065995, OI 45737.28244, OI change vs prior snapshot 1.47%

**ETH**: price 1,379.16, 24h -6.32%, z -1.56
- kraken: funding (raw, units unverified) 0.003288579150166207, OI 23932.908, OI change vs prior snapshot 2.35%
- hyperliquid: funding (raw, units unverified) 0.0000118268, OI 765570.5906000001, OI change vs prior snapshot 0.03%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.3s)
- fred:SOFR -> TimeoutError: The read operation timed out (33.9s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (37.9s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s)
