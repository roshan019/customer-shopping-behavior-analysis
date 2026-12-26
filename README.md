# Customer Shopping Behavior Analysis

End-to-end retail data analytics project built with **Python (pandas, SQLAlchemy)**, **PostgreSQL**, and **Power BI**. Analyzes **3,900 customer transactions** across 18 features to uncover revenue drivers, customer segments, discount dependency, and subscription behavior.

---

## Business Problem

A retail company wants to understand how demographics, product categories, discounts, reviews, shipping types, and payment preferences influence purchasing behavior and repeat orders — and identify actionable strategies to grow revenue, subscriptions, and customer loyalty.

## Project Workflow

1. **Data Cleaning & Feature Engineering (Python / pandas)**
   - Loaded and profiled 3,900 transactions × 18 columns (`df.info()`, `df.describe()`).
   - Imputed **37 missing `Review Rating` values** using the median rating per product category.
   - Standardized column names to `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
   - Engineered `age_group` quartiles (`pd.qcut`) and `purchase_frequency_days` mapping.
   - Verified `promo_code_used` was 100% redundant with `discount_applied` and dropped it.
   - Loaded the cleaned dataset into **PostgreSQL** (`customer` table) using `SQLAlchemy` + `psycopg2`.

2. **Business Analysis (PostgreSQL)**
   - Authored **10 structured SQL queries** using CTEs, `CASE` segmentation, subqueries, aggregations, and window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`):
     1. Total revenue by gender
     2. High-spending customers using discounts (above average spend)
     3. Top 5 products by average review rating
     4. Average spend: Standard vs. Express shipping
     5. Subscribers vs. non-subscribers spend & revenue
     6. Top 5 discount-dependent products (% discounted)
     7. Customer segmentation (`New`, `Returning`, `Loyal`)
     8. Top 3 most purchased products within each category
     9. Repeat buyers (>5 previous purchases) and subscription status
     10. Revenue contribution by age group

3. **Interactive Dashboard (Power BI)**
   - Built `customer_behaviour.pbix` featuring KPI cards (**3.9K customers**, **$59.76 avg purchase**, **3.75/5 avg rating**) and slicers for Subscription Status, Gender, Category, and Shipping Type.

---

## Key Findings

- **Subscription Gap:** **73% of customers (2,847)** are non-subscribers vs. **27% (1,053)** subscribers — representing a major recurring-revenue opportunity.
- **Top Age Group:** **Young Adults** contribute the highest total revenue (**$62,143**), followed by Middle-aged (**$59,197**), Adult (**$55,978**), and Senior (**$55,763**).
- **Top Category:** **Clothing** accounts for the largest share of orders (**1,737 / 3,900 ≈ 44.5%**).
- **Core Metrics:** Average purchase amount is **$59.76** (range $20–$100); average review rating is **3.75 / 5.0**.

## Business Recommendations

- **Boost Subscriptions:** Offer exclusive perks (free express shipping, member discounts) targeted at repeat buyers.
- **Strengthen Loyalty Programs:** Incentivize `Returning` customers (2–10 purchases) to transition into the `Loyal` segment.
- **Optimize Discount Policy:** Audit high-discount-rate products to protect margins while preserving high-value orders.
- **Promote Top Performers:** Feature top-rated and best-selling items per category in seasonal campaigns.
- **Target High-Value Segments:** Focus marketing budget on Young Adults and Express-shipping customers.

---

## Repository Structure

```text
customer-shopping-behavior-analysis/
├── Customer_Shopping_behaviour_analysis.ipynb   # Python cleaning, EDA & PostgreSQL load
├── customer_behaiour.sql                        # 10 PostgreSQL business queries
├── customer_behaviour.pbix                      # Interactive Power BI dashboard
├── Business Problem  Document.pdf               # Project scope & deliverables
├── Customer Shopping Behavior Analysis.pdf      # Written report with visuals
├── Customer-Shopping-Behavior-Analysis.pptx     # Stakeholder presentation
├── .env.example                                 # Environment variable template
├── .gitignore
└── README.md
```

## How to Run Locally

1. **Create a PostgreSQL database** named `customer_behaviour`.
2. **Set environment variables** (copy `.env.example` or export in your shell):
   ```bash
   export DB_USER=postgres
   export DB_PASSWORD=your_password
   export DB_HOST=localhost
   export DB_PORT=5432
   export DB_NAME=customer_behaviour
   ```
   *(On Windows PowerShell: `$env:DB_PASSWORD="your_password"`)*
3. **Install dependencies and run the notebook:**
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   jupyter notebook Customer_Shopping_behaviour_analysis.ipynb
   ```
4. **Run SQL analysis:** Execute `customer_behaiour.sql` in pgAdmin / DBeaver / `psql`.
5. **Explore the dashboard:** Open `customer_behaviour.pbix` in Power BI Desktop.

---

## Tech Stack

- **Python** (`pandas`, `SQLAlchemy`, `psycopg2`)
- **PostgreSQL**
- **Power BI**
- **Jupyter Notebook**

## Author

**Roshan Budha** — [LinkedIn](https://www.linkedin.com/in/roshan-budha-tkp/) | [GitHub](https://github.com/roshan019) | `budharoshn@gmail.com`
