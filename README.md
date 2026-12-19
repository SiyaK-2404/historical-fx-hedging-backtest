
# Multi-Currency FX Hedging Backtest

A historical backtesting framework for evaluating foreign exchange (FX) hedging strategies across a multi-currency international portfolio. The project compares unhedged exposure, forward contracts, and options-based hedging to understand their impact on portfolio returns, volatility, and downside risk.

## Overview

Multinational portfolios are exposed to fluctuations in foreign exchange rates, which can significantly affect investment returns. This project examines how different hedging strategies perform across historical market conditions and evaluates the trade-off between currency risk reduction and hedging costs.

The framework models a **USD 1 billion multi-currency portfolio** with exposure to four Asian markets:

- India (INR)
- China (CNY)
- Japan (JPY)
- South Korea (KRW)

Rather than relying on a single observation period, the analysis employs rolling one-year historical windows to evaluate the consistency of each hedging strategy across different market conditions.

## Hedging Strategies

The framework evaluates three approaches:

### 1. No Hedge
The portfolio remains fully exposed to foreign exchange movements. Returns reflect the combined impact of underlying portfolio performance and currency fluctuations.

### 2. Forward Hedge
Currency exposure is hedged using forward contracts, allowing exchange rates to be locked in for a future settlement date. This strategy is evaluated for its ability to reduce FX-related uncertainty.

### 3. Option Hedge
The portfolio uses at-the-money (ATM) currency options to manage adverse exchange rate movements while retaining potential upside from favourable currency movements. Option premium costs are incorporated into the analysis.

## Methodology

The backtesting framework follows a rolling historical evaluation approach:

1. Historical FX data is used to construct currency exposure across the four markets.
2. One-year rolling observation windows are generated.
3. Each of the three hedging strategies is evaluated over the same historical windows.
4. Portfolio returns and risk measures are calculated for each strategy.
5. Results are aggregated and compared to assess the risk-return trade-offs of alternative hedging approaches.

The framework conducts **257 rolling backtests**, enabling comparisons across multiple historical market environments rather than relying on a single period.

## Performance Evaluation

The strategies are evaluated using the following measures:

| Metric | Purpose |
|---|---|
| Portfolio Returns | Measures overall portfolio performance |
| Volatility | Quantifies variability in portfolio returns |
| Downside Risk | Evaluates exposure to adverse portfolio outcomes |
| Option Premium Costs | Captures the cost associated with options-based hedging |

The analysis focuses on understanding how much risk each strategy mitigates and whether the reduction in currency exposure justifies the associated hedging costs.

## Technology Stack

- **Python** – Core implementation
- **Pandas** – Historical data manipulation and rolling-window analysis
- **NumPy** – Numerical computations and portfolio calculations
- **Matplotlib** – Performance visualisation and comparative analysis
- **Jupyter Notebook** – Interactive research and backtesting environment

## Repository Structure

```text
historical-fx-hedging-backtest/
│
├── code.ipynb          # Backtesting implementation and analysis
├── casestudyexcel.xlsx # Supporting case study and calculations
├── casestudyppt.pptx   # Project presentation
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or Google Colab

### Installation

Clone the repository:

```bash
git clone https://github.com/SiyaK-2404/historical-fx-hedging-backtest.git
cd historical-fx-hedging-backtest
```

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib openpyxl
```

### Running the Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook code.ipynb
```

Alternatively, upload `code.ipynb` to Google Colab and execute the notebook cells sequentially.

## Key Objective

The central objective is to identify how alternative FX hedging strategies influence portfolio-level risk and returns across varying historical market conditions.

By comparing unhedged, forward-hedged, and options-hedged exposures through a consistent rolling backtesting framework, the project provides a quantitative basis for evaluating currency risk management decisions in multi-currency portfolios.

## Disclaimer

This project is intended for historical research and educational purposes. Backtested performance does not guarantee future results and should not be interpreted as investment advice.
