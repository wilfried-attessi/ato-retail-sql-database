# ATO Retail Store – Relational Database (MySQL + Python)

A normalised MySQL database for an online retail store – customers, products, orders, payments, shipments, coupons, reviews and inventory – with business rules enforced in the database itself, and analysis-ready datasets pulled into Python.

Team project (3 people). Summary below, with my part described at the end.

## At a glance
| | |
|---|---|
| Schema | **13 tables**, 3NF, InnoDB, primary / foreign / composite keys, CHECK and ENUM constraints |
| Logic in the database | **6 triggers**, **5 stored procedures**, **4 views**, **14 indexes** |
| Semi-structured data | JSON (customer preferences, product attributes) and XML (invoices, shipping labels) |
| Data | 200+ synthetic rows per table, loaded in dependency order to respect foreign keys |
| Analysis | 3 datasets exported to Python: product performance, customer segmentation, sales over time |

## Design highlights
- **Many-to-many relationships** resolved with junction tables (`order_item`, `product_category`, `order_coupon`) and composite primary keys.
- **Triggers** keep the data honest without relying on the application: recalculate order totals, decrement inventory on sale, block negative stock, protect paid orders from edits, prevent unsafe deletions, validate XML before insert.
- **Stored procedures** for the main workflows: insert a new order, update order status, apply a coupon, record a payment, sales summary by date.
- **Indexes** chosen from the main query patterns: unique keys on SKU, email, transaction reference and tracking number; secondary indexes on status fields and foreign keys in junction tables.
- **Testing**: schema inspection, normalisation checks, constraint tests, JSON/XML tests, referential integrity tests and stored-procedure tests.

## From SQL to Python
SQL queries produce three analysis datasets, which are loaded into a Jupyter notebook with pandas:
1. **Product performance** – units sold, revenue and ratings per product (regression / clustering).
2. **Customer behaviour** – simple purchase metrics per customer, segmented with k-means.
3. **Sales over time** – daily totals for trend and time-series analysis.

## My contribution
- Helped design the entity–relationship model and checked that the relationships made sense.
- Created tables and wrote several **triggers** for key business rules: recalculating order totals, updating inventory and preventing negative stock.
- Wrote the **analytical SQL**: joins, aggregations, subqueries, window functions, JSON/XML extraction and full-text search. These queries generate the three machine-learning datasets.
- **Connected the database to Python**: loaded the query outputs with pandas and built the first visualisations in matplotlib.

## Tools
MySQL · MySQL Workbench · SQL (DDL, DML, DQL) · Python · pandas · matplotlib · Jupyter
