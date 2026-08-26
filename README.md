# 🛡️ Black Insurance Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-1f4e79?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

## 📊 Project Overview

**PRISM Insurance Analytics Dashboard** is an interactive **Power BI dashboard** built using an insurance dataset containing policy, customer, premium, coverage, and claim information.

The dashboard is designed to analyze insurance business performance through KPIs, policy-type analysis, claim status, customer demographics, and claim trends.

This project demonstrates practical skills in **Power BI, Power Query, DAX, data modeling, KPI development, data visualization, and business storytelling**.

---

## 🎯 Business Objectives

- Monitor total **Premium Amount**
- Track total **Coverage Amount**
- Analyze total **Claim Amount**
- Compare premium contribution across **policy types**
- Analyze **Active vs Inactive policies**
- Analyze claims by **claim status**
- Compare claim amounts across **age groups**
- Analyze customer distribution by **gender**
- Provide interactive filtering using **Policy Number, Claim Number, and Customer ID**
- Present insurance KPIs in a management-friendly dashboard

---

## 🖥️ Dashboard Preview

![BLACK Insurance Power BI Dashboard]
<img width="1330" height="733" alt="Image" src="https://github.com/user-attachments/assets/45c1ee1d-e1d0-4118-a946-64f17c2e0095" />

---

## 📁 Dataset

The dashboard was created using the included **BLACK Insurance dataset**.

### Dataset Size

- **Rows:** 10,004
- **Columns:** 13
- **Unique Policy Numbers:** 10,000
- **Unique Customer IDs:** 10,000
- **Unique Claim Numbers:** 10,000
- **Policy Types:** 5
- **Gender Categories:** Female, Male
- **Claim Status Categories:** Rejected, Pending, Settled

### Dataset Columns

| Column | Description |
|---|---|
| `PolicyNumber` | Unique insurance policy identifier |
| `CustomerID` | Unique customer identifier |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `PolicyType` | Type of insurance policy |
| `PolicyStartDate` | Policy start date |
| `PolicyEndDate` | Policy end date |
| `PremiumAmount` | Premium paid for the policy |
| `CoverageAmount` | Insurance coverage amount |
| `ClaimNumber` | Claim identifier |
| `ClaimDate` | Date of claim |
| `ClaimAmount` | Amount associated with the claim |
| `ClaimStatus` | Claim processing status |

### Policy Types

The dataset contains:

- Travel
- Health
- Auto
- Life
- Home

### Claim Status

The dataset contains:

- Rejected
- Settled
- Pending

---

## 📌 Key Dashboard KPIs

| KPI | Dashboard Value |
|---|---:|
| 💰 Premium Amount | **5.98M** |
| 🛡️ Coverage Amount | **600.55M** |
| 💵 Claim Amount | **16.91M** |
| 👩 Female Customers | **5,001** |
| 👨 Male Customers | **5,003** |
| 🟢 Active Policies | **5.82K (58.13%)** |
| 🟡 Inactive Policies | **4.19K (41.87%)** |

> Values above are from the Power BI dashboard shown in the project screenshot.

---

## 📈 Dashboard Visualizations

### 1. Premium Amount by Policy Type

The dashboard compares premium amounts across Travel, Health, Auto, Life, and Home insurance.

Based on the dataset, the approximate premium contribution is:

| Policy Type | Premium Amount |
|---|---:|
| Travel | 2.48M |
| Health | 1.20M |
| Auto | 0.96M |
| Life | 0.73M |
| Home | 0.60M |

**Travel insurance has the highest premium contribution.**

### 2. Active vs Inactive Policies

A donut chart displays the distribution of policy status.

- Active: **5.82K — 58.13%**
- Inactive: **4.19K — 41.87%**

The policy status is derived in the Power BI model from the policy dates/business logic.

### 3. Number of Claims by Claim Status

The dashboard shows:

| Claim Status | Number of Records |
|---|---:|
| Rejected | 4,355 |
| Settled | 3,386 |
| Pending | 2,263 |

Rejected claims represent the largest category by count in the dataset.

### 4. Claim Amount by Age Group

The dashboard groups customers into:

- Young
- Adult
- Elder

This visualization helps identify which age segment contributes the highest claim amount.

### 5. Policy Type × Claim Status Matrix

The matrix provides detailed analysis by policy type and claim status:

- Pending
- Rejected
- Settled
- Total

This allows users to compare claim performance across different insurance categories.

---

## 🎛️ Interactive Filters

The dashboard includes slicers for:

- **Policy Number**
- **Claim Number**
- **Customer ID**

Users can select individual policies, claims, or customers to dynamically update the dashboard.

---

## 🧰 Tools & Technologies

- **Microsoft Power BI Desktop**
- Power Query
- DAX
- Data Modeling
- Data Cleaning & Transformation
- KPI Development
- Interactive Dashboard Design

---

## 🔄 Project Workflow

```text
Raw Insurance Dataset
        ↓
Data Import
        ↓
Data Cleaning & Transformation
        ↓
Data Type / Date Validation
        ↓
Data Modeling
        ↓
DAX Measures & Calculated Logic
        ↓
KPI Development
        ↓
Interactive Visualizations
        ↓
Dashboard Design
        ↓
Business Insights
```

---

## 🧹 Data Preparation

The project workflow included:

1. Importing the insurance CSV dataset into Power BI
2. Reviewing columns, data types, and data quality
3. Transforming policy and claim date fields
4. Validating numeric fields such as premium, coverage, and claim amounts
5. Creating age-group and policy-status logic
6. Creating DAX measures for KPIs
7. Building visualizations
8. Adding slicers for interactive analysis
9. Formatting the dashboard
10. Validating the final dashboard results

---

## 📐 Example DAX Measures

Example measures used/appropriate for the dashboard:

```DAX
Total Premium Amount =
SUM(Insurance[PremiumAmount])
```

```DAX
Total Coverage Amount =
SUM(Insurance[CoverageAmount])
```

```DAX
Total Claim Amount =
SUM(Insurance[ClaimAmount])
```

```DAX
Number of Policies =
DISTINCTCOUNT(Insurance[PolicyNumber])
```

```DAX
Number of Customers =
DISTINCTCOUNT(Insurance[CustomerID])
```

Example policy-status logic can be implemented using the policy end date and the selected reporting date.

> Replace the table name `Insurance` with the exact table name used in your `.pbix` model.

---

## 📊 Dataset Summary

### Gender Distribution

- Male: **5,003**
- Female: **5,001**

### Policy Distribution

| Policy Type | Records |
|---|---:|
| Travel | 4,148 |
| Health | 2,000 |
| Auto | 1,595 |
| Life | 1,248 |
| Home | 1,013 |

### Claim Status Distribution

| Claim Status | Records |
|---|---:|
| Rejected | 4,355 |
| Settled | 3,386 |
| Pending | 2,263 |

---

## 💡 Key Business Insights

- **Travel insurance** generates the highest premium amount.
- The dashboard shows a higher proportion of **Active policies** than Inactive policies.
- **Rejected claims** are the largest claim-status category by record count.
- The dataset contains an almost equal distribution of male and female customers.
- The dashboard combines high-level KPIs with detailed policy and claim analysis.
- Interactive slicers make it possible to investigate individual customers, policies, and claims.

---

## 📂 Repository Structure

```text
Prism-Insurance-PowerBI-Dashboard/
│
├── data/
│   └── prism_insurance_dataset.csv
│
├── images/
│   └── insurance-dashboard.png
│
├── PRISM_Insurance_Dashboard.pbix   # Add your PBIX file here
├── README.md
└── requirements.txt
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open **PRISM_Insurance_Dashboard.pbix** in Microsoft Power BI Desktop.
3. If the data source path is broken, reconnect the report to:
   `data/prism_insurance_dataset.csv`
4. Apply/refresh the data.
5. Use the slicers to filter the report.
6. Explore KPIs, claim analysis, policy analysis, and age-group insights.

---

## 📚 Skills Demonstrated

### Power BI
- Power Query
- DAX
- Data Modeling
- KPI Cards
- Slicers
- Interactive Reports
- Matrix Visuals
- Dashboard Design

### Data Analytics
- Data Cleaning
- Exploratory Analysis
- Business KPI Analysis
- Customer Analysis
- Policy Analysis
- Claim Analysis
- Data Storytelling

### Visualization
- Bar Chart
- Donut Chart
- Funnel Chart
- Area/Line Chart
- Matrix/Table
- KPI Cards

---

## ⭐ Future Improvements

- Add monthly/quarterly claim trends
- Add geographical analysis
- Add claim approval/rejection rate
- Add policy renewal analysis
- Add customer segmentation
- Add year-over-year KPI comparison
- Add drill-through pages for customers and policies
- Add a dedicated executive summary page

---

## 👨‍💻 Project Type

**Portfolio Project — Power BI / Data Analytics**

This project demonstrates an end-to-end Power BI workflow using a real structured insurance dataset and is suitable for a **Data Analyst / BI Analyst portfolio and GitHub repository**.

---

## 📄 License

This project is created for **educational and portfolio purposes**.
