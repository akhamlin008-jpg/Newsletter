# Data snapshot 2027-01-01 11:00 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 6.23), rates (max |z| 3.22)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.983 | 12-31 14:30 | not trading now; last trade 12-31 14:30 ET | +14.40 bp | 3.03 | **YES** | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.200 | 12-31 14:59 | not trading now; last trade 12-31 14:59 ET | +14.40 bp (vs 2026-12-30) | 3.22 | **YES** | yahoo:^TNX (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.217 | 12-31 14:30 | not trading now; last trade 12-31 14:30 ET | +0.00 bp | 0.00 |  | calc: yahoo:^TNX minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.900 | 12-30 close | official value for 2026-12-30 (not live) | +1.00 bp (vs 2026-12-29) | 0.27 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.200 | 12-31 close | official value for 2026-12-31 (not live) | +4.00 bp (vs 2026-12-30) | 2.06 | **YES** | fred:T10YIE |
| SOFR | 4.200 | 12-30 close | official value for 2026-12-30 (not live) | -1.00 bp (vs 2026-12-29) | -0.22 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> fewer than 2 observations (6.9s) |
| US dollar index (DXY) | 107.447 | 12-31 18:00 | not trading now; last trade 12-31 18:00 ET | +0.42 % (vs 2026-12-30) | 1.16 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 162.550 | 01-01 10:56 | **LIVE (~5 min old)** | +0.08 % (vs 2026-12-31) | 0.30 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.055 | 12-31 23:29 | not trading now; last trade 12-31 23:29 ET | -0.73 % (vs 2026-12-30) | -1.82 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.375 | 12-24 close | official value for 2026-12-24 (not live) | -0.27 % (vs 2026-12-23) | -1.19 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,315.500 | 12-31 close | prior close 2026-12-31 (not live) | -1.03 % (vs 2026-12-30) | -0.74 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,493.250 | 12-31 close | prior close 2026-12-31 (not live) | -1.17 % (vs 2026-12-30) | -0.59 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,636.000 | 12-31 close | prior close 2026-12-31 (not live) | -1.03 % (vs 2026-12-30) | -0.78 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,265.610 | 12-31 16:00 | not trading now; last trade 12-31 16:00 ET | -0.90 % (vs 2026-12-30) | -0.66 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,264.361 | 12-31 16:00 | not trading now; last trade 12-31 16:00 ET | -1.06 % (vs 2026-12-30) | -0.55 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,621.442 | 12-31 16:00 | not trading now; last trade 12-31 16:00 ET | -0.90 % (vs 2026-12-30) | -0.72 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.690 | 12-31 16:15 | not trading now; last trade 12-31 16:15 ET | +0.87 pts (vs 2026-12-30) | 0.35 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (4.7s) |
| WTI crude | 80.870 | 12-31 close | prior close 2026-12-31 (not live) | +5.91 % (vs 2026-12-30) | 2.30 | **YES** | yahoo:CL=F (unofficial feed) |
| Brent crude | 90.330 | 12-31 close | prior close 2026-12-31 (not live) | +3.79 % (vs 2026-12-30) | 1.48 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,596.700 | 12-31 close | prior close 2026-12-31 (not live) | +1.79 % (vs 2026-12-30) | 1.12 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.981 | 12-31 close | prior close 2026-12-31 (not live) | +10.11 % (vs 2026-12-30) | 6.23 | **YES** | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: yahoo:2YY=F -> fewer than 2 observations (10.6s)
- **US 10-year yield**: fell back after: yahoo:10Y=F -> fewer than 2 observations (11.0s)
- **2s10s spread (10Y minus 2Y)**: legs come from different sources; spread is approximate
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: fell back after: yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (5.4s)
- **USD/JPY**: live move vs prior close, scored against full-day volatility (approximate)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: no intraday data (YFPricesMissingError: $ES=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: latest change not checkable (reference has no close for that date yet) (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: no intraday data (YFPricesMissingError: $NQ=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: no intraday data (YFPricesMissingError: $RTY=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: no intraday data (YFPricesMissingError: $CL=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Brent crude**: no intraday data (YFPricesMissingError: $BZ=F: possibly delisted; no price data found  (period=5d)); showing daily close
- **Gold**: no intraday data (YFPricesMissingError: $GC=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok
- **Copper**: no intraday data (YFPricesMissingError: $HG=F: possibly delisted; no price data found  (period=5d)); showing daily close; roll check: ok

## Crypto

**BTC**: price 49,023.80, 24h -0.16%, z -0.05
- kraken: funding (raw, units unverified) -0.22120838364501635, OI 2409.2394, OI change vs prior snapshot -0.95%
- hyperliquid: funding (raw, units unverified) 0.0000047368, OI 55258.31298, OI change vs prior snapshot -0.02%

**ETH**: price 1,614.96, 24h 1.84%, z 0.58
- kraken: funding (raw, units unverified) 0.002669977603333872, OI 21535.516, OI change vs prior snapshot 0.04%
- hyperliquid: funding (raw, units unverified) 0.0000049858, OI 637927.0833999995, OI change vs prior snapshot 0.02%


## Source errors

- yahoo:2YY=F -> fewer than 2 observations (10.6s)
- yahoo:10Y=F -> fewer than 2 observations (11.0s)
- yahoo:SR3=F -> fewer than 2 observations (6.9s)
- yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (5.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (4.7s)
