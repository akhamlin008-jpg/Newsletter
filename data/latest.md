# Data snapshot 2026-12-24 09:46 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.862 | 12-24 09:45 | **LIVE (~1 min old)** | -0.30 bp | -0.05 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.028 | 12-24 09:46 | **LIVE (~0 min old)** | +0.00 bp | 0.00 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.166 | 12-24 09:45 | **LIVE (~1 min old)** | +0.30 bp | 0.12 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-23 close | official value for 2026-12-23 (not live) | +1.00 bp (vs 2026-12-22) | 0.46 |  | fred:T10YIE |
| SOFR | 4.190 | 12-23 close | official value for 2026-12-23 (not live) | +2.00 bp (vs 2026-12-22) | 0.40 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (8.2s) |
| US dollar index (DXY) | 106.075 | 12-24 09:36 | **LIVE (~11 min old)** | -0.28 % (vs 2026-12-23) | -0.74 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.906 | 12-24 09:46 | **LIVE (~1 min old)** | +0.18 % (vs 2026-12-23) | 0.70 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-24 09:46 | **LIVE (~1 min old)** | +0.04 % (vs 2026-12-23) | 0.11 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,471.000 | 12-24 09:36 | **LIVE (~11 min old)** | +0.40 % (vs 2026-12-23) | 0.26 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,285.500 | 12-24 09:36 | **LIVE (~11 min old)** | +0.51 % (vs 2026-12-23) | 0.23 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,715.700 | 12-24 09:36 | **LIVE (~11 min old)** | +0.24 % (vs 2026-12-23) | 0.17 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,412.920 | 12-24 09:46 | **LIVE (~1 min old)** | +0.47 % (vs 2026-12-23) | 0.31 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 28,033.326 | 12-24 09:46 | **LIVE (~1 min old)** | +0.60 % (vs 2026-12-23) | 0.28 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,693.450 | 12-24 09:31 | **LIVE (~16 min old)** | +0.17 % (vs 2026-12-23) | 0.13 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.350 | 12-24 09:32 | **LIVE (~15 min old)** | -0.33 pts (vs 2026-12-23) | -0.12 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.7s) |
| WTI crude | 80.670 | 12-24 09:37 | **LIVE (~10 min old)** | -0.76 % (vs 2026-12-23) | -0.28 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.830 | 12-24 09:36 | **LIVE (~11 min old)** | -3.11 % (vs 2026-12-23) | -1.11 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,648.100 | 12-24 09:37 | **LIVE (~10 min old)** | +0.82 % (vs 2026-12-23) | 0.47 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.527 | 12-24 09:37 | **LIVE (~10 min old)** | +2.15 % (vs 2026-12-23) | 1.21 |  | yahoo:HG=F (unofficial feed) |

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
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 48,582.34, 24h 4.41%, z 1.10
- kraken: funding (raw, units unverified) 0.9403396090545, OI 2390.8724, OI change vs prior snapshot 2.20%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49232.7600800001, OI change vs prior snapshot 1.16%

**ETH**: price 1,568.10, 24h 4.98%, z 1.31
- kraken: funding (raw, units unverified) 0.007948493943750521, OI 24057.464, OI change vs prior snapshot 0.44%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 676321.2334000003, OI change vs prior snapshot 2.83%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (8.2s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.7s)
