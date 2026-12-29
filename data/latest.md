# Data snapshot 2026-12-29 10:43 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.876 | 12-29 10:42 | **LIVE (~1 min old)** | +1.10 bp | 0.21 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.064 | 12-29 10:42 | **LIVE (~0 min old)** | +2.80 bp | 0.55 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.188 | 12-29 10:42 | **LIVE (~1 min old)** | +1.70 bp | 0.72 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-24 close | official value for 2026-12-24 (not live) | +1.00 bp (vs 2026-12-23) | 0.25 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:T10YIE |
| SOFR | 4.220 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.1s) |
| US dollar index (DXY) | 106.392 | 12-29 10:33 | **LIVE (~10 min old)** | -0.01 % (vs 2026-12-28) | -0.02 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.702 | 12-29 10:43 | **LIVE (~0 min old)** | +0.49 % (vs 2026-12-28) | 1.97 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-29 10:42 | **LIVE (~1 min old)** | -0.22 % (vs 2026-12-28) | -0.55 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,467.500 | 12-29 10:33 | **LIVE (~10 min old)** | -0.17 % (vs 2026-12-28) | -0.12 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,181.500 | 12-29 10:33 | **LIVE (~10 min old)** | -0.01 % (vs 2026-12-28) | -0.01 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,707.800 | 12-29 10:33 | **LIVE (~10 min old)** | -0.15 % (vs 2026-12-28) | -0.12 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,401.360 | 12-29 10:43 | **LIVE (~0 min old)** | -0.24 % (vs 2026-12-28) | -0.17 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,910.330 | 12-29 10:43 | **LIVE (~0 min old)** | -0.05 % (vs 2026-12-28) | -0.03 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,685.903 | 12-29 10:28 | **LIVE (~15 min old)** | -0.23 % (vs 2026-12-28) | -0.18 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.620 | 12-29 10:28 | **LIVE (~15 min old)** | +0.19 pts (vs 2026-12-28) | 0.07 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s) |
| WTI crude | 80.170 | 12-29 10:33 | **LIVE (~10 min old)** | +0.35 % (vs 2026-12-28) | 0.14 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.360 | 12-29 10:33 | **LIVE (~10 min old)** | -1.99 % (vs 2026-12-28) | -0.75 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,574.800 | 12-29 10:33 | **LIVE (~10 min old)** | -0.79 % (vs 2026-12-28) | -0.47 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.465 | 12-29 10:33 | **LIVE (~10 min old)** | +1.29 % (vs 2026-12-28) | 0.76 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,202.48, 24h -0.62%, z -0.17
- kraken: funding (raw, units unverified) -0.1508392409930161, OI 2791.9428, OI change vs prior snapshot 1.61%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 55035.85108, OI change vs prior snapshot 6.94%

**ETH**: price 1,542.48, 24h 0.20%, z 0.06
- kraken: funding (raw, units unverified) 0.00438671933975, OI 24600.75, OI change vs prior snapshot -10.19%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 672629.8012000001, OI change vs prior snapshot 1.02%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s)
