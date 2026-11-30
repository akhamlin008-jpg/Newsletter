# Data snapshot 2026-11-30 15:08 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.5), dollar (max |z| 2.19)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.737 | 11-30 15:06 | **LIVE (~2 min old)** | +3.30 bp | 0.50 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.932 | 11-30 15:08 | **LIVE (~0 min old)** | -0.20 bp | -0.03 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.195 | 11-30 15:06 | **LIVE (~2 min old)** | -3.50 bp | -1.11 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.730 | 11-25 close | official value for 2026-11-25 (not live) | -6.00 bp (vs 2026-11-24) | -1.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.35 |  | fred:T10YIE |
| SOFR | 3.980 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.42 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.6s) |
| US dollar index (DXY) | 104.398 | 11-30 14:58 | **LIVE (~11 min old)** | +0.37 % (vs 2026-11-27) | 1.10 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 159.519 | 11-30 15:08 | **LIVE (~1 min old)** | +0.15 % (vs 2026-11-27) | 0.47 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.089 | 11-30 15:07 | **LIVE (~2 min old)** | -0.73 % (vs 2026-11-27) | -2.19 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.598 | 11-20 close | official value for 2026-11-20 (not live) | +0.06 % (vs 2026-11-19) | 0.23 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,356.750 | 11-30 14:58 | **LIVE (~11 min old)** | +0.66 % (vs 2026-11-27) | 0.38 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,117.000 | 11-30 14:58 | **LIVE (~11 min old)** | +1.32 % (vs 2026-11-27) | 0.50 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,752.400 | 11-30 14:58 | **LIVE (~11 min old)** | -0.07 % (vs 2026-11-27) | -0.04 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,344.780 | 11-30 15:08 | **LIVE (~1 min old)** | +0.65 % (vs 2026-11-27) | 0.36 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,040.621 | 11-30 15:08 | **LIVE (~1 min old)** | +1.18 % (vs 2026-11-27) | 0.44 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,749.739 | 11-30 14:53 | **LIVE (~16 min old)** | -0.02 % (vs 2026-11-27) | -0.01 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 22.030 | 11-30 14:53 | **LIVE (~16 min old)** | -1.78 pts (vs 2026-11-27) | -0.48 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.7s) |
| WTI crude | 82.540 | 11-30 14:58 | **LIVE (~11 min old)** | -0.65 % (vs 2026-11-27) | -0.23 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.130 | 11-30 14:57 | **LIVE (~12 min old)** | -7.66 % (vs 2026-11-27) | -2.50 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,657.000 | 11-30 14:58 | **LIVE (~11 min old)** | +0.48 % (vs 2026-11-27) | 0.23 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.556 | 11-30 14:58 | **LIVE (~11 min old)** | +0.72 % (vs 2026-11-27) | 0.32 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 57,972.48, 24h -3.64%, z -1.64
- kraken: funding (raw, units unverified) 0.59246275509225, OI 2368.577, OI change vs prior snapshot 14.91%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 37305.0242999999, OI change vs prior snapshot 4.63%

**ETH**: price 1,621.12, 24h -2.54%, z -0.86
- kraken: funding (raw, units unverified) 0.013093115013332794, OI 28349.262, OI change vs prior snapshot -16.56%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 656227.7689999993, OI change vs prior snapshot 9.12%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.6s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.7s)
