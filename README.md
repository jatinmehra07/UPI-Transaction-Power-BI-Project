# 💳 UPI Transaction & Account Balance Analytics Dashboard

An interactive Power BI analytics dashboard designed to monitor UPI transaction activity, monthly remaining account balances, and city-wise financial behavior across multiple banking channels.

---

## 📌 Project Overview
This project provides a comprehensive overview of Unified Payments Interface (UPI) transaction dynamics for 2024. It visualizes monthly balance shifts, transaction volumes, and regional distribution to help financial analysts and product managers track liquidity, user transaction behavior, and channel performance.

---

## 🖥️ Dashboard Preview
![UPI Dashboard Overview](assets/dashboard_preview.png)
<img width="1173" height="784" alt="Screenshot 2026-08-26 165616" src="https://github.com/user-attachments/assets/2cc39a11-ef98-416c-a2ca-839d5aa11716" />

<img width="940" height="625" alt="Screenshot 2026-08-26 164602" src="https://github.com/user-attachments/assets/65a989fc-ba41-4844-9ad7-c289df5bf0c2" />




---

## 📊 Key Features & Visualizations
- **Dynamic Multi-Dimensional Slicers:** Filter and slice data by *Bank Name (Sent/Received)*, *City*, *Device Type*, *Gender*, *Age Groups*, *Merchant Name*, *Payment Method*, and *Transaction Type*.
- **Monthly Balance & Volume Trends (2024):** Interactive column and line chart toggle tracking monthly balance fluctuation (ranging from ~8.2M in Jan/May to peak ~8.5M in June).
- **City-Wise Financial Matrix:** Granular monthly breakdown comparing transacted *Amount* vs. *Remaining Balance* across major metropolitan hubs (*Bangalore, Delhi, Hyderabad, Mumbai*).
- **Dynamic Chart Switchers:** Custom buttons allowing seamless toggling between Line and Column views for transacted amounts and balances.

---

## 🛠️ Tech Stack & Skills
- **BI Tool:** Microsoft Power BI Desktop / Power BI Service
- **Data Modeling & Calculations:** DAX (Measures, Aggregations, Time-Intelligence)
- **Data Transformation (ETL):** Power Query (Schema typing, data profiling, categorical cleaning)
- **Data Source:** Structured Transactional Excel / CSV Dataset

---

## 📂 Repository Structure
```text
├── assets/
│   └── dashboard_preview.png   # Dashboard screenshots & previews
├── data/
│   └── upi_transactions.xlsx   # Cleaned dataset (sanitized)
├── UPI_Transaction_Dashboard.pbix  # Full Power BI report & data model
├── UPI_Transaction_Dashboard.pdf   # High-resolution presentation export
└── README.md                   # Project documentation
