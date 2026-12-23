# Data snapshot 2026-12-23 12:25 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 2.0)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.857 | 12-23 12:22 | **LIVE (~3 min old)** | +1.40 bp | 0.25 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.028 | 12-23 12:25 | **LIVE (~0 min old)** | +1.70 bp | 0.31 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.171 | 12-23 12:22 | **LIVE (~3 min old)** | +0.30 bp | 0.12 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-21 close | official value for 2026-12-21 (not live) | +3.00 bp (vs 2026-12-18) | 0.68 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-22 close | official value for 2026-12-22 (not live) | +1.00 bp (vs 2026-12-21) | 0.45 |  | fred:T10YIE |
| SOFR | 4.170 | 12-22 close | official value for 2026-12-22 (not live) | +0.00 bp (vs 2026-12-21) | 0.00 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (7.5s) |
| US dollar index (DXY) | 106.379 | 12-23 12:15 | **LIVE (~11 min old)** | +0.21 % (vs 2026-12-21) | 0.52 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.835 | 12-23 12:26 | **LIVE (~0 min old)** | +0.09 % (vs 2026-12-22) | 0.33 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.067 | 12-23 12:25 | **LIVE (~1 min old)** | -0.30 % (vs 2026-12-22) | -0.69 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,400.000 | 12-23 12:16 | **LIVE (~10 min old)** | +0.22 % (vs 2026-12-22) | 0.14 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,937.750 | 12-23 12:16 | **LIVE (~10 min old)** | +0.44 % (vs 2026-12-22) | 0.19 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,693.500 | 12-23 12:16 | **LIVE (~10 min old)** | -0.12 % (vs 2026-12-22) | -0.08 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,337.570 | 12-23 12:26 | **LIVE (~0 min old)** | -0.16 % (vs 2026-12-21) | -0.10 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,669.184 | 12-23 12:26 | **LIVE (~0 min old)** | -0.82 % (vs 2026-12-21) | -0.36 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,672.371 | 12-23 12:11 | **LIVE (~15 min old)** | -0.86 % (vs 2026-12-21) | -0.61 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 16.320 | 12-23 12:11 | **LIVE (~15 min old)** | -0.68 pts (vs 2026-12-21) | -0.23 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.0s) |
| WTI crude | 81.530 | 12-23 12:16 | **LIVE (~10 min old)** | -3.33 % (vs 2026-12-22) | -1.26 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.740 | 12-23 12:16 | **LIVE (~10 min old)** | -5.50 % (vs 2026-12-22) | -2.00 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,614.300 | 12-23 12:16 | **LIVE (~10 min old)** | +0.19 % (vs 2026-12-22) | 0.11 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.460 | 12-23 12:16 | **LIVE (~10 min old)** | +1.32 % (vs 2026-12-22) | 0.72 |  | yahoo:HG=F (unofficial feed) |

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
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 46,937.62, 24h 4.30%, z 1.05
- kraken: funding (raw, units unverified) 0.5635698573288178, OI 2339.2916, OI change vs prior snapshot 1.48%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 48669.5908, OI change vs prior snapshot 1.02%

**ETH**: price 1,507.25, 24h 3.21%, z 0.82
- kraken: funding (raw, units unverified) 0.004496986646, OI 23950.989, OI change vs prior snapshot -3.17%
- hyperliquid: funding (raw, units unverified) 0.0000096123, OI 657707.2782000001, OI change vs prior snapshot 0.57%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (7.5s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.0s)
