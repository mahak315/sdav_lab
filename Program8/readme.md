# Program 8 – Time Series Analysis

## Aim
To perform time series analysis using decomposition, smoothing techniques, stationarity testing and ARIMA modelling.

## Theory

Time Series Analysis is a statistical technique used to study data collected over a period of time. It helps identify patterns, trends and seasonal variations in the data and is useful for forecasting future values.

The main concepts used in this program are:

**1. Time Series Decomposition**

Decomposition separates a time series into three main components:
- **Trend:** Represents the long-term increase or decrease in data.
- **Seasonality:** Represents repeating patterns occurring at regular intervals.
- **Residual:** Represents random variations that cannot be explained by trend or seasonality.

**2. Moving Average Smoothing**

Moving averages are used to smooth fluctuations in data and identify the underlying trend. In this program, moving averages of 3, 6 and 12 periods are calculated.

**3. Exponential Smoothing**

Exponential smoothing assigns more importance to recent observations while making predictions. Holt-Winters smoothing considers the level, trend and seasonal components of a time series.

**4. Stationarity**

A stationary time series has statistical properties such as mean and variance that remain relatively constant over time. The Augmented Dickey-Fuller (ADF) test is used to check stationarity. Differencing can be applied to make a non-stationary series stationary.

**5. ACF and PACF**

- **ACF (Autocorrelation Function):** Measures the correlation between observations and their previous values at different lags.
- **PACF (Partial Autocorrelation Function):** Measures the correlation between observations at a particular lag after removing the effects of intermediate lags.

**6. ARIMA Model**

ARIMA stands for AutoRegressive Integrated Moving Average. It is used for forecasting time series data and consists of three parameters:
- **AR (p):** Uses previous observations.
- **I (d):** Applies differencing to make the series stationary.
- **MA (q):** Uses previous forecast errors.

Seasonal ARIMA also considers repeating seasonal patterns in the data.

## Lab Program Explanation

The program begins by generating a synthetic monthly time series containing 72 observations from January 2018. The data is created using a combination of an increasing trend, yearly seasonal variations and random noise.

The following operations are performed:

1. **Time Series Decomposition:** The `seasonal_decompose()` function is used to separate the data into trend, seasonal and residual components. An additive model with a seasonal period of 12 is considered.

2. **Moving Average:** Moving averages with window sizes of 3, 6 and 12 are calculated using the `rolling()` function to smooth the time series and observe its trend.

3. **Holt-Winters Smoothing:** The `ExponentialSmoothing()` model is applied with additive trend and seasonality. The fitted model is used to forecast future values.

4. **Stationarity Test:** The `adfuller()` function performs the Augmented Dickey-Fuller test on the original time series. First-order differencing is then applied, and the test is repeated to check whether the series has become stationary.

5. **ACF and PACF Analysis:** The `plot_acf()` and `plot_pacf()` functions are used on the differenced series to study autocorrelation patterns.

6. **ARIMA Modelling:** The dataset is divided into training and testing sets, with the last 12 observations reserved for testing. A seasonal ARIMA model with order (1,1,1) and seasonal order (1,1,1,12) is fitted using the training data.

7. **Forecasting:** The fitted model predicts the next 12 observations. The predicted values are compared with the actual test values using RMSE and MAPE to evaluate forecasting accuracy.

Finally, plots are generated to compare the actual and forecasted values and visualize the different time series components.

## Output and Result

The following results were obtained:

- The original time series was found to be non-stationary with an ADF p-value of 0.9976.
- After first-order differencing, the series became stationary with an ADF p-value close to 0.
- Moving Average RMSE:
  - MA(3): 7.8077
  - MA(6): 14.5240
  - MA(12): 14.5975
- Holt-Winters smoothing RMSE: 4.0972
- ARIMA model AIC: 307.3881
- ARIMA model BIC: 316.6389
- **ARIMA Forecast RMSE:** 4.4580
- **ARIMA Forecast MAPE:** 2.48%

Thus, time series decomposition, smoothing, stationarity testing and seasonal ARIMA forecasting were successfully performed.
