# auto-mpg-analysis
# Auto MPG Predictive Analysis

##  Project Overview
This project explores the **Auto MPG dataset** (UCI Machine Learning Repository) to predict miles per gallon (mpg) based on car attributes such as cylinders, displacement, horsepower, weight, acceleration, model year, and origin.  

Two models were compared:
- **Linear Regression** → interpretable coefficients showing direction of effect.  
- **Random Forest Regressor** → ensemble method capturing non‑linear relationships and interactions.  

The goal is to highlight the trade‑off between **explainability vs accuracy** in machine learning.

---

##  Dataset
- **Source:** [Auto MPG – UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/auto+mpg)  
- **Size:** 398 cars manufactured between 1970 and 1982  
- **Features:** mpg, cylinders, displacement, horsepower, weight, acceleration, model year, origin, car name  

Note: The dataset is not included in this repository. Please download it from the link above.

---

## Workflow
1. **Data Cleaning**  
   - Converted `horsepower` to numeric.  
   - Imputed missing values with column mean.  

2. **Exploratory Data Analysis (EDA)**  
   - Grouped averages by cylinders, model year, and origin.  
   - Correlation analysis showed strong negative relationships between mpg and weight/horsepower.  

3. **Feature Engineering**  
   - Dropped `car name`.  
   - One‑hot encoded `origin`.  

4. **Modeling**  
   - Linear Regression  
   - Random Forest Regressor  

5. **Evaluation**  
   - Metrics: R² and RMSE  
   - Residual plots and feature importance visualizations  

---

##  Results
- **Linear Regression:**  
  - R² = 0.84  
  - RMSE ≈ 2.89 mpg  

- **Random Forest:**  
  - R² = 0.91  
  - RMSE ≈ 2.19 mpg  

**Key Insights:**
- Engine size (displacement) and weight are the strongest drivers of mpg.  
- Model year reflects technological improvements in fuel efficiency.  
- Origin differences exist, but Random Forest shows they matter less once specifications are included.  

---

##  Visualizations
- Predicted vs Actual mpg plots  
- Residual plots comparing both models  
- Feature importance bar charts (Linear Regression vs Random Forest)  

---

##  How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/Shruti-B-29/auto-mpg-analysis.git
   
