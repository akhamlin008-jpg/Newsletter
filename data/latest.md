# Data snapshot 2026-12-17 09:35 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.18)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.772 | 12-17 09:35 | **LIVE (~0 min old)** | +5.90 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.955 | 12-17 09:35 | **LIVE (~0 min old)** | +6.00 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.183 | 12-17 09:35 | **LIVE (~0 min old)** | +0.10 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 4.180 | 12-16 close | official value for 2026-12-16 (not live) | -2.00 bp (vs 2026-12-15) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.1s) |
| US dollar index (DXY) | 106.338 | 12-17 09:25 | **LIVE (~10 min old)** | -0.26 % (vs 2026-12-16) | -0.65 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.409 | 12-17 09:35 | **LIVE (~0 min old)** | -0.24 % (vs 2026-12-16) | -0.84 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-17 09:34 | **LIVE (~1 min old)** | -0.50 % (vs 2026-12-16) | -1.26 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,113.250 | 12-17 09:25 | **LIVE (~10 min old)** | +2.02 % (vs 2026-12-16) | 1.37 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,968.000 | 12-17 09:25 | **LIVE (~10 min old)** | +2.74 % (vs 2026-12-16) | 1.27 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,642.200 | 12-17 09:25 | **LIVE (~10 min old)** | +1.35 % (vs 2026-12-16) | 0.95 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,073.300 | 12-17 09:35 | **LIVE (~0 min old)** | +1.42 % (vs 2026-12-16) | 0.95 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,808.900 | 12-17 09:35 | **LIVE (~0 min old)** | +2.12 % (vs 2026-12-16) | 0.97 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,606.771 | 12-16 16:00 | not trading now; last trade 12-16 16:00 ET | +0.82 % (vs 2026-12-15) | 0.57 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 22.000 | 12-17 09:20 | **LIVE (~15 min old)** | -1.77 pts (vs 2026-12-16) | -0.58 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s) |
| WTI crude | 80.390 | 12-17 09:25 | **LIVE (~10 min old)** | +2.62 % (vs 2026-12-16) | 0.97 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 86.850 | 12-17 09:25 | **LIVE (~10 min old)** | +0.78 % (vs 2026-12-16) | 0.28 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,687.700 | 12-17 09:25 | **LIVE (~10 min old)** | +1.34 % (vs 2026-12-16) | 0.74 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.432 | 12-17 09:25 | **LIVE (~10 min old)** | +4.01 % (vs 2026-12-16) | 2.18 | **YES** | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,105.14, 24h 3.94%, z 0.92
- kraken: funding (raw, units unverified) -0.3126674572577235, OI 3069.1866, OI change vs prior snapshot 1.98%
- hyperliquid: funding (raw, units unverified) 0.0000023957, OI 46706.34102, OI change vs prior snapshot 0.49%

**ETH**: price 1,436.52, 24h 7.45%, z 1.95
- kraken: funding (raw, units unverified) 0.006696242256000482, OI 22545.311, OI change vs prior snapshot 0.93%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 814945.8031999998, OI change vs prior snapshot 0.03%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.1s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s)
