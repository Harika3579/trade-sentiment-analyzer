Trader Behavior vs Market Sentiment Analysis

Overview

This project analyzes the relationship between cryptocurrency market sentiment and trader performance using:

- Historical Hyperliquid trading data
- Bitcoin Fear & Greed Index data

The objective is to identify how market sentiment influences trading behavior, profitability, trading volume, and overall performance.

---

Datasets

1. Historical Trader Data

Contains trade-level information including:

- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side (BUY/SELL)
- Timestamp
- Closed PnL
- Fee

2. Bitcoin Fear & Greed Index

Contains daily market sentiment metrics:

- Date
- Fear & Greed Value (0–100)
- Sentiment Classification
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

Methodology

1. Data Cleaning and Preprocessing
2. Date Alignment and Dataset Merging
3. Exploratory Data Analysis (EDA)
4. Profitability Analysis
5. Trading Volume Analysis
6. Win Rate Analysis
7. Profit Factor Evaluation
8. Time-Series Performance Analysis

---

Key Analyses

Sentiment Distribution

Examined the distribution of trades across market sentiment categories.

Profitability by Sentiment

Compared trader profits and losses under different sentiment conditions.

Trade Size Analysis

Analyzed average trade sizes during Fear and Greed periods.

Buy vs Sell Behavior

Studied directional trading behavior across sentiment regimes.

Win Rate Analysis

Measured the percentage of profitable trades for each sentiment category.

Profit Factor

Calculated Gross Profit / Gross Loss to evaluate trading efficiency.

Daily Activity Analysis

Investigated:

- Daily trading volume
- Daily trade count
- Daily profitability

Time-Series Analysis

Compared cumulative trading performance against changes in the Fear & Greed Index.

---

Visualizations

- Sentiment Distribution
- Average PnL by Sentiment
- Trade Size by Sentiment
- Buy vs Sell Distribution
- Win Rate by Sentiment
- Profit Factor by Sentiment
- Daily Volume by Sentiment
- Daily Trade Frequency by Sentiment
- PnL vs Fear & Greed Value Scatter Plot
- Equity Curve vs Fear & Greed Index

---

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

Conclusion

The analysis explores how trader behavior changes across different market sentiment regimes and identifies patterns that can be used to develop more informed trading strategies. By combining trading activity with sentiment indicators, the project provides insights into risk-taking behavior, profitability trends, and market participation dynamics.

