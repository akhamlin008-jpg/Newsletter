# Data snapshot 2026-12-17 09:11 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.26), crypto (max |z| 2.12)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.762 | 12-17 09:10 | **LIVE (~1 min old)** | +4.90 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.949 | 12-17 09:11 | **LIVE (~1 min old)** | +5.40 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.187 | 12-17 09:10 | **LIVE (~1 min old)** | +0.50 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 4.180 | 12-16 close | official value for 2026-12-16 (not live) | -2.00 bp (vs 2026-12-15) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.2s) |
| US dollar index (DXY) | 106.302 | 12-17 09:01 | **LIVE (~11 min old)** | -0.30 % (vs 2026-12-16) | -0.74 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.437 | 12-17 09:11 | **LIVE (~1 min old)** | -0.22 % (vs 2026-12-16) | -0.78 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-17 09:10 | **LIVE (~2 min old)** | -0.60 % (vs 2026-12-16) | -1.50 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,114.750 | 12-17 09:01 | **LIVE (~11 min old)** | +2.04 % (vs 2026-12-16) | 1.39 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,968.000 | 12-17 09:01 | **LIVE (~11 min old)** | +2.74 % (vs 2026-12-16) | 1.27 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,641.900 | 12-17 09:01 | **LIVE (~11 min old)** | +1.34 % (vs 2026-12-16) | 0.94 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 6,974.080 | 12-16 16:00 | not trading now; last trade 12-16 16:00 ET | +1.17 % (vs 2026-12-15) | 0.77 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,252.682 | 12-16 16:00 | not trading now; last trade 12-16 16:00 ET | +2.04 % (vs 2026-12-15) | 0.93 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,606.771 | 12-16 16:00 | not trading now; last trade 12-16 16:00 ET | +0.82 % (vs 2026-12-15) | 0.57 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 22.180 | 12-17 08:56 | **LIVE (~16 min old)** | -1.59 pts (vs 2026-12-16) | -0.52 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.1s) |
| WTI crude | 80.560 | 12-17 09:01 | **LIVE (~11 min old)** | +2.83 % (vs 2026-12-16) | 1.05 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.080 | 12-17 09:01 | **LIVE (~11 min old)** | +1.04 % (vs 2026-12-16) | 0.38 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,692.500 | 12-17 09:01 | **LIVE (~11 min old)** | +1.48 % (vs 2026-12-16) | 0.81 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.440 | 12-17 09:01 | **LIVE (~11 min old)** | +4.16 % (vs 2026-12-16) | 2.26 | **YES** | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.3s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,349.50, 24h 4.51%, z 1.05
- kraken: funding (raw, units unverified) -0.3126674572577235, OI 3009.4875, OI change vs prior snapshot -3.36%
- hyperliquid: funding (raw, units unverified) -0.0000044332, OI 46478.60736, OI change vs prior snapshot -6.23%

**ETH**: price 1,445.01, 24h 8.08%, z 2.12 **FLAG**
- kraken: funding (raw, units unverified) 0.006696242256000482, OI 22337.18, OI change vs prior snapshot -14.74%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 814661.4672000005, OI change vs prior snapshot 1.99%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (33.9s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.2s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (23.4s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.1s)
