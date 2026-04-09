{\rtf1\ansi\ansicpg936\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 #  LSTM-Based Multi-Factor Quantitative Trading Strategy\
\
\
##  1. Project Overview\
\
This project builds a **multi-factor LSTM-based trading strategy** for the CSI A50 constituents (2020\'962024).  \
It integrates **fundamental and technical factors**, uses an **LSTM model** for price forecasting,  \
and constructs a **confidence-weighted trading strategy** with full backtesting, cost modeling, and parameter optimization.\
\
**Workflow Summary:**\
1. Data Preparation \'97 Factor generation and cleaning  \
2. LSTM Model Training \'97 Predict stock prices and compute directional accuracy  \
3. Strategy Construction \'97 Use predicted signals and confidence weights  \
4. Parameter Optimization \'97 Grid search to find Sharpe-optimal configuration  \
5. Backtesting & Visualization \'97 Evaluate performance vs CSI A50 benchmark  \
\
---\
\
##  2. Strategy Logic\
\
### Signal Construction\
For each stock *i* on day *t*:\
\
\\\\[\
score(i,t) = \\\\hat\{r\}_\{i,t\} \\\\times directional\\\\_accuracy(i)\
\\\\]\
\
Where:  \
- \\\\(\\\\hat\{r\}_\{i,t\}\\\\): predicted return from the LSTM model  \
- \\\\(directional\\\\_accuracy(i)\\\\): stock-level prediction accuracy from validation set  \
\
---\
\
### Portfolio Selection\
- Apply a **confidence threshold** (default = 0.7) to filter low-confidence stocks.  \
- Select the top **K = 10** stocks with the highest scores.  \
- Allocate equal weights (equal-weight model performs better than z-score weighting).  \
- Rebalance **daily** to update the portfolio composition.  \
\
---\
\
### Transaction Cost Modeling\
| Cost Component | Value (bps) | Description |\
|----------------|--------------|-------------|\
| Buy Commission | 3.0 | Applied on buy trades |\
| Sell Commission | 3.0 | Applied on sell trades |\
| Stamp Duty | 5.0 | Sell-side tax (China A-share standard) |\
| Spread | 2.0 | Half-spread for bid\'96ask cost modeling |\
\
All costs are converted to decimal form via `bps2rate = 1 / 10000`.\
\
---\
\
##  3. Parameter Optimization\
\
A grid-search tuning module tests different parameter sets:\
\
| Parameter | Candidates | Description |\
|------------|-------------|-------------|\
| Confidence Threshold | 0.65, 0.7 | Filter threshold for signal reliability |\
| Number of Stocks (K) | 5, 10, 15 | Top-ranked stocks to include in portfolio |\
| Weighting Scheme | equal, z-score | Equal weighting or score-proportional weighting |\
| Rebalance Frequency | D | Daily (extendable to weekly/monthly) |\
\
The optimal configuration is determined by **maximum Sharpe ratio** across all tested combinations.  \
The final model uses:\
> **CONF_TH = 0.7**, **TOP_K = 10**, **equal weighting**, **daily rebalancing**\
\
---\
\
##  4. Backtesting Results (2024)\
\
| Metric | Value |\
|---------|--------|\
| Annualized Return | **32.47%** |\
| Sharpe Ratio | **1.16** |\
| Max Drawdown | **\uc0\u8722 12.6%** |\
| Calmar Ratio | **2.58** |\
| Annualized Excess Return | **+4.52%** |\
| Winning Rate | **51.3%** |\
\
The strategy significantly outperforms the CSI A50 benchmark, confirming the effectiveness of LSTM-driven confidence-weighted signals in alpha generation.\
\
---\
\
##  5. Key Insights\
\
- LSTM models capture nonlinear temporal dependencies in price movements.  \
- Confidence weighting improves robustness of predictive signals.  \
- Equal weighting yields higher Sharpe ratio than z-score weighting.  \
- Daily rebalancing maintains adaptiveness with controlled transaction costs.  }