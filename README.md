## Project Title : 
Trader performane vs Market sentiment Analysis

## Objective:
Analyze how market sentiment (Fear/Greed) relates to trader behavior and performance using trading data. The goal is to identify patterns that can help improve trading strategies.

## Datasets
1. Bitcoin Market Sentiment Data
   - Columns: Date, Classification (Fear/Greed)
2. Historical Trader Data (Hyperliquid)
   - Columns include: account, direction, size_usd, closed_pnl, timestamp, crossed, etc.
   - 
## Steps Performed
1. Data Cleaning
   - Handled missing values
   - Converted timestamps to date format
   - Standardized column names

2. Data Preparation
   - Extracted date and minute from timestamp
   - Created new metrics (PnL, win rate, trade frequency)

3. Analysis
   - Trade direction distribution
   - Crossed vs non-crossed PnL comparison
   - Trader segmentation (frequent/infrequent, consistent/inconsistent)
   - Trade size vs PnL relationship

 ## Key Insights
- Strong bullish bias observed (open long trades dominant)
- Passive (non-crossed) trades are more profitable
- Majority of traders are inconsistent
- Larger trade sizes increase risk but not guaranteed profit
- Trading activity varies across time intervals

- ## Actionable Strategies
1. Prefer passive (limit) orders to improve execution and profitability
2. Maintain disciplined position sizing to control risk and avoid large losses
