# econ5200-lab21-forecasting
# Forecasting CPI and Market Volatility

## Objective

I diagnosed and repaired a forecast of U.S. consumer prices, compared three forecasters across multiple years, and measured how long S&P 500 volatility shocks persist.

## Methodology

- I corrected the ADF decision for CPI, excluded start-up residuals from the Ljung–Box test, and fitted a SARIMA with 12-month seasonality.
- I fitted a GARCH(1,1) model to daily S&P 500 log returns and estimated the half-life of a shock to conditional variance.
- I scored 12-month CPI forecasts at 11 expanding-window origins using MASE and packaged the backtest in [`src/forecast_evaluation.py`](src/forecast_evaluation.py).

## Key Findings

- SARIMA recovered the seasonal pattern in monthly CPI changes. Its Ljung–Box p-values were 0.0144 and 0.0183 at lags 12 and 24, indicating that some residual autocorrelation remained.
- A shock to S&P 500 conditional variance had an estimated half-life of **39.5 trading days**.
- Mean MASE was **0.4719** for SARIMA, **0.6178** for ARIMA(2,1,1), and **1.6324** for seasonal naive. SARIMA beat nonseasonal ARIMA at 8 of 11 origins. All three performed worst from the June 2021 origin.
- Model orders were chosen on the full sample, and the final test window includes an interpolated October 2025 CPI value.

## Run the Notebook

Open [`lab_ch21_diagnostic.ipynb`](lab_ch21_diagnostic.ipynb) to view the saved charts and outputs. To rerun it in Colab, add `FRED_API_KEY` as a Colab secret and enable notebook access. The notebook requests the October 9, 2026 vintage of CPI and downloads the course copy of the S&P 500 data.
