<div align="center">

# 📈 Enigma 2.0: Building a $100K Retirement Portfolio

### ✨ Finding the best risk/return mix for a client's retirement, one Solver run at a time.

![Excel](https://img.shields.io/badge/Excel-DDEDF5?style=for-the-badge&logo=microsoftexcel&logoColor=32536B)
![Solver](https://img.shields.io/badge/Solver-E8DDF5?style=for-the-badge)
![Portfolio Theory](https://img.shields.io/badge/Portfolio%20Theory-F9E6AC?style=for-the-badge)
![Risk Metrics](https://img.shields.io/badge/Risk%20Metrics-FADADD?style=for-the-badge)

**Gonzaga University**

[📊 See the results](#-a-look-at-the-results) · [📗 Excel model](Enigma-Portfolio-Model.xlsx) · [🎤 Client slides](Enigma-Presentation.pptx) · [📂 Monthly returns](data/monthly_returns.csv) · [🌐 Case study](https://vuanhthule.com/project-enigma-portfolio.html)

</div>

---

## 🌷 A little about this project

Our "client" had **$100,000**, a **10-year horizon**, and needed at least a **10% expected annual return** to retire on time. As their consulting team, we had to recommend a diversified portfolio of **at least 10 securities** with the best risk/return trade-off, and explain it simply.

We picked ten securities across tech, finance, energy, retail, and gold. Then we used Excel Solver to build three portfolios from them and compared each one with the market.

## ✨ Project at a glance

| 🧺 Securities | 🗓️ Monthly data | ⚖️ Best Sharpe ratio | 💰 $100K became |
| :---: | :---: | :---: | :---: |
| **10** | **Feb 2015 – Feb 2025** | **1.19** | **$774K** |

**Securities:** Apple (AAPL), Microsoft (MSFT), Amazon (AMZN), Tesla (TSLA), Netflix (NFLX), JPMorgan Chase (JPM), Visa (V), Exxon Mobil (XOM), Costco (COST), and SPDR Gold Shares (GLD)

## 📊 A look at the results

<div align="center">

<img src="assets/enigma-growth.svg" alt="Growth of $100,000 in the optimal, minimum variance, and maximum return portfolios compared with the market" width="750">

*Growth of $100,000 in each portfolio, from our Excel model (log scale).*

</div>

| | ⚖️ Optimal | 🛡️ Min variance | 🚀 Max return | 🏛️ Market* |
| --- | :---: | :---: | :---: | :---: |
| Expected return | **20.5%** | 17.7% | 30.5% | 10.9% |
| Standard deviation | 13.6% | **12.4%** | 30.8% | 15.9% |
| Sharpe ratio | **1.19** | 1.08 | 0.85 | 0.41 |
| Sortino ratio | **1.87** | 1.59 | 1.52 | 0.55 |
| Max drawdown | −20.3% | **−14.5%** | −45.8% | −25.5% |
| $100K became | $774K | $590K | $2.08M | $292K |

<sub>Risk-free rate 4.3%. \*Market = Fama-French U.S. market return (Feb 2015 – Dec 2024) from the workbook, measured with the same formulas.</sub>

<div align="center">

<img src="assets/enigma-weights.svg" alt="Portfolio weights for each of the three portfolios" width="750">

*Weights chosen by Solver. Every holding stays between 3% and 30%.*

</div>

### 💡 Our recommendation: the optimal portfolio
It has the best risk-adjusted return and about double the client's 10% goal. Its worst drop is also smaller than the market's. Most of the money goes to **gold (26%), Microsoft (25%), Costco (20%), and JPMorgan (11%)**. Gold helps because it moves differently from stocks.

| Portfolio | 💗 Best for | 👍 Pros | 👎 Cons |
| --- | --- | --- | --- |
| ⚖️ **Optimal** | Most clients | Best Sharpe & Sortino, 20.5% return | Concentrated in a few names |
| 🛡️ **Min variance** | Cautious clients | Lowest volatility and drawdown | Least growth |
| 🚀 **Max return** | High risk tolerance | $100K → $2.08M | 46% worst drop, 60% in Tesla + Netflix |

## 🪄 How it works

| Step | What happens |
| --- | --- |
| 🧺 **Select** | Choose 10 securities with at least 10 years of monthly data |
| 📥 **Collect** | Pull monthly returns plus the Fama-French risk-free rate and market return |
| 🎯 **Optimize** | Run Excel Solver to maximize Sharpe, minimize variance, and maximize return (3%–30% per holding) |
| 📏 **Measure** | Calculate return, standard deviation, Sharpe, Sortino, max drawdown, and 5% VaR |
| 🤝 **Advise** | Compare with the market and match each portfolio to a client's risk tolerance |

## 📁 Explore the materials

| File | What's inside |
| --- | --- |
| [📗 Excel model](Enigma-Portfolio-Model.xlsx) | Data, Solver setups, and risk metrics for each portfolio |
| [🎤 Client slides](Enigma-Presentation.pptx) | Our presentation to the client |
| [📂 Monthly returns](data/monthly_returns.csv) | 121 months of returns for all 10 securities, plus the market and risk-free rate |
| [📋 Portfolio results](data/portfolio_results.csv) | Weights and risk/return statistics for each portfolio |
| [🖼️ Charts](assets/) | The two charts above |

## 🌱 What I learned

Building this model taught me how Solver constraints shape the answer. I also learned to read Sharpe, Sortino, drawdown, and VaR together instead of chasing one number. The hardest and most fun part was explaining the trade-offs simply enough for a client to choose.

## 🔒 A note on limitations

Mean-variance optimization assumes past returns, volatility, and correlations will repeat, and that returns are roughly normal. It doesn't account for taxes, trading costs, inflation, rebalancing, or when the client needs to withdraw money. Also, 2015–2025 was an unusually strong decade for big tech, so these results are a starting point for a retirement plan, not a promise.

---

<div align="center">

**Built with curiosity, spreadsheets, and a love for finance. 💗**

*Team project with three classmates · BFIN 423 Financial Management Cases*

[Personal Finance Health Checker](https://github.com/thule3002/personal-finance-health-checker) · [Spokane Housing Market Analysis](https://github.com/thule3002/spokane-housing-market-analysis) · [Costco WACC](https://github.com/thule3002/costco-wacc-analysis) · [Coffee Shop Customer Analysis](https://github.com/thule3002/coffee-shop-customer-analysis) · [Charles Book Club](https://github.com/thule3002/charles-book-club-classification) · [Back to my GitHub](https://github.com/thule3002)

</div>
