# Data snapshot 2026-12-18 09:20 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** equity (max |z| 2.13)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.824 | 12-18 09:19 | **LIVE (~1 min old)** | +3.30 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.983 | 12-18 09:20 | **LIVE (~0 min old)** | +1.20 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.159 | 12-18 09:19 | **LIVE (~1 min old)** | -2.10 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.170 | 12-17 close | official value for 2026-12-17 (not live) | -1.00 bp (vs 2026-12-16) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.2s) |
| US dollar index (DXY) | 106.318 | 12-18 09:10 | **LIVE (~11 min old)** | +0.25 % (vs 2026-12-17) | 0.61 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.675 | 12-18 09:20 | **LIVE (~1 min old)** | -0.29 % (vs 2026-12-17) | -1.04 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.069 | 12-18 09:20 | **LIVE (~1 min old)** | +0.20 % (vs 2026-12-17) | 0.46 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,249.000 | 12-18 09:10 | **LIVE (~11 min old)** | +0.73 % (vs 2026-12-17) | 0.45 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,546.000 | 12-18 09:10 | **LIVE (~11 min old)** | +0.59 % (vs 2026-12-17) | 0.25 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,688.000 | 12-18 09:10 | **LIVE (~11 min old)** | +0.65 % (vs 2026-12-17) | 0.43 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,196.600 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +3.19 % (vs 2026-12-16) | 2.13 | **YES** | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,406.295 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +4.39 % (vs 2026-12-16) | 2.01 | **YES** | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,667.863 | 12-17 16:00 | not trading now; last trade 12-17 16:00 ET | +2.34 % (vs 2026-12-16) | 1.65 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.440 | 12-18 09:05 | **LIVE (~16 min old)** | +0.06 pts (vs 2026-12-17) | 0.02 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.0s) |
| WTI crude | 80.880 | 12-18 09:10 | **LIVE (~11 min old)** | -0.77 % (vs 2026-12-17) | -0.28 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.060 | 12-18 09:10 | **LIVE (~11 min old)** | -1.78 % (vs 2026-12-17) | -0.63 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,652.900 | 12-18 09:10 | **LIVE (~11 min old)** | -2.19 % (vs 2026-12-17) | -1.17 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.436 | 12-18 09:10 | **LIVE (~11 min old)** | +0.45 % (vs 2026-12-17) | 0.23 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (17.2s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (22.1s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.9s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 44,103.54, 24h -4.01%, z -0.96
- kraken: funding (raw, units unverified) -0.13752937391898531, OI 3015.5868, OI change vs prior snapshot -0.98%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 47684.09366, OI change vs prior snapshot 0.42%

**ETH**: price 1,429.32, 24h -3.30%, z -0.84
- kraken: funding (raw, units unverified) -0.014186693027000475, OI 25566.323, OI change vs prior snapshot 3.35%
- hyperliquid: funding (raw, units unverified) 0.0000081582, OI 735612.6005999999, OI change vs prior snapshot 0.29%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.2s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (6.2s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (22.1s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (21.9s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.0s)
