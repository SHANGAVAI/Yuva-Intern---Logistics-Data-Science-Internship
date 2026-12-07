# 🚚 Logistics Data Preprocessing & Integrity Pipeline

A Python-based data engineering and preprocessing pipeline designed to clean, validate, and prepare IoT-enabled supply chain telemetry data (`smart_logistics_dataset.csv`) for predictive modeling and logistics delay analysis.

---

## 📌 Project Overview

Modern logistics operations generate continuous streams of GPS, environmental, traffic, and inventory records. Raw telemetry data often contains mixed data types, unencoded categorical labels, missing delay reasons, and high-variance numerical scales. 

This project implements an end-to-end preprocessing workflow in **Google Colab** using **Pandas** and **Scikit-Learn** to transform 1,000 raw fleet records across 10 delivery assets (`Truck_1` – `Truck_10`) into a clean, standardized, and analysis-ready dataset.

---

## 📊 Dataset Summary

* **Total Records:** 1,000 rows
* **Total Features:** 16 columns
* **Timeframe:** January 2024 – December 2024
* **Tracked Assets:** 10 fleet vehicles (`Truck_1` through `Truck_10`)
* **Target Variable:** `Logistics_Delay` (`0` = On Time, `1` = Delayed)

### Key Feature Categories
* **Temporal & Spatial:** `Timestamp`, `Latitude`, `Longitude`
* **Fleet & Traffic Operations:** `Asset_ID`, `Shipment_Status`, `Traffic_Status`, `Waiting_Time`, `Asset_Utilization`
* **Cargo Environment:** `Temperature`, `Humidity`
* **Supply Chain & Demand:** `Inventory_Level`, `User_Transaction_Amount`, `User_Purchase_Frequency`, `Demand_Forecast`
* **Delay Diagnostics:** `Logistics_Delay_Reason`, `Logistics_Delay`

---

## 🔄 End-to-End Project Workflow

1. **Environmental Setup**
   * Configured the Python runtime in Google Colab with `pandas` for data manipulation and `scikit-learn` (`LabelEncoder`, `StandardScaler`) for feature transformation.
2. **Data Ingestion & Initial Inspection**
   * Loaded `smart_logistics_dataset.csv` into a Pandas DataFrame and inspected the first 10 records (`df.head(10)`) alongside schema metadata (`df.info()`) to identify raw data types and non-null distributions.
3. **Temporal Data Type Enforcement**
   * Converted the `Timestamp` column from raw `object` strings into standardized `datetime64[ns]` objects using `pd.to_datetime(..., errors='coerce')` to support chronological ordering and time-series feature extraction.
4. **Categorical Feature Encoding**
   * Transformed text-based operational columns (`Asset_ID`, `Shipment_Status`, `Traffic_Status`, and `Logistics_Delay_Reason`) into integer representations using `LabelEncoder` for machine learning compatibility.
5. **Feature Scaling & Normalization**
   * Standardized high-variance numerical columns (`Inventory_Level`, `User_Transaction_Amount`, and `Demand_Forecast`) to zero mean and unit variance using `StandardScaler` so large numerical ranges do not bias downstream predictive models.
6. **Data Integrity & Quality Verification**
   * Verified dataset completeness and uniqueness using `df.isnull().sum()` and `df.duplicated().sum()`, confirming **0 null entries** and **0 duplicate rows** in the final processed table.

---

## 🛠️ Tech Stack

* **Language:** Python 3
* **Environment:** Google Colab
* **Libraries:** `pandas`, `scikit-learn`

---

## 🚀 How to Run

1. Clone this repository or download the `.ipynb` notebook.
2. Upload `smart_logistics_dataset.csv` to your working directory (or `/content/` in Google Colab).
3. Install dependencies if running locally:
   ```bash
   pip install pandas scikit-learn
   ```
4. Run all cells sequentially from **Environmental Setup** through **Data Integrity Verification**.

---

## 🔮 Future Enhancements

* **Explicit Missing-Value Handling:** Impute missing values in `Logistics_Delay_Reason` (263 non-delayed records) with `"No Delay"` prior to `LabelEncoder` transformation.
* **Train-Test Split Isolation:** Apply `StandardScaler` after splitting into training and testing sets to prevent data leakage.
* **Predictive Modeling:** Train classification models (e.g., Random Forest, XGBoost, Logistic Regression) to predict `Logistics_Delay`.
