# ARIMA & SARIMA Time-Series Forecasting

A hands-on time-series forecasting project demonstrating stationarity testing, differencing, ACF/PACF order selection, and comparing non-seasonal **ARIMA** against seasonal **SARIMA (`SARIMAX`)** on monthly data.

## Project Structure

- `ARIMA1.ipynb` — Main analysis notebook covering ADF stationarity tests, differencing, ACF/PACF plots, ARIMA vs. log-SARIMA modeling, Ljung-Box residual diagnostics, and a 12-month forecast.
- `dataset.csv` — Monthly time-series dataset (`204` observations from `1991-07-01` to `2008-06-01`, with `date` and `value` columns).
- `overview.md` — Detailed conceptual guide and interview notes on AR, I, MA, ARIMA, SARIMA, diagnostics, and Python examples.
- `how_to_find_p_q.pdf` — Reference guide on selecting `p` and `q` from PACF and ACF plots.
- `SARIMA.pdf` — Reference notes on seasonal ARIMA modeling.

## Workflow & Key Results

1. **Stationarity & Differencing (ADF Test):**
   - Original series (`d=0`): `p-value = 1.0000` (non-stationary)
   - First difference (`d=1`): `p-value = 0.1167` (still non-stationary due to 12-month seasonality)
   - Seasonal difference alone (`D=1, m=12`): `p-value = 0.2475`
   - First + seasonal difference (`d=1, D=1, m=12`): `p-value = 5.85e-05` (stationary)
   - Log transform + `d=1, D=1`: `p-value = 5.80e-05` (stationary, stabilizes growing variance)

2. **Model Comparison (80/20 Chronological Split):**
   - `ARIMA(1, 1, 1)` (selected over `ARIMA(1, 1, 2)` by lower AIC `855.52` vs. `857.14` and significant coefficients): **Test RMSE = `4.6243`**
   - `SARIMAX(1, 1, 1)(0, 1, 1, 12)` on `log(train)`: **Test RMSE = `1.4915`**
   - `SARIMAX(3, 1, 1)(0, 1, 1, 12)` on `log(train)`: passes Ljung-Box residual diagnostics after skipping the 13-month differencing burn-in (`lb_pvalue = 0.5585` at lag 12, `0.5791` at lag 24) and is refit on the full series to forecast `2008-07-01` through `2009-06-01`.

## Getting Started

1. **Create and activate a virtual environment** (or use the existing `myvenv`):
   ```powershell
   python -m venv myvenv
   .\myvenv\Scripts\Activate.ps1
   ```

2. **Install required packages:**
   ```powershell
   pip install numpy pandas matplotlib statsmodels scikit-learn jupyter
   ```

3. **Run the notebook:**
   Open `ARIMA1.ipynb` in VS Code or Jupyter (`jupyter notebook ARIMA1.ipynb`) and run the cells sequentially.
