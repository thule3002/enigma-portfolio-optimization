# Enigma 2.0: Building a $100K Retirement Portfolio

**Excel · Portfolio optimization · Gonzaga University team project (Spring 2025)**

📖 **Case study:** [vuanhthule.com/project-enigma-portfolio.html](https://vuanhthule.com/project-enigma-portfolio.html)

## The brief
A client has **$100,000**, a **10-year horizon**, and needs at least a **10% expected annual return** for retirement. As their consulting team, we recommended a diversified portfolio of at least 10 securities with the best risk/return trade-off. We also reported the minimum variance and maximum return portfolios.

## Approach
- **Securities (10):** Apple (AAPL), Microsoft (MSFT), Amazon (AMZN), Tesla (TSLA), Netflix (NFLX), JPMorgan Chase (JPM), Visa (V), Exxon Mobil (XOM), Costco (COST), and SPDR Gold Shares (GLD)
- **Data:** monthly returns, Feb 2015 to Feb 2025 (121 months), plus the Fama-French risk-free rate and market return
- **Optimization:** Excel Solver, with each weight between 3% and 30%
  - **Optimal:** maximize the Sharpe ratio
  - **Min variance:** minimize standard deviation
  - **Max return:** maximize expected return
- **Metrics:** expected return, standard deviation, Sharpe, Sortino, max drawdown, 5% VaR, and growth of $100K

![Growth of $100,000](images/enigma-growth.svg)

## Results

| | Optimal | Min variance | Max return | Market* |
|---|---:|---:|---:|---:|
| Expected return | **20.5%** | 17.7% | 30.5% | 10.9% |
| Standard deviation | 13.6% | **12.4%** | 30.8% | 15.9% |
| Sharpe ratio | **1.19** | 1.08 | 0.85 | 0.41 |
| Sortino ratio | **1.87** | 1.59 | 1.52 | 0.55 |
| Max drawdown | −20.3% | **−14.5%** | −45.8% | −25.5% |
| $100K became | $774K | $590K | $2.08M | $292K |

Risk-free rate: 4.3%.

\*Market = Fama-French U.S. market return, Feb 2015 to Dec 2024, from the workbook's data tab. It is measured with the same formulas as the portfolios.

![Portfolio weights](images/enigma-weights.svg)

**Recommendation: the optimal portfolio.** It has the best risk-adjusted return (Sharpe 1.19, Sortino 1.87) and an expected return about double the 10% goal. Its drawdown is also smaller than the market's.

- **Min variance** suits a more cautious client.
- **Max return** only suits a client who can live through a 46% drop.

## Limitations
- Mean-variance optimization assumes past returns, volatility, and correlations will continue.
- It treats risk as standard deviation.
- It ignores taxes, fees, inflation, rebalancing, and withdrawal timing.
- The 2015–2025 period was unusually strong for large tech stocks.

## Files
| File | What it is |
|---|---|
| `Enigma-Portfolio-Model.xlsx` | Excel model: data, Solver setups, and risk metrics for each portfolio |
| `Enigma-Presentation.pptx` | Client presentation slides |
| `images/` | Charts used on the portfolio site |

*Team project with three classmates for BFIN 423, Financial Management Cases.*
