# HDFC Bank Portfolio Risk Analysis Using VaR and Stress Testing

## Project Overview
This project analyzes the financial risk of HDFC Bank (HDFCBANK.NS) using historical stock market data.

The main objective is to understand potential portfolio losses under normal market conditions and extreme market situations.

Two major risk analysis techniques are used:
- Value at Risk (VaR)
- Stress Testing

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yFinance
- Google Colab / Jupyter Notebook

## Data Source
Historical stock market data is collected using the Yahoo Finance API through the yFinance library.

**Stock Symbol:** HDFCBANK.NS

**Company:** HDFC Bank Limited

**Data Fields:**
- Open
- High
- Low
- Close
- Volume
- Dividends
- Stock Splits

## Risk Analysis Methods

### 1. Value at Risk (VaR)
Historical VaR is calculated to estimate potential daily portfolio losses.

Two confidence levels are considered:
- 95% Confidence Level
- 99% Confidence Level

### 2. Stress Testing
Stress testing evaluates portfolio performance under extreme market conditions.

**Scenario 1: Equity Market Fall**
- Assumed market decline: 15%
- Initial portfolio value: 974.78
- New portfolio value: 828.56
- Estimated loss: 146.22

**Scenario 2: Banking Sector Fall**
- Assumed banking stock decline: 10%
- Initial portfolio value: 974.78
- New portfolio value: 877.30
- Estimated loss: 97.48

## Results

| Risk Measure | Result |
|---|---:|
| 95% 1-Day Historical VaR | -1.93% |
| 99% 1-Day Historical VaR | -3.58% |
| Scenario 1 Loss | 15% |
| Scenario 2 Loss | 10% |

## Visualizations
The project includes:
- Portfolio value comparison under different stress scenarios.
- Percentage loss comparison under stress scenarios.

## Risk Management Recommendations

1. **Diversification:** Invest across different asset classes to reduce concentration risk.
2. **Hedging:** Consider suitable hedging strategies to manage downside risk.
3. **Monitoring:** Regularly monitor stock performance and portfolio risk.
4. **Stress Testing:** Test the portfolio under different market conditions.

## Conclusion
This project demonstrates how Value at Risk and Stress Testing can help measure financial risk.

The analysis shows that a portfolio concentrated in a single banking stock can face significant losses during market downturns.

Diversification and proper risk management are important for controlling portfolio risk.

## Author
**Drashti Peshivadiya**

MBA (FinTech)
