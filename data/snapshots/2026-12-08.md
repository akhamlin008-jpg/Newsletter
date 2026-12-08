# Data snapshot 2026-12-08 15:18 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.826 | 12-08 15:18 | **LIVE (~0 min old)** | +3.00 bp | 0.46 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.012 | 12-08 15:16 | **LIVE (~1 min old)** | +0.80 bp | 0.13 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.186 | 12-08 15:16 | **LIVE (~1 min old)** | -2.20 bp | -0.73 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.900 | 12-04 close | official value for 2026-12-04 (not live) | -5.00 bp (vs 2026-12-03) | -0.96 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.120 | 12-07 close | official value for 2026-12-07 (not live) | +1.00 bp (vs 2026-12-04) | 0.44 |  | fred:T10YIE |
| SOFR | 3.910 | 12-07 close | official value for 2026-12-07 (not live) | +0.00 bp (vs 2026-12-04) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.6s) |
| US dollar index (DXY) | 104.723 | 12-08 15:08 | **LIVE (~10 min old)** | +0.08 % (vs 2026-12-07) | 0.25 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.789 | 12-08 15:18 | **LIVE (~0 min old)** | +0.03 % (vs 2026-12-07) | 0.10 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.087 | 12-08 15:18 | **LIVE (~0 min old)** | +0.44 % (vs 2026-12-07) | 1.40 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,270.500 | 12-08 15:08 | **LIVE (~10 min old)** | +0.54 % (vs 2026-12-07) | 0.35 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,733.500 | 12-08 15:08 | **LIVE (~10 min old)** | +0.92 % (vs 2026-12-07) | 0.39 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,722.200 | 12-08 15:08 | **LIVE (~10 min old)** | -0.25 % (vs 2026-12-07) | -0.17 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,259.830 | 12-08 15:18 | **LIVE (~0 min old)** | +0.52 % (vs 2026-12-07) | 0.33 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,700.682 | 12-08 15:18 | **LIVE (~0 min old)** | +0.93 % (vs 2026-12-07) | 0.39 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,717.627 | 12-08 15:03 | **LIVE (~15 min old)** | -0.28 % (vs 2026-12-07) | -0.19 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 21.670 | 12-08 15:03 | **LIVE (~15 min old)** | -1.59 pts (vs 2026-12-07) | -0.49 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.8s) |
| WTI crude | 82.040 | 12-08 15:08 | **LIVE (~10 min old)** | +0.55 % (vs 2026-12-07) | 0.20 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.540 | 12-08 15:08 | **LIVE (~10 min old)** | +0.72 % (vs 2026-12-07) | 0.27 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,789.600 | 12-08 15:08 | **LIVE (~10 min old)** | +0.13 % (vs 2026-12-07) | 0.07 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.584 | 12-08 15:08 | **LIVE (~10 min old)** | +2.10 % (vs 2026-12-07) | 1.06 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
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

**BTC**: price 47,732.04, 24h 0.16%, z 0.03
- kraken: funding (raw, units unverified) -0.014881769568, OI 2256.6772, OI change vs prior snapshot 0.33%
- hyperliquid: funding (raw, units unverified) 0.0000045918, OI 46562.67272, OI change vs prior snapshot -0.14%

**ETH**: price 1,437.81, 24h -1.26%, z -0.29
- kraken: funding (raw, units unverified) -0.014177954729333812, OI 25396.156, OI change vs prior snapshot -0.26%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 778398.4457999998, OI change vs prior snapshot 0.08%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.6s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.8s)
