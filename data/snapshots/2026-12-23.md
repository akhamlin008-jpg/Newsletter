# Data snapshot 2026-12-23 10:09 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.21)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.872 | 12-23 10:08 | **LIVE (~1 min old)** | +2.90 bp | 0.51 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.028 | 12-23 10:08 | **LIVE (~0 min old)** | +1.70 bp | 0.31 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.156 | 12-23 10:08 | **LIVE (~1 min old)** | -1.20 bp | -0.47 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-21 close | official value for 2026-12-21 (not live) | +3.00 bp (vs 2026-12-18) | 0.68 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-22 close | official value for 2026-12-22 (not live) | +1.00 bp (vs 2026-12-21) | 0.45 |  | fred:T10YIE |
| SOFR | 4.170 | 12-22 close | official value for 2026-12-22 (not live) | +0.00 bp (vs 2026-12-21) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.9s) |
| US dollar index (DXY) | 106.473 | 12-23 09:59 | **LIVE (~10 min old)** | +0.29 % (vs 2026-12-21) | 0.75 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.890 | 12-23 10:09 | **LIVE (~0 min old)** | +0.12 % (vs 2026-12-22) | 0.45 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-23 10:09 | **LIVE (~0 min old)** | -0.34 % (vs 2026-12-22) | -0.78 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,409.250 | 12-23 09:59 | **LIVE (~10 min old)** | +0.35 % (vs 2026-12-22) | 0.22 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,959.500 | 12-23 09:59 | **LIVE (~10 min old)** | +0.52 % (vs 2026-12-22) | 0.23 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,702.700 | 12-23 09:59 | **LIVE (~10 min old)** | +0.22 % (vs 2026-12-22) | 0.15 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,333.310 | 12-23 10:09 | **LIVE (~0 min old)** | -0.22 % (vs 2026-12-21) | -0.14 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,670.773 | 12-23 10:09 | **LIVE (~0 min old)** | -0.81 % (vs 2026-12-21) | -0.36 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,684.796 | 12-23 09:54 | **LIVE (~15 min old)** | -0.40 % (vs 2026-12-21) | -0.28 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 16.780 | 12-23 09:54 | **LIVE (~15 min old)** | -0.22 pts (vs 2026-12-21) | -0.07 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.0s) |
| WTI crude | 81.060 | 12-23 09:59 | **LIVE (~10 min old)** | -3.89 % (vs 2026-12-22) | -1.47 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.200 | 12-23 09:59 | **LIVE (~10 min old)** | -6.07 % (vs 2026-12-22) | -2.21 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,596.200 | 12-23 09:59 | **LIVE (~10 min old)** | -0.31 % (vs 2026-12-22) | -0.17 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.436 | 12-23 09:59 | **LIVE (~10 min old)** | +0.88 % (vs 2026-12-22) | 0.48 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 46,575.26, 24h 2.33%, z 0.57
- kraken: funding (raw, units unverified) 0.01429319516625, OI 2284.9541, OI change vs prior snapshot -0.83%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49045.99126, OI change vs prior snapshot 1.39%

**ETH**: price 1,496.30, 24h 1.48%, z 0.38
- kraken: funding (raw, units unverified) -0.016414145603333832, OI 24675.064, OI change vs prior snapshot 1.17%
- hyperliquid: funding (raw, units unverified) 0.0000003297, OI 652578.5160000009, OI change vs prior snapshot -0.63%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.9s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.0s)
