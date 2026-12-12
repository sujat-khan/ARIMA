# ARIMA (AutoRegressive Integrated Moving Average)

## 1. Introduction to ARIMA

ARIMA is a statistical time-series forecasting model used to predict future values based on historical observations.

For example, imagine working at a financial institution and wanting to predict daily loan disbursement amounts based on historical loan disbursements.

ARIMA learns patterns from previous observations and the errors made by previous predictions to forecast future values.

ARIMA consists of three components:

1. **AR (AutoRegressive):** Uses past values to predict future values.
2. **I (Integrated):** Makes the time series stationary using differencing.
3. **MA (Moving Average):** Uses past forecasting errors to improve predictions.

ARIMA is represented as:

\[
ARIMA(p,d,q)
\]

Where:

| Parameter | Meaning | Purpose |
|---|---|---|
| p | AR order | Number of past observations used |
| d | Differencing order | Number of times differencing is applied |
| q | MA order | Number of past forecast errors used |

---

## 2. AR – AutoRegressive

The fundamental idea behind AutoRegression is that **the current value depends on previous observations.**

Suppose daily loan disbursement data looks like this:

| Day | Loan Disbursement |
|---|---:|
| Monday | 100 |
| Tuesday | 110 |
| Wednesday | 120 |
| Thursday | 130 |
| Friday | ? |

If historical values show a consistent pattern, the model uses previous observations to predict Friday's value.

For example, an AR(2) model uses the previous two observations.

### Mathematical representation

\[
Y_t = c + \phi_1Y_{t-1}+\phi_2Y_{t-2}+\epsilon_t
\]

Where:

- \(Y_t\): Current value.
- \(Y_{t-1}\): Previous observation.
- \(Y_{t-2}\): Observation two periods ago.
- \(\phi_1,\phi_2\): Model coefficients learned during training.
- \(c\): Constant.
- \(\epsilon_t\): Random error.

### Visual representation

```mermaid
flowchart TD
    A["Observation at t-2"] --> C["AR(2) Model"]
    B["Observation at t-1"] --> C
    C --> D["Predict Observation at t"]
```

**Intuition:** If the last two days had high loan disbursements, that information helps predict today's disbursement.

The model learns how strongly previous observations influence the current observation.

---

## 3. I – Integrated (Differencing)

This is one of the most important concepts in ARIMA.

ARIMA generally requires the time series to be **stationary**.

### What is stationarity?

A stationary time series has statistical properties that remain approximately constant over time.

The main properties are:

1. Mean remains constant.
2. Variance remains constant.
3. Autocorrelation structure does not change over time.

Consider this example:

| Day | Loan Disbursement |
|---|---:|
| Monday | 100 |
| Tuesday | 110 |
| Wednesday | 120 |
| Thursday | 130 |
| Friday | 140 |

There is an increasing trend.

The mean is changing over time, so this series is not stationary.

### How does differencing solve this?

Differencing calculates the difference between consecutive observations.

First-order differencing:

\[
Y'_t=Y_t-Y_{t-1}
\]

Our transformed dataset becomes:

| Day | Original Value | Differenced Value |
|---|---:|---:|
| Monday | 100 | - |
| Tuesday | 110 | 10 |
| Wednesday | 120 | 10 |
| Thursday | 130 | 10 |
| Friday | 140 | 10 |

Now, the differenced series is constant at 10.

This is a stationary series.

### Visual representation

```mermaid
flowchart TD
    A["Original Time Series"] --> B["Check Stationarity"]
    B --> C{"Stationary?"}
    C -->|Yes| D["No Differencing Required"]
    C -->|No| E["Apply Differencing"]
    E --> F["Check Stationarity Again"]
    F --> G{"Stationary?"}
    G -->|Yes| H["Proceed with AR and MA"]
    G -->|No| I["Consider Additional Differencing"]
    I --> F
```

### What does d represent?

| d | Meaning |
|---|---|
| 0 | No differencing |
| 1 | First-order differencing |
| 2 | Second-order differencing |

Second-order differencing means applying differencing again to the already differenced series.

**Important:** Differencing does not guarantee stationarity. The transformed series must still be evaluated.

### Statistical tests for stationarity

**1. ADF (Augmented Dickey-Fuller) Test**

The ADF test checks for a unit root.

Hypotheses:

- Null hypothesis (H0): The series has a unit root (non-stationary).
- Alternative hypothesis (H1): The series is stationary.

Interpretation:

| P-value | Interpretation |
|---|---|
| Below 0.05 | Reject H0; evidence of stationarity |
| Above 0.05 | Insufficient evidence to reject H0 |

**2. KPSS Test**

KPSS is another statistical test used to assess stationarity.

Its hypotheses are opposite to those of ADF:

- Null hypothesis (H0): The series is stationary.
- Alternative hypothesis (H1): The series is non-stationary.

Using both tests can provide complementary evidence about stationarity.

---

## 4. MA – Moving Average

This component is slightly confusing because it is not the same as a simple moving average.

The MA component uses **previous forecasting errors to predict the current value.**

Let's understand with an example.

Suppose your model makes the following predictions:

| Day | Actual | Predicted | Error |
|---|---:|---:|---:|
| Monday | 100 | 95 | +5 |
| Tuesday | 110 | 105 | +5 |
| Wednesday | 120 | ? | ? |

An MA(1) model considers the previous period's forecast error when predicting the current value.

### Mathematical representation

\[
Y_t = \mu+\epsilon_t+\theta_1\epsilon_{t-1}
\]

Where:

- \(\mu\): Mean of the series.
- \(\epsilon_t\): Current random error.
- \(\epsilon_{t-1}\): Previous forecasting error.
- \(\theta_1\): Learned coefficient.

**Intuition:** If the model consistently underestimated the previous observation, the previous error can help correct its next prediction.

Note that MA models use past errors, not simply past actual observations.

### Visual representation

```mermaid
flowchart TD
    A["Previous Forecast"] --> C["Calculate Forecast Error"]
    B["Previous Actual Value"] --> C
    C --> D["Previous Error"]
    D --> E["MA(1) Model"]
    E --> F["Current Prediction"]
```

---

## 5. Putting Everything Together: ARIMA

Now combine all three components.

\[
ARIMA(p,d,q)
\]

| Component | Meaning | Role |
|---|---|---|
| AR | AutoRegressive | Uses previous observations |
| I | Integrated | Applies differencing |
| MA | Moving Average | Uses previous forecast errors |

### How ARIMA works

```mermaid
flowchart TD
    A["Historical Time Series Data"] --> B["Check Stationarity"]
    B --> C{"Is Series Stationary?"}
    C -->|No| D["Apply Differencing"]
    D --> B
    C -->|Yes| E["Identify p and q using ACF/PACF"]
    E --> F["Fit ARIMA Model"]
    F --> G["Estimate Model Parameters"]
    G --> H["Check Residuals"]
    H --> I{"Residuals Look Like White Noise?"}
    I -->|No| J["Reconsider Model Specification"]
    J --> F
    I -->|Yes| K["Generate Forecast"]
    K --> L["Reverse Differencing"]
    L --> M["Forecast in Original Scale"]
```

### Example: ARIMA(2,1,1)

Suppose you train an ARIMA(2,1,1) model.

This means:

- p = 2: Uses two previous observations of the differenced series.
- d = 1: Applies first-order differencing.
- q = 1: Uses one previous forecast error.

The model learns how changes in daily loan disbursement depend on previous changes and previous prediction errors.

In mathematical terms, the model operates on the differenced series:

\[
\Delta Y_t = Y_t-Y_{t-1}
\]

\[
\Delta Y_t =
c+\phi_1\Delta Y_{t-1}
+\phi_2\Delta Y_{t-2}
+\epsilon_t+\theta_1\epsilon_{t-1}
\]

The resulting forecasts are then transformed back to the original scale by reversing differencing.

---

## 6. How Do We Select p, d, and q?

This is a common data science interview question.

There are three important techniques:

1. ADF test: Determine d.
2. ACF: Identify potential q values.
3. PACF: Identify potential p values.

### A. ADF Test – Determine d

The Augmented Dickey-Fuller test helps determine whether the time series is stationary.

- If the original series is stationary, d = 0 may be appropriate.
- If first-order differencing makes it stationary, d = 1.
- If second-order differencing is required, d = 2.

Avoid excessive differencing because it can introduce unnecessary complexity and artificial autocorrelation.

### B. ACF – Determine q

ACF stands for Autocorrelation Function.

It measures the correlation between observations and their lagged values.

For example:

- Lag 1: Correlation between today's value and yesterday's value.
- Lag 2: Correlation between today's value and the value two periods ago.
- Lag 3: Correlation between today's value and the value three periods ago.

ACF is particularly useful for identifying the MA order.

**Theoretical identification guideline:**

For a pure MA(q) process, ACF typically cuts off after lag q.

### C. PACF – Determine p

PACF stands for Partial Autocorrelation Function.

It measures the relationship between observations at different lags after controlling for intermediate lags.

For example, PACF at lag 2 measures the direct relationship between today's value and the value two periods ago after accounting for lag 1.

PACF is particularly useful for identifying the AR order.

**Theoretical identification guideline:**

For a pure AR(p) process, PACF typically cuts off after lag p.

### ACF vs PACF

| Feature | ACF | PACF |
|---|---|---|
| Full form | Autocorrelation Function | Partial Autocorrelation Function |
| Measures | Total correlation at different lags | Direct correlation after controlling for intermediate lags |
| Used to identify | MA order (q) | AR order (p) |
| Typical cutoff | MA(q) | AR(p) |

**Important:** These are theoretical identification guidelines, not rigid rules. Real-world ACF/PACF plots can be less clear, particularly for mixed ARMA processes.

### D. AIC and BIC

After identifying potential p, d, and q values, compare different candidate models.

Two commonly used metrics are:

- AIC: Akaike Information Criterion.
- BIC: Bayesian Information Criterion.

Both balance model fit and model complexity.

Generally, lower AIC/BIC indicates a preferable model among comparable candidates.

---

## 7. ARIMA vs SARIMA

What if your loan disbursement data has weekly or monthly seasonality?

For example:

- Loan disbursements increase around the beginning of every month.
- Business activity decreases on weekends.
- Loan demand increases during certain months.

Standard ARIMA does not explicitly model seasonal patterns.

This is where SARIMA comes in.

### SARIMA

\[
SARIMA(p,d,q)(P,D,Q)_s
\]

The additional parameters represent seasonal AR, differencing, and MA components.

| Parameter | Meaning |
|---|---|
| p | Non-seasonal AR |
| d | Non-seasonal differencing |
| q | Non-seasonal MA |
| P | Seasonal AR |
| D | Seasonal differencing |
| Q | Seasonal MA |
| s | Seasonal period |

For daily data with weekly seasonality, you might start by investigating a seasonal period of 7.

For monthly data with yearly seasonality, the seasonal period is typically 12.

---

## 8. ARIMA vs Other Forecasting Models

As a Senior Data Scientist, it is important to understand when ARIMA is appropriate and when alternative models should be considered.

| Model | Best Suited For |
|---|---|
| ARIMA | Non-seasonal univariate time series |
| SARIMA | Time series with seasonality |
| SARIMAX | Seasonality and external variables |
| Exponential Smoothing | Trend and seasonality |
| Prophet | Trend, seasonality, holidays |
| XGBoost | Nonlinear patterns with engineered lag features |
| LSTM | Complex sequential patterns with sufficient data |

### Limitations of ARIMA

1. Primarily models linear relationships.
2. Standard ARIMA is univariate.
3. Requires careful stationarity and residual analysis.
4. Can struggle with complex nonlinear patterns.
5. Forecasting uncertainty generally increases with forecast horizon.
6. Can be sensitive to structural changes in the underlying time series.

### When should you use ARIMA?

ARIMA is a good starting point when:

- You have historical time-series data.
- The target variable has meaningful autocorrelation.
- The series can be made stationary.
- The underlying patterns are reasonably linear.
- You want an interpretable statistical forecasting model.

---

## 9. Python Implementation

You can implement ARIMA using the `statsmodels` library.

### Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn
```

### Train an ARIMA model

```python
import pandas as pd
from statsmodels.tsa.arima.model import ARIMA

# Load historical loan disbursement data
df = pd.read_csv("loan_data.csv")

# Convert date to datetime
df['date'] = pd.to_datetime(df['date'])

# Set date as index
df = df.set_index('date').sort_index()

# Define target time series
y = df['loan_amount']

# Train ARIMA model
model = ARIMA(
    y,
    order=(2, 1, 1)
)

results = model.fit()

# Forecast next 7 days
forecast = results.forecast(steps=7)

print(forecast)
```

### Check stationarity using ADF

```python
from statsmodels.tsa.stattools import adfuller

result = adfuller(y.dropna())

print("ADF Statistic:", result[0])
print("P-value:", result[1])

if result[1] < 0.05:
    print("Series is stationary")
else:
    print("Series is non-stationary")
```

### Plot ACF and PACF

```python
import matplotlib.pyplot as plt

from statsmodels.graphics.tsaplots import (
    plot_acf,
    plot_pacf
)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

plot_acf(y.dropna(), lags=30, ax=axes[0])
axes[0].set_title("ACF Plot")

plot_pacf(y.dropna(), lags=30, ax=axes[1])
axes[1].set_title("PACF Plot")

plt.tight_layout()
plt.show()
```

### Evaluate the model

Use a time-based train/test split rather than randomly splitting time-series data.

```python
from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error
)
import numpy as np

# Time-based split
train_size = int(len(y) * 0.8)

train = y.iloc[:train_size]
test = y.iloc[train_size:]

# Fit model
model = ARIMA(
    train,
    order=(2, 1, 1)
)

results = model.fit()

# Forecast test period
predictions = results.forecast(steps=len(test))

# Evaluation
mae = mean_absolute_error(test, predictions)

rmse = np.sqrt(
    mean_squared_error(test, predictions)
)

print("MAE:", mae)
print("RMSE:", rmse)
```

For robust evaluation, consider rolling-origin or walk-forward validation, particularly when forecasting performance needs to be assessed across multiple time periods.

### Residual diagnostics

After fitting an ARIMA model, residuals should ideally behave like white noise.

This means:

- Mean approximately zero.
- No significant autocorrelation.
- Approximately constant variance.

You can inspect residuals using:

```python
results.plot_diagnostics(figsize=(12, 8))

import matplotlib.pyplot as plt

plt.tight_layout()
plt.show()
```

You can also use the Ljung-Box test to check for residual autocorrelation.

```python
from statsmodels.stats.diagnostic import acorr_ljungbox

print(
    acorr_ljungbox(
        results.resid,
        lags=[10, 20],
        return_df=True
    )
)
```

---

## 10. Interview Questions and Answers

### Q1. What is ARIMA?

ARIMA stands for AutoRegressive Integrated Moving Average. It is a statistical time-series forecasting model that combines previous observations, differencing, and previous forecasting errors to predict future values.

### Q2. What is the difference between AR and MA?

- AR uses previous actual observations to predict future values.
- MA uses previous forecasting errors to predict future values.

### Q3. Why do we need differencing?

Differencing helps remove trends and make a non-stationary time series stationary, allowing ARIMA to model the underlying temporal relationships more effectively.

### Q4. What is the difference between ACF and PACF?

ACF measures total correlation between observations and their lagged values, while PACF measures direct correlation after controlling for intermediate lags.

ACF helps identify q, while PACF helps identify p.

### Q5. What happens if we over-difference a time series?

Over-differencing can introduce artificial autocorrelation, increase variance, and make the model unnecessarily complex.

### Q6. What is the difference between ARIMA and SARIMA?

ARIMA models non-seasonal time-series patterns, whereas SARIMA extends ARIMA by incorporating seasonal autoregressive, differencing, and moving-average components.

### Q7. Can ARIMA handle multiple independent variables?

Standard ARIMA is primarily univariate. If you want to incorporate external variables, you can use ARIMAX or SARIMAX.

### Q8. How do you evaluate an ARIMA model?

Common evaluation metrics include:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error), when appropriate.

Additionally, inspect residuals to ensure that they do not contain significant unexplained autocorrelation.

### Q9. What is the difference between ARIMA and LSTM?

| Feature | ARIMA | LSTM |
|---|---|---|
| Model type | Statistical | Deep Learning |
| Relationships | Primarily linear | Can learn nonlinear relationships |
| Data requirement | Can work with relatively small datasets | Usually benefits from larger datasets |
| Interpretability | Relatively high | Lower |
| Feature handling | Primarily univariate | Can handle multivariate inputs |
| Computational cost | Generally lower | Generally higher |
| Long-term dependencies | Limited by model specification | Can learn complex sequential dependencies |

### Q10. Why would you choose ARIMA over XGBoost or LSTM?

I would consider ARIMA when the time series has relatively stable, linear temporal relationships, meaningful autocorrelation, and a limited number of observations.

It provides a relatively interpretable baseline with lower computational overhead.

However, if the data contains nonlinear patterns, multiple external variables, or complex relationships, I would benchmark models such as XGBoost or LSTM as well.

---

## 11. Important Takeaways

| Concept | Remember |
|---|---|
| AR | Uses previous observations |
| I | Uses differencing to achieve stationarity |
| MA | Uses previous forecasting errors |
| p | Number of AR lags |
| d | Number of differencing operations |
| q | Number of MA lags |
| ADF | Tests for a unit root |
| KPSS | Tests stationarity |
| ACF | Helps identify MA order |
| PACF | Helps identify AR order |
| AIC/BIC | Compare model fit and complexity |
| SARIMA | Handles seasonal patterns |
| SARIMAX | Incorporates external variables |

### My recommendation for interview preparation

Make sure you understand the following concepts particularly well:

1. Stationarity and differencing.
2. AR vs MA.
3. ACF vs PACF.
4. How to determine p, d, and q.
5. ARIMA vs SARIMA vs SARIMAX.
6. Residual diagnostics and white noise.
7. ARIMA vs XGBoost vs LSTM.
8. Time-series cross-validation and data leakage.

These concepts frequently come up in Senior Data Scientist interviews, particularly when discussing forecasting projects.
