# Data snapshot 2026-12-21 11:47 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.852 | 12-21 11:45 | **LIVE (~2 min old)** | +3.50 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.011 | 12-21 11:46 | **LIVE (~0 min old)** | +3.20 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.159 | 12-21 11:45 | **LIVE (~2 min old)** | -0.30 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 4.180 | 12-18 close | official value for 2026-12-18 (not live) | +1.00 bp (vs 2026-12-17) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.1s) |
| US dollar index (DXY) | 106.183 | 12-21 11:37 | **LIVE (~10 min old)** | -0.10 % (vs 2026-12-18) | -0.25 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.630 | 12-21 11:47 | **LIVE (~0 min old)** | +0.08 % (vs 2026-12-18) | 0.29 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.070 | 12-21 11:47 | **LIVE (~0 min old)** | -0.29 % (vs 2026-12-18) | -0.65 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,402.250 | 12-21 11:37 | **LIVE (~10 min old)** | +2.59 % (vs 2026-12-18) | 1.59 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,032.500 | 12-21 11:37 | **LIVE (~10 min old)** | +2.42 % (vs 2026-12-18) | 1.03 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,712.500 | 12-21 11:37 | **LIVE (~10 min old)** | +2.31 % (vs 2026-12-18) | 1.54 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,328.600 | 12-21 11:47 | **LIVE (~0 min old)** | +0.37 % (vs 2026-12-18) | 0.23 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,734.557 | 12-21 11:47 | **LIVE (~0 min old)** | -0.33 % (vs 2026-12-18) | -0.14 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,695.390 | 12-21 11:32 | **LIVE (~15 min old)** | +0.31 % (vs 2026-12-18) | 0.21 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.550 | 12-21 11:32 | **LIVE (~15 min old)** | +0.16 pts (vs 2026-12-18) | 0.05 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.8s) |
| WTI crude | 81.160 | 12-21 11:37 | **LIVE (~10 min old)** | -0.11 % (vs 2026-12-18) | -0.04 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.880 | 12-21 11:37 | **LIVE (~10 min old)** | -2.38 % (vs 2026-12-18) | -0.86 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,643.500 | 12-21 11:37 | **LIVE (~10 min old)** | -0.94 % (vs 2026-12-18) | -0.50 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.476 | 12-21 11:37 | **LIVE (~10 min old)** | +1.74 % (vs 2026-12-18) | 0.90 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (33.8s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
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

**BTC**: price 45,303.40, 24h -3.04%, z -0.77
- kraken: funding (raw, units unverified) 1.1592702807995683, OI 2715.9923, OI change vs prior snapshot -10.21%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 48855.75422, OI change vs prior snapshot 5.00%

**ETH**: price 1,483.57, 24h -3.81%, z -0.97
- kraken: funding (raw, units unverified) 0.011560666429083826, OI 27730.393, OI change vs prior snapshot 0.93%
- hyperliquid: funding (raw, units unverified) 0.0000120517, OI 721504.455, OI change vs prior snapshot -0.84%


## Source errors

- history fred:DGS2 -> TimeoutError: The read operation timed out
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (33.8s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (5.1s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (1.8s)
