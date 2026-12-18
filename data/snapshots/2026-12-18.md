# Data snapshot 2026-12-18 09:56 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.811 | 12-18 09:56 | **LIVE (~0 min old)** | +2.00 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.979 | 12-18 09:56 | **LIVE (~0 min old)** | +0.80 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.168 | 12-18 09:56 | **LIVE (~0 min old)** | -1.20 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 4.170 | 12-17 close | official value for 2026-12-17 (not live) | -1.00 bp (vs 2026-12-16) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.1s) |
| US dollar index (DXY) | 106.386 | 12-18 09:46 | **LIVE (~10 min old)** | +0.32 % (vs 2026-12-17) | 0.77 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.659 | 12-18 09:56 | **LIVE (~0 min old)** | -0.30 % (vs 2026-12-17) | -1.08 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.068 | 12-18 09:55 | **LIVE (~1 min old)** | +0.10 % (vs 2026-12-17) | 0.23 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,277.750 | 12-18 09:46 | **LIVE (~10 min old)** | +1.13 % (vs 2026-12-17) | 0.69 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,686.500 | 12-18 09:46 | **LIVE (~10 min old)** | +1.10 % (vs 2026-12-17) | 0.47 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,699.900 | 12-18 09:46 | **LIVE (~10 min old)** | +1.10 % (vs 2026-12-17) | 0.73 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,209.160 | 12-18 09:56 | **LIVE (~0 min old)** | +0.17 % (vs 2026-12-17) | 0.11 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,334.330 | 12-18 09:56 | **LIVE (~0 min old)** | -0.26 % (vs 2026-12-17) | -0.11 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,672.239 | 12-18 09:41 | **LIVE (~15 min old)** | +0.16 % (vs 2026-12-17) | 0.11 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.000 | 12-18 09:41 | **LIVE (~15 min old)** | -0.38 pts (vs 2026-12-17) | -0.12 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.5s) |
| WTI crude | 80.870 | 12-18 09:46 | **LIVE (~10 min old)** | -0.79 % (vs 2026-12-17) | -0.28 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.950 | 12-18 09:46 | **LIVE (~10 min old)** | -1.91 % (vs 2026-12-17) | -0.67 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,650.000 | 12-18 09:46 | **LIVE (~10 min old)** | -2.27 % (vs 2026-12-17) | -1.21 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.442 | 12-18 09:46 | **LIVE (~10 min old)** | +0.56 % (vs 2026-12-17) | 0.28 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 44,680.52, 24h -2.76%, z -0.66
- kraken: funding (raw, units unverified) -0.13752937391898531, OI 3024.967, OI change vs prior snapshot 0.31%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46530.7164599999, OI change vs prior snapshot -2.42%

**ETH**: price 1,457.24, 24h -1.41%, z -0.36
- kraken: funding (raw, units unverified) -0.014186693027000475, OI 27475.056, OI change vs prior snapshot 7.47%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 727581.0850000001, OI change vs prior snapshot -1.09%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.1s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.1s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.5s)
