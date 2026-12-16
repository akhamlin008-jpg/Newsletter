# Data snapshot 2026-12-16 12:53 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.3)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.708 | 12-16 12:52 | **LIVE (~1 min old)** | +1.70 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.903 | 12-16 12:53 | **LIVE (~0 min old)** | +6.40 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.195 | 12-16 12:52 | **LIVE (~1 min old)** | +4.70 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.200 | 12-15 close | official value for 2026-12-15 (not live) | +6.00 bp (vs 2026-12-14) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.0s) |
| US dollar index (DXY) | 106.586 | 12-16 12:43 | **LIVE (~11 min old)** | +0.82 % (vs 2026-12-15) | 2.30 | **YES** | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.243 | 12-16 12:53 | **LIVE (~1 min old)** | +0.30 % (vs 2026-12-15) | 1.03 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-16 12:52 | **LIVE (~2 min old)** | -0.68 % (vs 2026-12-15) | -1.66 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,003.000 | 12-16 12:43 | **LIVE (~11 min old)** | +1.51 % (vs 2026-12-15) | 1.01 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,302.250 | 12-16 12:43 | **LIVE (~11 min old)** | +2.15 % (vs 2026-12-15) | 0.99 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,614.200 | 12-16 12:43 | **LIVE (~11 min old)** | +0.99 % (vs 2026-12-15) | 0.68 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,945.440 | 12-16 12:53 | **LIVE (~1 min old)** | +0.75 % (vs 2026-12-15) | 0.50 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,044.326 | 12-16 12:53 | **LIVE (~1 min old)** | +1.23 % (vs 2026-12-15) | 0.56 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,594.417 | 12-16 12:38 | **LIVE (~16 min old)** | +0.34 % (vs 2026-12-15) | 0.24 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 24.140 | 12-16 12:38 | **LIVE (~16 min old)** | -1.26 pts (vs 2026-12-15) | -0.41 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.9s) |
| WTI crude | 78.380 | 12-16 12:43 | **LIVE (~11 min old)** | +3.02 % (vs 2026-12-15) | 1.13 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.650 | 12-16 12:43 | **LIVE (~11 min old)** | +1.78 % (vs 2026-12-15) | 0.66 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,645.500 | 12-16 12:43 | **LIVE (~11 min old)** | -2.48 % (vs 2026-12-15) | -1.42 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.299 | 12-16 12:43 | **LIVE (~11 min old)** | +1.06 % (vs 2026-12-15) | 0.56 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 42,772.89, 24h -4.89%, z -1.11
- kraken: funding (raw, units unverified) 1.125062162158125, OI 3229.417, OI change vs prior snapshot 6.62%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46939.84424, OI change vs prior snapshot 4.26%

**ETH**: price 1,314.62, 24h -5.44%, z -1.39
- kraken: funding (raw, units unverified) -0.00253193075625, OI 26120.021, OI change vs prior snapshot -13.60%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 792682.1113999994, OI change vs prior snapshot 3.24%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (34.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.0s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.9s)
