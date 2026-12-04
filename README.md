# Explore-the-relationship-between-trader-performance-and-market-sentiment

# Trader Behavior Insights

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)

> Does market sentiment predict how traders perform? This project merges Hyperliquid trader data with the Fear & Greed index to find out.

---

## Overview

Analysis of Hyperliquid trader data merged with Fear & Greed index to understand if market sentiment predicts trade outcomes.

## 📊 Key Results

- Sentiment score shows **minimal predictive power** for per-trade PnL.
- **Execution price and trade side (buy/sell) dominate** predictive importance.
- RandomForest baseline: **strong ROC AUC (0.94)**, driven largely by the execution_price signal.

## 📂 Dataset

- `historical_data.csv` — Hyperliquid trader history (compressed as `historical_data.csv.gz` in the repo)
- `fear_greed_index.csv` — Fear & Greed index, merged on date to add a daily sentiment score per trade

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| Python | Programming Language |
| Pandas | Data merging & preparation |
| Scikit-Learn | RandomForest baseline model |
| Jupyter Notebook | Analysis & visualization |

## 📁 Project Structure

```
├── Notebook.ipynb           # Full analysis notebook
├── historical_data.csv.gz   # Hyperliquid trader data (compressed)
├── fear_greed_index.csv     # Fear & Greed index
├── README.md
└── results/                 # Exported plots (optional)
```

## ▶️ How to run

1. Put `historical_data.csv` and `fear_greed_index.csv` in the project folder.
2. Open the notebook and run cells in order.
3. Inspect `results/` for exported plots (optional).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## Author

**Aditya Jaypalsing Patil**
Email: [adityapatil11aj@gmail.com](mailto:adityapatil11aj@gmail.com)
LinkedIn: [https://www.linkedin.com/in/aditya-patil-aj7900/](https://www.linkedin.com/in/aditya-patil-aj7900/)
