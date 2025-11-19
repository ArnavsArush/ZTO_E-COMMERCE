# ZTO_E-COMMERCE
This dataset provides a detailed view of the product catalog and pricing structure of Zepto, a fast-growing 10-minute grocery delivery platform. The data captures essential attributes for over 3,000+ SKUs (Stock Keeping Units) across various categories like Fruits & Vegetables, Dairy, Packaged Foods, Beverages, and more. 
# INTRODUCTION
This project presents a comprehensive analysis of an e-commerce product catalog dataset using SQL. The goal was to uncover key insights that help understand product performance, category distribution, and inventory availability using complex SQL queries like CASE EXPRESSIONS & CTEs.
SQL CODE FILE: [QUERY_FILE](/Query_file)
# BACKGROUND
The dataset was sourced from Kaggle and was originally scraped from Zepto’s official product listings. It mimics what you’d typically encounter in a real-world e-commerce inventory system.
The goal is to simulate how actual data analysts in the e-commerce or retail industries work behind the scenes to use SQL to:

✅ Set up a messy, real-world e-commerce inventory database

✅ Perform Exploratory Data Analysis (EDA) to explore product categories, availability, and pricing inconsistencies

✅ Implement Data Cleaning to handle null values, remove invalid entries, and convert pricing from paise to rupees

✅ Write business-driven SQL queries to derive insights around pricing, inventory, stock availability, revenue and more
# TOOLS I USED
- SQL: The backbone of my analysis, allowing me to query the database and unearth critical insights.
- PostgreSQL: The chosen database management system to store database.
- Visual Code Studio: My go-to software for data analysis i.e to execute queries.
- Github: Essential for sharing my SQL scripts and analysis.
# THE ANALYSIS
Considering my analysis, The SQL queries executed found answers to:
### Top 10 best products for customers as per discount percentage
```SQL
SELECT DISTINCT name, mrp, discountpercent, discountedsellingprice FROM zepto
ORDER BY discountpercent DESC
LIMIT 10;
```
### The category which has maximum DISTINCT products listed
```SQL
SELECT COUNT(DISTINCT name) AS Product_count, category FROM zepto
GROUP BY category
ORDER BY Product_count DESC;
```

### What are the products with high mrp but out of stock
```SQL
SELECT DISTINCT name, mrp FROM zepto
WHERE outofstock= 'TRUE'
ORDER BY mrp DESC
LIMIT 10; 
```

### Estimated revenue for each category & also total estimated revenue
```SQL
SELECT category, SUM(discountedsellingprice * availablequantity) AS Estimated_Revenue 
FROM zepto
GROUP BY category
ORDER BY Estimated_Revenue DESC;-- ABOVE QUERY IS CATEGORY WISE ESTIMATED REVENUE
WITH EST_REVENUE_CAT AS(SELECT category, SUM(discountedsellingprice * availablequantity) AS Estimated_Revenue 
FROM zepto
GROUP BY category
ORDER BY Estimated_Revenue DESC)
SELECT SUM(Estimated_Revenue) AS Total_Revenue FROM EST_REVENUE_CAT;
--Total Estimated Revenue
```

### Products with high mrp and low discount percentage
```SQL
SELECT DISTINCT name, mrp, discountpercent FROM zepto
WHERE discountpercent < 10
ORDER BY mrp DESC; 
```

### Products with 0% discount
```SQL
SELECT DISTINCT name, mrp, discountpercent FROM zepto
WHERE discountpercent= 0
ORDER BY mrp DESC;
```

### Top 10 categories offering highest average discount percentage
```SQL
SELECT category, ROUND (AVG (discountpercent),2) AS Avg_Discount FROM zepto
GROUP BY category
ORDER BY Avg_Discount DESC
LIMIT 10;
```

### Find price per gram for products above 100gms and sort by best value
```SQL
SELECT DISTINCT name, discountedsellingprice, weightingms, ROUND((discountedsellingprice/weightingms),4) AS Price_per_Gm 
FROM zepto
WHERE weightingms > 100
ORDER BY Price_per_Gm ASC;
```

### Group products into quant_category based on available quantity to show stock availability status
```SQL
SELECT AVG(availablequantity) FROM zepto;

SELECT DISTINCT name, CASE 
    WHEN availablequantity>4 THEN 'high_stock'
    WHEN availablequantity<4 THEN 'low_stock'
    ELSE 'medium_stock'
END AS Quant_Category
FROM zepto;
```

### Find total available quantity as per category
```SQL
SELECT category, SUM(availablequantity) AS Total_Available_Quantity 
FROM zepto
GROUP BY category
ORDER BY Total_Available_Quantity DESC;
```
# WHAT I LEARNED
- Data Aggregation: Got cozy with GROUP BY & turned aggregate functions like COUNT(), SUM(), AVG() into actionable, insightful SQL queries.

- Complex query crafting: Along with basic functions I also dived into more advanced SQL queries like CASE Expressions & CTEs using WITH clause.

- Real world data handling: Learned that databases are sensitive, one wrong UPDATE, DELETE clause can ruin whole database.
# CONCLUSION
Learning a skill is easy; applying it requires a lot more efforts. This is my first ever project on SQL so it may not be perfect. However, what matters most is the learning :) 