# merge-excel
0.
---

# 📊 Sales Forecasting & Data Processing Project

## 📌 Project Overview

This project focuses on **data preprocessing, merging multiple Excel files, date conversion (Shamsi to Gregorian), and sales forecasting** using historical data.

The main goal is to:

* Merge multiple weekly Excel files into a single structured dataset
* Convert Persian (Jalali) dates to Gregorian format
* Clean and preprocess the data
* Perform time-series forecasting for future sales prediction

The implementation is done using **Python (Pandas, NumPy, Matplotlib, etc.)** inside a Jupyter Notebook.

---

## 📂 Project Structure

```
├── merg_data_.ipynb        # Main notebook
├── README.md               # Project documentation
└── data/                   # (Optional) Input Excel files
```

---

## ⚙️ Features

### ✅ 1. Merge Multiple Excel Files

* Reads multiple Excel files
* Appends them into a single dataset
* Ensures consistent column structure

### ✅ 2. Date Handling

* Converts Jalali (Shamsi) dates to Gregorian
* Standardizes date format for time-series analysis

### ✅ 3. Data Cleaning

* Removes null values
* Handles missing dates
* Ensures numeric consistency

### ✅ 4. Time Series Preparation

* Aggregates data by date
* Prepares dataset for forecasting models

---

## 🛠 Technologies Used

* Python 3.x
* Pandas
* NumPy
* Matplotlib
* OpenPyXL
* Jupyter Notebook

---

## 🚀 How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2️⃣ Install required libraries

```bash
pip install pandas numpy matplotlib openpyxl
```

### 3️⃣ Run the notebook

```bash
jupyter notebook
```

Then open:

```
merg_data_.ipynb
```

---

## 📈 Forecasting Goal

The objective is to:

> Use historical weekly sales data (e.g., past 4 weeks) to predict future sales (e.g., next month).

This project can be extended using:

* ARIMA / SARIMA
* Prophet
* LSTM (Deep Learning)
* XGBoost / ML regression models

---

## 📊 Possible Future Improvements

* Add automated feature engineering
* Include exogenous variables:

  * Promotions / Discounts
  * Marketing campaigns
  * Inventory shortages
  * Weather data
  * POS data
* Build a dashboard using Power BI or Streamlit
* Deploy as a web application

---

## 🎯 Business Value

This project helps:

* Improve inventory planning
* Reduce stock shortages
* Optimize supply chain decisions
* Support financial forecasting

---

## 👨‍💻 Author

Developed as part of a **sales forecasting and data analytics project**.

🚀
