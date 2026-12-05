# Olist E-Commerce Revenue Forecasting

## Project Overview
This project analyzes the Olist Brazilian e-commerce dataset and develops a weekly revenue forecasting system to support business planning and decision-making.

## Objectives
- Explore e-commerce sales and revenue patterns.
- Perform data cleaning and exploratory data analysis (EDA).
- Build and compare time-series forecasting models.
- Evaluate forecasting performance using MAE, RMSE, and WAPE.

## Models
- Naive Baseline
- ARIMA
- ARIMAX
- LSTM

## Results

ARIMA achieved the best forecasting performance:

| Metric | Result |
|---|---:|
| MAE | 32,104.27 BRL |
| RMSE | 38,416.06 BRL |
| WAPE | 14.96% |

It outperformed the Naive Baseline by approximately 60.2% in relative WAPE reduction.

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- PyTorch
- Jupyter Notebook

## Dataset
The project uses the Olist Brazilian E-Commerce Public Dataset.

Dataset source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce 

## Limitations
The dataset covers a relatively short historical period, limiting the ability to identify reliable long-term seasonal patterns. Model performance is evaluated on a chronological 12-week holdout period.

## Future Improvements
- Incorporate additional historical data.
- Include marketing campaigns, promotions, and holiday indicators.
- Explore additional forecasting models.
- Apply rolling-origin cross-validation.
