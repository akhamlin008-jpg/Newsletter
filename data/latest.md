# Data snapshot 2026-12-21 12:50 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.858 | 12-21 12:45 | **LIVE (~6 min old)** | +4.10 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.016 | 12-21 12:50 | **LIVE (~1 min old)** | +3.70 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.158 | 12-21 12:45 | **LIVE (~6 min old)** | -0.40 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.180 | 12-18 close | official value for 2026-12-18 (not live) | +1.00 bp (vs 2026-12-17) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.4s) |
| US dollar index (DXY) | 106.178 | 12-21 12:40 | **LIVE (~11 min old)** | -0.11 % (vs 2026-12-18) | -0.26 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.646 | 12-21 12:50 | **LIVE (~1 min old)** | +0.09 % (vs 2026-12-18) | 0.32 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-21 12:50 | **LIVE (~1 min old)** | -0.28 % (vs 2026-12-18) | -0.62 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,409.000 | 12-21 12:40 | **LIVE (~11 min old)** | +2.69 % (vs 2026-12-18) | 1.65 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,130.250 | 12-21 12:40 | **LIVE (~11 min old)** | +2.78 % (vs 2026-12-18) | 1.19 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,714.000 | 12-21 12:41 | **LIVE (~10 min old)** | +2.37 % (vs 2026-12-18) | 1.58 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,341.870 | 12-21 12:51 | **LIVE (~0 min old)** | +0.56 % (vs 2026-12-18) | 0.34 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,831.445 | 12-21 12:51 | **LIVE (~0 min old)** | +0.02 % (vs 2026-12-18) | 0.01 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,691.259 | 12-21 12:35 | **LIVE (~16 min old)** | +0.15 % (vs 2026-12-18) | 0.10 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.630 | 12-21 12:36 | **LIVE (~15 min old)** | +0.24 pts (vs 2026-12-18) | 0.08 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.7s) |
| WTI crude | 81.200 | 12-21 12:41 | **LIVE (~10 min old)** | -0.06 % (vs 2026-12-18) | -0.02 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.080 | 12-21 12:40 | **LIVE (~11 min old)** | -2.16 % (vs 2026-12-18) | -0.78 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,641.800 | 12-21 12:41 | **LIVE (~10 min old)** | -0.98 % (vs 2026-12-18) | -0.53 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.481 | 12-21 12:41 | **LIVE (~10 min old)** | +1.82 % (vs 2026-12-18) | 0.94 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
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

**BTC**: price 44,933.99, 24h -3.74%, z -0.95
- kraken: funding (raw, units unverified) 1.1212726482370683, OI 2705.7087, OI change vs prior snapshot 0.13%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49636.53182, OI change vs prior snapshot 2.02%

**ETH**: price 1,481.27, 24h -4.25%, z -1.09
- kraken: funding (raw, units unverified) 0.009739434777916172, OI 27524.489, OI change vs prior snapshot -0.73%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 723341.8004000001, OI change vs prior snapshot 0.12%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (33.9s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.4s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.7s)
