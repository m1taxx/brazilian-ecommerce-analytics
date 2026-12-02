<div align="center">

# 🛒 Brazilian E-Commerce Analytics (Olist)

**What drives revenue on a Brazilian marketplace, how much does late delivery hurt customer reviews, and how concentrated are customers, payments and sellers?**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/m1taxx/brazilian-ecommerce-analytics/blob/main/notebook/brazilian_ecommerce.ipynb)

</div>

---

End-to-end analysis of the **Olist Brazilian E-Commerce** dataset (about 100 thousand orders, 2016–2018, nine related tables) with Python, SQL (SQLite) and pandas, plus a four-page interactive Power BI dashboard.

## 🎯 Questions

1. 🏷️ Which product categories generate the most revenue, and how does revenue change over time?
2. 🚚 How long does delivery take, and how often are orders delivered later than promised?
3. ⭐ Does late delivery lower customer review scores?
4. 🔁 How many customers order more than once, and how much do they spend?
5. 💳 Which payment methods do customers use?
6. 🏪 How concentrated is revenue among sellers?

## 📌 Key findings

### 🏷️ Categories and revenue over time

- `bed_bath_table` sells the most units (11,115), but `health_beauty` (1,258,681) and `watches_gifts` (1,205,006) lead in revenue. `watches_gifts` is second with only 5,991 units, so its revenue comes from a higher price per item.
- Monthly orders grew from 787 in January 2017 to a peak of 7,421 orders and about 1.00M in item revenue in November 2017 (likely Black Friday), then stayed on a plateau of about 6,100–7,200 orders per month in January–August 2018.
- The average order value stayed in a stable range of about 125–153.

### 🚚 Delivery and ⭐ reviews

Of 96,470 delivered orders, **93.2%** arrived on or before the promised date and 6.8% were late. Late orders are associated with much lower review scores (mean 4.29 for on-time vs 2.27 for late), and satisfaction falls with every extra day:

| Delivery vs promised date | Orders | Mean score | 1-star | 5-star |
|---|---|---|---|---|
| 7+ days early | 75,744 | 4.31 | 6.49% | 63.36% |
| 0–6 days early | 13,699 | 4.17 | 7.34% | 56.22% |
| 1–3 days late | 1,852 | 3.29 | 25.11% | 33.15% |
| 4–7 days late | 1,748 | 2.10 | 58.58% | 14.07% |
| More than 7 days late | 2,781 | 1.70 | 69.83% | 7.01% |

### 🔁 Customers

- Only **3.05%** of 95,420 unique customers ordered more than once, and 91.8% of those ordered exactly twice.
- Repeat customers place 6.24% of all orders and generate 5.71% of revenue. Their average order value is lower than that of one-time customers (146.85 vs 161.49), so they matter because they order more often, not because they spend more per order.

### 💳 Payments

Credit cards dominate: **73.92%** of payments and **78.34%** of the paid amount, followed by `boleto` (19.04% of payments). Vouchers (5.56%) and debit cards (1.47%) are small.

### 🏪 Sellers

Revenue is concentrated in a top tier of sellers: the top 10% of 3,095 sellers generate **67.56%** of product revenue, and 130 sellers (about 4.2%) are enough to reach half, although no single seller accounts for more than 1.69%. Average revenue per seller (4,391) is about 5.3 times the median (821). The largest sellers are mostly specialised in one category.

## 📊 Power BI dashboard

The report is built on tables prepared in the notebook, with explicit DAX measures, Power Query transformations and a custom dark theme: [`powerbi/olist_ecommerce_dashboard.pbix`](powerbi/olist_ecommerce_dashboard.pbix).

### 1. Overview

![Overview](screenshots/01_overview.png)

KPIs: product revenue (13.59M), items sold (113K), freight (2.25M) and total GMV (15.84M, items plus freight). Monthly revenue and orders show the growth through 2017 and the plateau in 2018, and the top 7 categories are ranked by revenue.

### 2. Categories and products

![Categories and products](screenshots/02_categories_products.png)

Top 15 categories by revenue (treemap), revenue vs freight for the top 5, and a table with units sold, revenue, freight and total value. `health_beauty` leads with 1.26M in revenue and about 10K units.

### 3. Delivery and reviews

![Delivery and reviews](screenshots/03_delivery_reviews.png)

KPIs: average review score (4.16), on-time delivery (93%), average delivery time (12 days). Orders delivered on time mostly earn 5-star reviews, while delays cause sharp drops across the 1–3, 4–7 and 7+ day buckets.

### 4. Customers and payments

![Customers and payments](screenshots/04_customers_payments.png)

KPIs: 95K customers, 3.1% repeat buyers, 99K orders and a 78.34% credit card share of the paid amount. Customer demand is concentrated in São Paulo (SP), followed by RJ and MG.

## 🧭 How it works

- **Python and SQL:** the nine tables are loaded into an in-memory SQLite database; joins and aggregations are written in SQL (CTEs, `GROUP BY`) and pandas.
- **Data decisions:**
  - Products without a category are kept with category `unknown` instead of being dropped.
  - Orders with several reviews are reduced to the latest one (529 duplicate rows removed), and delivered orders without a review are excluded.
  - The promised delivery date has no time of day, so lateness is compared by date.
  - Monthly revenue excludes `canceled` and `unavailable` orders.
- **Power BI:** aggregated tables from the notebook feed four report pages.

## 📂 Data and repository structure

Source: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

```text
├── data/          # Prepared analytical tables used by the dashboard
├── notebook/      # Python and SQL analysis notebook
├── powerbi/       # Power BI report (.pbix)
├── screenshots/   # Dashboard page previews
└── README.md
```

## ▶️ How to run

- **Notebook:** click **Open in Colab** and choose *Runtime → Run all*. The notebook downloads the dataset from Kaggle with `kagglehub`.
- **Dashboard:** open the `.pbix` file in Power BI Desktop (Windows), or look at the screenshots above.

## ⚠️ Limitations

<details>
<summary>Click to expand</summary>

- The data covers about two years, and the edge months (September and December 2016, September 2018) contain only a handful of orders, so they are not used for conclusions about trends.
- The review analysis shows an association, not a cause: late orders may also differ in distance, seller or product. About 0.7% of delivered orders have no review and are excluded.
- Category and seller totals include all order statuses, while the monthly analysis excludes canceled and unavailable orders. Average order value excludes freight in the monthly analysis and includes it in the customer analysis.
- Payments are analysed at the level of payment records, not orders.
- The customer analysis cannot see customers who return after the end of the data or who buy elsewhere.

</details>

## 🚀 Next steps

- [ ] Link sellers to delivery delays and review scores
- [ ] Check whether late deliveries reduce repeat purchases
- [ ] Analyse payments at the order level (installments vs. order value)
