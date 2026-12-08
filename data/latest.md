# Data snapshot 2026-12-08 14:27 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.819 | 12-08 14:26 | **LIVE (~1 min old)** | +2.30 bp | 0.36 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.004 | 12-08 14:25 | **LIVE (~2 min old)** | +0.00 bp | 0.00 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.185 | 12-08 14:25 | **LIVE (~2 min old)** | -2.30 bp | -0.77 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.900 | 12-04 close | official value for 2026-12-04 (not live) | -5.00 bp (vs 2026-12-03) | -0.96 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.120 | 12-07 close | official value for 2026-12-07 (not live) | +1.00 bp (vs 2026-12-04) | 0.44 |  | fred:T10YIE |
| SOFR | 3.910 | 12-07 close | official value for 2026-12-07 (not live) | +0.00 bp (vs 2026-12-04) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.8s) |
| US dollar index (DXY) | 104.732 | 12-08 14:17 | **LIVE (~11 min old)** | +0.09 % (vs 2026-12-07) | 0.28 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.783 | 12-08 14:27 | **LIVE (~1 min old)** | +0.03 % (vs 2026-12-07) | 0.09 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.087 | 12-08 14:27 | **LIVE (~1 min old)** | +0.43 % (vs 2026-12-07) | 1.36 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 124.589 | 12-04 close | official value for 2026-12-04 (not live) | -0.02 % (vs 2026-12-03) | -0.09 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,266.250 | 12-08 14:17 | **LIVE (~11 min old)** | +0.48 % (vs 2026-12-07) | 0.31 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,725.250 | 12-08 14:17 | **LIVE (~11 min old)** | +0.89 % (vs 2026-12-07) | 0.37 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,720.500 | 12-08 14:17 | **LIVE (~11 min old)** | -0.32 % (vs 2026-12-07) | -0.22 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,255.900 | 12-08 14:27 | **LIVE (~1 min old)** | +0.46 % (vs 2026-12-07) | 0.30 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,679.680 | 12-08 14:27 | **LIVE (~1 min old)** | +0.85 % (vs 2026-12-07) | 0.35 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,716.796 | 12-08 14:12 | **LIVE (~16 min old)** | -0.31 % (vs 2026-12-07) | -0.21 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 21.620 | 12-08 14:12 | **LIVE (~16 min old)** | -1.64 pts (vs 2026-12-07) | -0.50 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.9s) |
| WTI crude | 82.100 | 12-08 14:17 | **LIVE (~11 min old)** | +0.63 % (vs 2026-12-07) | 0.23 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.670 | 12-08 14:17 | **LIVE (~11 min old)** | +0.87 % (vs 2026-12-07) | 0.32 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,793.800 | 12-08 14:17 | **LIVE (~11 min old)** | +0.24 % (vs 2026-12-07) | 0.13 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.589 | 12-08 14:17 | **LIVE (~11 min old)** | +2.19 % (vs 2026-12-07) | 1.10 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 47,493.14, 24h -0.31%, z -0.06
- kraken: funding (raw, units unverified) 0.29138891663698413, OI 2243.9782, OI change vs prior snapshot -7.08%
- hyperliquid: funding (raw, units unverified) 0.0000031665, OI 46683.3220400001, OI change vs prior snapshot -0.54%

**ETH**: price 1,438.08, 24h -1.10%, z -0.26
- kraken: funding (raw, units unverified) -0.004972409985832854, OI 25391.981, OI change vs prior snapshot -3.19%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 778509.2707999994, OI change vs prior snapshot 4.08%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.8s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.9s)
