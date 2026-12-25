# Data snapshot 2026-12-25 10:07 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.855 | 12-24 14:29 | not trading now; last trade 12-24 14:29 ET | -1.00 bp | -0.18 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.028 | 12-24 14:30 | not trading now; last trade 12-24 14:30 ET | +0.00 bp | 0.00 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.173 | 12-24 14:29 | not trading now; last trade 12-24 14:29 ET | +1.00 bp | 0.41 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.860 | 12-22 close | official value for 2026-12-22 (not live) | -1.00 bp (vs 2026-12-21) | -0.23 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.170 | 12-24 close | official value for 2026-12-24 (not live) | +0.00 bp (vs 2026-12-23) | 0.00 |  | fred:T10YIE |
| SOFR | 4.190 | 12-23 close | official value for 2026-12-23 (not live) | +2.00 bp (vs 2026-12-22) | 0.40 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (8.4s) |
| US dollar index (DXY) | 106.053 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | -0.30 % (vs 2026-12-23) | -0.80 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.800 | 12-25 03:19 | not trading now; last trade 12-25 03:19 ET | -0.01 % (vs 2026-12-24) | -0.02 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.072 | 12-25 02:49 | not trading now; last trade 12-25 02:49 ET | +0.39 % (vs 2026-12-24) | 0.93 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,495.000 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.72 % (vs 2026-12-23) | 0.46 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 28,276.500 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.48 % (vs 2026-12-23) | 0.21 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,720.700 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.43 % (vs 2026-12-23) | 0.30 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,431.110 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.71 % (vs 2026-12-23) | 0.47 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 28,003.510 | 12-24 close | official value for 2026-12-24 (not live) | +0.50 % (vs 2026-12-23) | 0.23 |  | fred:NASDAQ100 |
| Russell 2000 index (cash) | 2,701.392 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.47 % (vs 2026-12-23) | 0.35 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 14.820 | 12-24 13:15 | not trading now; last trade 12-24 13:15 ET | -0.86 pts (vs 2026-12-23) | -0.31 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (4.4s) |
| WTI crude | 80.530 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | -0.93 % (vs 2026-12-23) | -0.34 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.720 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | -3.23 % (vs 2026-12-23) | -1.16 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,647.400 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +0.80 % (vs 2026-12-23) | 0.46 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.508 | 12-24 13:00 | not trading now; last trade 12-24 13:00 ET | +1.78 % (vs 2026-12-23) | 1.00 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: yahoo:2YY=F -> no prior close before the current session (13.6s)
- **US 10-year yield**: fell back after: yahoo:10Y=F -> no prior close before the current session (14.0s)
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: fell back after: yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (7.0s)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **Gold**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-10)
- **Copper**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 49,366.22, 24h 0.04%, z 0.01
- kraken: funding (raw, units unverified) 0.08448034272675, OI 2298.0087, OI change vs prior snapshot 1.26%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 49521.5718000001, OI change vs prior snapshot -0.33%

**ETH**: price 1,571.29, 24h -0.38%, z -0.10
- kraken: funding (raw, units unverified) -0.0089103060195, OI 26129.948, OI change vs prior snapshot 0.58%
- hyperliquid: funding (raw, units unverified) -0.0000023562, OI 654255.3633999999, OI change vs prior snapshot -0.62%


## Source errors

- yahoo:2YY=F -> no prior close before the current session (13.6s)
- yahoo:10Y=F -> no prior close before the current session (14.0s)
- yahoo:SR3=F -> no prior close before the current session (8.4s)
- yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (7.0s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (4.4s)
