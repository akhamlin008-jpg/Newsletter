# Data snapshot 2026-12-17 10:00 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** crypto (max |z| 3.3), commodities (max |z| 2.3)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.793 | 12-17 10:00 | **LIVE (~0 min old)** | +8.00 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.977 | 12-17 10:00 | **LIVE (~0 min old)** | +8.20 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.184 | 12-17 10:00 | **LIVE (~0 min old)** | +0.20 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (18.4s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (18.5s) |
| SOFR | 4.180 | 12-16 close | official value for 2026-12-16 (not live) | -2.00 bp (vs 2026-12-15) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.5s) |
| US dollar index (DXY) | 106.363 | 12-17 09:50 | **LIVE (~11 min old)** | -0.24 % (vs 2026-12-16) | -0.60 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.491 | 12-17 10:00 | **LIVE (~1 min old)** | -0.19 % (vs 2026-12-16) | -0.66 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-17 10:00 | **LIVE (~1 min old)** | -0.60 % (vs 2026-12-16) | -1.50 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (18.4s) |
| S&P 500 futures (ES) | 7,173.500 | 12-17 09:50 | **LIVE (~11 min old)** | +2.89 % (vs 2026-12-16) | 1.96 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,260.750 | 12-17 09:50 | **LIVE (~11 min old)** | +3.85 % (vs 2026-12-16) | 1.79 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,665.800 | 12-17 09:50 | **LIVE (~11 min old)** | +2.26 % (vs 2026-12-16) | 1.59 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,111.460 | 12-17 10:00 | **LIVE (~1 min old)** | +1.97 % (vs 2026-12-16) | 1.32 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,971.189 | 12-17 10:00 | **LIVE (~1 min old)** | +2.74 % (vs 2026-12-16) | 1.25 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,636.456 | 12-17 09:45 | **LIVE (~16 min old)** | +1.14 % (vs 2026-12-16) | 0.80 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 21.600 | 12-17 09:45 | **LIVE (~16 min old)** | -2.17 pts (vs 2026-12-16) | -0.71 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s) |
| WTI crude | 80.520 | 12-17 09:50 | **LIVE (~11 min old)** | +2.78 % (vs 2026-12-16) | 1.03 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 86.970 | 12-17 09:50 | **LIVE (~11 min old)** | +0.92 % (vs 2026-12-16) | 0.33 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,693.400 | 12-17 09:50 | **LIVE (~11 min old)** | +1.50 % (vs 2026-12-16) | 0.83 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.444 | 12-17 09:50 | **LIVE (~11 min old)** | +4.23 % (vs 2026-12-16) | 2.30 | **YES** | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (37.3s); history fred:SOFR -> TimeoutError: The read operation timed out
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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.0s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,917.14, 24h 7.30%, z 1.70
- kraken: funding (raw, units unverified) -0.36249622851652635, OI 3038.486, OI change vs prior snapshot -1.00%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46442.8123, OI change vs prior snapshot -0.56%

**ETH**: price 1,478.67, 24h 12.59%, z 3.30 **FLAG**
- kraken: funding (raw, units unverified) 0.001327674181083826, OI 23957.166, OI change vs prior snapshot 6.26%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 810473.7910000007, OI change vs prior snapshot -0.55%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (18.4s)
- fred:T10YIE -> TimeoutError: The read operation timed out (18.5s)
- fred:SOFR -> TimeoutError: The read operation timed out (37.3s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.5s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (18.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.0s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (2.0s)
