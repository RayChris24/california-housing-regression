# 🏡 California Real Estate Valuation: Econometric Modeling & Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Latest-green.svg)
![Pandas](https://img.shields.io/badge/Pandas-Latest-red.svg)

## 📌 Project Overview
This project develops a statistically rigorous predictive model for the California housing market. By bridging the gap between **classical econometric theory** (OLS Assumption Testing) and **modern machine learning optimization** (Regularization), this model establishes a reliable baseline for real estate valuation. 

The primary objective was not just to achieve high predictive accuracy, but to build an *interpretable* model where the driving factors of housing prices could be clearly explained to business stakeholders.

## 🎯 Key Highlights & Skills Demonstrated
* **Advanced Data Cleaning:** Identified and removed artificial target variable caps and geographical outliers to preserve the natural variance of the real estate market.
* **Multicollinearity Resolution:** Utilized **Variance Inflation Factor (VIF)** to detect severe spatial collinearity, strategically dropping `Latitude` to stabilize model coefficients.
* **Rigorous Statistical Testing:** Validated core Ordinary Least Squares (OLS) assumptions using statistical tests:
  * **Linearity:** Rainbow Test
  * **Homoscedasticity:** Breusch-Pagan Test
  * **Autocorrelation:** Durbin-Watson Test
  * **Normality:** Shapiro-Wilk, Jarque-Bera, and Q-Q Plot visualization.
* **Algorithmic Validation:** Applied **Ridge (L2)** and **Lasso (L1) Cross-Validation** to ensure the baseline model was not overfitted and required minimal algorithmic penalization.

## 📊 The Dataset
The dataset utilized is the **California Housing Dataset** (sourced via Scikit-Learn), which contains aggregate census data for California districts. 
* **Target Variable:** `PRICE` (Median House Value, measured in $100,000s)
* **Key Features:** Median Income (`MedInc`), House Age (`HouseAge`), Average Rooms/Bedrooms, Population, and Longitude.

## 🚀 Methodology & Workflow
1. **Exploratory Data Analysis (EDA):** Visualized distributions and pairwise relationships to understand underlying market trends.
2. **Feature Engineering & Scaling:** Standardized all features (Mean=0, Std=1) to ensure the magnitude of final coefficients directly correlated to feature importance.
3. **Econometric Modeling:** Built a baseline Multiple Linear Regression model using `statsmodels` to extract highly interpretable P-values and statistical summaries.
4. **Machine Learning Optimization:** Transitioned to `scikit-learn` to test the model on unseen data and apply Cross-Validated Ridge and Lasso regularization.

## 📈 Results & Business Insights

### Predictive Performance
![Actual vs Predicted Housing Prices](actual_vs_predicted.png)

* **R-Squared:** `0.5200` (The model successfully captures over half the variance in a highly volatile market).
* **Root Mean Squared Error (RMSE):** `0.6813` (Predictions deviate by an average of roughly **$68,130**, establishing a highly reliable predictive baseline).
* **Regularization Check:** Lasso CV yielded a near-zero optimal alpha (0.0010), mathematically proving that the manual VIF feature selection successfully eliminated structural noise.

### What Drives California Housing Prices?
![Feature Importance Drivers](feature_importance.png)

* **Income is King:** **Median Income** is the overwhelming positive driver of housing value. For every standard deviation increase in neighborhood income, property values rise substantially.
* **Age & Density:** Established neighborhoods (higher **House Age**) and higher density areas command higher premiums in this specific dataset.
* **Diminishing Returns on Size:** Holding income and location constant, excessively large homes (high **Average Rooms**) show a negative coefficient, suggesting diminishing marginal returns on overall property price in certain areas.

## 🛠️ How to Run the Project
1. Clone this repository: `git clone https://github.com/yourusername/california-housing-prediction.git`
2. Install the required dependencies: `pip install -r requirements.txt`
3. Open the Jupyter Notebook: `jupyter notebook "Multiple Linear Regression.ipynb"`
4. Run all cells to reproduce the data cleaning, assumption testing, and predictive modeling.
