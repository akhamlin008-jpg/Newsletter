# Data snapshot 2026-12-01 23:17 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.38), rates (max |z| 2.1)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.847 | 12-01 23:15 | **LIVE (~2 min old)** | +1.40 bp | 0.21 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.070 | 12-01 23:17 | **LIVE (~0 min old)** | +1.60 bp | 0.27 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.223 | 12-01 23:15 | **LIVE (~2 min old)** | +0.20 bp | 0.06 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.780 | 11-30 close | official value for 2026-11-30 (not live) | -1.00 bp (vs 2026-11-27) | -0.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 11-30 close | official value for 2026-11-30 (not live) | +0.00 bp (vs 2026-11-27) | 0.00 |  | fred:T10YIE |
| SOFR | 4.030 | 11-30 close | official value for 2026-11-30 (not live) | +5.00 bp (vs 2026-11-27) | 2.10 | **YES** | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | 4.305 | 12-01 23:06 | **LIVE (~12 min old)** | +0.00 bp (vs 2026-12-01) | n/a |  | yahoo:SR3=F (unofficial feed) |
| US dollar index (DXY) | 104.728 | 12-01 23:07 | **LIVE (~11 min old)** | +0.32 % (vs 2026-11-30) | 0.95 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.742 | 12-01 23:17 | **LIVE (~1 min old)** | +0.74 % (vs 2026-11-30) | 2.38 | **YES** | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.086 | 12-01 23:17 | **LIVE (~1 min old)** | -0.67 % (vs 2026-11-30) | -2.00 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,393.000 | 12-01 23:07 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,366.500 | 12-01 23:07 | **LIVE (~11 min old)** | -0.01 % (vs 2026-12-01) | -0.00 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,766.500 | 12-01 23:07 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,404.200 | 12-01 16:00 | not trading now; last trade 12-01 16:00 ET | +0.81 % (vs 2026-11-30) | 0.47 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,523.768 | 12-01 16:00 | not trading now; last trade 12-01 16:00 ET | +1.69 % (vs 2026-11-30) | 0.65 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,766.056 | 12-01 16:00 | not trading now; last trade 12-01 16:00 ET | +0.54 % (vs 2026-11-30) | 0.33 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 19.260 | 12-01 16:15 | not trading now; last trade 12-01 16:15 ET | -2.70 pts (vs 2026-11-30) | -0.75 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s) |
| WTI crude | 86.720 | 12-01 23:07 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 92.450 | 12-01 23:01 | **LIVE (~17 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,618.300 | 12-01 23:07 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.604 | 12-01 23:07 | **LIVE (~11 min old)** | +0.00 % (vs 2026-12-01) | 0.00 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 59,958.26, 24h -0.85%, z -0.37
- kraken: funding (raw, units unverified) 0.61584321444075, OI 2179.6863, OI change vs prior snapshot -10.15%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 34968.488, OI change vs prior snapshot -7.72%

**ETH**: price 1,669.67, 24h -1.67%, z -0.60
- kraken: funding (raw, units unverified) -0.003045492450000554, OI 30393.944, OI change vs prior snapshot 4.41%
- hyperliquid: funding (raw, units unverified) 0.0000098076, OI 615683.1984000005, OI change vs prior snapshot -8.10%


## Source errors

- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s)
