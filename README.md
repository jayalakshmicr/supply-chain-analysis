# Supply Chain Management – SQL Data Analysis

## 1. Project Overview

This project focuses on analyzing supply chain operations using SQL. The database contains information about orders, products, suppliers, shipments, and vehicles.

SQL queries are used to retrieve, analyze, and organize data to understand different aspects of supply chain management.

## 2. Project Objective

- Analyze the total number of orders and suppliers.
- Identify expensive and high-demand products.
- Analyze product categories based on order quantity.
- Evaluate supplier order performance.
- Classify shipments based on delivery status.
- Calculate average delivery duration.
- Analyze vehicle usage and delivery costs.
- Identify the top destination cities based on order quantity.

## 3. Dataset Information

- *Dataset Name:* SUPPLY_CHAIN
- *Total Tables:* 5

### Tables Used

| Table Name | Records | Main Fields |
|---|---:|---|
| Orders | 5,000 | Order_id, supplier_id, product_id, quantity, order_date, destination_city |
| Products | 200 | Product_id, product_name, category, unit_price |
| Suppliers | 50 | Supplier_id, supplier_name, country |
| Shipments | 4,000 | Shipment_id, order_id, vehicle_id, scheduled_delivery, actual_delivery, delivery_cost |
| Vehicles | 100 | Vehicle_id, vehicle_name, capacity_kg, driver_name |

## 4. Tools and Technologies

- SQL – Data analysis and querying
- MySQL – Database management

## 5. SQL Concepts Used

- Aggregate Functions – COUNT(), SUM(), AVG(), MAX(), MIN()
- JOIN – INNER JOIN and LEFT JOIN
- GROUP BY – Data summarization
- HAVING – Filtering grouped results
- ORDER BY and LIMIT – Sorting and identifying top records
- Subqueries – Comparing product prices with average price
- CASE – Shipment status classification
- CREATE VIEW – Creating reusable views
- CTE – Organizing intermediate query results
- DENSE_RANK() – Ranking products within categories

## 6. SQL Analysis Performed

### Basic Data Analysis
- Total number of orders.
- Top 5 most expensive products.
- Total unique suppliers.
- Highest and lowest product prices.

### Product Analysis
- Total quantity ordered for each product.
- Category-wise ordered quantity.
- Top 5 products based on order quantity.
- Total order value for each product.
- Products priced above the average unit price.

### Supplier Analysis
- Total ordered quantity for each supplier.
- Suppliers associated with more than 100 orders.

### Shipment Analysis
- Shipment status classification: Not Delivered, On Time, and Delayed.

### Vehicle and Delivery Analysis
- Number of shipments handled by each vehicle.
- Top 3 destination cities based on order quantity.
- Average delivery cost by vehicle type.

## 7. Key Insights

- Total orders: 5,000.
- Total unique suppliers: 50.
- Bluetooth Speaker is the top product by total order quantity.
- Montreal is the top destination city.
- Van is the most frequently used vehicle for shipments.
- Truck has the highest average delivery cost of 258.74.

## 8. Business Impact

- Improve product demand planning.
- Monitor supplier performance.
- Identify delivery delays and improve delivery management.
- Allocate vehicles more efficiently.
- Monitor delivery costs.
- Support better decision-making through data-driven insights.

## 9. Project Files

- SQL Queries (.sql)
- Project Report (.pptx)
- Dataset

## 10. Author

*Jayalakshmi C R*

 Data Analyst
