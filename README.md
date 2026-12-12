# MYSQL-Analytics-Transaction
SQL aggregations, subqueries and ACID bank transactions
A collection of relational SQL scripts demonstrating *GROUP BY / HAVING aggregations, **multi-table subqueries, and **ACID transaction control* (START TRANSACTION, COMMIT, ROLLBACK, SAVEPOINT).

## What This Project Demonstrates
- *Payroll & Aggregations:* Grouped employee and department records using COUNT, SUM, AVG, MIN, MAX, GROUP BY, and HAVING.
- *Subqueries:* Queried across departments and employees using single-row, multi-row (IN, ANY, ALL), and correlated subqueries.
- *Transaction Integrity:* Managed multi-step account updates safely using START TRANSACTION, COMMIT, ROLLBACK, and SAVEPOINT.
