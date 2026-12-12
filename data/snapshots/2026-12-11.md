# Data snapshot 2026-12-11 19:23 EST

Machine-generated. Numbers here are the only numbers the letter may use.

**Flagged groups (top two get commentary):** commodities (max |z| 3.33), dollar (max |z| 2.96)

Status: LIVE = a trade within the last 60 min (free feeds are typically ~10-15 min delayed). Anything else is labeled with the date it refers to.

| Row | Value | Data time (ET) | Status | Change vs prior close | z | Flag | Source |
|---|---|---|---|---|---|---|---|
| US 2-year yield | 4.761 | 12-11 17:05 | not trading now; last trade 12-11 17:05 ET | -1.00 bp | n/a |  | cnbc:US2Y (unofficial feed) |
| US 10-year yield | 4.895 | 12-11 17:05 | not trading now; last trade 12-11 17:05 ET | -3.40 bp | n/a |  | cnbc:US10Y (unofficial feed) |
| 2s10s spread (10Y minus 2Y) | 0.134 | 12-11 17:05 | not trading now; last trade 12-11 17:05 ET | -2.40 bp | n/a |  | calc: cnbc:US10Y minus cnbc:US2Y (unofficial feed) |
| 10-year real yield (TIPS) | FAILED | | | | | | fred:DFII10 -> TimeoutError: The read operation timed out (17.1s) |
| 10-year breakeven inflation | FAILED | | | | | | fred:T10YIE -> TimeoutError: The read operation timed out (17.1s) |
| SOFR | 4.150 | 12-10 close | official value for 2026-12-10 (not live) | +24.00 bp (vs 2026-12-09) | n/a |  | nyfed:SOFR |
| 3M SOFR futures implied rate (front) | FAILED | | | | | | yahoo:SR3=F -> no prior close before the current session (6.3s) |
| US dollar index (DXY) | 105.493 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | -0.17 % (vs 2026-12-10) | -0.45 |  | yahoo:DX-Y.NYB (unofficial feed) |
| USD/JPY | 161.370 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | +0.17 % (vs 2026-12-10) | 0.57 |  | yahoo:JPY=X (unofficial feed) |
| EUR/USD | 1.079 | 12-11 17:29 | not trading now; last trade 12-11 17:29 ET | -0.93 % (vs 2026-12-10) | -2.96 | **YES** | yahoo:EURUSD=X (unofficial feed) |
| Broad trade-weighted dollar | FAILED | | | | | | fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s) |
| S&P 500 futures (ES) | 7,082.750 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | +0.42 % (vs 2026-12-10) | 0.27 |  | yahoo:ES=F (unofficial feed) |
| Nasdaq 100 futures (NQ) | 26,348.500 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | +1.28 % (vs 2026-12-10) | 0.55 |  | yahoo:NQ=F (unofficial feed) |
| Russell 2000 futures (RTY) | 2,650.200 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | -0.18 % (vs 2026-12-10) | -0.12 |  | yahoo:RTY=F (unofficial feed) |
| S&P 500 index (cash) | 7,066.170 | 12-11 16:00 | not trading now; last trade 12-11 16:00 ET | +0.28 % (vs 2026-12-10) | 0.17 |  | yahoo:^GSPC (unofficial feed) |
| Nasdaq 100 index (cash) | 26,312.846 | 12-11 16:00 | not trading now; last trade 12-11 16:00 ET | +1.28 % (vs 2026-12-10) | 0.55 |  | yahoo:^NDX (unofficial feed) |
| Russell 2000 index (cash) | 2,646.159 | 12-11 16:00 | not trading now; last trade 12-11 16:00 ET | -0.26 % (vs 2026-12-10) | -0.17 |  | yahoo:^RUT (unofficial feed) |
| VIX (spot) | 23.250 | 12-11 16:15 | not trading now; last trade 12-11 16:15 ET | -2.98 pts (vs 2026-12-10) | -0.90 |  | yahoo:^VIX (unofficial feed) |
| VIX futures (front month) | FAILED | | | | | | yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (0.8s) |
| WTI crude | 76.950 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | -6.06 % (vs 2026-12-10) | -2.43 | **YES** | yahoo:CL=F (unofficial feed) |
| Brent crude | 82.740 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | -8.25 % (vs 2026-12-10) | -3.33 | **YES** | yahoo:BZ=F (unofficial feed) |
| Gold | 3,753.400 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | +0.20 % (vs 2026-12-10) | 0.11 |  | yahoo:GC=F (unofficial feed) |
| Copper | 5.489 | 12-11 16:59 | not trading now; last trade 12-11 16:59 ET | +0.25 % (vs 2026-12-10) | 0.13 |  | yahoo:HG=F (unofficial feed) |

## Row notes

- **US 2-year yield**: fell back after: fred:DGS2 -> TimeoutError: The read operation timed out (42.5s); history fred:DGS2 -> TimeoutError: The read operation timed out
- **US 10-year yield**: fell back after: yahoo:10Y=F -> no prior close before the current session (9.0s); fred:DGS10 -> TimeoutError: The read operation timed out (39.0s); history fred:DGS10 -> TimeoutError: The read operation timed out
- **2s10s spread (10Y minus 2Y)**: fell back after: history fred:T10Y2Y -> TimeoutError: The read operation timed out
- **10-year real yield (TIPS)**: official end-of-day series, published with a lag; no free live source
- **10-year breakeven inflation**: official end-of-day series, published with a lag; no free live source
- **SOFR**: NY Fed publishes ~8:00 AM ET for the prior business day; before that, the latest is the previous day's; fell back after: fred:SOFR -> TimeoutError: The read operation timed out (17.0s); history fred:SOFR -> TimeoutError: The read operation timed out
- **3M SOFR futures implied rate (front)**: 100 minus futures price; forward-looking proxy for SOFR
- **US dollar index (DXY)**: fell back after: yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (3.6s)
- **USD/JPY**: fell back after: fred:DEXJPUS -> TimeoutError: The read operation timed out (27.1s)
- **EUR/USD**: fell back after: fred:DEXUSEU -> TimeoutError: The read operation timed out (26.7s)
- **Broad trade-weighted dollar**: official end-of-day series, published with a lag; no free live source; use DXY / EUR/USD / USD/JPY for the live picture
- **S&P 500 futures (ES)**: quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Nasdaq 100 futures (NQ)**: quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **Russell 2000 futures (RTY)**: quarterly roll window: roll date 2026-12-10, expiry 2026-12-18; a jump may be the contract switch; roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open
- **S&P 500 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:SP500 -> TimeoutError: The read operation timed out (20.9s)
- **Nasdaq 100 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures); fell back after: fred:NASDAQ100 -> TimeoutError: The read operation timed out (20.3s)
- **Russell 2000 index (cash)**: cash index is only calculated 9:30-16:00 ET; before the open this is the prior close (use futures)
- **VIX (spot)**: Cboe publishes spot VIX overnight (~3:15-9:25 AM ET); some feeds show only the prior close; fell back after: cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s); fred:VIXCLS -> TimeoutError: The read operation timed out (30.5s)
- **VIX futures (front month)**: futures price, not the same number as spot VIX
- **WTI crude**: fell back after: fred:DCOILWTICO -> TimeoutError: The read operation timed out (30.5s)
- **Brent crude**: fell back after: fred:DCOILBRENTEU -> TimeoutError: The read operation timed out (46.6s)
- **Gold**: roll check: last completed session: POSSIBLE ROLL on latest change; flag suppressed; the live move vs prior close can't be checked before the cash open (possible rolls in recent history: 2026-12-09, 2026-12-10)
- **Copper**: roll check: last completed session: ok; the live move vs prior close can't be checked before the cash open

## Crypto

**BTC**: price 47,284.12, 24h -0.07%, z -0.01
- kraken: funding (raw, units unverified) -0.31426786469668233, OI 2856.5029, OI change vs prior snapshot -1.19%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 45161.86296, OI change vs prior snapshot 4.91%

**ETH**: price 1,452.57, 24h -0.68%, z -0.16
- kraken: funding (raw, units unverified) 0.011524428764333816, OI 29153.617, OI change vs prior snapshot 12.97%
- hyperliquid: funding (raw, units unverified) 0.0000125, OI 760081.4718000005, OI change vs prior snapshot 2.23%


## Source errors

- fred:DGS2 -> TimeoutError: The read operation timed out (42.5s)
- history fred:DGS2 -> TimeoutError: The read operation timed out
- yahoo:10Y=F -> no prior close before the current session (9.0s)
- fred:DGS10 -> TimeoutError: The read operation timed out (39.0s)
- history fred:DGS10 -> TimeoutError: The read operation timed out
- history fred:T10Y2Y -> TimeoutError: The read operation timed out
- fred:DFII10 -> TimeoutError: The read operation timed out (17.1s)
- fred:T10YIE -> TimeoutError: The read operation timed out (17.1s)
- fred:SOFR -> TimeoutError: The read operation timed out (17.0s)
- history fred:SOFR -> TimeoutError: The read operation timed out
- yahoo:SR3=F -> no prior close before the current session (6.3s)
- yahoo:DX=F -> YFTzMissingError: $DX=F: possibly delisted; no timezone found (3.6s)
- fred:DEXJPUS -> TimeoutError: The read operation timed out (27.1s)
- fred:DEXUSEU -> TimeoutError: The read operation timed out (26.7s)
- fred:DTWEXBGS -> TimeoutError: The read operation timed out (17.1s)
- fred:SP500 -> TimeoutError: The read operation timed out (20.9s)
- fred:NASDAQ100 -> TimeoutError: The read operation timed out (20.3s)
- cboe:VIX -> HTTPError: HTTP Error 403: Forbidden (0.1s)
- fred:VIXCLS -> TimeoutError: The read operation timed out (30.5s)
- yahoo:VX=F -> YFTzMissingError: $VX=F: possibly delisted; no timezone found (0.8s)
- fred:DCOILWTICO -> TimeoutError: The read operation timed out (30.5s)
- fred:DCOILBRENTEU -> TimeoutError: The read operation timed out (46.6s)
