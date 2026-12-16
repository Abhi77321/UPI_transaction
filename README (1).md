# 📊 UPI Transaction Dashboard

An interactive **Excel dashboard** that analyses over **5 lakh (502,887) UPI transactions** across India, covering transaction volume, value, cashback, success rates, suspected fraud, and breakdowns by app, bank, state, status, and transaction type.

![UPI Transaction Dashboard](images/dashboard.png)

---

## 📌 Project Overview

Unified Payments Interface (UPI) is India's leading real-time payment system. This project turns raw UPI transaction records into a single-page, filterable dashboard so that patterns in payment behaviour, app adoption, regional activity, and fraud risk can be understood at a glance.

**Goals**

- Track overall transaction volume, value, and cashback
- Measure payment success vs. failure rates
- Identify which UPI apps, banks, states, and transaction types dominate
- Flag and quantify suspected fraudulent transactions
- Provide slicers so users can drill down by city, gender, merchant, and category

---

## 🔑 Key Metrics (KPIs)

| KPI | Value |
|---|---|
| Total Transactions | 5,02,887 |
| Total Amount (INR) | ₹44.25 Cr |
| Total Cashback (INR) | ₹34.63 L |
| Success Rate | 91.0% |
| Suspected Fraud | 17,089 transactions |

---

## 🔍 Key Insights

- **PhonePe leads** the market with ~49.8% of transactions, followed by Google Pay (21.3%) and Paytm (14.3%).
- **91.05%** of transactions succeed, while ~6.95% fail, ~1.96% are pending, and ~0.04% are refunded.
- **P2M (Person-to-Merchant)** is the largest transaction type by value (₹18.88 Cr), well ahead of P2P (₹8.77 Cr) and Bill Payments (₹6.17 Cr).
- **HDFC Bank** (₹5.89 Cr) and **SBI** (₹5.84 Cr) process the highest transaction value.
- **Maharashtra, Karnataka, and Delhi** are the top three states by transaction amount.
- Daily transaction value stays fairly steady across the month, with a visible peak around the 5th.

---

## 🧩 Dashboard Components

| Section | Description |
|---|---|
| **KPI Cards** | Total transactions, amount, cashback, success rate, suspected fraud |
| **Total Amount Over Time (Daily)** | Area/line chart of daily transaction value |
| **Transactions by UPI Apps** | Donut chart of app market share |
| **Transactions by Status** | Donut chart of Success / Failed / Pending / Refunded |
| **Total Transaction by State** | Filled map of India with a ranked state table |
| **Total Transaction by Bank** | Bar chart of transaction value by bank |
| **Total Transaction by Type** | Bar chart for P2M, P2P, Bill Payment, Online Shopping, Recharge, Subscription, Wallet Transfer |
| **Filters Panel** | Slicers for City, Gender, Merchant Name, and Merchant Category |

---

## 🗂️ Dataset

The workbook's `RAW DATA` sheet holds the transaction records with the following columns:

| Column | Description |
|---|---|
| `Transaction_ID` | Unique transaction identifier |
| `Transaction_Date` / `Transaction_Time` | When the transaction happened |
| `UPI_App` | App used (PhonePe, Google Pay, Paytm, etc.) |
| `Customer_ID` | Anonymised customer identifier |
| `Age_Group` | Customer age bracket |
| `Gender` | Customer gender |
| `State` / `City` | Transaction location |
| `Merchant_Name` / `Merchant_Category` | Merchant details |
| `Transaction_Type` | P2P, P2M, Bill Payment, Recharge, etc. |
| `Payment_Mode` | Bank Account, UPI ID, QR Scan, etc. |
| `Bank_Name` | Bank used for the transaction |
| `Amount_INR` | Transaction amount in rupees |
| `Cashback_INR` | Cashback earned |
| `Transaction_Fee_INR` | Fee charged |
| `Status` | Success, Failed, Pending, or Refunded |
| `Failure_Reason` | Reason for failure (if applicable) |
| `Device_OS` | Android / iOS |
| `Risk_Score` | Risk score assigned to the transaction |
| `Is_Suspected_Fraud` | Fraud flag (Yes / No) |

> **Note:** The dataset appears to be synthetic/simulated and is intended for learning and portfolio purposes only.

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
  - Pivot Tables & Pivot Charts
  - Slicers for interactive filtering
  - Map charts for state-level analysis
  - Conditional formatting (colour scales on the state table)
  - Custom KPI cards and dashboard layout design
- **Data cleaning & preparation** in Excel's `RAW DATA` sheet

---

## 📁 Repository Structure

```
├── UPI_TRANSACTIONS.xlsx     # Workbook with raw data, pivots, and dashboard
├── images/
│   └── dashboard.png         # Dashboard screenshot used in this README
└── README.md
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `UPI_TRANSACTIONS.xlsx` in **Microsoft Excel** (2016 or later recommended; map charts need Excel 2019 / Microsoft 365).
3. Go to the dashboard sheet and use the **Filters Panel** (City, Gender, Merchant Name, Merchant Category) to explore the data.
4. Click a slicer item to filter every chart simultaneously. Use the clear-filter icon to reset.

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

> ⚠️ **Large file notice:** `UPI_TRANSACTIONS.xlsx` is roughly 90 MB. GitHub blocks files over 100 MB and warns above 50 MB, so consider using [Git LFS](https://git-lfs.com/) or hosting the file on Google Drive / OneDrive and linking it here.

---

## 🔮 Future Improvements

- Add month-over-month and year-over-year comparisons
- Deeper fraud analysis using `Risk_Score` and failure reasons
- Age-group and device (Android vs. iOS) breakdowns
- Rebuild the dashboard in Power BI or Tableau for web sharing

---

## 👤 Author

**Your Name**
📧 your.email@example.com
🔗 [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

---

## 📄 License

This project is for educational and portfolio purposes. Feel free to use and adapt it with attribution.
