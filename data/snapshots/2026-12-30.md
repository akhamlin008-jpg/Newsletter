# Data snapshot 2026-12-30 09:59 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.856 | 12-30 09:59 | **LIVE (~0 min old)** | -0.80 bp | -0.16 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.062 | 12-30 09:59 | **LIVE (~0 min old)** | -0.20 bp | -0.04 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.206 | 12-30 09:59 | **LIVE (~0 min old)** | +0.60 bp | 0.25 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.870 | 12-28 close | official value for 2026-12-28 (not live) | +0.00 bp (vs 2026-12-24) | 0.00 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.180 | 12-29 close | official value for 2026-12-29 (not live) | +1.00 bp (vs 2026-12-28) | 0.50 |  | fred:T10YIE |
| SOFR | 4.210 | 12-29 close | official value for 2026-12-29 (not live) | -1.00 bp (vs 2026-12-28) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.4s) |
| US dollar index (DXY) | 106.831 | 12-30 09:49 | **LIVE (~10 min old)** | +0.02 % (vs 2026-12-29) | 0.05 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.274 | 12-30 09:59 | **LIVE (~0 min old)** | -0.19 % (vs 2026-12-29) | -0.72 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.062 | 12-30 09:58 | **LIVE (~1 min old)** | -0.53 % (vs 2026-12-29) | -1.34 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,458.000 | 12-30 09:49 | **LIVE (~10 min old)** | +0.04 % (vs 2026-12-29) | 0.03 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,130.500 | 12-30 09:49 | **LIVE (~10 min old)** | +0.39 % (vs 2026-12-29) | 0.19 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,697.400 | 12-30 09:49 | **LIVE (~10 min old)** | -0.28 % (vs 2026-12-29) | -0.21 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,393.160 | 12-30 09:59 | **LIVE (~0 min old)** | -0.00 % (vs 2026-12-29) | -0.00 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,849.094 | 12-30 09:59 | **LIVE (~0 min old)** | +0.34 % (vs 2026-12-29) | 0.17 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,679.708 | 12-30 09:44 | **LIVE (~15 min old)** | -0.25 % (vs 2026-12-29) | -0.20 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 15.540 | 12-30 09:44 | **LIVE (~15 min old)** | -0.01 pts (vs 2026-12-29) | -0.00 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.1s) |
| WTI crude | 76.790 | 12-30 close | prior close 2026-12-30 (not live) | -2.71 % (vs 2026-12-29) | -1.08 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 84.940 | 12-30 09:49 | **LIVE (~10 min old)** | -4.96 % (vs 2026-12-29) | -1.94 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,559.600 | 12-30 09:49 | **LIVE (~10 min old)** | -0.13 % (vs 2026-12-29) | -0.08 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.519 | 12-30 09:49 | **LIVE (~10 min old)** | +2.61 % (vs 2026-12-29) | 1.58 |  | yahoo:HG=F (unofficial feed) |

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
- **WTI crude**: no intraday data (YFPricesMissingError: $CL=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 49,126.45, 24h 1.67%, z 0.47
- kraken: funding (raw, units unverified) 0.693305363400933, OI 2684.3299, OI change vs prior snapshot -2.88%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 54185.22286, OI change vs prior snapshot -2.36%

**ETH**: price 1,584.93, 24h 2.26%, z 0.69
- kraken: funding (raw, units unverified) 0.017081132233250525, OI 23267.018, OI change vs prior snapshot -8.20%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 644692.0904000003, OI change vs prior snapshot -2.63%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (6.1s)
