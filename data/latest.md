# Data snapshot 2026-11-30 16:17 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.45), dollar (max |z| 2.35)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.758 | 11-30 16:17 | **LIVE (~0 min old)** | +5.40 bp | 0.82 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.952 | 11-30 16:16 | **LIVE (~1 min old)** | +1.80 bp | 0.31 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.194 | 11-30 16:16 | **LIVE (~1 min old)** | -3.60 bp | -1.14 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.730 | 11-25 close | official value for 2026-11-25 (not live) | -6.00 bp (vs 2026-11-24) | -1.20 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.35 |  | fred:T10YIE |
| SOFR | 3.980 | 11-27 close | official value for 2026-11-27 (not live) | +3.00 bp (vs 2026-11-25) | 1.42 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (8.4s) |
| US dollar index (DXY) | 104.440 | 11-30 16:07 | **LIVE (~11 min old)** | +0.41 % (vs 2026-11-27) | 1.22 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 159.603 | 11-30 16:17 | **LIVE (~1 min old)** | +0.20 % (vs 2026-11-27) | 0.64 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.089 | 11-30 16:17 | **LIVE (~1 min old)** | -0.78 % (vs 2026-11-27) | -2.35 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,356.250 | 11-30 16:07 | **LIVE (~11 min old)** | +0.66 % (vs 2026-11-27) | 0.37 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,082.750 | 11-30 16:07 | **LIVE (~11 min old)** | +1.19 % (vs 2026-11-27) | 0.45 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,755.400 | 11-30 16:07 | **LIVE (~11 min old)** | +0.04 % (vs 2026-11-27) | 0.02 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,344.730 | 11-30 16:00 | **LIVE (~18 min old)** | +0.65 % (vs 2026-11-27) | 0.36 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,065.432 | 11-30 16:00 | **LIVE (~18 min old)** | +1.27 % (vs 2026-11-27) | 0.47 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,751.273 | 11-30 16:00 | **LIVE (~18 min old)** | +0.04 % (vs 2026-11-27) | 0.02 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 22.120 | 11-30 16:01 | **LIVE (~17 min old)** | -1.69 pts (vs 2026-11-27) | -0.46 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.8s) |
| WTI crude | 82.700 | 11-30 16:07 | **LIVE (~11 min old)** | -0.46 % (vs 2026-11-27) | -0.16 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.260 | 11-30 16:07 | **LIVE (~11 min old)** | -7.52 % (vs 2026-11-27) | -2.45 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,652.400 | 11-30 16:07 | **LIVE (~11 min old)** | +0.35 % (vs 2026-11-27) | 0.17 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.552 | 11-30 16:07 | **LIVE (~11 min old)** | +0.63 % (vs 2026-11-27) | 0.28 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 58,631.94, 24h -1.34%, z -0.61
- kraken: funding (raw, units unverified) 1.1741292086012693, OI 2425.8316, OI change vs prior snapshot 1.92%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 37893.387, OI change vs prior snapshot 1.69%

**ETH**: price 1,636.62, 24h -0.27%, z -0.09
- kraken: funding (raw, units unverified) 0.028592440181333875, OI 29110.721, OI change vs prior snapshot 2.13%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 669957.4064, OI change vs prior snapshot 1.83%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (8.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.8s)
