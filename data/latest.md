# Data snapshot 2026-12-28 12:39 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** dollar (max |z| 2.07)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.871 | 12-28 12:38 | **LIVE (~0 min old)** | +1.30 bp | 0.24 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.040 | 12-28 12:38 | **LIVE (~1 min old)** | +0.80 bp | 0.15 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.169 | 12-28 12:38 | **LIVE (~0 min old)** | -0.50 bp | -0.20 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-24 close | official value for 2026-12-24 (not live) | +0.00 bp (vs 2026-12-23) | 0.00 |  | fred:T10YIE |
| SOFR | 4.220 | 12-24 close | official value for 2026-12-24 (not live) | +3.00 bp (vs 2026-12-23) | 0.61 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.4s) |
| US dollar index (DXY) | 106.463 | 12-28 12:29 | **LIVE (~10 min old)** | +0.38 % (vs 2026-12-24) | 1.03 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.668 | 12-28 12:39 | **LIVE (~0 min old)** | +0.53 % (vs 2026-12-24) | 2.07 | **YES** | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-28 12:38 | **LIVE (~1 min old)** | -0.04 % (vs 2026-12-24) | -0.10 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,468.250 | 12-28 12:29 | **LIVE (~10 min old)** | -0.35 % (vs 2026-12-24) | -0.23 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,070.750 | 12-28 12:29 | **LIVE (~10 min old)** | -0.71 % (vs 2026-12-24) | -0.33 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,714.300 | 12-28 12:29 | **LIVE (~10 min old)** | -0.19 % (vs 2026-12-24) | -0.14 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,403.920 | 12-28 12:39 | **LIVE (~0 min old)** | -0.36 % (vs 2026-12-24) | -0.25 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,797.881 | 12-28 12:39 | **LIVE (~0 min old)** | -0.73 % (vs 2026-12-24) | -0.35 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,693.597 | 12-28 12:24 | **LIVE (~15 min old)** | -0.29 % (vs 2026-12-24) | -0.22 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.920 | 12-28 12:24 | **LIVE (~15 min old)** | +1.10 pts (vs 2026-12-24) | 0.40 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s) |
| WTI crude | 79.590 | 12-28 12:29 | **LIVE (~10 min old)** | -1.66 % (vs 2026-12-24) | -0.63 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.620 | 12-28 12:29 | **LIVE (~10 min old)** | -3.50 % (vs 2026-12-24) | -1.29 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,603.800 | 12-28 12:29 | **LIVE (~10 min old)** | -1.18 % (vs 2026-12-24) | -0.70 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.460 | 12-28 12:29 | **LIVE (~10 min old)** | +0.09 % (vs 2026-12-24) | 0.05 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 48,557.22, 24h -3.15%, z -0.85
- kraken: funding (raw, units unverified) -0.1223680798355, OI 2764.5628, OI change vs prior snapshot 20.55%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 51147.7560799999, OI change vs prior snapshot 3.92%

**ETH**: price 1,542.96, 24h -4.07%, z -1.19
- kraken: funding (raw, units unverified) 0.003102516546666151, OI 27266.673, OI change vs prior snapshot 4.57%
- hyperliquid: funding (raw, units unverified) 0.0000072972, OI 666742.0150000002, OI change vs prior snapshot 1.92%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.8s)
