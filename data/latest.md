# Data snapshot 2026-12-14 23:00 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.717 | 12-14 22:59 | **LIVE (~0 min old)** | -1.90 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.855 | 12-14 22:59 | **LIVE (~0 min old)** | -0.40 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.138 | 12-14 22:59 | **LIVE (~0 min old)** | +1.50 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.130 | 12-11 close | official value for 2026-12-11 (not live) | -2.00 bp (vs 2026-12-10) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.590 | 12-14 22:47 | **LIVE (~13 min old)** | +0.00 bp (vs 2026-12-14) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.966 | 12-14 22:50 | **LIVE (~10 min old)** | +0.43 % (vs 2026-12-11) | 1.19 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.756 | 12-14 23:00 | **LIVE (~0 min old)** | +0.12 % (vs 2026-12-11) | 0.40 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.074 | 12-14 22:59 | **LIVE (~1 min old)** | -0.19 % (vs 2026-12-11) | -0.46 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,097.250 | 12-14 22:50 | **LIVE (~10 min old)** | -0.00 % (vs 2026-12-14) | -0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,376.500 | 12-14 22:50 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,654.100 | 12-14 22:50 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,984.580 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -1.15 % (vs 2026-12-11) | -0.75 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,951.631 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -1.37 % (vs 2026-12-11) | -0.60 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,620.578 | 12-14 16:00 | not trading now; last trade 12-14 16:00 ET | -0.97 % (vs 2026-12-11) | -0.65 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 24.610 | 12-14 16:15 | not trading now; last trade 12-14 16:15 ET | +1.36 pts (vs 2026-12-11) | 0.41 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.6s) |
| WTI crude | 77.470 | 12-14 22:50 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.580 | 12-14 22:50 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,714.000 | 12-14 22:50 | **LIVE (~10 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.284 | 12-14 22:48 | **LIVE (~12 min old)** | +0.00 % (vs 2026-12-14) | 0.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (34.1s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-14)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (21.5s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.0s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s); fred:VIXCLS -> TimeoutError: The read operation timed out (34.7s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,141.62, 24h -4.62%, z -1.03
- kraken: funding (raw, units unverified) 0.07460604859, OI 2854.5255, OI change vs prior snapshot -1.50%
- hyperliquid: funding (raw, units unverified) 0.0000041276, OI 45075.89686, OI change vs prior snapshot 0.18%

**ETH**: price 1,379.64, 24h -6.18%, z -1.53
- kraken: funding (raw, units unverified) 0.003288579150166207, OI 23383.493, OI change vs prior snapshot -0.08%
- hyperliquid: funding (raw, units unverified) 0.000001855, OI 765363.9332000002, OI change vs prior snapshot 0.14%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (34.1s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (21.5s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (34.7s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.6s)
