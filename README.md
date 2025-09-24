# Primetrade.ai Data Science Assignment

**Candidate:** Waseem Ibn Yousef C M
**Email:** cmwaseemyousef@gmail.com
**Phone:** +919746460363
**Location:** Kozhikode, Kerala, India
**GitHub:** https://github.com/cmwaseemyousef
**LinkedIn:** https://www.linkedin.com/in/waseemibnyousefcm

## Assignment Overview

This project analyzes the relationship between trader behavior and market sentiment using Bitcoin Fear & Greed Index data and historical trader data from Hyperliquid. The analysis identifies patterns in trading performance across different market sentiment regimes and classifies traders as contrarian or trend-following based on their performance.

## Project Structure

```
ds_waseem_ibn_yousef_cm/
├── notebook_1.ipynb          # Main analysis notebook (Google Colab compatible)
├── csv_files/                # Data files and results
│   ├── fear_greed_index.csv
│   ├── historical_data.csv
│   ├── sentiment_performance_results.csv
│   ├── win_rates_results.csv
│   └── trader_classification_results.csv
├── outputs/                  # Visualizations and charts
│   ├── primetrade_assignment_results.png
│   ├── comprehensive_trader_analysis.png
│   ├── sentiment_analysis_overview.png
│   └── trader_sentiment_analysis_final.png
├── ds_report.md             # Detailed analysis report
└── README.md               # This file
```

## Key Findings

### Performance by Sentiment Regime
- **Extreme Fear**: Highest average PnL ($197.37)
- **Neutral**: Highest win rate (49.3%)
- **Fear**: Largest volume of trades (6,535 trades)
- **Extreme Greed**: Lowest performance ($33.18 avg PnL)

### Trader Classification
- **Contrarian Traders**: Perform better during fear periods
- **Trend Followers**: Perform better during greed periods
- Strong negative correlation (-1.0) between Fear and Greed performance

### Strategic Insights
1. **Sentiment-Based Allocation**: Increase positions during Extreme Fear periods
2. **Risk Management**: Implement stricter controls during Extreme Greed conditions
3. **Trader Selection**: Prioritize contrarian traders for fear market opportunities

## Data Sources

1. **Bitcoin Fear & Greed Index**: 2,644 daily sentiment readings (2018-2025)
2. **Hyperliquid Historical Trader Data**: 10,000 trade sample with execution details

## Technologies Used

- **Python**: pandas, numpy, matplotlib, seaborn
- **Analysis**: Statistical correlation, performance aggregation
- **Visualization**: Multi-panel charts, distribution plots
- **Environment**: Jupyter Notebook (Google Colab compatible)

## How to Run

1. **Google Colab**:
   - Open `notebook_1.ipynb` in Google Colab
   - Upload the CSV files from `csv_files/` directory
   - Run all cells sequentially

2. **Local Environment**:
   ```bash
   pip install pandas numpy matplotlib seaborn
   jupyter notebook notebook_1.ipynb
   ```

## Results Summary

- **Total Trades Analyzed**: 9,994
- **Unique Accounts**: 3
- **Overall Profitability**: 36.7%
- **Best Performance Period**: Extreme Fear ($197.37 avg PnL)
- **Most Consistent Period**: Neutral (49.3% win rate)

## Contact Information

For any questions about this analysis or the implementation:

- **Name**: Waseem Ibn Yousef C M
- **Email**: cmwaseemyousef@gmail.com
- **Phone**: +919746460363
- **GitHub**: https://github.com/cmwaseemyousef
- **LinkedIn**: https://www.linkedin.com/in/waseemibnyousefcm

---

*This analysis demonstrates practical application of data science in cryptocurrency trading strategy development and provides actionable insights for algorithmic trading systems.*