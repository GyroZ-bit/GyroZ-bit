# China Index Futures Backtest Audit

I audited and rebuilt the performance reporting for a volatility-band reversal strategy across four Chinese equity-index futures series. The study asks whether a historical result holds up when the trading calendar, signal timing, and portfolio accounting are made explicit.

## Corrected historical replay

**243 complete sessions · 2025-07-01 to 2026-07-01 · end-of-session mark-to-market**

| Portfolio | Closed trades | Net P&L (CNY) | Maximum drawdown (CNY) | Annualized P&L Sharpe |
| --- | ---: | ---: | ---: | ---: |
| Four contracts | 335 | +662,380 | -134,125 | 1.997 |
| Excluding IH00 | 281 | +645,880 | -142,795 | 2.000 |

![Net profit and the magnitude of maximum drawdown for the four-product portfolio and for the portfolio excluding IH00](portfolio-comparison.png)

Removing IH00 slightly increased the P&L Sharpe in this replay, while net P&L declined and the deepest cash drawdown widened. The comparison uses the same historical sessions. It does not establish a forward-looking product selection rule.

## What I changed

- Aligned portfolios by trading date, included flat sessions, and excluded the two partial edge sessions. The legacy three-product summary annualized 85 nonzero P&L days from a 245-session calendar. Recomputing the legacy ledger on its full calendar moved its P&L Sharpe from 2.825 to **1.667**, before any strategy changes.
- Used expanding historical calibration for the trend feature and used information available by the 14:50 carry decision. Matched the opening price to the intraday feed.
- Marked overnight positions at each session's last minute close, reconciled terminal marked P&L to recorded fills after modeled fees, and included day-zero equity in peak-to-trough drawdown.

## Account sensitivity

These examples assume fixed position sizes, zero risk-free rate, no external cash flows, and the stated hypothetical starting equity. Sharpe uses daily P&L divided by previous equity, with sample standard deviation and 252 trading days per year. Calmar divides geometric annualized return by absolute percentage drawdown.

| Initial equity (CNY) | CAGR | Account Sharpe | Max. equity drawdown | Calmar |
| ---: | ---: | ---: | ---: | ---: |
| 2m | 34.54% | 2.08 | -5.83% | 5.92 |
| 5m | 13.77% | 2.03 | -2.53% | 5.44 |
| 10m | 6.88% | 2.01 | -1.30% | 5.28 |

P&L Sharpe in the first table uses daily currency P&L with zero benchmark P&L. The account scenarios model the equity denominator only. The replay uses minute-close fills, continuous futures series, fractional position sizing, and fixed per-lot fees. Margin calls, slippage, contract rolls, and capacity were outside the simulation. The results describe one retrospective sample.
