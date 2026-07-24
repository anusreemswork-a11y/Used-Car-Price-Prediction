#  Used Car Price Prediction – Data Preparation

## 📊 Dataset Overview
- **Source:** Used Car Price Prediction dataset (Kaggle).  
- **Records:** Contains thousands of car listings with attributes such as brand, model, year, mileage, fuel type, engine, transmission, exterior/interior colors, accident history, title status, and price.  
- **Goal:** Prepare clean, structured data for accurate machine learning model development.

---

## 🧹 Data Quality Issues Identified
- Missing values in categorical columns like `fuel_type`, `accident`, and `clean_title`.  
- Duplicate records detected.  
- Incorrect data types (e.g., numeric columns stored as strings).  
- Outliers in `price`, `milage`, and `model_year`.  
- Inconsistent text formatting (e.g., “mi.”, “Yes/No”, mixed casing).

---

## 🛠️ Cleaning Techniques Applied
- Imputed missing values using **mode** for categorical features.  
- Removed duplicate rows.  
- Converted data types using `pd.to_numeric()` and `astype()`.  
- Standardized text fields (trimmed spaces, unified casing).  
- Outliers handled using **IQR Winsorization** and logical thresholds.

---

## 🧩 Feature Engineering Performed
Five new features were created to enhance predictive modeling:

1. **`car_age`** → Current year − model year  
2. **`milage_per_year`** → Mileage ÷ car age  
3. **`price_per_milage`** → Price ÷ mileage  
4. **`engine_power_cat`** → Categorized engine sizes (low/medium/high)  
5. **`accident_flag`** → Binary indicator for accident history  

---

## 🔍 Key Insights Obtained
1. Price distribution is highly skewed — luxury cars form the upper tail.  
2. Lower mileage cars generally have higher resale prices.  
3. Petrol cars dominate listings; hybrid/electric are rare.  
4. Newer model years correlate with higher prices and lower mileage.  
5. Certain brands (Toyota, Hyundai, Maruti) appear most frequently.

---



