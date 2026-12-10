# Data snapshot 2026-12-10 18:58 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 3.39), equity (max |z| 2.16)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.755 | 12-10 18:57 | **LIVE (~1 min old)** | -1.60 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.901 | 12-10 18:58 | **LIVE (~0 min old)** | -2.80 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.146 | 12-10 18:57 | **LIVE (~1 min old)** | -1.20 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 3.910 | 12-09 close | official value for 2026-12-09 (not live) | +0.00 bp (vs 2026-12-08) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.295 | 12-10 18:47 | **LIVE (~12 min old)** | +0.00 bp (vs 2026-12-10) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.697 | 12-10 18:04 | **LIVE (~55 min old)** | +1.00 % (vs 2026-12-09) | 3.39 | **YES** | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.627 | 12-10 18:58 | **LIVE (~1 min old)** | +0.56 % (vs 2026-12-09) | 1.81 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.076 | 12-10 18:58 | **LIVE (~1 min old)** | -0.95 % (vs 2026-12-09) | -2.98 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,039.500 | 12-10 18:48 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 25,873.000 | 12-10 18:48 | **LIVE (~11 min old)** | -0.02 % (vs 2026-12-10) | -0.01 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,651.000 | 12-10 18:48 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,046.570 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -2.91 % (vs 2026-12-09) | -1.98 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,980.117 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -3.25 % (vs 2026-12-09) | -1.43 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,653.026 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -2.99 % (vs 2026-12-09) | -2.16 | **YES** | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 26.230 | 12-10 16:15 | not trading now; last trade 12-10 16:15 ET | +5.50 pts (vs 2026-12-09) | 1.77 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.0s) |
| WTI crude | 81.130 | 12-10 18:48 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.400 | 12-10 18:47 | **LIVE (~12 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,690.600 | 12-10 18:48 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.500 | 12-10 18:48 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:HG=F (unofficial feed) |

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
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (23.5s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.2s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s); fred:VIXCLS -> TimeoutError: The read operation timed out (38.3s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 46,893.08, 24h -7.03%, z -1.47
- kraken: funding (raw, units unverified) 0.31857718872565105, OI 2543.7994, OI change vs prior snapshot 1.51%
- hyperliquid: funding (raw, units unverified) 0.0000085025, OI 42645.81594, OI change vs prior snapshot -3.03%

**ETH**: price 1,448.76, 24h -4.04%, z -0.95
- kraken: funding (raw, units unverified) 0.01026153641916715, OI 26576.821, OI change vs prior snapshot -8.81%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 735817.2523999998, OI change vs prior snapshot -2.04%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- fred:SP500 -> TimeoutError: The read operation timed out (23.5s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (23.2s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (38.3s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.0s)
