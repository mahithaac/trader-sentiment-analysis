# Trader Behavior vs Market Sentiment Analysis

## Objective
Analyze how Bitcoin market sentiment relates to trader behavior and performance on Hyperliquid.

## Datasets
- Bitcoin Fear & Greed Index
- Hyperliquid Historical Trader Data

## Methodology
- Data cleaning and preprocessing
- Daily-level merge of sentiment with trade data
- Feature engineering (PnL, win rate, trade frequency, direction bias)
- Trader segmentation (frequency & consistency)
- Simple predictive modeling (bonus)

## Key Insights
- Traders achieve higher average PnL during Greed regimes
- Traders take larger position sizes during Fear regimes
- Direction bias shifts meaningfully across sentiment conditions
- Low-frequency traders outperform significantly during Greed
- Consistent traders are resilient across all regimes

## Strategy Implications
- Reduce exposure during Fear due to higher volatility and larger trade sizes
- During Greed, controlled short bias may improve risk-adjusted returns
- Prioritize positions for consistent traders

## How to Run
Open the notebook:
`TraderSentimentAnalysis.ipynb`

All analysis is self-contained in this notebook.
