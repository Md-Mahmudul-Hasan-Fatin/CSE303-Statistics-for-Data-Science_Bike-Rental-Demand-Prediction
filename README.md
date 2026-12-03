# Bike Rental Demand Prediction Using Machine Learning

**Course:** CSE303 – Statistics for Data Science (Fall 2026)  
**Institution:** Department of Computer Science and Engineering, East West University  

## Team Members
1. **Md. Mahmudul Hasan Fatin** (ID: `2023-3-60-182`)
2. **Md. Saif Ahsan Ruhin** (ID: `2024-1-60-198`)

## Project Overview
This project predicts hourly bike rental demand (`Rented Bike Count`) using weather and calendar attributes from the **UCI Seoul Bike Sharing Demand Dataset** (`SeoulBikeData.csv`). We compare a simple mean baseline against Linear Regression, Decision Tree Regressor, and Random Forest Regressor.

## Dataset
- **Source:** UCI Machine Learning Repository (`SeoulBikeData.csv`)
- **Samples:** 8,760 hourly records (0 missing values)
- **Features:** 13 input predictors (Hour, Month, Temperature, Humidity, Wind speed, Visibility, Dew point temperature, Solar Radiation, Rainfall, Snowfall, Seasons, Holiday, Functioning Day)
- **Target:** `Rented Bike Count` (continuous integer, range: 0 to 3,556)

## Held-Out Test Set Results (80/20 Split, `random_state=42`)
| Model | MAE | RMSE | R² Score |
| :--- | :---: | :---: | :---: |
| Simple Baseline (Mean) | 520.94 | 645.48 | 0.0000 |
| Linear Regression | 330.33 | 440.63 | 0.5340 |
| Decision Tree Regressor (`max_depth=10`) | 169.62 | 286.63 | 0.8028 |
| **Random Forest Regressor (`n_estimators=100`, `max_depth=15`)** | **139.86** | **232.33** | **0.8704** |

## How to Reproduce
1. Download `CSE303_Bike_Rental_Demand_Prediction.ipynb` and `SeoulBikeData.csv` from this repository.
2. Open the notebook in Google Colab or Jupyter Notebook and upload `SeoulBikeData.csv` to the working directory.
3. Run all cells sequentially to reproduce preprocessing, model training, evaluation metrics, and saved figures (`eda_plots.png` and `actual_vs_predicted.png`).
