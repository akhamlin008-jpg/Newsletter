# Data snapshot 2026-12-31 10:41 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 7.5), rates (max |z| 2.5)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.950 | 12-31 10:41 | **LIVE (~0 min old)** | +11.10 bp | 2.28 | **YES** | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.177 | 12-31 10:41 | **LIVE (~1 min old)** | +12.10 bp | 2.50 | **YES** | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.227 | 12-31 10:41 | **LIVE (~0 min old)** | +1.00 bp | 0.43 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.890 | 12-29 close | official value for 2026-12-29 (not live) | +2.00 bp (vs 2026-12-28) | 0.52 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-30 close | official value for 2026-12-30 (not live) | -2.00 bp (vs 2026-12-29) | -1.03 |  | fred:T10YIE |
| SOFR | 4.200 | 12-30 close | official value for 2026-12-30 (not live) | -1.00 bp (vs 2026-12-29) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> fewer than 2 observations (5.7s) |
| US dollar index (DXY) | 107.183 | 12-31 10:31 | **LIVE (~11 min old)** | +0.17 % (vs 2026-12-30) | 0.48 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.763 | 12-31 10:41 | **LIVE (~1 min old)** | +0.02 % (vs 2026-12-30) | 0.06 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.058 | 12-31 10:41 | **LIVE (~1 min old)** | -0.51 % (vs 2026-12-30) | -1.27 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,350.250 | 12-31 close | prior close 2026-12-31 (not live) | -0.56 % (vs 2026-12-30) | -0.40 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,639.000 | 12-31 close | prior close 2026-12-31 (not live) | -0.65 % (vs 2026-12-30) | -0.32 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,638.400 | 12-31 close | prior close 2026-12-31 (not live) | -0.94 % (vs 2026-12-30) | -0.71 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,263.230 | 12-31 10:41 | **LIVE (~1 min old)** | -0.93 % (vs 2026-12-30) | -0.68 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,225.527 | 12-31 10:41 | **LIVE (~1 min old)** | -1.20 % (vs 2026-12-30) | -0.62 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,621.130 | 12-31 10:26 | **LIVE (~16 min old)** | -0.91 % (vs 2026-12-30) | -0.72 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.990 | 12-31 10:26 | **LIVE (~16 min old)** | +1.17 pts (vs 2026-12-30) | 0.46 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.6s) |
| WTI crude | 81.270 | 12-31 close | prior close 2026-12-31 (not live) | +6.43 % (vs 2026-12-30) | 2.51 | **YES** | yahoo:CL=F (unofficial feed) |
| Brent crude | 89.880 | 12-31 close | prior close 2026-12-31 (not live) | +3.27 % (vs 2026-12-30) | 1.28 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,603.200 | 12-31 close | prior close 2026-12-31 (not live) | +1.97 % (vs 2026-12-30) | 1.24 |  | yahoo:GC=F (unofficial feed) |
| Copper | 6.093 | 12-31 close | prior close 2026-12-31 (not live) | +12.16 % (vs 2026-12-30) | 7.50 | **YES** | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: no intraday data (YFPricesMissingError: $ES=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: latest change not checkable (reference has no close for that date yet) (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: no intraday data (YFPricesMissingError: $NQ=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: latest change not checkable (reference has no close for that date yet) (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: no intraday data (YFPricesMissingError: $RTY=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: no intraday data (YFPricesMissingError: $CL=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Brent crude**: no intraday data (YFPricesMissingError: $BZ=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Gold**: no intraday data (YFPricesMissingError: $GC=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok
- **Copper**: no intraday data (YFPricesMissingError: $HG=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok

## Crypto

**BTC**: price 50,095.09, 24h 2.58%, z 0.73
- kraken: funding (raw, units unverified) 0.1733463865065, OI 2394.3122, OI change vs prior snapshot 0.02%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 55166.37844, OI change vs prior snapshot 0.47%

**ETH**: price 1,618.74, 24h 2.72%, z 0.82
- kraken: funding (raw, units unverified) -0.00705791605725, OI 19598.975, OI change vs prior snapshot 2.59%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 657232.2482000004, OI change vs prior snapshot -0.05%


## Source errors

- yahoo:SR3=F -> fewer than 2 observations (5.7s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.6s)
