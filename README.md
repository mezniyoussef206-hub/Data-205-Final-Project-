# Stock Market Analysis — DATA 205 Final Project

**Author:** Youssef Mezni  
**Course:** DATA 205  
**CRN:** 23917  
**Professor:** Mais Alraee  
**Institution:** Montgomery College  
**Semester:** Fall 2026

## Project Overview

This project explores whether historical stock returns and company financial fundamentals can explain or predict stock market movements. The analysis focuses on four major technology companies: Apple (AAPL), Microsoft (MSFT), Google (GOOGL), and Meta (META).

The project uses historical stock market data and quarterly financial data covering the period from 2016 to 2026.

## Project Objectives

The project is divided into three analytical layers:

- Layer 1 — ARIMA: Predict future daily stock returns.
- Layer 2 — Multiple Linear Regression: Explain quarterly stock returns using financial fundamentals.
- Layer 3 — K-Nearest Neighbors (KNN): Predict whether stocks will go up or down.

## Data Sources

- [Nasdaq](https://www.nasdaq.com/market-activity/stocks): Historical stock prices and trading volume.
- [SEC EDGAR Company Facts API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces): Quarterly company financial data.

## Data Cleaning and Preparation

- Checked for missing values and duplicate observations.
- Calculated daily and quarterly stock returns.
- Reconstructed missing fourth-quarter financial values.
- Combined financial data and stock prices.
- Prepared datasets for statistical analysis and machine learning.

## Tools and Libraries

- Python
- Google Colab
- pandas
- NumPy
- Matplotlib
- statsmodels
- scikit-learn

## Main Findings

### Layer 1 — ARIMA

ARIMA showed limited ability to predict daily stock returns. The forecasts became nearly flat while actual daily returns continued to fluctuate.

### Layer 2 — Multiple Linear Regression

None of the four selected financial variables showed a strong linear correlation with quarterly stock returns. The R-squared values ranged from 3.5% to 11.1%, and none of the overall regression models was statistically significant at the 0.05 significance level.

### Layer 3 — KNN

The KNN model used four financial features to predict stock direction over the following 20 trading days after financial information became available.

- Training observations: 80
- Testing observations: 35
- Selected K: 1
- Test accuracy: 40%
- Correct predictions: 14 out of 35

## Repository Contents

- Data: Raw and processed datasets.
- Data Preparation: Data collection, cleaning and transformation.
- Exploratory Data Analysis: Descriptive statistics and visualizations.
- Analysis: ARIMA, multiple linear regression and KNN notebooks.
- Reports: Final report, final presentation and supporting figures.
- Docs: Dataset sources and references.

## Conclusion

The results suggest that historical returns and the selected financial fundamentals have limited ability to explain or predict stock market movements within the scope of this project.

**A profitable company does not guarantee positive stock returns.**

## Reflection

Throughout this project, I learned how to retrieve and work with API data, combine different datasets, perform statistical analysis and use different models to answer specific research questions.

## Future Improvements

- Explore ARIMAX models with external variables.
- Include economic indicators and financial news.
- Expand the analysis to more companies.
- Investigate financial crisis periods such as 2008 and COVID-19.
- Apply walk-forward validation, backtesting and paper trading.

## Acknowledgments

I would like to thank Professor Mais Alraee, Professor Julia Bennett and Professor Rachel Saidi for their guidance and support throughout this project.

## Disclaimer

This project was completed for educational and research purposes and is not intended as investment advice.

