# Data snapshot 2026-12-16 13:19 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.42)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.706 | 12-16 13:19 | **LIVE (~0 min old)** | +1.50 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.891 | 12-16 13:19 | **LIVE (~0 min old)** | +5.20 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.185 | 12-16 13:19 | **LIVE (~0 min old)** | +3.70 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.3s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.3s) |
| SOFR | 4.200 | 12-15 close | official value for 2026-12-15 (not live) | +6.00 bp (vs 2026-12-14) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.4s) |
| US dollar index (DXY) | 106.634 | 12-16 13:09 | **LIVE (~11 min old)** | +0.86 % (vs 2026-12-15) | 2.42 | **YES** | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.225 | 12-16 13:19 | **LIVE (~1 min old)** | +0.29 % (vs 2026-12-15) | 0.99 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-16 13:19 | **LIVE (~1 min old)** | -0.69 % (vs 2026-12-15) | -1.68 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.3s) |
| S&P 500 futures (ES) | 7,003.250 | 12-16 13:09 | **LIVE (~11 min old)** | +1.51 % (vs 2026-12-15) | 1.01 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,300.000 | 12-16 13:09 | **LIVE (~11 min old)** | +2.14 % (vs 2026-12-15) | 0.99 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,614.000 | 12-16 13:09 | **LIVE (~11 min old)** | +0.98 % (vs 2026-12-15) | 0.67 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,934.080 | 12-16 13:19 | **LIVE (~1 min old)** | +0.59 % (vs 2026-12-15) | 0.39 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,000.133 | 12-16 13:19 | **LIVE (~1 min old)** | +1.06 % (vs 2026-12-15) | 0.48 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,593.273 | 12-16 13:04 | **LIVE (~16 min old)** | +0.30 % (vs 2026-12-15) | 0.21 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 24.110 | 12-16 13:04 | **LIVE (~16 min old)** | -1.29 pts (vs 2026-12-15) | -0.42 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s) |
| WTI crude | 78.470 | 12-16 13:09 | **LIVE (~11 min old)** | +3.14 % (vs 2026-12-15) | 1.18 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.700 | 12-16 13:08 | **LIVE (~12 min old)** | +1.84 % (vs 2026-12-15) | 0.68 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,635.500 | 12-16 13:09 | **LIVE (~11 min old)** | -2.74 % (vs 2026-12-15) | -1.57 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.287 | 12-16 13:09 | **LIVE (~11 min old)** | +0.83 % (vs 2026-12-15) | 0.44 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 42,535.99, 24h -6.12%, z -1.38
- kraken: funding (raw, units unverified) 0.514191381556875, OI 3206.2783, OI change vs prior snapshot -0.72%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 47287.89604, OI change vs prior snapshot 0.74%

**ETH**: price 1,315.42, 24h -6.14%, z -1.57
- kraken: funding (raw, units unverified) -0.00554096885325, OI 26058.178, OI change vs prior snapshot -0.24%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 794944.4383999994, OI change vs prior snapshot 0.29%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.3s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.3s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.1s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.4s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s)
