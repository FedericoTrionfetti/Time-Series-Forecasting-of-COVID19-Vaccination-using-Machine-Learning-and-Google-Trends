# Time Series Forecasting of COVID-19 Vaccination using Machine Learning and Google Trends

**Big Data for Official Statistics**  
**Sapienza University of Rome**

This repository contains a comprehensive statistical analysis and predictive modeling study aimed at forecasting COVID-19 vaccination dynamics in Italy. The core research question addresses whether incorporating public search interest (via Google Trends) can improve the predictive accuracy of machine learning forecasting models beyond standard administrative and epidemiological data.

---

## 🎯 Project Overview & Core Hypothesis

The study spans from December 27, 2020, to September 24, 2023, analyzing panel data consisting of ~300,000 observations across 360 distinct parallel time series (by region, supplier, and age group). 

**Hypothesis:** Google Trends acts as a leading indicator of public sentiment and vaccination intent. Cross-correlation analysis revealed an optimal lag of **29 days**, suggesting that individuals search for vaccine-related information approximately four weeks before administration.

---

## 🛠️ Data Sources & Feature Engineering

To capture the full context of the vaccination campaign, a multi-source approach was employed:
- **Administration Data:** Daily first doses by demographics (Italian Ministry of Health).
- **Epidemiological Data:** New cases, ICU admissions, and deaths (Protezione Civile).
- **Google Trends Data:** Search volumes for keywords like "Vaccino" and "Covid19 Vaccino".

### Addressing Look-Ahead Bias
Standard Google Trends data normalizes against the peak value over the entire selected period, introducing severe "look-ahead bias" in real-world forecasting. This study implements a **Progressive Normalization Algorithm** `(value_t / max_until_t) * 100` to simulate realistic, real-time data availability and ensure statistical integrity.

---

## 🧠 Models in Competition & Validation

Four machine learning architectures were benchmarked:
1. **Linear Regression:** A fast, interpretable baseline.
2. **XGBoost:** A robust gradient boosting tree model.
3. **Random Forest:** A stable, parallel bagging model.
4. **Multilayer Perceptron (MLP):** A deep learning approach tailored with BatchNorm and Dropout for noise handling.

### Time-Series Validation
To avoid data leakage, traditional cross-validation was replaced with **TimeSeriesSplit**. An expanding training window with a 27-day forecasting horizon was utilized to preserve the temporal ordering of the data.

---

## 📊 Key Findings & Results

1. **Universal Performance Boost:** Incorporating the 29-day lagged Google Trends feature consistently improved forecasting accuracy (RMSE, MAPE, $R^2$) across all models.
2. **Top Performers:** Tree-based models (**XGBoost** and **Random Forest**) achieved the best absolute performance on this dataset.
3. **The "Blind Test" (Feature Importance Revolution):** 
   - When autoregressive features (historical lags) were deliberately removed to isolate the predictive power of external signals, traditional models collapsed.
   - However, the introduction of Google Trends triggered a massive performance recovery. Under these conditions, the **Google Trends 29-day lag became the #1 predictor** (accounting for ~40% importance in tree models).

**Conclusion:** Google Trends is not mere statistical noise; it contains a strong, independent predictive signal that effectively anticipates trend changes, proving highly valuable for long-term public health forecasting.

---

## 📁 Repository Contents

- `model results.ipynb`: The Jupyter Notebook containing data preprocessing, Progressive Normalization, model training, validation (TimeSeriesSplit), and evaluation metrics.
- `Trionfetti_Federico_1991289.pdf`: The complete slide deck summarizing the research methodology, visual correlations, and statistical conclusions.

## 👨‍💻 Author
**Federico Trionfetti**
Data Science Master's Degree (Honor Program) - Sapienza University of Rome
