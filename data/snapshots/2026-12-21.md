# Data snapshot 2026-12-21 12:09 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.856 | 12-21 12:07 | **LIVE (~3 min old)** | +3.90 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.020 | 12-21 12:09 | **LIVE (~0 min old)** | +4.10 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.164 | 12-21 12:07 | **LIVE (~3 min old)** | +0.20 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.3s) |
| SOFR | 4.180 | 12-18 close | official value for 2026-12-18 (not live) | +1.00 bp (vs 2026-12-17) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.7s) |
| US dollar index (DXY) | 106.211 | 12-21 11:59 | **LIVE (~11 min old)** | -0.07 % (vs 2026-12-18) | -0.18 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.676 | 12-21 12:09 | **LIVE (~1 min old)** | +0.11 % (vs 2026-12-18) | 0.39 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-21 12:09 | **LIVE (~1 min old)** | -0.31 % (vs 2026-12-18) | -0.70 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.3s) |
| S&P 500 futures (ES) | 7,394.000 | 12-21 11:59 | **LIVE (~11 min old)** | +2.48 % (vs 2026-12-18) | 1.52 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,041.500 | 12-21 11:59 | **LIVE (~11 min old)** | +2.45 % (vs 2026-12-18) | 1.05 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,713.200 | 12-21 11:59 | **LIVE (~11 min old)** | +2.34 % (vs 2026-12-18) | 1.56 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,324.420 | 12-21 12:09 | **LIVE (~1 min old)** | +0.32 % (vs 2026-12-18) | 0.19 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,743.148 | 12-21 12:09 | **LIVE (~1 min old)** | -0.30 % (vs 2026-12-18) | -0.13 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,693.114 | 12-21 11:54 | **LIVE (~16 min old)** | +0.22 % (vs 2026-12-18) | 0.15 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.740 | 12-21 11:54 | **LIVE (~16 min old)** | +0.35 pts (vs 2026-12-18) | 0.11 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.9s) |
| WTI crude | 81.210 | 12-21 12:00 | **LIVE (~10 min old)** | -0.05 % (vs 2026-12-18) | -0.02 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.060 | 12-21 11:59 | **LIVE (~11 min old)** | -2.18 % (vs 2026-12-18) | -0.79 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,644.600 | 12-21 11:59 | **LIVE (~11 min old)** | -0.91 % (vs 2026-12-18) | -0.49 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.486 | 12-21 12:00 | **LIVE (~10 min old)** | +1.90 % (vs 2026-12-18) | 0.98 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,079.68, 24h -3.43%, z -0.87
- kraken: funding (raw, units unverified) 1.1212726482370683, OI 2702.2413, OI change vs prior snapshot -0.51%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 48655.0272, OI change vs prior snapshot -0.41%

**ETH**: price 1,481.51, 24h -4.23%, z -1.08
- kraken: funding (raw, units unverified) 0.009739434777916172, OI 27726.136, OI change vs prior snapshot -0.02%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 722499.8558, OI change vs prior snapshot 0.14%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.3s)
- fred:SOFR -> TimeoutError: The read operation timed out (34.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.7s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.9s)
