# End-to-End Financial Analysis Platform

## 📊 Overview

This project provides an interactive **Financial & Sales Analysis Dashboard** built using **Streamlit**. It enables users to upload CSV sales data and instantly generate insights, visualizations, and key business metrics.

---

## ✨ Features

* 📂 **Raw Data Preview**
* 🧹 **Data Cleaning** (handles missing values, duplicates)
* 🕒 **Date Parsing & Feature Engineering** (Month, Year, Hour extraction)
* 📈 **Summary Statistics & KPIs**
* 🧠 **Business Insights** (Top cities, states, orders/day, etc.)
* 📊 **Visualizations:**

  * Monthly sales trend
  * Sales distribution by city
  * Top 10 profitable sub-categories
  * Monthly profit trend
  * Category-wise pie chart
  * Payment mode analysis

---

## 🚀 How to Run the Project

### 1️⃣ Install Required Libraries

```bash
pip install streamlit pandas matplotlib seaborn
```

### 2️⃣ Run the Streamlit App

```bash
streamlit run app.py
```

---

## 📁 Project Structure

```
├── app.py
├── README.md
└── .gitignore
```

---

## 📝 Expected CSV Columns

Your CSV file should include the following headers:

* Order ID
* Order Date
* Amount
* Profit
* Quantity
* Category
* Sub-Category
* City
* State
* PaymentMode

---

## 🛠️ Technologies Used

* **Python**
* **Streamlit**
* **Pandas**
* **Matplotlib**
* **Seaborn**

---

## 📜 License

This project is open-source. You may modify and redistribute it freely.