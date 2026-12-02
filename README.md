# SPY Volatility Analysis

Forecasting next-day SPY volatility with regression models in Python.  
University of Southampton, Business Analytics coursework (May 2026).

## Question

Which prior-day market indicators help forecast the size of SPY's next daily price move?

## Data

- 326 cleaned trading-day observations, 2 January 2025 to 29 April 2026.
- Sources: Yahoo Finance (SPY, VIX and VVIX) and FRED (US 10-year Treasury yield).
- Outcome: the absolute daily log return on SPY.
- Predictors: prior-day SPY volatility, log trading volume, change in the US 10-year Treasury yield, VIX and VVIX.

## Method

- Compared four ordinary least squares regression models.
- Checked multicollinearity and tested coefficient significance using HC3 and HAC robust standard errors.
- Compared Models 3 and 4 on a chronological 80:20 train-test split using root mean squared error (RMSE) and mean absolute error (MAE).
- Tools: Python, pandas, NumPy, statsmodels, Matplotlib and Seaborn.

## Key findings

- Model 3 was the preferred specification. It used lagged SPY volatility, VIX, log trading volume and changes in the 10-year Treasury yield.
- Lagged VIX added information about next-day volatility after accounting for the other predictors (HC3 p = 0.029).
- Adding VVIX in Model 4 worsened both forecast metrics. Model 3's test RMSE was 0.00643 versus 0.00693 for Model 4, about 7.2% lower using the rounded figures. Its MAE was 0.00519 versus 0.00556.

## Why it matters

Position sizing and hedging decisions depend partly on how large the next price move might be. In this sample, VIX helped explain that magnitude, although individual daily forecasts still had substantial errors.

## Limitations

- A close-to-close return can hide large intraday swings. If SPY falls sharply and recovers before the close, the model records a quiet day.
- The test covered one ETF and one holdout period. Even the preferred model's mean absolute error was about 0.52 percentage points against an average daily move of 0.71% in the test set. Its accuracy in other market conditions remains untested.

## Files

- [SPY_Volatility_Report.pdf](SPY_Volatility_Report.pdf) contains the full report, Python code in Appendix A and supporting results in Appendix B.

## Author

Kanashima Naomi | [LinkedIn](https://www.linkedin.com/in/kanashimanaomi)

## Licence

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with attribution.
