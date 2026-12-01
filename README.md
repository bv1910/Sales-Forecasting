# Sales Forecasting using Time Series and Regression

Forecasting monthly retail sales from four years of historical order data. Regression and time-series models are compared, and the best one is used to predict sales for the next 12 months.

## Dataset

**Superstore Sales Dataset** (Kaggle)

- 9,800 order lines from January 2015 to December 2018
- Columns include order date, ship date, customer, segment, region, category, sub-category, product and sales value
- Aggregated into 48 monthly sales totals for forecasting

## Tools and Libraries

- Python
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn (LinearRegression, evaluation metrics)
- statsmodels (Holt-Winters Exponential Smoothing, seasonal decomposition)
- Kaggle Notebooks

## Methodology

1. **Data cleaning**
   - Checked the data for missing values and duplicate rows.
   - Converted order dates from DD/MM/YYYY text to datetime.
   - Removed columns not needed for forecasting (Row ID, Postal Code).

2. **Time-series preparation**
   - Resampled order-level sales into monthly totals (48 months).

3. **Exploratory analysis**
   - Plotted the monthly sales trend.
   - Plotted average sales by calendar month to check for seasonality.
   - Ran an additive seasonal decomposition into trend, seasonal and residual components.

4. **Train-test split**
   - Chronological split: 2015 to 2017 for training (36 months) and 2018 for testing (12 months).
   - No random shuffling, so the models are always evaluated on future, unseen data.

5. **Models compared**
   - **Naive baseline:** each month equals the same month of the previous year.
   - **Linear Regression:** a time-index trend plus month-of-year dummy variables for seasonality.
   - **Holt-Winters Exponential Smoothing:** additive trend and additive 12-month seasonality.

6. **Evaluation metrics**
   - MAE (Mean Absolute Error)
   - RMSE (Root Mean Squared Error)
   - MAPE (Mean Absolute Percentage Error)

7. **Final forecast**
   - The best model was retrained on all 48 months and used to forecast January to December 2019.

## Model Performance (Test Period: 2018)

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Holt-Winters | 10,562 | 14,272 | 17.4% |
| Linear Regression | 10,840 | 14,610 | 17.5% |
| Naive Baseline | 15,444 | 18,932 | 24.9% |

Holt-Winters gave the lowest error on all three metrics and was selected as the final model. Both trained models clearly outperform the naive baseline, reducing MAPE by about 7.5 percentage points.

## 2019 Forecast

| Month | Forecast Sales |
|---|---|
| Jan 2019 | 49,374 |
| Feb 2019 | 41,567 |
| Mar 2019 | 72,033 |
| Apr 2019 | 60,862 |
| May 2019 | 68,056 |
| Jun 2019 | 62,727 |
| Jul 2019 | 66,171 |
| Aug 2019 | 65,278 |
| Sep 2019 | 105,628 |
| Oct 2019 | 76,633 |
| Nov 2019 | 114,300 |
| Dec 2019 | 116,148 |
| **Total** | **898,777** |

Total forecast sales for 2019 are about 899K, roughly 24% higher than 2018 actual sales (722K).

## Key Insights

- **Upward trend.** Sales dipped slightly in 2016, then grew strongly in 2017 and 2018.
- **Strong seasonality.** September, November and December are consistently the highest-selling months, and January and February are the lowest.
- **Year-end matters most.** The last four months of the year account for a large share of annual revenue, which matters for inventory and staffing.
- **Modelling seasonality pays off.** Explicitly modelling seasonality (Holt-Winters and month-based regression) significantly improves accuracy over a simple repeat-last-year approach.
- **Some months are hard to predict.** The remaining error comes mostly from irregular spikes in individual months, which monthly-level models cannot fully capture.

## Recommendations

- Increase inventory and marketing spend ahead of the September to December peak.
- Run promotions in January and February to lift the weakest months.
- Retrain the model as new monthly data becomes available to keep the forecast current.

## Possible Improvements

- Forecast at the category or region level for more detailed planning.
- Try SARIMA, Prophet or gradient-boosting models with lag features as more history becomes available.
- Add external factors such as holidays and promotions.

## Repository Structure

```
Sales-Forecasting/
├── Sales_Forecasting.ipynb       # Full analysis notebook
├── train.csv                     # Raw dataset
├── sales_forecast_2019.csv       # 12-month forecast output
└── README.md
```

## How to Run

1. Download the Superstore Sales Dataset (`train.csv`) from Kaggle.
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels
   ```
3. Update the file path in the data loading cell.
4. Run all cells in `Sales_Forecasting.ipynb`.

## Author

Varshini Balaji
B.Tech Artificial Intelligence and Data Science, Amrita Vishwa Vidyapeetham, Coimbatore
GitHub: [bv1910](https://github.com/bv1910)
