# task-3-
task 3 on sql for data analysis
-- ===============================
-- TASK 3 – SQL DATA ANALYSIS
-- ===============================

-- Assume table name: orders
-- Columns:
-- order_id, order_date, customer_id, customer_name,
-- category, sub_category, sales, profit, quantity, region


-- 1️⃣ View full dataset
SELECT *
FROM orders;


-- 2️⃣ Total Sales and Profit
SELECT 
    SUM(sales) AS total_sales,
    SUM(profit) AS total_profit
FROM orders;


-- 3️⃣ Sales by Category
SELECT 
    category,
    SUM(sales) AS category_sales
FROM orders
GROUP BY category
ORDER BY category_sales DESC;


-- 4️⃣ Profit by Category
SELECT 
    category,
    SUM(profit) AS category_profit
FROM orders
GROUP BY category
ORDER BY category_profit DESC;


-- 5️⃣ Top 10 Highest Sales Orders
SELECT *
FROM orders
ORDER BY sales DESC
LIMIT 10;


-- 6️⃣ Loss-making Orders
SELECT *
FROM orders
WHERE profit < 0
ORDER BY profit ASC;


-- 7️⃣ Average Sales per Order
SELECT 
    AVG(sales) AS avg_sales
FROM orders;


-- 8️⃣ Region-wise Performance
SELECT 
    region,
    COUNT(*) AS total_orders,
    SUM(sales) AS total_sales,
    SUM(profit) AS total_profit
FROM orders
GROUP BY region
ORDER BY total_sales DESC;


-- 9️⃣ Best Performing Sub-Category
SELECT 
    sub_category,
    SUM(profit) AS subcat_profit
FROM orders
GROUP BY sub_category
ORDER BY subcat_profit DESC
LIMIT 5;


-- 🔟 Orders with Above Average Sales (Subquery)
SELECT *
FROM orders
WHERE sales > (
    SELECT AVG(sales)
    FROM orders
);


-- 1️⃣1️⃣ Customer-wise Total Spend
SELECT 
    customer_id,
    customer_name,
    SUM(sales) AS total_spent
FROM orders
GROUP BY customer_id, customer_name
ORDER BY total_spent DESC;


-- 1️⃣2️⃣ Monthly Sales Trend
SELECT 
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(sales) AS monthly_sales
FROM orders
GROUP BY month
ORDER BY month;


-- 1️⃣3️⃣ Category with Negative Total Profit
SELECT 
    category,
    SUM(profit) AS total_profit
FROM orders
GROUP BY category
HAVING SUM(profit) < 0;


-- 1️⃣4️⃣ Highest Profit Order per Region
SELECT *
FROM orders o
WHERE profit = (
    SELECT MAX(profit)
    FROM orders
    WHERE region = o.region
);


-- ===============================
-- END OF TASK 3 SQL SCRIPT
-- ===============================
