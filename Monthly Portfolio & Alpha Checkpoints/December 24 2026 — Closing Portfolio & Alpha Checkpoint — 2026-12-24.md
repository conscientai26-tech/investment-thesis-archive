# December 24, 2026 — Closing Portfolio & Alpha Checkpoint

**Observation:** December 24, 2026, 19:20 CET (after the shortened US regular trading session).  
**Status:** nominal virtual/paper research portfolio; modeled daily returns, not broker-verified performance. This is a new standalone closing checkpoint, not a rewrite of any historical checkpoint. The earlier 18:00 CET intraday calculation remains in [Notion](https://app.notion.com/p/44067b6787f881f79e55d75aacf6d704).

## Closing summary

| Metric | Result |
| --- | ---: |
| Active equity P&L | +$954.72 |
| Active equity return | +1.1475% |
| S&P 500 close (AP) | 7,430.93 |
| S&P 500 return (52.49 / 7,378.44) | +0.7114% |
| Active excess return | +0.4361 pp |
| Index allocation P&L | +$120.94 |
| Total modeled daily P&L | +$1,075.66 |
| Total portfolio return including cash | +0.8250% |
| Total portfolio excess return | +0.1136 pp |
| Active positions positive / negative | 13 / 1 |
| Equal-weight 20-name watchlist | +0.9845% (18 positive / 2 negative) |

The earlier chat used AP's rounded +0.70% benchmark: +0.4475 pp active excess return, +$1,073.72 total P&L, +0.8236% total return and +0.1236 pp total excess return. The primary table uses the more precise point-change calculation. Reuters reported 7,430.92 (+0.71%); the 0.01 index-point discrepancy is immaterial.

## Nominal capital structure

| Allocation | USD | Weight |
| --- | ---: | ---: |
| 14 active equities | 83,201.60 | 63.82% |
| S&P 500 allocation | 17,000.00 | 13.04% |
| Cash | 30,175.40 | 23.14% |
| Total | 130,377.00 | 100.00% |

## Active equity positions

| Ticker | Nominal USD allocation | Total weight | Observed quote | Daily change | Modeled P&L USD |
| --- | ---: | ---: | ---: | ---: | ---: |
| AMZN | 11,700.00 | 8.97% | 274.21 | +0.35% | +40.95 |
| GOOG | 9,600.00 | 7.36% | 289.20 | +1.30% | +124.80 |
| ADBE | 8,000.00 | 6.14% | 209.30 | +2.07% | +165.60 |
| META | 8,000.00 | 6.14% | 736.89 | +0.91% | +72.80 |
| MA | 6,301.60 | 4.83% | 683.51 | +1.51% | +95.15 |
| SAP | 6,160.00 | 4.72% | 204.61 | +1.03% | +63.45 |
| MSFT | 6,000.00 | 4.60% | 466.63 | +1.40% | +84.00 |
| APP | 5,000.00 | 3.84% | 505.65 | +1.84% | +92.00 |
| CRM | 4,312.00 | 3.31% | 156.42 | +1.70% | +73.30 |
| SNPS | 4,000.00 | 3.07% | 425.73 | +0.79% | +31.60 |
| NOW | 4,000.00 | 3.07% | 80.16 | +2.66% | +106.40 |
| 4186.T | 3,600.00 | 2.76% | 7,400.00 | +1.04% | +37.44 |
| WKL.AS | 3,528.00 | 2.71% | 97.88 | +0.27% | +9.53 |
| MU | 3,000.00 | 2.30% | 760.19 | -1.41% | -42.30 |
| **Total** | **83,201.60** | **63.82%** | — | **+1.1475%** | **+954.72** |

Quotes are screenshot observations in listing currency, not purchase prices. 4186.T is in JPY and WKL.AS in EUR; SAP is the USD listing assumed in the existing model. GOOG is the observed Alphabet proxy for the older GOOGL position. No after-hours percentage moves are incorporated. The allocation-weighted computation uses the stated nominal USD allocations, not current marked-to-market lot values.

## Watchlist-only candidates (not confirmed holdings)

| Ticker | Daily change |
| --- | ---: |
| AEIS | -1.47% |
| UBER | +0.57% |
| VRSK | +1.40% |
| VEEV | +0.92% |
| NICE | +1.23% |
| SSNC | +1.58% |

AMBQ, PATH and PEGA remain fully exited per the December 15 portfolio record; this checkpoint records no new trades.

## Cumulative context

- December excess return: approximately +3 percentage points, as previously estimated in conversation on December 23.
- Since July 2026: approximately +20 percentage points of provisional cumulative relative performance. This is a carried-forward, unreconciled estimate, not a newly calculated cumulative return or an independently verified track record.
- Earlier November 5 committed modeled checkpoint: +14.8202 pp; subsequent cumulative estimates have execution and reconciliation limitations described in the archive README. Today's daily excess return is not mechanically added to prior cumulative estimates.

## Method and evidence limits

Daily equity P&L = nominal position allocation × observed regular-session daily price change. Active return = equity P&L / $83,201.60. Total return = (equity P&L + modeled index allocation P&L) / $130,377. Cash earns zero in this daily model. Excess return is arithmetic return minus index return, not risk-adjusted alpha.

No FX adjustment, dividends, fees, exact simulated lot fills or current market-value weights are included. The original three screenshots are user-supplied chat evidence and are not independently archived in this Git commit. The calculation is reproducible from the transcribed figures above. The US benchmark was cross-checked against contemporaneous reporting. All figures remain model estimates.

## Sources

- Three user-supplied watchlist screenshots, December 24, 2026, 19:20 CET; transcribed above.
- [Notion: December 24 intraday and closing checkpoint](https://app.notion.com/p/44067b6787f881f79e55d75aacf6d704), including the nominal position ledger.
- [December 15 official virtual exits and allocation record](../Portfolio%20Rebalance%20-%20Official%20Full%20Virtual%20Exits%20AMBQ%20PATH%20PEGA%20-%202026-12-15.md).
- [Associated Press: US stock indices, December 24, 2026](https://apnews.com/article/dcbd87ad2f33878336d558458af1d023).
- [Reuters: Christmas Eve closing report](https://www.reuters.com/world/china/us-stock-futures-edge-higher-us-china-trade-truce-lifts-sentiment-2026-12-24/).
- [Schwab: December 23 benchmark closing reference](https://www.schwab.com/learn/story/stock-market-update-open?cmp=em-YQT).
