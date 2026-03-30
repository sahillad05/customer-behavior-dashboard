# 🛍️ Customer Shopping Behavior – Power BI Dashboard

An end-to-end data analytics project that explores retail customer shopping patterns. Raw data is cleaned using Python/Pandas, stored in a **Supabase (PostgreSQL)** database, and visualized through an interactive **Power BI** dashboard.

---

## 📌 Project Overview

| Detail | Info |
|---|---|
| **Dataset** | Customer Shopping Behavior |
| **Records** | 3,900 customers |
| **Tool** | Power BI Desktop (`.pbix`) |
| **Database** | Supabase – PostgreSQL |
| **Language** | Python (Pandas) |
| **Goal** | Understand purchase trends across demographics, categories, seasons & payment behavior |

---

## 📂 Project Structure

```
├── customer_shopping_behavior.csv   # Raw dataset
├── data_cleaning.ipynb              # Python data cleaning notebook
├── cleaned_sales_data.csv           # Cleaned & feature-engineered dataset
└── customer_behavior_dashboard.pbix # Power BI dashboard file
```

---

## 📊 Dataset – Features

### Raw Dataset (`customer_shopping_behavior.csv`)
| Column | Description |
|---|---|
| `Customer ID` | Unique identifier per customer |
| `Age` | Customer age |
| `Gender` | Male / Female |
| `Item Purchased` | Product name |
| `Category` | Clothing, Footwear, Outerwear, Accessories |
| `Purchase Amount (USD)` | Transaction value in USD |
| `Location` | US state of purchase |
| `Size` | Item size (S, M, L, XL) |
| `Color` | Item color |
| `Season` | Winter, Spring, Summer, Fall |
| `Review Rating` | Customer rating (1–5) |
| `Subscription Status` | Active subscription (Yes/No) |
| `Shipping Type` | Express, Standard, Free Shipping, etc. |
| `Discount Applied` | Whether a discount was used (Yes/No) |
| `Promo Code Used` | Whether a promo code was used (Yes/No) |
| `Previous Purchases` | Number of past orders |
| `Payment Method` | Cash, Credit Card, PayPal, Venmo, etc. |
| `Frequency of Purchases` | Weekly, Monthly, Fortnightly, etc. |

---

## 🧹 Data Cleaning – `data_cleaning.ipynb`

All cleaning and feature engineering was performed using **Python (Pandas)**:

### Steps Performed

1. **Load Data**
   ```python
   df = pd.read_csv('customer_shopping_behavior.csv')
   ```

2. **Null Value Imputation** – Missing `Review Rating` values filled with the **median rating per product category**
   ```python
   df['Review Rating'] = df.groupby('Category')['Review Rating'].transform(
       lambda x: x.fillna(x.median())
   )
   ```

3. **Column Renaming** – Converted to `snake_case` for consistency
   ```python
   df.columns = df.columns.str.lower().str.replace(' ', '_')
   df = df.rename(columns={'purchase_amount_(usd)': 'purchase_amount'})
   ```

4. **Feature Engineering – `age_group`** – Customers grouped into 4 quartile-based segments
   ```python
   labels = ['Young Adult', 'Adult', 'Middle-aged', 'Senior']
   df['age_group'] = pd.qcut(df['age'], q=4, labels=labels)
   ```

5. **Feature Engineering – `purchase_frequency_days`** – Frequency label mapped to number of days
   ```python
   frequency_mapping = {
       'Weekly': 7, 'Fortnightly': 14, 'Bi-Weekly': 14,
       'Monthly': 30, 'Quarterly': 90,
       'Every 3 Months': 90, 'Annually': 365
   }
   df['purchase_frequency_days'] = df['frequency_of_purchases'].map(frequency_mapping)
   ```

6. **Dropped Redundant Column** – `promo_code_used` was found to be **100% identical** to `discount_applied` and was removed
   ```python
   df = df.drop('promo_code_used', axis=1)
   ```

7. **Export Cleaned Data**
   ```python
   df.to_csv('cleaned_sales_data.csv', index=False)
   ```

### Cleaned Dataset – Final Columns (19)
`customer_id` · `age` · `gender` · `item_purchased` · `category` · `purchase_amount` · `location` · `size` · `color` · `season` · `review_rating` · `subscription_status` · `shipping_type` · `discount_applied` · `previous_purchases` · `payment_method` · `frequency_of_purchases` · `age_group` · `purchase_frequency_days`

---

## 🗄️ Database – Supabase (PostgreSQL)

The cleaned dataset was loaded into a **Supabase PostgreSQL** database. Below are the SQL queries used for table creation and key analytical operations.

### Add Table

```sql
Add the cleaned_sales_data.csv file to the SQL table and name it customer_shopping_behavior.

### Analytical Queries

**Total Revenue & Average Purchase Amount**
```sql
SELECT
    COUNT(customer_id)          AS total_customers,
    SUM(purchase_amount)        AS total_revenue,
    ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
FROM customer_shopping_behavior;
```

**Revenue by Product Category**
```sql
SELECT
    category,
    SUM(purchase_amount)  AS total_revenue,
    COUNT(customer_id)    AS total_orders,
    ROUND(AVG(purchase_amount), 2) AS avg_order_value
FROM customer_shopping_behavior
GROUP BY category
ORDER BY total_revenue DESC;
```

**Sales by Season**
```sql
SELECT
    season,
    SUM(purchase_amount)  AS total_revenue,
    COUNT(customer_id)    AS total_orders
FROM customer_shopping_behavior
GROUP BY season
ORDER BY total_revenue DESC;
```

**Customer Segmentation by Age Group**
```sql
SELECT
    age_group,
    COUNT(customer_id)             AS total_customers,
    ROUND(AVG(purchase_amount), 2) AS avg_spend,
    SUM(purchase_amount)           AS total_spend
FROM customer_shopping_behavior
GROUP BY age_group
ORDER BY total_spend DESC;
```

**Payment Method Distribution**
```sql
SELECT
    payment_method,
    COUNT(customer_id)             AS usage_count,
    ROUND(AVG(purchase_amount), 2) AS avg_transaction
FROM customer_shopping_behavior
GROUP BY payment_method
ORDER BY usage_count DESC;
```

**Subscription vs. Non-Subscription Spending**
```sql
SELECT
    subscription_status,
    COUNT(customer_id)             AS total_customers,
    SUM(purchase_amount)           AS total_revenue,
    ROUND(AVG(purchase_amount), 2) AS avg_spend
FROM customer_shopping_behavior
GROUP BY subscription_status;
```

**Discount Impact on Revenue**
```sql
SELECT
    discount_applied,
    COUNT(customer_id)             AS total_orders,
    SUM(purchase_amount)           AS total_revenue,
    ROUND(AVG(purchase_amount), 2) AS avg_order_value
FROM customer_shopping_behavior
GROUP BY discount_applied;
```

**Top Purchased Items**
```sql
SELECT
    item_purchased,
    category,
    COUNT(customer_id)    AS purchase_count,
    SUM(purchase_amount)  AS total_revenue
FROM customer_shopping_behavior
GROUP BY item_purchased, category
ORDER BY purchase_count DESC
LIMIT 10;
```

**Purchase Frequency Analysis**
```sql
SELECT
    frequency_of_purchases,
    purchase_frequency_days,
    COUNT(customer_id)             AS total_customers,
    ROUND(AVG(purchase_amount), 2) AS avg_spend
FROM customer_shopping_behavior
GROUP BY frequency_of_purchases, purchase_frequency_days
ORDER BY purchase_frequency_days ASC;
```

**Shipping Preference by Category**
```sql
SELECT
    category,
    shipping_type,
    COUNT(customer_id) AS total_orders
FROM customer_shopping_behavior
GROUP BY category, shipping_type
ORDER BY category, total_orders DESC;
```

---

## 📈 Power BI Dashboard

The `.pbix` file connects directly to the Supabase PostgreSQL database and includes the following analysis views:

- **Overview KPIs** – Total Revenue, Total Customers, Avg Purchase Amount, Avg Review Rating
- **Sales by Category** – Revenue breakdown across Clothing, Footwear, Outerwear & Accessories
- **Seasonal Trends** – Purchase patterns across Winter, Spring, Summer & Fall
- **Customer Demographics** – Age group segmentation and gender-based spending
- **Payment Behavior** – Payment method usage and transaction values
- **Subscription Analysis** – Subscribed vs. non-subscribed customer spending
- **Discount Impact** – Effect of discounts on order volume and revenue
- **Shipping Preferences** – Shipping type distribution across categories
- **Geographic Distribution** – Purchase locations across US states
- **Purchase Frequency** – Customer loyalty signals by purchase frequency

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/customer-behavior-dashboard.git
   cd customer-behavior-dashboard
   ```

2. **Run the data cleaning notebook**
   ```bash
   pip install pandas jupyter
   jupyter notebook data_cleaning.ipynb
   ```

3. **Set up the PostgreSQL table** – Run the SQL from the [Table Creation](#table-creation) section in your PostgreSQL client

4. **Load cleaned data into PostgreSQL**
   ```python
   from sqlalchemy import create_engine
   import pandas as pd

   engine = create_engine("postgresql://user:password@host:port/database")
   df = pd.read_csv("cleaned_sales_data.csv")
   df.to_sql("customer_shopping_behavior", engine, if_exists="replace", index=False)
   ```

5. **Open the dashboard** – Open `customer_behavior_dashboard.pbix` in **Power BI Desktop** and update the data source credentials under `Transform Data > Data Source Settings`

---

## Dashboard

![Customer Behavior Dashboard](assets/dashboard.png)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python / Pandas** | Data cleaning & feature engineering |
| **Jupyter Notebook** | Cleaning pipeline documentation |
| **Supabase** | Cloud PostgreSQL database hosting |
| **PostgreSQL** | Data storage & analytical queries |
| **Power BI Desktop** | Interactive dashboard & visualization |

---


## 📄 License

This project is open source and available under the [MIT License](LICENSE).
