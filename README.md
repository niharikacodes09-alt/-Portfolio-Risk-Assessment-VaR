# Portfolio Risk Assessment & 1-Day 95% VaR Calculation

This project quantifies the daily financial risk of a four-stock equity portfolio by calculating the **1-Day 95% Value at Risk (VaR)** using Python.

### Key Highlights
- Fetched historical stock price data and computed daily log-returns and summary statistics (mean, variance, skewness, kurtosis).
- Fitted Normal and Student's t distributions to return data and built 95% confidence intervals.
- Calculated 1-Day 95% VaR using Parametric (Normal & Student's t) and Historical Simulation methods.
- Performed hypothesis testing to evaluate whether mean returns differ significantly from zero.

### Tools & Libraries
- **Language:** Python
- **Libraries:** Pandas, NumPy, SciPy, Matplotlib, yfinance
