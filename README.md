# Heavy Equipment Selling Price Prediction

An end-to-end machine learning project to predict the selling price of heavy equipment based on equipment specifications, operational hours, manufacturing year, transaction history, and geographical information.

## Dataset

- Training samples: 138,701
- Test samples: 15,000
- Target variable: `TargetValue`
- Problem type: Supervised Learning — Regression

## Project Workflow

- Exploratory Data Analysis (EDA)
- Data Cleaning and Missing Value Handling
- Feature Engineering and Selection
- Data Preprocessing using Scikit-learn Pipelines
- Logarithmic Target Transformation
- Model Training and Evaluation
- Hyperparameter Tuning using RandomizedSearchCV
- XGBoost and CatBoost Ensemble

## Models Implemented

- Linear Regression
- Decision Tree
- Random Forest
- XGBoost
- CatBoost
- Weighted Ensemble (XGBoost + CatBoost)

## Final Model Performance

| Metric | Validation Score |
|---|---:|
| MAE | 5394.58 |
| RMSE | 8006.25 |
| RMSLE | 0.201446 |
| R² Score | 0.906459 |

The final model combines XGBoost and CatBoost predictions in logarithmic space to minimise RMSLE.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, CatBoost and Kaggle.

