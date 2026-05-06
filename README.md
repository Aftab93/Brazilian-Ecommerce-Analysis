# 🛒 Brazilian E-Commerce Analysis

## 📌 Overview
Exploratory data analysis of 100,000+ real orders 
from Olist — Brazil's largest e-commerce marketplace.
Data spans 2016–2018 across multiple dimensions including
sales, products, customers, and payments.

---

## 📂 Dataset
**Source:** [Olist Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

6 tables merged for analysis:

| Table | Description |
|---|---|
| olist_orders_dataset | Order status & timestamps |
| olist_order_items_dataset | Products per order & price |
| olist_customers_dataset | Customer location info |
| olist_order_payments_dataset | Payment method & value |
| olist_products_dataset | Product dimensions & category |
| product_category_name_translation | Category names in English |

> ⚠️ Dataset not included — download from Kaggle link above
> and place all CSV files in the same folder as the notebook.

---

## 🔍 Key Findings

- 📅 **May** recorded highest revenue — driven by Mother's Day
- 🏙️ **São Paulo (SP)** dominates orders and revenue
- 🛏️ **Bed & Bath Table** is the #1 selling category
- 💳 **Credit card** is the most preferred payment method
- 📈 **2018** significantly outperformed 2017 — growing business

---

## 💡 Business Recommendations

1. Run promotions in **April** — prepare before May spike
2. Focus marketing on **São Paulo** — highest ROI region
3. Expand **Health & Beauty** category — fast growing
4. Offer **credit card installment** deals — highest spenders
5. Target **Monday mornings** with push notifications

---

## 🛠️ Tools Used

- Python 3
- Pandas — data manipulation & merging
- NumPy — numerical operations
- Matplotlib & Seaborn — visualizations

---

## 📁 Files

| File | Description |
|---|---|
| `ecom_analysis.ipynb` | Main analysis notebook |
| `README.md` | Project documentation |

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/yourusername/Brazilian-Ecommerce-Analysis

# 2. Download dataset from Kaggle and place CSVs in same folder

# 3. Open notebook
jupyter notebook ecom_analysis.ipynb
```

---
