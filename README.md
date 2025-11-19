# Explore-the-relationship-between-trader-performance-and-market-sentiment
# Trader Behavior Insights

## Overview
Analysis of Hyperliquid trader data merged with Fear & Greed index to understand if market sentiment predicts trade outcomes.

## Key Results
- Sentiment score shows minimal predictive power for per-trade PnL.
- Execution price and trade side (buy/sell) dominate predictive importance.
- RandomForest baseline: strong ROC AUC (example: 0.94) because of execution_price signal.

## How to run
1. Put `historical_data.csv` and `fear_greed_index.csv` in the project folder.
2. Open the notebook and run cells in order.
3. Inspect `results/` for exported plots (optional).

## Author
**Aditya Jaypalsing Patil**  
Email: [adityapatil0790@gmail.com](mailto:Adityapatil0790@gmail.com)  
LinkedIn: [https://www.linkedin.com/in/aditya-patil-aj7900/](https://www.linkedin.com/in/aditya-patil-aj7900/)

