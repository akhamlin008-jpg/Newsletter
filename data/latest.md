# Data snapshot 2026-12-28 13:07 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.11)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.873 | 12-28 13:07 | **LIVE (~0 min old)** | +1.50 bp | 0.27 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.046 | 12-28 13:06 | **LIVE (~1 min old)** | +1.40 bp | 0.26 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.173 | 12-28 13:06 | **LIVE (~1 min old)** | -0.10 bp | -0.04 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-24 close | official value for 2026-12-24 (not live) | +0.00 bp (vs 2026-12-23) | 0.00 |  | fred:T10YIE |
| SOFR | 4.220 | 12-24 close | official value for 2026-12-24 (not live) | +3.00 bp (vs 2026-12-23) | 0.61 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (7.5s) |
| US dollar index (DXY) | 106.453 | 12-28 12:57 | **LIVE (~11 min old)** | +0.37 % (vs 2026-12-24) | 1.00 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.684 | 12-28 13:07 | **LIVE (~1 min old)** | +0.54 % (vs 2026-12-24) | 2.11 | **YES** | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-28 13:07 | **LIVE (~1 min old)** | -0.04 % (vs 2026-12-24) | -0.10 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,465.250 | 12-28 12:57 | **LIVE (~11 min old)** | -0.39 % (vs 2026-12-24) | -0.26 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,051.000 | 12-28 12:57 | **LIVE (~11 min old)** | -0.78 % (vs 2026-12-24) | -0.36 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,708.700 | 12-28 12:57 | **LIVE (~11 min old)** | -0.40 % (vs 2026-12-24) | -0.29 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,403.120 | 12-28 13:07 | **LIVE (~1 min old)** | -0.37 % (vs 2026-12-24) | -0.25 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,793.443 | 12-28 13:07 | **LIVE (~1 min old)** | -0.75 % (vs 2026-12-24) | -0.36 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,689.330 | 12-28 12:52 | **LIVE (~16 min old)** | -0.45 % (vs 2026-12-24) | -0.34 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.910 | 12-28 12:52 | **LIVE (~16 min old)** | +1.09 pts (vs 2026-12-24) | 0.40 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s) |
| WTI crude | 79.800 | 12-28 12:57 | **LIVE (~11 min old)** | -1.40 % (vs 2026-12-24) | -0.53 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.810 | 12-28 12:57 | **LIVE (~11 min old)** | -3.29 % (vs 2026-12-24) | -1.22 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,603.300 | 12-28 12:57 | **LIVE (~11 min old)** | -1.19 % (vs 2026-12-24) | -0.71 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.455 | 12-28 12:57 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-24) | 0.00 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,474.18, 24h -3.37%, z -0.91
- kraken: funding (raw, units unverified) 0.083774761643625, OI 2756.7404, OI change vs prior snapshot -0.28%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 51229.48714, OI change vs prior snapshot 0.16%

**ETH**: price 1,541.09, 24h -4.07%, z -1.19
- kraken: funding (raw, units unverified) 0.011532448508, OI 27316.554, OI change vs prior snapshot 0.18%
- hyperliquid: funding (raw, units unverified) 0.0000084508, OI 665453.6570000001, OI change vs prior snapshot -0.19%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (7.5s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s)
