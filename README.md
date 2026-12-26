# Sales Database Analysis using SQL (MySQL)

![Dashboard](SQL_Project_Dashboard.png)

An e-commerce database analysed with SQL (MySQL) to answer business questions about revenue, products, customers and cities.

## Database (5 tables)

`categories` -> `products` -> `order_items` <- `orders` <- `customers`

- 300 customers, 36 products, 6 categories
- 2,000 orders and 5,075 order items (Jan 2025 - Jun 2026)
- Order status: Delivered / Cancelled / Returned
- Revenue = `quantity * unit_price`, calculated on **Delivered** orders only

## How to run

1. Install MySQL 8+ (with MySQL Workbench).
2. Open `Sales_Database_Analysis.sql` in Workbench.
3. Run Part 1 (creates the tables and loads the data), then run the queries in Part 2 one by one.

## SQL concepts used

INNER JOIN, LEFT JOIN, GROUP BY, HAVING, Subqueries, CTEs (WITH), CASE WHEN, RANK(), ROW_NUMBER(), LAG(), running total with SUM() OVER()

## Business questions (17 queries)

| # | Question | Concept |
|---|----------|---------|
| 1 | Total orders, customers and revenue | JOIN, aggregate functions |
| 2 | Top 10 products by revenue | Multi-table JOIN |
| 3 | Monthly revenue | GROUP BY |
| 4 | Top 10 customers by spend | JOIN, ORDER BY |
| 5 | Category revenue and % share | Subquery |
| 6 | City-wise revenue | JOIN |
| 7 | Loyal customers (more than 8 orders) | HAVING |
| 8 | Customers with no orders | LEFT JOIN |
| 9 | Average order value by payment method | Subquery |
| 10 | Monthly cancellation and return rate | CASE WHEN |
| 11 | Customers spending above average | CTE, Subquery |
| 12 | Top 3 products in each category | RANK() |
| 13 | Monthly revenue with running total | SUM() OVER() |
| 14 | Month-over-month growth % | LAG() |
| 15 | Top customer in each city | ROW_NUMBER() |
| 16 | Repeat vs one-time customers | CASE WHEN |
| 17 | Customer segmentation (High / Medium / Low) | CTE, CASE WHEN |

## Key insights

Based on Delivered orders:

1. **Total revenue was Rs 76.3 lakh** from 1,710 delivered orders and 293 customers.
2. **Fashion is the biggest category** (30.3% of revenue), followed by Electronics (22.8%). The top 3 products (Kurta, T-Shirt, Sneakers) all belong to Fashion.
3. **Pune has the highest revenue** (Rs 14.5 lakh), followed by Noida and Delhi.
4. **December 2025 was the best month** (Rs 7.1 lakh) and February 2025 the weakest (Rs 1.8 lakh). June 2026 grew 43% over May.
5. **90% of customers are repeat buyers** (264 of 293). The 148 customers in the High segment bring Rs 60.6 lakh.
6. **Card payments have the highest average order value** (Rs 4,772), while UPI has the most orders (746).
7. **November 2025 had the highest cancellation rate** (12%).

## Project structure

- `Sales_Database_Analysis.sql` - database, data and all 17 queries
- `SQL_Project_Dashboard.png` - summary dashboard
