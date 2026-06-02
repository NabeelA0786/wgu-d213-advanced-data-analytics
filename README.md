# D213 – Advanced Data Analytics

**WGU Master of Science in Data Analytics**

## Overview
Two advanced analytics projects covering time series forecasting and natural language processing (NLP).

---

## Task 1 – Time Series Forecasting (ARIMA)

### Dataset
Telecommunications daily revenue — 2 years of data

### What Was Done
- Decomposed time series into trend, seasonality, and residuals
- Tested for stationarity using the Augmented Dickey-Fuller (ADF) test
- Analyzed ACF and PACF plots to determine ARIMA parameters
- Built and evaluated an **ARIMA model** for revenue forecasting
- Assessed model accuracy using MAE, RMSE, and MAPE

---

## Task 2 – Sentiment Analysis (NLP)

### Dataset
Amazon product reviews (UCI Sentiment Labelled Sentences dataset)

### What Was Done
- Preprocessed raw text: cleaning, tokenization, and sequence padding
- Built a vocabulary and encoded text sequences
- Designed and trained a **neural network** for binary sentiment classification (positive/negative)
- Implemented early stopping to prevent overfitting
- Evaluated model accuracy and loss on test data

---

## Tools & Libraries
`Python` · `Pandas` · `Statsmodels` · `TensorFlow/Keras` · `NLTK` · `Matplotlib` · `Jupyter Notebook`

## Files
| File | Description |
|------|-------------|
| `D213_1.ipynb` | Task 1: ARIMA forecasting notebook |
| `Task 2/D213_2.ipynb` | Task 2: NLP sentiment notebook |
| `teleco_time_series_clean.xls` | Time series dataset |
| `Task 2/amazon_cells_labelled.txt` | Raw Amazon reviews |
| `Task 2/sentiment_model.keras` | Trained sentiment model |
| `Task 2/tokenizer.pkl` | Saved tokenizer |
| `D213_Report.pdf` | Task 1 written report |
| `Task 2/D213_2 Report.pdf` | Task 2 written report |
