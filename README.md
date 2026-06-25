# 📉 Customer Churn Analysis | Power BI Dashboard


An end-to-end Power BI analytics project built on a telecom customer dataset, analyzing churn behavior across demographics, geography, services, account info, and contract types — covering **6,418 customers** with an overall churn rate of **26.99%**.

---

## 📸 Dashboard Preview

![Churn Analysis Dashboard](CC_SS.png)

---

## 📊 Key KPIs

| 👥 Total Customers | 6,418 |
| 🚪 Total Churned Customers | 2K |
| 🆕 Total New Joiners | 411 |
| 📉 Overall Churn Rate | 26.99% |

---

## 📌 Features & Visuals

- **KPI Banner** — Highlighted Total Customers, New Joiners, Total Churn, and Churn Rate as hero metrics for instant executive-level visibility.
- **Donut Chart: Churn by Gender** — Segmented churn distribution between Male and Female customers to identify demographic-level patterns.
- **Combo Chart: Customers & Churn Rate by Age Group** — Overlaid total customer volume and churn rate across age bands (<20, 20–35, 35–50, >50), revealing the **>50 age group** carries the highest churn rate at **31.04%**.
- **Bar Chart: Churn Rate by State (Geographic)** — Surfaced state-level churn hotspots, with **Jammu & Kashmir leading at 57.19%**, followed by Assam (38.13%) and Jharkhand (34.51%).
- **Bar Chart: Churn Rate by Internet Type** — Identified **Fiber Optic** as the highest-risk internet service with a **41.10%** churn rate, compared to Cable (25.72%) and DSL (19.37%).
- **Bar Chart: Churn Rate by Payment Method** — Revealed **Mailed Check (37.82%)** and **Bank Withdrawal (34.43%)** as payment methods most associated with churn, versus Credit Card (14.80%).
- **Bar Chart: Churn Rate by Contract Type** — Highlighted **Month-to-Month contracts at 46.53%** churn rate versus One Year contracts at 11.04%, underscoring contract length as a key retention lever.
- **Combo Chart: Customers & Churn Rate by Tenure Group** — Tracked churn risk across tenure bands, showing customers with **<6 months tenure** as the highest churn risk segment.
- **Bar Chart: Total Churn by Churn Category** — Broke down churn reasons into Competition (761), Attitude (301), Dissatisfaction (300), Price (196), and Other (174).
- **Matrix Table: Churn by Services Used** — Cross-tabulated churn (Yes/No) across 8 services including Internet Service, Phone Service, Online Security, and Device Protection — highlighting **Internet Service (93.7%)** and **Phone Service (90.6%)** as top churn-linked services.
- **Slicers** — Enabled dynamic filtering by **Monthly Charge Status** and **Marital Status** for targeted segment-level analysis.

---

## 💡 Key Insights

- 📋 Customers on **Month-to-Month contracts churn at 46.53%** — nearly 4x higher than One Year contract holders, making contract upsell a critical retention strategy.
- 🌐 **Fiber Optic internet users** exhibit the highest churn rate (41.10%), suggesting service quality or pricing dissatisfaction in that segment.
- 🕐 **New customers with <6 months tenure** are the most vulnerable churn segment, pointing to a need for stronger onboarding and early engagement programs.
- ⚔️ **Competition is the #1 churn driver** (761 cases), indicating pricing and feature competitiveness as the primary business risk.
- 🗺️ **Jammu & Kashmir (57.19%)** shows disproportionately high geographic churn, warranting targeted region-specific retention campaigns.
- 📡 Customers subscribed to **Internet Service and Phone Service** show churn rates above **90%**, highlighting bundling or service quality issues as key pain points.

---

## 🛠️ Tools & Techniques


| **Power BI Desktop** | Multi-section report design, data modeling, and interactive visual layout |
| **Power Query (M)** | Data cleaning, column transformations, tenure group bucketing, and null handling |
| **DAX** | Custom measures for Churn Rate %, Total Churn, New Joiners, and segment-level KPIs |
| **Data Modeling** | Structured dimension and fact table relationships for cross-filter behavior |
| **Conditional Formatting** | Applied to matrix table to visually highlight high-churn service segments |
| **GitHub** | Version controlled `.pbit` template for reproducibility and portfolio sharing |

---

## 🗂️ Dataset

- **Source:** [Telecom Customer Churn Dataset — Kaggle](https://www.kaggle.com/datasets/shilongzhuang/telecom-customer-churn-by-maven-analytics)
- **Format:** CSV
- **Records:** 6,418 customer records
- **Key Columns:** `Customer_ID`, `Gender`, `Age`, `State`, `Contract`, `Internet_Type`, `Payment_Method`, `Tenure_in_Months`, `Churn_Category`, `Churn_Label`, and 20+ service & account attributes

---


## 📁 Project Structure

```
customer-churn-analysis/
│
├── Churn_Analysis_up.pbit       # Power BI template file
├── CC_SS.png                    # Dashboard screenshot
└── README.md                    # Project documentation
```

## 🙋‍♂️ Author

**Vishnu**
Data Analyst | Power BI | SQL | Python
📍 Hyderabad, India
🔗 [Naukri](https://www.naukri.com/mnjuser/homepage) | [GitHub](https://github.com/koushikvishnuch-gif)



