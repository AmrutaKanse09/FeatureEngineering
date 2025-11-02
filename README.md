# FeatureEngineering
Feature engineering and preprocessing on Air Quality UCI dataset.

# 🌫️ Air Quality Dataset – Feature Engineering and Data Preprocessing

## 📘 Overview
This project focuses on **feature engineering and data preprocessing** using the **Air Quality UCI dataset**.  
The dataset contains hourly average responses of an array of gas sensors deployed in an Italian city, along with temperature and humidity information.  
The goal of this assignment was to **clean**, **transform**, and **prepare** the data for further analysis or modeling.

---

## 🧩 Dataset Information
- **Source:** UCI Machine Learning Repository  
- **File used:** `AirQualityUCI.xlsx`
- **Data Type:** Time Series (hourly measurements)
- **Key Features:**  
  - `Date`, `Time`  
  - Gas sensor readings (CO, NMHC, C6H6, NOx, NO2, etc.)  
  - Temperature, Humidity, Absolute humidity

---

## ⚙️ Feature Engineering Steps

### 1. Data Loading
- Loaded the dataset using `pandas.read_excel()`.
- Combined `Date` and `Time` columns into a single **DateTime** column for time-based operations.

### 2. Data Cleaning
- Checked for missing and null values.
- Dropped duplicate rows.
- Converted all numeric columns to proper data types.

### 3. Handling Missing Values
- Used **interpolation** (time-based for time series data).
- Filled any remaining missing values with the **column mean** to maintain data consistency.

### 4. Feature Creation
- Extracted useful time-based features from the DateTime column:
  - **Year**
  - **Month**
  - **Day**
  - **Hour**
  - **Day of Week**
- Created additional engineered features such as:
  - **Daily Average Temperature**
  - **Relative Humidity Variation**

### 5. Data Transformation
- Applied **Min-Max Scaling** to bring all numerical features to a consistent range.
- Rounded off floating-point values for readability.

### 6. Final Dataset
- The final dataset now contains both raw and engineered features.
- It is clean, well-structured, and ready for further visualization or machine learning analysis.

---

## 🧠 Observations
- Many sensor readings contained missing values, especially in NMHC(GT), which required careful handling.
- Time-based interpolation provided smoother trends for continuous features like CO and temperature.
- The transformed features help visualize seasonal and daily air quality variations effectively.

---

## 🛠️ Technologies Used
- **Python**
- **Pandas**, **NumPy**, **Matplotlib**
- **Jupyter Notebook**

---

## 📂 Repository Structure
AirQuality-FeatureEngineering/
│
├── AirQualityUCI.xlsx # Original dataset
├── AirQuality_Preprocessing.ipynb # Main Jupyter Notebook
├── README.md # Project documentation
