# Data snapshot 2026-12-07 15:59 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.792 | 12-07 15:59 | **LIVE (~0 min old)** | -1.40 bp | -0.22 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.996 | 12-07 15:59 | **LIVE (~0 min old)** | -2.60 bp | -0.42 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.204 | 12-07 15:59 | **LIVE (~0 min old)** | -1.20 bp | -0.39 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.950 | 12-03 close | official value for 2026-12-03 (not live) | +4.00 bp (vs 2026-12-02) | 0.76 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.110 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.87 |  | fred:T10YIE |
| SOFR | 3.910 | 12-04 close | official value for 2026-12-04 (not live) | -2.00 bp (vs 2026-12-03) | -0.74 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.5s) |
| US dollar index (DXY) | 104.644 | 12-07 15:49 | **LIVE (~10 min old)** | -0.24 % (vs 2026-12-04) | -0.77 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.356 | 12-07 15:59 | **LIVE (~0 min old)** | -0.36 % (vs 2026-12-04) | -1.12 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.087 | 12-07 15:59 | **LIVE (~0 min old)** | +0.57 % (vs 2026-12-04) | 1.73 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,226.500 | 12-07 15:49 | **LIVE (~10 min old)** | -1.07 % (vs 2026-12-04) | -0.69 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,478.500 | 12-07 15:49 | **LIVE (~10 min old)** | -1.70 % (vs 2026-12-04) | -0.71 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,727.400 | 12-07 15:49 | **LIVE (~10 min old)** | -1.66 % (vs 2026-12-04) | -1.15 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,220.040 | 12-07 15:59 | **LIVE (~0 min old)** | -1.06 % (vs 2026-12-04) | -0.66 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,456.350 | 12-07 15:59 | **LIVE (~0 min old)** | -1.63 % (vs 2026-12-04) | -0.67 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,724.321 | 12-07 15:44 | **LIVE (~15 min old)** | -1.75 % (vs 2026-12-04) | -1.22 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 23.310 | 12-07 15:44 | **LIVE (~15 min old)** | +1.64 pts (vs 2026-12-04) | 0.49 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s) |
| WTI crude | 81.270 | 12-07 15:49 | **LIVE (~10 min old)** | -2.26 % (vs 2026-12-04) | -0.82 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.560 | 12-07 15:48 | **LIVE (~11 min old)** | -2.26 % (vs 2026-12-04) | -0.83 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,803.200 | 12-07 15:49 | **LIVE (~10 min old)** | +0.53 % (vs 2026-12-04) | 0.27 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.577 | 12-07 15:49 | **LIVE (~10 min old)** | -0.01 % (vs 2026-12-04) | -0.00 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 47,655.32, 24h 1.93%, z 0.39
- kraken: funding (raw, units unverified) 0.5502957061739742, OI 2417.2972, OI change vs prior snapshot 0.14%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 47623.2424600001, OI change vs prior snapshot -0.16%

**ETH**: price 1,456.34, 24h 0.37%, z 0.08
- kraken: funding (raw, units unverified) -0.02824192973341618, OI 26186.2, OI change vs prior snapshot -0.03%
- hyperliquid: funding (raw, units unverified) 0.0000065822, OI 752351.9474000002, OI change vs prior snapshot 0.24%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.5s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s)
