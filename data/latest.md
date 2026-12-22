# Data snapshot 2026-12-22 09:55 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.841 | 12-22 09:55 | **LIVE (~0 min old)** | -1.10 bp | -0.19 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.007 | 12-22 09:54 | **LIVE (~0 min old)** | -0.20 bp | -0.04 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.166 | 12-22 09:54 | **LIVE (~0 min old)** | +0.90 bp | 0.34 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.840 | 12-18 close | official value for 2026-12-18 (not live) | -2.00 bp (vs 2026-12-17) | -0.44 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 12-21 close | official value for 2026-12-21 (not live) | +1.00 bp (vs 2026-12-18) | 0.44 |  | fred:T10YIE |
| SOFR | 4.170 | 12-21 close | official value for 2026-12-21 (not live) | -1.00 bp (vs 2026-12-18) | -0.19 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.3s) |
| US dollar index (DXY) | 106.075 | 12-22 09:45 | **LIVE (~10 min old)** | -0.08 % (vs 2026-12-21) | -0.20 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.624 | 12-22 09:55 | **LIVE (~0 min old)** | -0.04 % (vs 2026-12-21) | -0.15 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-22 09:55 | **LIVE (~0 min old)** | +0.25 % (vs 2026-12-21) | 0.57 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,374.750 | 12-22 09:45 | **LIVE (~10 min old)** | -0.54 % (vs 2026-12-21) | -0.31 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,767.500 | 12-22 09:45 | **LIVE (~10 min old)** | -1.46 % (vs 2026-12-21) | -0.62 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,700.700 | 12-22 09:45 | **LIVE (~10 min old)** | -0.60 % (vs 2026-12-21) | -0.40 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,298.430 | 12-22 09:55 | **LIVE (~0 min old)** | -0.69 % (vs 2026-12-21) | -0.43 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,409.660 | 12-22 09:55 | **LIVE (~0 min old)** | -1.75 % (vs 2026-12-21) | -0.77 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,685.663 | 12-22 09:40 | **LIVE (~15 min old)** | -0.37 % (vs 2026-12-21) | -0.26 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.590 | 12-22 09:40 | **LIVE (~15 min old)** | +0.59 pts (vs 2026-12-21) | 0.20 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.4s) |
| WTI crude | 83.770 | 12-22 09:45 | **LIVE (~10 min old)** | +2.23 % (vs 2026-12-21) | 0.85 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.640 | 12-22 09:45 | **LIVE (~10 min old)** | +0.03 % (vs 2026-12-21) | 0.01 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,624.400 | 12-22 09:45 | **LIVE (~10 min old)** | -0.32 % (vs 2026-12-21) | -0.17 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.455 | 12-22 09:45 | **LIVE (~10 min old)** | +0.73 % (vs 2026-12-21) | 0.39 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **US 10-year yield**: live move vs prior close, scored against full-day volatility (approximate)
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: live move vs prior close, scored against full-day volatility (approximate)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **EUR/USD**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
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

**BTC**: price 45,315.01, 24h 0.67%, z 0.17
- kraken: funding (raw, units unverified) 0.6154844710259016, OI 2513.3802, OI change vs prior snapshot -7.11%
- hyperliquid: funding (raw, units unverified) 0.0000098953, OI 46764.73794, OI change vs prior snapshot -5.79%

**ETH**: price 1,470.31, 24h -0.50%, z -0.13
- kraken: funding (raw, units unverified) -0.007590952378917155, OI 24358.619, OI change vs prior snapshot -11.50%
- hyperliquid: funding (raw, units unverified) 0.0000032976, OI 696324.5902, OI change vs prior snapshot -3.74%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.0s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.4s)
