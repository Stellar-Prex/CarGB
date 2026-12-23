<h1 align="center">Team Analytics Avengers</h1>

# Used Car Price Prediction (Gradient Boosting Regressor)

End-to-end supervised continuous regression pipeline to estimate fair market selling prices (`selling_price`, in INR) for used vehicles in the Indian automotive market, using `GradientBoostingRegressor` benchmarked against `RandomForestRegressor`.

## Project Files
- `used_car_price_prediction.ipynb`: Full notebook covering EDA, data cleaning & feature engineering, model training & comparison, feature importance explainability, and sample inference.
- `cardekho_imputated.xlsx`: Dataset (15,411 raw rows; 15,244 unique rows after deduplication).

## Model Performance (Test Set)
| Model | Train $R^2$ | Test $R^2$ | Test MAE (₹) | Test RMSE (₹) |
| :--- | :---: | :---: | :---: | :---: |
| **Gradient Boosting Regressor** | 0.9655 | 0.8815 | ₹96,638 | ₹268,407 |
| **Random Forest Regressor** | 0.9685 | 0.8982 | ₹97,722 | ₹248,751 |

## Tech Stack
- Python, `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn` (`GradientBoostingRegressor`, `RandomForestRegressor`, `ColumnTransformer`, `OneHotEncoder`, `TargetEncoder`, `StandardScaler`)
- Jupyter Notebook
