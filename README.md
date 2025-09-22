
# Monthly Sales Revenue Forecasting Using SARIMA

This project implements an **advanced time series revenue forecasting model** to predict monthly sales revenue, incorporating exogenous variables to improve accuracy. The workflow includes data preprocessing, model optimization, and rigorous residual testing.

---

## 🔑 Features

* **Time Series Modeling**

  * Predicted monthly sales revenue using **SARIMA** with exogenous variables for enhanced forecasting accuracy.
* **Data Preprocessing**

  * Analysed temporal patterns, imputed missing values, and tested for **stationarity** using the **Augmented Dickey-Fuller test**.
* **Model Optimization**

  * Tuned SARIMA parameters via **Maximum Likelihood Estimation (MLE)**, **Yule-Walker**, and **AIC/BIC grid search**.
* **Residual Analysis**

  * Evaluated model adequacy using **Jarque-Bera** and **Ljung-Box tests**; achieved **26% lower MSE** compared to base SARIMA.

---

## 🛠️ Technology & Tools

* **Language**: Python
* **Libraries**: pandas, numpy, statsmodels, matplotlib, seaborn
* **Techniques**: SARIMA with exogenous variables, MLE, Yule-Walker, AIC/BIC grid search

---

## 📊 Results

* Accurate monthly sales revenue predictions incorporating external variables.
* Reduced **Mean Squared Error (MSE)** by 26% over baseline SARIMA.
* Residual tests confirmed model adequacy and normality.

---

## 📂 Repository Structure

```
├── /data            # Raw and processed datasets
├── /notebooks       # Jupyter notebooks with analysis and modeling
├── /scripts         # Python scripts for model building and evaluation
├── /docs            # Reports, visualizations, and methodology notes
└── README.md        # Project description
```

---

## 🚀 Applications

* Sales forecasting and revenue planning
* Business decision-making and inventory management
* Time series modeling with exogenous factors

---

