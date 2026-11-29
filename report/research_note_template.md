# SPY vs. RSP

Ike Andrews · Oregon Quant Group · 11/27/2026

## Summary

I explored the SPY and RSP. SPY tracks the S&P index, the 500 largest US companies weighted by market capitalization, meanwhile, RSP tracks the equally weighted S&P index. The question what why these two assets have different returns while tracking the same companies, and my answer is that there is a difference in exposure. SPY is heavily weighted towards massive capitalization stocks, especially as AI companies surged, as opposed to RSP which is expossed to relatively smaller companies more effected by market realities. 


## 1. Returns and Risk

![Cumulative returns](../figures/week1_returns.png)

SPY and RSP track eachother very closely and are similar in most respects. 

| Date | Annual Return (SPY) | Annual Return (RSP) | Volitility (SPY) | Volitility (RSP) | Downturn (SPY) | Downturn (RSP) |
| --- | --- | --- | --- | --- | --- | --- |
| 2016 | 13.59 | 15.79 | 13.01 | 14.67 | -9.19 | -10.37 |
| 2017 | 20.78 | 17.58 | 6.74 | 7.11 | -2.61 | -3.20 |
| 2018 | -5.25 | -8.52 | 17.04 | 15.57 | -19.35 | -19.78 |
| 2019 | 31.09 | 28.84 | 12.51 | 12.73 | -15.95 | -16.54 |
| 2020 | 17.24 | 12.34 | 33.40 | 37.68 | -33.72 | -39.04 |
| 2021 | 30.51 | 31.30 | 12.99 | 13.70 | -5.11 | -6.45 |
| 2022 | -18.65 | -11.69 | 24.24 | 22.75 | -24.50 | -21.38 |
| 2023 | 26.71 | 13.80 | 13.08 | 14.24 | -19.30 | -15.96 |
| 2024 | 25.59 | 12.76 | 12.57 | 11.50 | -8.41 | -7.14 |
| 2025 | 18.01 | 11.54 | 19.49 | 17.17 | -18.76 | -17.81 |

In the past, RSP had slightly higher volitility with barely comperable retuns. More recently, SPY has substantially pulled ahead and is about equal on volitility. Overall, SPY's wighting of the multi-trillion capitalization stocks involved in the AI boom has brought it ousized returns in recent years, with nearly equal risk and volitility,.

## 2. Data Quality

There were no defects in the data or fixes required because both of these are massive ETFs with a long and well documented history.

![Adj Close, Close, and Raw Close](../figures/week2_data_quality_splits.png)

ETFs don't split the way equities do so raw close overlaps with close. Close and adjusted close did drift apart the further back you go due to quarterly dividends from at least some of the 500 companies tracked.

Volume (SPY): $26,569,762,676.31
Volume (RSP): $232,330,425.57

As expected, there's over 100 times more volume in SPY versus RSP.

## 3. Volatility

![21_day rolling volatility](../figures/week3_volatility_rolling.png)
![Autocorrelation of absolute returns](../figures/week3_volatility_correlation.png)

Panics hit both ETFs simultaneously. They almost perficly match in both their volatility and correlations. SPY does seem to have slightly larger swings in volatility, and RSP does have higher autocorrelation. The biggest difference I could find is that near the later part of the COVID spike, RSP kept higher volatility. likely because it was weighting smaller, more affected, companies higher. They both move due to almost the exact same events. 

## 4. What Drives Them

![252_day rolling beta vs SPY](../figures/week4_risk_adjusted.png)

| | SPY | RSP |
| --- | --- | --- |
| Sharpe | 0.74 | 0.57 |
| Sortino | 1.04 | 0.80 |
| Beta | 1.00 | 0.97 |
| Alpha (annual) | 0.00 | -0.02 |
| Alpha t-stat |  | -1.23 |
| $R^2$ | 1.00 | 0.89 |

Sharpe matches raw return rankings because they have nearly identical volitility. Both basically ride the market, with SPY literally being the market. No evidence of alpha for either. That isn't even a question for SPY, and RSP \|t\| value is 1.23. RSP's market exposure is not stable and has been declining as SPY's larger companies have grown, however, exposure does seem to increase in crisis such as COVID 19 and Liberation Day. In conclusion, they are both literally tracking the market, but recently SPY has been doing better for less risk.

## 5. A Systematic Rule

![Startegy returns](../figures/week5_systematic_rule_returns.png)

| | SPY rule | SPY buy & hold | RSP rule | RSP buy & hold |
| --- | --- | --- | --- | --- |
| Sharpe | 1.02 | 0.87 | 0.61 | 0.68 |
| Max drawdown | -0.20 | -0.34 | -0.24 | -0.39 |
| Total return | 1.89 | 2.72 | 0.82 | 1.75 |
| Trades | 49.00 | 1.00 | 67.00 | 1.00 |

Both beat buy-and-hold on max drawdown because that is exactly what this strategy attempts to avoid. Otherwise, the rule loses to buy and hold on returns for SPY and that plus sharpe ratio for RSP.

![Stategy preformance on varied windows](../figures/week5_systematic_rule_reliability.png)

Furthermore, based on this varied windows graph, SPY's sharpe ratio success might be a magic number senario. The spike around a 200 day rule returns to around that of buy and hold after just a few days in either direction.

| | 0 bp | 5 bp | 10 bp | 20 bp | 50 bp | Buy and hold |
| --- | --- | --- | --- | --- | --- | --- |
| Sharpe | 1.02 | 1.00 | 0.98 | 0.93 | 0.80 | 0.87 |
| Max drawdown | -0.20 | -0.21 | -0.22 | -0.23 | -0.28 | -0.34 |
| Total return | 1.89 | 1.82 | 1.76 | 1.62 | 1.26 | 2.72 |
| Trades | 49.00 | 49.00 | 49.00 | 49.00 | 49.00 | 1.00 |

| | 0 bp | 5 bp | 10 bp | 20 bp | 50 bp | Buy and hold |
| --- | --- | --- | --- | --- | --- | --- |
| Sharpe | 0.61 | 0.58 | 0.54 | 0.48 | 0.30 | 0.68 |
| Max drawdown | -0.24 | -0.25 | -0.26 | -0.28 | -0.35 | -0.39 |
| Total return | 0.82 | 0.76 | 0.70 | 0.59 | 0.30 | 1.75 |
| Trades | 67.00 | 67.00 | 67.00 | 67.00 | 67.00 | 1.00 |

Both SPY and RSP would have minimal bp costs because they have massive volumes. Ignoring that, since SPY is a diversified and stable asset, it requires few trades, and its sharpe ratio advantage survived until about 30 bp loss per trade. RSP didn't even have an advantege at 0 bp. 

![Preformance in a shuffled market](../figures/week5_systematic_rule_significance.png)

The gains from the rule for SPY on the market were significantly better compared to a shuffled market, enough to consider likely real. For RSP, it was not.

## 6. Verdict

**How the assets differ:** They're nearly identicle in broad strokes. SPY is more popular, with larger volume. It also has better returns with similar risks, possibly because it weighs big tech companies higher in the current, AI bullish, market. RSP has higher autocorrelation, and has higher correlation with SPY during panics. While its more diversified, that diversification is in smaller, less stable companies.

**What evidence would change my mind about their tradability:** They are the market, so they aren't straightfowardly tradable beyond buy and hold. SPY is also the clear winner of the two. If the AI companies weren't doing as well, I would reconsider my opinion on RSP. The rolling average strategy may be more interesting if it were more consistent across windows and if it also worked for RSP. RSP is supposed to trade similarly, yet the strategy entirely fails to find success even in idealized senarios.