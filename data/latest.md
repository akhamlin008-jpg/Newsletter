# Data snapshot 2026-12-07 15:41 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.798 | 12-07 15:41 | **LIVE (~0 min old)** | -0.80 bp | -0.12 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.004 | 12-07 15:40 | **LIVE (~1 min old)** | -1.80 bp | -0.29 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.206 | 12-07 15:40 | **LIVE (~1 min old)** | -1.00 bp | -0.32 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.950 | 12-03 close | official value for 2026-12-03 (not live) | +4.00 bp (vs 2026-12-02) | 0.76 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.110 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.87 |  | fred:T10YIE |
| SOFR | 3.910 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.74 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.0s) |
| US dollar index (DXY) | 104.639 | 12-07 15:31 | **LIVE (~11 min old)** | -0.25 % (vs 2026-12-04) | -0.79 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.346 | 12-07 15:41 | **LIVE (~1 min old)** | -0.37 % (vs 2026-12-04) | -1.14 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.088 | 12-07 15:41 | **LIVE (~1 min old)** | +0.58 % (vs 2026-12-04) | 1.77 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,219.500 | 12-07 15:31 | **LIVE (~11 min old)** | -1.17 % (vs 2026-12-04) | -0.75 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,440.000 | 12-07 15:31 | **LIVE (~11 min old)** | -1.85 % (vs 2026-12-04) | -0.76 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,724.700 | 12-07 15:31 | **LIVE (~11 min old)** | -1.76 % (vs 2026-12-04) | -1.21 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,217.880 | 12-07 15:41 | **LIVE (~1 min old)** | -1.09 % (vs 2026-12-04) | -0.68 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,438.705 | 12-07 15:41 | **LIVE (~1 min old)** | -1.70 % (vs 2026-12-04) | -0.69 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,723.174 | 12-07 15:26 | **LIVE (~16 min old)** | -1.79 % (vs 2026-12-04) | -1.24 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 23.550 | 12-07 15:26 | **LIVE (~16 min old)** | +1.88 pts (vs 2026-12-04) | 0.56 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.9s) |
| WTI crude | 81.340 | 12-07 15:31 | **LIVE (~11 min old)** | -2.18 % (vs 2026-12-04) | -0.78 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.630 | 12-07 15:31 | **LIVE (~11 min old)** | -2.18 % (vs 2026-12-04) | -0.80 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,801.500 | 12-07 15:32 | **LIVE (~10 min old)** | +0.48 % (vs 2026-12-04) | 0.25 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.574 | 12-07 15:32 | **LIVE (~10 min old)** | -0.06 % (vs 2026-12-04) | -0.03 |  | yahoo:HG=F (unofficial feed) |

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
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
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

**BTC**: price 47,716.01, 24h 2.06%, z 0.41
- kraken: funding (raw, units unverified) 0.5502957061739742, OI 2413.802, OI change vs prior snapshot 8.27%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 47697.56156, OI change vs prior snapshot 4.92%

**ETH**: price 1,459.77, 24h 0.61%, z 0.14
- kraken: funding (raw, units unverified) -0.02824192973341618, OI 26194.781, OI change vs prior snapshot -22.85%
- hyperliquid: funding (raw, units unverified) 0.0000056523, OI 750586.2891999993, OI change vs prior snapshot -8.08%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.9s)
