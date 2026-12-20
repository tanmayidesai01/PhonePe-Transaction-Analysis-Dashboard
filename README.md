# 📱 PhonePe Transactions Dashboard (Power BI)

An interactive **Power BI** dashboard analysing **300,000 digital payment transactions** and **107,658 users** of a PhonePe-style payments platform for the year 2024. It covers transaction value, success rate, service mix, monthly trends, user demographics and top customers.

![Dashboard Preview](dashboard_preview.png)

---

## 📌 Project Overview

| Item | Details |
|------|---------|
| **Tool** | Microsoft Power BI Desktop (Power Query, DAX, data modelling) |
| **Source data** | `Phonepe-Final-Dataset.xlsx` (Excel) |
| **Transactions** | 300,000 records |
| **Users** | 107,658 unique users |
| **Data period** | 1 Jan 2024 – 30 Dec 2024 |
| **Total transaction value** | ≈ ₹347.4 Cr (₹3.47 billion) |
| **Report file** | `Phonepe_Dashboard_Power_BI.pbix` |

---

## 🎯 Objectives

- Track overall **transaction value, volume and success rate**
- Compare performance across **services** (Money Transfer, Loans, Insurance, Recharge & Bills)
- Analyse **monthly trends** and weekday vs weekend behaviour
- Understand the **user base by age segment**
- Identify the **top 5 customers** by transaction value
- Investigate **failed payments** and their reasons

---

## 🗂️ Data Model

**Tables**

| Table | Key columns |
|-------|-------------|
| `All_Transactions` | Transaction_ID, User_ID, Amount, Service, Service Type, Payment_Status, Reason, Date |
| `All_Users` | User_ID, Name, Age, Age Segment, Join_Date |
| `Date_Table` | Date, Year, Month No., Month, Quarter, Weekday, Day No., Weekend |
| `Measures` | Dedicated table holding all DAX measures |

**Relationships (Star schema)**

```
All_Users (1) ───────< All_Transactions (many) >─────── (1) Date_Table
   User_ID                                                  Date
```

**Services and service types**

- **Money Transfer**: To UPI ID, To Self Account, To Mobile Number, To QR Code
- **Recharge Bills**: Mobile Recharge, DTH, Cable TV, FASTag Recharge
- **Loans**: Bike Loan, Gold Loan, Credit Score
- **Insurance**: Term Life, Health, Car, Bike, Mutual Fund

**Age segments:** Gen Z, Millennials, Gen X, Boomers

---

## 🧮 DAX Measures

```DAX
Total Transaction Value = SUM(All_Transactions[Amount])

Total Transactions = COUNT(All_Transactions[Transaction_ID])

Successful Transaction =
    CALCULATE([Total Transactions], All_Transactions[Payment_Status] = "Successful")

Success Rate = DIVIDE([Successful Transaction], [Total Transactions])

Total Users = DISTINCTCOUNT(All_Users[User_ID])

Average Transactions Per User = DIVIDE([Total Transactions], [Total Users])

Trans Value PM = CALCULATE([Total Transaction Value], DATEADD(Date_Table[Date], -1, MONTH))

Trans Value MOM% = DIVIDE([Total Transaction Value] - [Trans Value PM], [Trans Value PM], 0)

Total Trans PM = CALCULATE([Total Transactions], DATEADD(Date_Table[Date], -1, MONTH))

Total Trans MOM% = DIVIDE([Total Transactions] - [Total Trans PM], [Total Trans PM], 0)
```

---

## 📊 Dashboard Components

**KPI cards**
- 💰 Total Transaction Value
- 🔄 Total Transactions
- 📈 Success Rate
- 👥 Total Users

**Charts**
- **Transaction Value by Service**: column chart
- **Monthly Transaction Value Trend**: line chart
- **Users by Age Segment**: donut chart
- **Weekday vs Weekend Transactions**: donut chart
- **Top 5 Customers by Transaction Value**: column chart
- **Transaction Details**: table (Transaction ID, User ID, Service, Amount, Payment Status)

**Slicers**
- Service Type
- Payment Status
- Month

An additional page shows **Total Transactions by Service Type**.

---

## 🔍 Key Insights

- **Loans dominate value**: about ₹253 Cr, roughly **73%** of total transaction value, even though they make up only a sixth of transaction volume.
- **Money Transfer drives volume**: 150,000 transactions (50%), split almost evenly across UPI ID, self account, mobile number and QR code.
- The overall **success rate is about 96%**; around 3.3% of payments fail and 0.7% stay pending.
- The most common failure reasons are **server errors, wrong PIN and insufficient balance**, which together account for roughly 89% of all unsuccessful payments.
- **Gen X and Millennials** make up about 75% of the user base, followed by Gen Z and Boomers.
- Insurance contributes about ₹51 Cr and Recharge & Bills about ₹5 Cr.

---

## 🛠️ Skills Demonstrated

- Data import and transformation with **Power Query**
- **Star-schema data modelling** and relationships
- Custom **Date table** creation
- **DAX** (CALCULATE, DIVIDE, DISTINCTCOUNT, DATEADD, MoM% time intelligence)
- Interactive dashboard design with slicers, KPI cards and custom visuals

---

## 🚀 How to Use

1. Download `Phonepe_Dashboard_Power_BI.pbix`
2. Open it in **Power BI Desktop** (free from Microsoft)
3. If prompted, update the data source path to your local copy of `Phonepe-Final-Dataset.xlsx` (**Home → Transform data → Data source settings**)
4. Use the slicers to explore the dashboard

---

## 📁 Repository Structure

```
├── Phonepe_Dashboard_Power_BI.pbix
├── Phonepe-Final-Dataset.xlsx
├── dashboard_preview.png
└── README.md
```

---

## 👩‍💻 Author

**Tanmayi Desai**
B.Sc. Information Technology, Mumbai University
Aspiring Data Analyst | Mumbai, India

📫 [LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)

---

⭐ If you found this project useful, consider giving the repo a star!
