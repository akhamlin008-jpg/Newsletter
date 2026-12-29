# Data snapshot 2026-12-29 11:28 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.866 | 12-29 11:26 | **LIVE (~1 min old)** | +0.10 bp | 0.02 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.060 | 12-29 11:26 | **LIVE (~1 min old)** | +2.40 bp | 0.47 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.194 | 12-29 11:26 | **LIVE (~1 min old)** | +2.30 bp | 0.97 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-24 close | official value for 2026-12-24 (not live) | +1.00 bp (vs 2026-12-23) | 0.25 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:T10YIE |
| SOFR | 4.220 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.0s) |
| US dollar index (DXY) | 106.547 | 12-29 11:18 | **LIVE (~10 min old)** | +0.14 % (vs 2026-12-28) | 0.38 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.635 | 12-29 11:28 | **LIVE (~0 min old)** | +0.45 % (vs 2026-12-28) | 1.80 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.066 | 12-29 11:27 | **LIVE (~1 min old)** | -0.39 % (vs 2026-12-28) | -0.97 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,458.000 | 12-29 11:18 | **LIVE (~10 min old)** | -0.30 % (vs 2026-12-28) | -0.20 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,137.500 | 12-29 11:18 | **LIVE (~10 min old)** | -0.17 % (vs 2026-12-28) | -0.08 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,704.000 | 12-29 11:18 | **LIVE (~10 min old)** | -0.29 % (vs 2026-12-28) | -0.22 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,397.600 | 12-29 11:28 | **LIVE (~0 min old)** | -0.29 % (vs 2026-12-28) | -0.20 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,865.832 | 12-29 11:28 | **LIVE (~0 min old)** | -0.21 % (vs 2026-12-28) | -0.10 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,686.904 | 12-29 11:13 | **LIVE (~15 min old)** | -0.20 % (vs 2026-12-28) | -0.15 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.690 | 12-29 11:13 | **LIVE (~15 min old)** | +0.26 pts (vs 2026-12-28) | 0.10 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s) |
| WTI crude | 79.760 | 12-29 11:18 | **LIVE (~10 min old)** | -0.16 % (vs 2026-12-28) | -0.06 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.990 | 12-29 11:18 | **LIVE (~10 min old)** | -2.40 % (vs 2026-12-28) | -0.91 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,575.100 | 12-29 11:18 | **LIVE (~10 min old)** | -0.78 % (vs 2026-12-28) | -0.47 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.447 | 12-29 11:18 | **LIVE (~10 min old)** | +0.97 % (vs 2026-12-28) | 0.57 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 48,117.58, 24h -0.98%, z -0.27
- kraken: funding (raw, units unverified) -0.4371387446183494, OI 2792.9209, OI change vs prior snapshot -0.24%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 54749.5534800001, OI change vs prior snapshot -0.77%

**ETH**: price 1,541.76, 24h -0.28%, z -0.08
- kraken: funding (raw, units unverified) 0.009574863528832819, OI 24917.57, OI change vs prior snapshot 0.63%
- hyperliquid: funding (raw, units unverified) 0.0000100607, OI 674532.2054000001, OI change vs prior snapshot 0.24%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (6.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.7s)
