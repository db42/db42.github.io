---
title: "SQL learnings - Rank functions"
description: "When ranking runs in a query, and why ranking functions can give duplicate rows."
date: 2025-02-09
categories: [SQL, data]
---

Couple of notes around usage of rank related functions (e.g. rank, last_value etc.)

## Order of execution

Ranking happens after aggregation.

1. **FROM/JOIN**: First, SQL builds the complete dataset by combining tables
2. **WHERE**: Filters individual rows before any grouping occurs
3. **GROUP BY**: Creates groups from rows that share values
4. **HAVING**: Filters groups (similar to WHERE but for grouped data)
5. **Window Functions & Ranking**: RANK(), ROW_NUMBER(), etc. are calculated on the result set after aggregation
6. **SELECT**: Specifies which columns to include in the final result
7. **DISTINCT**: Removes duplicate rows from the result set
8. **ORDER BY**: Sorts the final results
9. **LIMIT/OFFSET**: Restricts the number of rows returned

So in a query like:

```sql
SELECT
    department,
    SUM(salary) as total_salary,
    RANK() OVER (ORDER BY SUM(salary) DESC) as salary_rank
FROM employees
GROUP BY department
```

SQL first groups by department and calculates the sum, then applies the ranking to those aggregated results.

Example result will look like:

| department | total_salary | salary_rank |
|---|---:|---:|
| Engineering | 1,250,000 | 1 |
| Sales | 980,000 | 2 |
| Marketing | 750,000 | 3 |
| HR | 520,000 | 4 |
| Support | 480,000 | 5 |

## Ranking functions are not aggregates

Ranking functions perform a calculation over a set of rows but return a result for each row.

Ranking function example:

```sql
SELECT
    employee_name,
    department,
    salary,
    RANK() OVER (ORDER BY salary DESC) as salary_rank
FROM employees;
```

Result (returns a rank for every row):

| employee_name | department | salary | salary_rank |
|---|---|---:|---:|
| John Smith | Sales | 85000 | 1 |
| Mary Johnson | Sales | 85000 | 1 |
| Bob Wilson | HR | 75000 | 3 |
| Alice Brown | HR | 60000 | 4 |
| Tom Davis | Sales | 50000 | 5 |
| James Lee | HR | 45000 | 6 |

## Ranking functions can give duplicate entries

A corollary from the fact that ranking function gives result for each row - ranking function can have same value for different rows.

Consider this example:

```sql
WITH sales_data AS (
    SELECT
        product_name,
        category,
        sales_amount,
        LAST_VALUE(sales_amount) OVER (
            PARTITION BY category
            ORDER BY sales_amount
            RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
        ) as highest_sale
    FROM sales
)
SELECT category, highest_sale
FROM sales_data;
```

Since each category will have same last_value, results will look like

| category | highest_sale |
|---|---:|
| Electronics | 2500 |
| Electronics | 2500 |
| Electronics | 2500 |
| Clothing | 1200 |
| Clothing | 1200 |
| Books | 800 |
| Books | 800 |
| Books | 800 |
| Books | 800 |

You'll have to use `DISTINCT` to remove duplicates.

```sql
SELECT DISTINCT category, highest_sale
FROM sales_data;
```
