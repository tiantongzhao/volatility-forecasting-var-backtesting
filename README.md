# Volatility Forecasting and VaR Backtesting for SPY

## Project Overview
This project analyzes and forecasts the volatility of SPY, the SPDR S&P 500 ETF, and evaluates how different volatility models translate into downside risk estimates through Value at Risk backtesting.

The workflow is organized into three stages:
1. exploratory analysis of SPY returns and realized volatility  
2. volatility model comparison using baseline, EWMA, and GARCH  
3. VaR construction and breach-rate backtesting  

## Data
- Asset: **SPY (SPDR S&P 500 ETF Trust)**
- Frequency: **Daily prices**
- Period: **Approximately 2016–2026**
- Source: **Downloaded CSV price history**

## Objectives
The project aims to:
- estimate realized volatility from daily returns
- compare simple and structured volatility forecasting models
- evaluate models under a forward-looking target
- translate volatility forecasts into 1-day VaR estimates
- assess downside risk calibration using backtesting

## Methods

### 1. Realized Volatility
Daily log returns were computed from SPY closing prices.  
Realized volatility was estimated as the **21-day rolling standard deviation of log returns**, annualized using √252.

### 2. Baseline Model
A persistence benchmark was used, where the current 21-day realized volatility served as the forecast.

### 3. EWMA Model
An **Exponentially Weighted Moving Average (EWMA)** model was implemented with λ = 0.94, assigning greater weight to recent squared returns.

### 4. GARCH Model
A **GARCH(1,1)** model was fit to daily log returns to model conditional variance as a function of past shocks and past variance.

### 5. Forward-Looking Evaluation
To avoid an overly favorable overlapping-window comparison, the forecasting target was redefined as **future 21-day realized volatility**.  
Models were compared using:
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

### 6. VaR Backtesting
Using model-implied volatility forecasts, the project constructed:
- **5% 1-day VaR**
- **1% 1-day VaR**

Backtesting was performed by comparing actual daily returns against the predicted VaR thresholds and calculating breach frequencies.

## Key Results
- Under a fairer forward-looking target, **EWMA and GARCH both outperformed the naive baseline** in volatility forecasting.
- **GARCH produced the lowest MSE and MAE**, making it the strongest model for forecasting future realized volatility in this project.
- In VaR backtesting, **EWMA produced the breach rate closest to the expected 5% level**.
- At the **1% VaR level**, all models produced breach rates above the expected 1%, suggesting that the normal VaR framework understates extreme downside risk.

## Main Takeaways
- Naive lagged-volatility baselines can appear very strong when evaluated against overlapping rolling-volatility targets.
- Forecast evaluation design matters as much as model choice.
- Better volatility forecast accuracy does not automatically imply better VaR calibration.
- Extreme downside risk is harder to capture under normality assumptions, especially at the 1% level.

## Project Structure
- `01_data_exploration.ipynb`  
  Exploratory analysis, log returns, realized volatility, and naive baseline intuition

- `02_volatility_models.ipynb`  
  Forward-looking volatility forecasting comparison using baseline, EWMA, and GARCH

- `03_var_backtesting.ipynb`  
  1-day VaR construction and backtesting at the 5% and 1% levels

## Tools Used
- Python
- pandas
- NumPy
- matplotlib
- arch

## How to Use

Run the notebooks in order:

1. `01_data_exploration.ipynb`
2. `02_volatility_models.ipynb`
3. `03_var_backtesting.ipynb`

Make sure the `SPY.csv` file is in the same project folder before running the notebooks.