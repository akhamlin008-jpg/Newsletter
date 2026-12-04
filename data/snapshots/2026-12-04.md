# Data snapshot 2026-12-04 10:50 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** rates (max |z| 2.2)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.779 | 12-04 10:49 | **LIVE (~0 min old)** | -8.30 bp | -1.25 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.998 | 12-04 10:49 | **LIVE (~0 min old)** | -7.80 bp | -1.23 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.219 | 12-04 10:49 | **LIVE (~0 min old)** | +0.50 bp | 0.16 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.910 | 12-02 close | official value for 2026-12-02 (not live) | +3.00 bp (vs 2026-12-01) | 0.56 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.130 | 12-03 close | official value for 2026-12-03 (not live) | -3.00 bp (vs 2026-12-02) | -1.34 |  | fred:T10YIE |
| SOFR | 3.930 | 12-03 close | official value for 2026-12-03 (not live) | -6.00 bp (vs 2026-12-02) | -2.20 | **YES** | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (9.4s) |
| US dollar index (DXY) | 104.896 | 12-04 10:40 | **LIVE (~10 min old)** | -0.14 % (vs 2026-12-03) | -0.42 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.547 | 12-04 10:50 | **LIVE (~0 min old)** | -0.02 % (vs 2026-12-03) | -0.06 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.084 | 12-04 10:49 | **LIVE (~1 min old)** | -0.07 % (vs 2026-12-03) | -0.21 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,323.000 | 12-04 10:40 | **LIVE (~10 min old)** | -1.25 % (vs 2026-12-03) | -0.79 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,945.250 | 12-04 10:40 | **LIVE (~10 min old)** | -2.57 % (vs 2026-12-03) | -1.07 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,781.400 | 12-04 10:40 | **LIVE (~10 min old)** | -0.04 % (vs 2026-12-03) | -0.03 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,314.480 | 12-04 10:50 | **LIVE (~0 min old)** | -1.24 % (vs 2026-12-03) | -0.77 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,917.191 | 12-04 10:50 | **LIVE (~0 min old)** | -2.51 % (vs 2026-12-03) | -1.03 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,776.937 | 12-04 10:35 | **LIVE (~15 min old)** | -0.06 % (vs 2026-12-03) | -0.04 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 21.400 | 12-04 10:35 | **LIVE (~15 min old)** | +2.94 pts (vs 2026-12-03) | 0.88 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.3s) |
| WTI crude | 82.130 | 12-04 10:40 | **LIVE (~10 min old)** | -2.64 % (vs 2026-12-03) | -0.93 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 87.810 | 12-04 10:40 | **LIVE (~10 min old)** | -5.52 % (vs 2026-12-03) | -1.98 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,752.500 | 12-04 10:40 | **LIVE (~10 min old)** | -0.49 % (vs 2026-12-03) | -0.24 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.625 | 12-04 10:40 | **LIVE (~10 min old)** | +0.12 % (vs 2026-12-03) | 0.06 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: latest change not checkable (reference has no close for that date yet); the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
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

**BTC**: price 50,991.35, 24h -6.61%, z -1.98
- kraken: funding (raw, units unverified) 0.7873806621433161, OI 2279.6379, OI change vs prior snapshot -5.89%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 44567.23384, OI change vs prior snapshot 7.68%

**ETH**: price 1,555.74, 24h -3.30%, z -1.24
- kraken: funding (raw, units unverified) -0.041771861181416146, OI 33914.136, OI change vs prior snapshot -7.20%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 807087.0813999998, OI change vs prior snapshot 2.88%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (9.4s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (7.3s)
