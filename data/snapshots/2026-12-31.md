# Data snapshot 2026-12-31 10:13 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 6.49), rates (max |z| 2.38)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.933 | 12-31 10:13 | **LIVE (~0 min old)** | +9.40 bp | 1.93 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.171 | 12-31 10:13 | **LIVE (~0 min old)** | +11.50 bp | 2.38 | **YES** | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.238 | 12-31 10:13 | **LIVE (~0 min old)** | +2.10 bp | 0.89 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.890 | 12-29 close | official value for 2026-12-29 (not live) | +2.00 bp (vs 2026-12-28) | 0.52 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-30 close | official value for 2026-12-30 (not live) | -2.00 bp (vs 2026-12-29) | -1.03 |  | fred:T10YIE |
| SOFR | 4.200 | 12-30 close | official value for 2026-12-30 (not live) | -1.00 bp (vs 2026-12-29) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> fewer than 2 observations (5.7s) |
| US dollar index (DXY) | 107.134 | 12-31 10:03 | **LIVE (~10 min old)** | +0.13 % (vs 2026-12-30) | 0.35 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.759 | 12-31 10:13 | **LIVE (~0 min old)** | +0.01 % (vs 2026-12-30) | 0.06 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.058 | 12-31 10:12 | **LIVE (~1 min old)** | -0.43 % (vs 2026-12-30) | -1.09 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,364.750 | 12-31 close | prior close 2026-12-31 (not live) | -0.36 % (vs 2026-12-30) | -0.26 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,700.750 | 12-31 close | prior close 2026-12-31 (not live) | -0.43 % (vs 2026-12-30) | -0.21 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,652.000 | 12-31 close | prior close 2026-12-31 (not live) | -0.43 % (vs 2026-12-30) | -0.33 |  | yahoo:RTY=F (unofficial feed) **possible roll** |
| S&P 500 index (cash) | 7,297.960 | 12-31 10:13 | **LIVE (~0 min old)** | -0.46 % (vs 2026-12-30) | -0.33 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,407.367 | 12-31 10:13 | **LIVE (~0 min old)** | -0.54 % (vs 2026-12-30) | -0.28 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,621.291 | 12-31 09:58 | **LIVE (~15 min old)** | -0.90 % (vs 2026-12-30) | -0.72 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.570 | 12-31 09:58 | **LIVE (~15 min old)** | +0.75 pts (vs 2026-12-30) | 0.30 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (21.7s) |
| WTI crude | 80.390 | 12-31 close | prior close 2026-12-31 (not live) | +5.28 % (vs 2026-12-30) | 2.06 | **YES** | yahoo:CL=F (unofficial feed) |
| Brent crude | 88.990 | 12-31 close | prior close 2026-12-31 (not live) | +2.25 % (vs 2026-12-30) | 0.88 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,583.600 | 12-31 close | prior close 2026-12-31 (not live) | +1.42 % (vs 2026-12-30) | 0.89 |  | yahoo:GC=F (unofficial feed) |
| Copper | 6.005 | 12-31 close | prior close 2026-12-31 (not live) | +10.53 % (vs 2026-12-30) | 6.49 | **YES** | yahoo:HG=F (unofficial feed) |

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
- **Russell 2000 futures (RTY)**: no intraday data (YFPricesMissingError: $RTY=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: POSSIBLE ROLL on latest change; flag suppressed (possible rolls in recent history: 2026-12-18, 2026-12-21, 2026-12-31)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: no intraday data (YFPricesMissingError: $CL=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Brent crude**: no intraday data (YFPricesMissingError: $BZ=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Gold**: no intraday data (YFPricesMissingError: $GC=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok
- **Copper**: no intraday data (YFPricesMissingError: $HG=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok

## Crypto

**BTC**: price 50,467.73, 24h 3.35%, z 0.94
- kraken: funding (raw, units unverified) 0.1733463865065, OI 2393.7725, OI change vs prior snapshot -10.32%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 54909.50974, OI change vs prior snapshot 3.31%

**ETH**: price 1,629.04, 24h 3.37%, z 1.02
- kraken: funding (raw, units unverified) -0.00705791605725, OI 19104.994, OI change vs prior snapshot -17.65%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 657569.7630000003, OI change vs prior snapshot 1.71%


## Source errors

- yahoo:SR3=F -> fewer than 2 observations (5.7s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (21.7s)
