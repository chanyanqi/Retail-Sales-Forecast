# What monthly retail sales should Singapore plan for in 2026
Can a seasonal time-series model forecast Singapore's monthly retail sales more accurately than repeating last year's pattern?

On a 24-month holdout, SARIMA reduced the average monthly error from S$131.83 million to S$86.35 million compared with seasonal naive. 
Using data through December 2025, the model projects S$51.57 billion in retail sales for 2026, around 1.0% above 2025. February has the lowest point forecast (S3.92 billion) and December has the highest (S$4.94 billion. The monthly profile helps time staffing and stock reviews. However, translating national sales value into store-level shifts or units requires local data. 

## Data and seasonality

The analysis uses SingStat’s estimated monthly retail sales values, measured in **S$ million**. The source CSV has one row per sales series and one column per month. Transposing it and converting labels such as `2025Dec` to dates produced a table with one row per month. [SingStat dataset](https://data.gov.sg/datasets/d_8c7032c995dd4c71bdc12429f2a32e92/view)

- **Forecast target:** Total retail sales, including motor vehicles. All 348 monthly observations are available from January 1997 to December 2025.
- **Missing values:** The series excluding motor vehicles begins in 2019. Its earlier entries contain the text marker `na`, which can cause pandas to read a month’s column as text. These entries were treated as missing.
- **Trend and seasonality:** Sales generally rose over the period, with a sharp drop in 2020. December recorded the highest sales in **23 of 29 years**.
- **Decomposition:** I used an additive decomposition because the typical difference between each year’s peak and trough changed little between 1997–2006 and 2007–2016, even as sales levels rose.

## Forecast accuracy on unseen months

I trained the models on data through **December 2023** and forecast all 24 months from **January 2024 to December 2025** from that cutoff. A chronological split reflects the forecasting task. A random split would let the model learn from months that occurred after some of the months it was asked to predict.

| Model | How it forecasts | MAE (S$ million) | MAPE |
|---|---|---:|---:|
| Naive | Repeats December 2023 sales every month | 596.17 | 14.59% |
| Seasonal naive | Repeats the January–December 2023 sales pattern twice | 131.83 | 3.12% |
| SARIMA(1,0,1)(0,1,1)[12] | Models monthly changes relative to the same month a year earlier | **86.35** | **2.03%** |

MAE measures the average size of a monthly miss in S$ million. MAPE expresses each miss as a percentage of that month’s observed sales and averages those percentages. SARIMA beat seasonal naive by **1.09 percentage points in MAPE** and **S$45.48 million in MAE**.

## Model choice and residual checks

Regular differencing left strong ACF spikes at lags 12 and 24, so the annual pattern was still visible. After taking a 12-month seasonal difference, those spikes became smaller. The ADF statistic fell from −0.92 to −4.43, below the 5% critical value of approximately −2.87. Together, these checks supported one seasonal difference (`D=1`) and zero regular differences (`d=0`).

I fitted four SARIMA models to monthly sales through December 2023. All four used a 12-month seasonal difference (`D=1`) and no regular difference (`d=0`). I compared their training AIC values, with lower values indicating a better balance between fit and model complexity.

| Model | SARIMA order | What the model tests | Training AIC |
|---|---|---|---:|
| 1 | `(1,0,0)(0,1,0)[12]` | Uses last month’s year-over-year sales change to predict this month’s change. | ... |
| 2 | `(1,0,0)(0,1,1)[12]` | Adds a seasonal MA term to Model 1. Does the forecast error from 12 months ago help? | ... |
| 3 | `(2,0,0)(0,1,1)[12]` | Adds a second AR lag to Model 2. Does the sales change from two months ago also help? | ... |
| **4** | **`(1,0,1)(0,1,1)[12]`** | Adds a short-run MA term to Model 2. Does last month’s forecast error also help? | **4079.00** |

I selected **Model 4** because it had the lowest training AIC at **4079.00**. On the January 2024–December 2025 test set, it achieved **2.03% MAPE**, an improvement of **1.09 percentage points** over seasonal naive (3.12%).
The model uses the previous month’s year-over-year change and accounts for forecast errors one month and one year earlier.

The standardized residuals fluctuated around zero, with the largest misses during the 2020 drop and rebound. No individual residual ACF spike stood out through lag 24. The Ljung–Box test detected some remaining short-run dependence at lag 4. At lags 12 and 24, the tests found no significant remaining autocorrelation. [Diagnostic plots](sarima_diagnostics.png)

## 2026 forecast

After evaluating the model, I refitted it on all 348 months and forecast January–December 2026. **February** has the lowest point forecast at **S$3.92 billion**. **December** has the highest at **S$4.94 billion**, with a 95% prediction interval of **S$4.43–5.46 billion**.

Each interval describes the uncertainty around one month’s sales. Under the model assumptions, a 95% prediction interval is expected to contain the observed value about 95% of the time across repeated forecasts. The intervals widen as the forecast looks further ahead and future shocks accumulate. [All 12 monthly forecasts and prediction intervals](forecast_2026.csv)

### Comparison with published sales

For October 2026, the model forecast **S$4.34 billion** in total retail sales. SingStat subsequently reported an estimated **S$4.5 billion**, putting the forecast about **S$160 million below** the published figure. The difference is approximate because the release rounds sales to the nearest S$0.1 billion. This is a one-month check on the 2026 forecast. The accuracy table above covers the full 2024–2025 test period. [SingStat’s October 2026 release](https://www.singstat.gov.sg/files/1cb9bae2-6c84-4d98-b86f-aa6e2c728bf6.pdf)

## Limits

The forecast assumes historical spending patterns continue. During Singapore’s circuit breaker, retail sales fell from **S$3.78 billion in May 2019 to S$1.84 billion in May 2020**. Another closure, a change in prices, or a shift in shopping habits could push sales outside the prediction intervals. The national forecast can help retailers anticipate busy months, while individual stores also need local sales and product data to plan staffing and stock. [SingStat’s May 2020 release](https://www.singstat.gov.sg/-/media/files/news/mrsmay2020.pdf)

## Run the analysis

The notebook covers data cleaning, seasonal plots and decomposition. The Python script evaluates the models and exports the forecast CSV and chart. From the project folder, run:

```bash
python -m pip install pandas numpy matplotlib statsmodels
python retail_forecast.py
```
