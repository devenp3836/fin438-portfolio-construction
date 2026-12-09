# Machine Learning Portfolio Construction with Trading Costs

**Do the benefits of machine learning in portfolio construction outweigh the trading costs they create?**

This project backtests five portfolio strategies on the 200 largest US stocks from 1968 to 2024, charging every trade its own stock-specific trading cost. The main result: **how a model handles trading costs mattered more than how well it forecast returns.** A cost-aware Markowitz optimizer earned **16.3% a year after costs (Sharpe 1.06)** in the 2013–2024 test period, while the same optimizer without a cost penalty traded about 30% of the portfolio every month and fell below a simple equal-weight portfolio.

Built as a group project for FIN 438 (Machine Learning in Finance).

---

## The five portfolios

Portfolios 2 → 3 → 4 each change one thing, so every improvement can be traced to a single cause. Portfolio 5 tests a different approach.

| | Portfolio | How it sets weights |
|---|---|---|
| P1 | Equal weight (benchmark) | 1/N in every eligible stock. No estimation (DeMiguel, Garlappi & Uppal, 2009). |
| P2 | Traditional Markowitz | Forecast returns with a regression on size, value and momentum; optimize with the sample covariance matrix. |
| P3 | Ledoit–Wolf Markowitz | Same as P2, but with a shrinkage covariance estimate (Ledoit & Wolf, 2004). |
| P4 | Cost-aware Markowitz | Same as P3, plus a penalty on trading inside the optimizer, scaled by each stock's own trading cost (Ledoit & Wolf, 2025). |
| P5 | Parametric portfolio policy | No return forecasts: weights tilt away from equal weight using three learned coefficients on size, value and momentum, chosen to maximize the investor's utility after costs (Brandt, Santa-Clara & Valkanov, 2009). |

## Design

- **Universe:** the 200 largest US stocks each month. In the training data, the largest stocks were about 35% cheaper to trade and 38% less volatile than the smallest.
- **Inputs:** three characteristics (size, book-to-market, 12-month momentum) and a rolling 60-month estimation window, refit every month.
- **Investor:** long-only, fully invested, risk aversion of 5, monthly rebalancing.
- **Trading costs:** each stock's own cost, charged on purchases and sales and measured from weights after they drift with returns.
- **Split:** training 1968–2002, validation 2003–2012 (used only to choose P4's penalty), test 2013–2024 (run once, after all settings were fixed).

## Results (test period, 2013–2024)

| Portfolio | Return before costs | Return after costs | Monthly turnover | Annual costs | Net Sharpe |
|---|---|---|---|---|---|
| **P4 Cost-aware Markowitz** | 16.5% | **16.3%** | 2.0% | 0.18% | **1.06** |
| P5 Parametric policy | 14.8% | 14.1% | 7.6% | 0.65% | 0.90 |
| P1 Equal weight | 12.9% | 12.5% | 4.7% | 0.41% | 0.79 |
| P3 Ledoit–Wolf Markowitz | 13.2% | 10.5% | 28.1% | 2.41% | 0.73 |
| P2 Traditional Markowitz | 13.3% | 10.3% | 30.7% | 2.63% | 0.71 |

Returns are annualized.

## Key findings

1. **Costs decided the ranking.** P2 and P3 beat equal weight before costs but lost to it after, because they rebuilt the portfolio on every small change in their forecasts.
2. **Fixing the risk estimate was not enough.** With about 185 stocks and only 60 months of data, the sample covariance matrix was singular every month, so P2 piled into about 12 stocks. Shrinkage fixed that but barely reduced trading.
3. **The trading penalty was the change that mattered.** P4 used exactly the same forecasts and risk model as P3; the penalty alone added about 5.8 points a year after costs. This is the only statistically significant comparison (p = 0.02).
4. **Surprise: P4 also earned the most *before* costs.** Our forecasts were weak, so most month-to-month changes were noise. The penalty made P4 act only on large forecast changes, which filtered out that noise. The gain was concentrated in 2020, 2022 and 2023, and training showed the opposite, so the cost saving is the reliable part.
5. **Limits.** P4's lead over equal weight (p = 0.18) and over P5 (p = 0.40) is not statistically significant over 144 months. The results cover large US stocks only, use proportional costs without market impact, and depend on one test period.

**Takeaway:** a model's forecasts are only worth as much as the way it trades on them. In every period, following the same forecasts slowly beat following them monthly by 4 to 7 points a year after costs.

## Running the notebook

The notebook runs top to bottom in Google Colab (Python, pandas, NumPy, scikit-learn, cvxpy, SciPy, statsmodels).

**The data is not included.** The stock panel was provided through the course and is derived from licensed databases (Jensen, Kelly & Pedersen global factor data, built from CRSP and Compustat), so it cannot be redistributed. To run the notebook you need `us_stock_panel.parquet` and `us_stock_characteristics.csv` in a Google Drive folder named `FIN438_Project`. The monthly risk-free rate is downloaded automatically from the Kenneth French Data Library.

## Team

Ayden Wong, Matthew Long, Andrew Klaich, Josh Saarnio, Deven Pawar

## References

- Brandt, M., Santa-Clara, P., & Valkanov, R. (2009). Parametric portfolio policies. *Review of Financial Studies*.
- DeMiguel, V., Garlappi, L., & Uppal, R. (2009). Optimal versus naive diversification. *Review of Financial Studies*.
- Jensen, T., Kelly, B., & Pedersen, L. (2023). Is there a replication crisis in finance? *Journal of Finance*.
- Ledoit, O., & Wolf, M. (2004). Honey, I shrunk the sample covariance matrix. *Journal of Portfolio Management*.
- Ledoit, O., & Wolf, M. (2025). Markowitz portfolios under transaction costs.
- Markowitz, H. (1952). Portfolio selection. *Journal of Finance*.
