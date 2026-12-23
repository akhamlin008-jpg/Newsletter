# Data snapshot 2026-12-23 09:46 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.24)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.869 | 12-23 09:46 | **LIVE (~0 min old)** | +2.60 bp | 0.46 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.022 | 12-23 09:46 | **LIVE (~0 min old)** | +1.10 bp | 0.20 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.153 | 12-23 09:46 | **LIVE (~0 min old)** | -1.50 bp | -0.59 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-21 close | official value for 2026-12-21 (not live) | +3.00 bp (vs 2026-12-18) | 0.68 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-22 close | official value for 2026-12-22 (not live) | +1.00 bp (vs 2026-12-21) | 0.45 |  | fred:T10YIE |
| SOFR | 4.170 | 12-22 close | official value for 2026-12-22 (not live) | +0.00 bp (vs 2026-12-21) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.4s) |
| US dollar index (DXY) | 106.398 | 12-23 09:36 | **LIVE (~11 min old)** | +0.22 % (vs 2026-12-21) | 0.57 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.874 | 12-23 09:46 | **LIVE (~1 min old)** | +0.11 % (vs 2026-12-22) | 0.42 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-23 09:46 | **LIVE (~1 min old)** | -0.32 % (vs 2026-12-22) | -0.73 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,384.750 | 12-23 09:36 | **LIVE (~11 min old)** | +0.02 % (vs 2026-12-22) | 0.01 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,793.750 | 12-23 09:37 | **LIVE (~10 min old)** | -0.07 % (vs 2026-12-22) | -0.03 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,703.800 | 12-23 09:37 | **LIVE (~10 min old)** | +0.26 % (vs 2026-12-22) | 0.18 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,343.270 | 12-23 09:47 | **LIVE (~0 min old)** | -0.08 % (vs 2026-12-21) | -0.05 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,654.816 | 12-23 09:47 | **LIVE (~0 min old)** | -0.87 % (vs 2026-12-21) | -0.39 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,680.802 | 12-23 09:31 | **LIVE (~16 min old)** | -0.55 % (vs 2026-12-21) | -0.39 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.430 | 12-23 09:32 | **LIVE (~15 min old)** | +0.43 pts (vs 2026-12-21) | 0.15 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.1s) |
| WTI crude | 81.180 | 12-23 09:37 | **LIVE (~10 min old)** | -3.75 % (vs 2026-12-22) | -1.41 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.120 | 12-23 09:36 | **LIVE (~11 min old)** | -6.16 % (vs 2026-12-22) | -2.24 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,601.300 | 12-23 09:37 | **LIVE (~10 min old)** | -0.17 % (vs 2026-12-22) | -0.09 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.434 | 12-23 09:36 | **LIVE (~11 min old)** | +0.84 % (vs 2026-12-22) | 0.46 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 46,542.32, 24h 2.43%, z 0.59
- kraken: funding (raw, units unverified) 0.012534211951348946, OI 2304.0521, OI change vs prior snapshot -7.30%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 48374.05708, OI change vs prior snapshot 3.56%

**ETH**: price 1,490.85, 24h 1.24%, z 0.32
- kraken: funding (raw, units unverified) -0.009538045581, OI 24390.559, OI change vs prior snapshot -0.44%
- hyperliquid: funding (raw, units unverified) -0.0000077131, OI 656696.2450000008, OI change vs prior snapshot -5.69%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (6.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.1s)
