# Data snapshot 2026-11-30 15:29 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.43), dollar (max |z| 2.22)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.737 | 11-30 15:29 | **LIVE (~0 min old)** | +3.30 bp | 0.50 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.928 | 11-30 15:28 | **LIVE (~0 min old)** | -0.60 bp | -0.10 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.191 | 11-30 15:28 | **LIVE (~0 min old)** | -3.90 bp | -1.23 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.730 | 11-25 close | official value for 2026-11-25 (not live) | -6.00 bp (vs 2026-11-24) | -1.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.35 |  | fred:T10YIE |
| SOFR | 3.980 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.42 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.3s) |
| US dollar index (DXY) | 104.416 | 11-30 15:19 | **LIVE (~10 min old)** | +0.39 % (vs 2026-11-27) | 1.15 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 159.509 | 11-30 15:29 | **LIVE (~0 min old)** | +0.14 % (vs 2026-11-27) | 0.45 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.089 | 11-30 15:28 | **LIVE (~1 min old)** | -0.74 % (vs 2026-11-27) | -2.22 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.598 | 11-20 close | official value for 2026-11-20 (not live) | +0.06 % (vs 2026-11-19) | 0.23 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,360.750 | 11-30 15:19 | **LIVE (~10 min old)** | +0.72 % (vs 2026-11-27) | 0.41 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,100.500 | 11-30 15:19 | **LIVE (~10 min old)** | +1.25 % (vs 2026-11-27) | 0.47 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,755.000 | 11-30 15:19 | **LIVE (~10 min old)** | +0.02 % (vs 2026-11-27) | 0.01 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,352.210 | 11-30 15:29 | **LIVE (~0 min old)** | +0.75 % (vs 2026-11-27) | 0.42 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,064.803 | 11-30 15:29 | **LIVE (~0 min old)** | +1.27 % (vs 2026-11-27) | 0.47 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,752.254 | 11-30 15:14 | **LIVE (~15 min old)** | +0.07 % (vs 2026-11-27) | 0.04 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 22.100 | 11-30 15:14 | **LIVE (~15 min old)** | -1.71 pts (vs 2026-11-27) | -0.46 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.2s) |
| WTI crude | 82.770 | 11-30 15:19 | **LIVE (~10 min old)** | -0.37 % (vs 2026-11-27) | -0.13 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.340 | 11-30 15:16 | **LIVE (~13 min old)** | -7.44 % (vs 2026-11-27) | -2.43 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,654.200 | 11-30 15:19 | **LIVE (~10 min old)** | +0.40 % (vs 2026-11-27) | 0.19 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.554 | 11-30 15:19 | **LIVE (~10 min old)** | +0.67 % (vs 2026-11-27) | 0.30 |  | yahoo:HG=F (unofficial feed) |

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
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 57,933.67, 24h -3.70%, z -1.67
- kraken: funding (raw, units unverified) 0.59246275509225, OI 2380.1107, OI change vs prior snapshot 0.49%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 37264.58934, OI change vs prior snapshot -0.11%

**ETH**: price 1,620.65, 24h -2.57%, z -0.87
- kraken: funding (raw, units unverified) 0.013093115013332794, OI 28504.507, OI change vs prior snapshot 0.55%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 657931.5469999999, OI change vs prior snapshot 0.26%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.2s)
