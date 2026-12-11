# Data snapshot 2026-12-10 20:26 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 3.18), equity (max |z| 2.16)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.751 | 12-10 20:26 | **LIVE (~0 min old)** | -2.00 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.901 | 12-10 20:26 | **LIVE (~0 min old)** | -2.80 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.150 | 12-10 20:26 | **LIVE (~0 min old)** | -0.80 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.2s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.2s) |
| SOFR | 3.910 | 12-09 close | official value for 2026-12-09 (not live) | +0.00 bp (vs 2026-12-08) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.298 | 12-10 20:15 | **LIVE (~12 min old)** | +0.00 bp (vs 2026-12-10) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 105.633 | 12-10 20:16 | **LIVE (~11 min old)** | +0.94 % (vs 2026-12-09) | 3.18 | **YES** | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.545 | 12-10 20:26 | **LIVE (~1 min old)** | +0.50 % (vs 2026-12-09) | 1.64 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.077 | 12-10 20:26 | **LIVE (~1 min old)** | -0.84 % (vs 2026-12-09) | -2.65 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s) |
| S&P 500 futures (ES) | 7,032.750 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 25,845.500 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,648.300 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,046.570 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -2.91 % (vs 2026-12-09) | -1.98 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 25,980.117 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -3.25 % (vs 2026-12-09) | -1.43 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,653.026 | 12-10 16:00 | not trading now; last trade 12-10 16:00 ET | -2.99 % (vs 2026-12-09) | -2.16 | **YES** | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 26.230 | 12-10 16:15 | not trading now; last trade 12-10 16:15 ET | +5.50 pts (vs 2026-12-09) | 1.77 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s) |
| WTI crude | 80.760 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.080 | 12-10 20:15 | **LIVE (~12 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,685.500 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.506 | 12-10 20:16 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-10) | 0.00 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (23.1s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (22.7s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s); fred:VIXCLS -> TimeoutError: The read operation timed out (37.7s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 47,153.27, 24h -3.49%, z -0.70
- kraken: funding (raw, units unverified) 0.30017876022734913, OI 2890.9809, OI change vs prior snapshot 10.75%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 43047.7138, OI change vs prior snapshot 0.68%

**ETH**: price 1,455.91, 24h -1.18%, z -0.28
- kraken: funding (raw, units unverified) 0.022581964368457847, OI 25806.348, OI change vs prior snapshot -2.03%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 743471.0580000001, OI change vs prior snapshot 0.61%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.2s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.2s)
- fred:SOFR -> TimeoutError: The read operation timed out (34.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.2s)
- fred:SP500 -> TimeoutError: The read operation timed out (23.1s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (22.7s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (37.7s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.2s)
