# Data snapshot 2026-12-03 04:30 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** crypto (max |z| 3.26), rates (max |z| 2.01)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.848 | 12-03 04:29 | **LIVE (~0 min old)** | -1.80 bp | -0.26 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.054 | 12-03 04:29 | **LIVE (~0 min old)** | -2.20 bp | -0.34 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.206 | 12-03 04:29 | **LIVE (~0 min old)** | -0.40 bp | -0.12 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.880 | 12-01 close | official value for 2026-12-01 (not live) | +10.00 bp (vs 2026-11-30) | 2.01 | **YES** | fred:DFII10 |
| 10-year breakeven inflation | 2.160 | 12-02 close | official value for 2026-12-02 (not live) | -2.00 bp (vs 2026-12-01) | -0.89 |  | fred:T10YIE |
| SOFR | 4.020 | 12-01 close | official value for 2026-12-01 (not live) | -1.00 bp (vs 2026-11-30) | -0.43 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (10.3s) |
| US dollar index (DXY) | 105.039 | 12-03 04:20 | **LIVE (~10 min old)** | +0.19 % (vs 2026-12-02) | 0.57 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 160.654 | 12-03 04:30 | **LIVE (~0 min old)** | -0.03 % (vs 2026-12-02) | -0.10 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.082 | 12-03 04:29 | **LIVE (~1 min old)** | -0.32 % (vs 2026-12-02) | -0.95 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 123.988 | 11-27 close | official value for 2026-11-27 (not live) | -0.09 % (vs 2026-11-25) | -0.38 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,388.250 | 12-03 04:20 | **LIVE (~10 min old)** | -0.36 % (vs 2026-12-02) | -0.22 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,386.750 | 12-03 04:20 | **LIVE (~10 min old)** | -0.10 % (vs 2026-12-02) | -0.04 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,777.700 | 12-03 04:20 | **LIVE (~10 min old)** | -0.28 % (vs 2026-12-02) | -0.18 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,401.260 | 12-02 16:00 | not trading now; last trade 12-02 16:00 ET | -0.04 % (vs 2026-12-01) | -0.02 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,367.555 | 12-02 16:00 | not trading now; last trade 12-02 16:00 ET | -0.57 % (vs 2026-12-01) | -0.22 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,781.239 | 12-02 16:00 | not trading now; last trade 12-02 16:00 ET | +0.55 % (vs 2026-12-01) | 0.35 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 18.920 | 12-03 04:15 | **LIVE (~15 min old)** | +0.54 pts (vs 2026-12-02) | 0.16 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.8s) |
| WTI crude | 86.670 | 12-03 04:20 | **LIVE (~10 min old)** | -0.37 % (vs 2026-12-02) | -0.13 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 92.180 | 12-03 04:20 | **LIVE (~10 min old)** | -3.30 % (vs 2026-12-02) | -1.18 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,680.900 | 12-03 04:20 | **LIVE (~10 min old)** | +0.04 % (vs 2026-12-02) | 0.02 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.649 | 12-03 04:20 | **LIVE (~10 min old)** | +1.07 % (vs 2026-12-02) | 0.51 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 55,266.59, 24h -7.33%, z -3.26 **FLAG**
- kraken: funding (raw, units unverified) 1.1012462642708116, OI 2803.3593, OI change vs prior snapshot 30.20%
- hyperliquid: funding (raw, units unverified) 0.0000037038, OI 41163.00158, OI change vs prior snapshot 18.06%

**ETH**: price 1,560.35, 24h -6.37%, z -2.35 **FLAG**
- kraken: funding (raw, units unverified) 0.03655181494285692, OI 34988.068, OI change vs prior snapshot 11.57%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 789280.2140000003, OI change vs prior snapshot 24.63%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (10.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.2s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (8.8s)
