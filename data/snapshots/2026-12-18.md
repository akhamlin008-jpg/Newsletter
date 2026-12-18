# Data snapshot 2026-12-18 08:45 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** equity (max |z| 2.13)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.809 | 12-18 08:45 | **LIVE (~0 min old)** | +1.80 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.979 | 12-18 08:44 | **LIVE (~1 min old)** | +0.80 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.170 | 12-18 08:44 | **LIVE (~1 min old)** | -1.00 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.170 | 12-17 close | official value for 2026-12-17 (not live) | -1.00 bp (vs 2026-12-16) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.4s) |
| US dollar index (DXY) | 106.209 | 12-18 08:35 | **LIVE (~10 min old)** | +0.15 % (vs 2026-12-17) | 0.36 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.597 | 12-18 08:45 | **LIVE (~0 min old)** | -0.34 % (vs 2026-12-17) | -1.22 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-18 08:44 | **LIVE (~1 min old)** | +0.31 % (vs 2026-12-17) | 0.70 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,241.500 | 12-18 08:35 | **LIVE (~10 min old)** | +0.63 % (vs 2026-12-17) | 0.39 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,505.000 | 12-18 08:35 | **LIVE (~10 min old)** | +0.44 % (vs 2026-12-17) | 0.19 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,687.900 | 12-18 08:35 | **LIVE (~10 min old)** | +0.65 % (vs 2026-12-17) | 0.43 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,196.600 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +3.19 % (vs 2026-12-16) | 2.13 | **YES** | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,406.295 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +4.39 % (vs 2026-12-16) | 2.01 | **YES** | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,667.863 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +2.34 % (vs 2026-12-16) | 1.65 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.770 | 12-18 08:30 | **LIVE (~15 min old)** | +0.39 pts (vs 2026-12-17) | 0.13 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s) |
| WTI crude | 80.610 | 12-18 08:35 | **LIVE (~10 min old)** | -1.10 % (vs 2026-12-17) | -0.40 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.740 | 12-18 08:34 | **LIVE (~11 min old)** | -2.14 % (vs 2026-12-17) | -0.75 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,653.900 | 12-18 08:35 | **LIVE (~10 min old)** | -2.16 % (vs 2026-12-17) | -1.15 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.434 | 12-18 08:35 | **LIVE (~10 min old)** | +0.41 % (vs 2026-12-17) | 0.20 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (17.1s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (22.0s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.7s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.3s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 43,941.02, 24h -3.44%, z -0.82
- kraken: funding (raw, units unverified) 0.1787846131012231, OI 3045.5156, OI change vs prior snapshot 0.23%
- hyperliquid: funding (raw, units unverified) 0.0000056147, OI 47484.76286, OI change vs prior snapshot 2.24%

**ETH**: price 1,424.90, 24h -1.44%, z -0.36
- kraken: funding (raw, units unverified) -0.013062378552499523, OI 24738.514, OI change vs prior snapshot 3.26%
- hyperliquid: funding (raw, units unverified) -0.0000001266, OI 733514.9624, OI change vs prior snapshot -9.50%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.1s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (6.4s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (22.0s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.7s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.3s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s)
