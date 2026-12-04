# Data snapshot 2026-12-04 11:54 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** rates (max |z| 2.2)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.792 | 12-04 11:54 | **LIVE (~0 min old)** | -7.00 bp | -1.06 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.008 | 12-04 11:54 | **LIVE (~0 min old)** | -6.80 bp | -1.07 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.216 | 12-04 11:54 | **LIVE (~0 min old)** | +0.20 bp | 0.06 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.910 | 12-02 close | official value for 2026-12-02 (not live) | +3.00 bp (vs 2026-12-01) | 0.56 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.130 | 12-03 close | official value for 2026-12-03 (not live) | -3.00 bp (vs 2026-12-02) | -1.34 |  | fred:T10YIE |
| SOFR | 3.930 | 12-03 close | official value for 2026-12-03 (not live) | -6.00 bp (vs 2026-12-02) | -2.20 | **YES** | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.1s) |
| US dollar index (DXY) | 104.837 | 12-04 11:44 | **LIVE (~11 min old)** | -0.19 % (vs 2026-12-03) | -0.60 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.528 | 12-04 11:54 | **LIVE (~1 min old)** | -0.03 % (vs 2026-12-03) | -0.10 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.084 | 12-04 11:54 | **LIVE (~1 min old)** | -0.00 % (vs 2026-12-03) | -0.01 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,330.250 | 12-04 11:44 | **LIVE (~11 min old)** | -1.15 % (vs 2026-12-03) | -0.73 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,052.000 | 12-04 11:44 | **LIVE (~11 min old)** | -2.19 % (vs 2026-12-03) | -0.91 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,784.800 | 12-04 11:44 | **LIVE (~11 min old)** | +0.08 % (vs 2026-12-03) | 0.05 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,330.480 | 12-04 11:54 | **LIVE (~1 min old)** | -1.02 % (vs 2026-12-03) | -0.64 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,078.758 | 12-04 11:54 | **LIVE (~1 min old)** | -1.93 % (vs 2026-12-03) | -0.79 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,783.834 | 12-04 11:39 | **LIVE (~16 min old)** | +0.18 % (vs 2026-12-03) | 0.12 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 20.280 | 12-04 11:39 | **LIVE (~16 min old)** | +1.82 pts (vs 2026-12-03) | 0.54 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s) |
| WTI crude | 83.090 | 12-04 11:44 | **LIVE (~11 min old)** | -1.51 % (vs 2026-12-03) | -0.53 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 91.670 | 12-04 11:44 | **LIVE (~11 min old)** | -1.37 % (vs 2026-12-03) | -0.49 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,774.800 | 12-04 11:44 | **LIVE (~11 min old)** | +0.10 % (vs 2026-12-03) | 0.05 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.646 | 12-04 11:44 | **LIVE (~11 min old)** | +0.51 % (vs 2026-12-03) | 0.25 |  | yahoo:HG=F (unofficial feed) |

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

**BTC**: price 50,697.27, 24h -6.10%, z -1.82
- kraken: funding (raw, units unverified) -0.918124411846875, OI 2229.4292, OI change vs prior snapshot 0.64%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 45458.9371800001, OI change vs prior snapshot 1.20%

**ETH**: price 1,554.02, 24h -3.61%, z -1.35
- kraken: funding (raw, units unverified) -0.06577207689341615, OI 33952.844, OI change vs prior snapshot 1.26%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 816535.8231999998, OI change vs prior snapshot 0.80%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.1s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.0s)
