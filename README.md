<div align="center">

# 🛍️ Customer Shopping Behavior Analysis

**An end-to-end data analytics project using Python, MySQL and Power BI**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📌 Overview

This project analyzes **3,900 purchases** across multiple product categories to uncover spending patterns, customer segments, product preferences and subscription behavior that can guide business decisions.

## 📊 Dashboard

![Customer Behavior Dashboard](images/dashboard.png)

| 👥 Customers | 💰 Revenue | 🧾 Average Spend | ⭐ Average Rating |
|:---:|:---:|:---:|:---:|
| **3,900** | **$233,081** | **$59.76** | **3.75** |

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[Raw Data] --> B[Cleaning in Pandas]
    B --> C[MySQL Database]
    C --> D[SQL Analysis]
    D --> E[Power BI Dashboard]
    E --> F[Recommendations]
```

## 🗂️ Dataset

- **Size:** 3,900 rows and 18 columns
- **Demographics:** age, gender, location, subscription status
- **Purchase details:** item, category, amount, season, size, color
- **Behavior:** discounts, promo codes, previous purchases, frequency, review rating, shipping type
- **Missing values:** 37 in `Review Rating`

## 🧹 Data Preparation

1. Filled missing review ratings with the median of each product category.
2. Renamed columns to `snake_case`.
3. Created `age_group` using quartiles: Young Adult, Adult, Middle-Aged, Senior.
4. Created `purchase_frequency_days` from purchase frequency labels.
5. Dropped `promo_code_used`, which was identical to `discount_applied`.
6. Loaded the cleaned data into MySQL.

## ❓ Business Questions Answered with SQL

- How much revenue does each gender and age group generate?
- Which customers used a discount but still spent above average?
- Which products have the highest ratings and the highest discount rates?
- How does spend differ by shipping type and subscription status?
- How are customers split across New, Returning and Loyal segments?
- What are the top 3 products in each category?

## 💡 Key Insights

| Area | Insight |
|---|---|
| Category | Clothing leads with 1,737 purchases and about $104K in revenue |
| Gender | Male customers contribute 67.7% of revenue |
| Age | Young Adults lead with $62,143, though all age groups are close |
| Loyalty | 79.9% of customers are Loyal; only 2.1% are New |
| Subscription | Subscribers average $59.49 per purchase vs. $59.87 for others |
| Discounts | 839 discounted purchases were still above the average amount |
| Shipping | Express averages $60.48 vs. $58.46 for Standard |

## ✅ Recommendations

- **Promote subscriber benefits:** 73% of customers are not subscribed.
- **Reward repeat buyers:** move Returning customers into the Loyal segment.
- **Review the discount policy:** balance sales growth against margin.
- **Highlight top performers:** feature top-rated and best-selling products in campaigns.
- **Target high-value groups:** focus on high-revenue age groups and Express shipping users.

---

<div align="center">

### 👤 Kuldeep Jha

[GitHub](https://github.com/jha-kuldeep) · [Portfolio](https://jha-kuldeep.github.io)

⭐ If you found this project useful, consider giving it a star!

</div>
