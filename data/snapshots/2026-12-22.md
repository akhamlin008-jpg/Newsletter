# Data snapshot 2026-12-22 10:48 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** none

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.848 | 12-22 10:47 | **LIVE (~0 min old)** | -0.40 bp | -0.07 |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 5.022 | 12-22 10:47 | **LIVE (~0 min old)** | +1.30 bp | 0.23 |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.174 | 12-22 10:47 | **LIVE (~0 min old)** | +1.70 bp | 0.65 |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | 2.840 | 12-18 close | official value for 2026-12-18 (not live) | -2.00 bp (vs 2026-12-17) | -0.44 |  | fred:DFII10 |
| 10-year breakeven inflation | 2.150 | 12-21 close | official value for 2026-12-21 (not live) | +1.00 bp (vs 2026-12-18) | 0.44 |  | fred:T10YIE |
| SOFR | 4.170 | 12-21 close | official value for 2026-12-21 (not live) | -1.00 bp (vs 2026-12-18) | -0.19 |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (5.3s) |
| US dollar index (DXY) | 106.057 | 12-22 10:38 | **LIVE (~10 min old)** | -0.10 % (vs 2026-12-21) | -0.25 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.596 | 12-22 10:48 | **LIVE (~0 min old)** | -0.06 % (vs 2026-12-21) | -0.21 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.071 | 12-22 10:47 | **LIVE (~1 min old)** | +0.27 % (vs 2026-12-21) | 0.60 |  | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | 125.880 | 12-18 close | official value for 2026-12-18 (not live) | +0.08 % (vs 2026-12-17) | 0.31 |  | fred:DTWEXBGS |
| S&P 500 futures (ES) | 7,376.000 | 12-22 10:38 | **LIVE (~10 min old)** | -0.52 % (vs 2026-12-21) | -0.32 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 27,749.500 | 12-22 10:38 | **LIVE (~10 min old)** | -1.52 % (vs 2026-12-21) | -0.65 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,703.200 | 12-22 10:38 | **LIVE (~10 min old)** | -0.51 % (vs 2026-12-21) | -0.34 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,313.300 | 12-22 10:48 | **LIVE (~0 min old)** | -0.49 % (vs 2026-12-21) | -0.31 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 27,492.205 | 12-22 10:48 | **LIVE (~0 min old)** | -1.45 % (vs 2026-12-21) | -0.64 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,684.810 | 12-22 10:33 | **LIVE (~15 min old)** | -0.40 % (vs 2026-12-21) | -0.28 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 17.320 | 12-22 10:33 | **LIVE (~15 min old)** | +0.32 pts (vs 2026-12-21) | 0.11 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.5s) |
| WTI crude | 84.470 | 12-22 10:38 | **LIVE (~10 min old)** | +3.09 % (vs 2026-12-21) | 1.17 |  | yahoo:CL=F (unofficial feed) |
| Brent crude | 91.220 | 12-22 10:37 | **LIVE (~11 min old)** | +0.67 % (vs 2026-12-21) | 0.25 |  | yahoo:BZ=F (unofficial feed) |
| Gold | 3,629.000 | 12-22 10:38 | **LIVE (~10 min old)** | -0.19 % (vs 2026-12-21) | -0.10 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.479 | 12-22 10:38 | **LIVE (~10 min old)** | +1.16 % (vs 2026-12-21) | 0.62 |  | yahoo:HG=F (unofficial feed) |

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
- **S&P 500 futures (ES)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Nasdaq 100 futures (NQ)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **Russell 2000 futures (RTY)**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-18, 2026-12-21)
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); live move vs prior close, scored against full-day volatility (approximate)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; live move vs prior close, scored against full-day volatility (approximate); fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Brent crude**: live move vs prior close, scored against full-day volatility (approximate)
- **Gold**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: live move vs prior close, scored against full-day volatility (approximate); roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 45,538.74, 24h 0.90%, z 0.23
- kraken: funding (raw, units unverified) 0.5049518693024848, OI 2485.3808, OI change vs prior snapshot -0.74%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 46710.62422, OI change vs prior snapshot 0.08%

**ETH**: price 1,477.94, 24h -0.15%, z -0.04
- kraken: funding (raw, units unverified) 0.000624344688833824, OI 24498.377, OI change vs prior snapshot 0.89%
- hyperliquid: funding (raw, units unverified) 0.0000093771, OI 696305.9872000003, OI change vs prior snapshot 0.10%


## Source errors

- yahoo:SR3=F -> no prior close before the current session (5.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (5.5s)
