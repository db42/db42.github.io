---
title: "Aggregating semi-additive measures"
description: "How to average a month-end balance in SQL, and why it needs a subquery."
date: 2025-03-07
categories: [SQL, data]
---

For simple measure, aggregations in sql are done by using aggregate keywords directly.

Lets say you want to see average sales per user:

```sql
SELECT AVG(sale_amount), user_id
FROM sales
GROUP BY user_id;
```

Consider a case where you have a semi-additive measure - account balance.

Here's the query to see monthly balance for all the users:

```sql
SELECT DISTINCT
  DATE_TRUNC('month', date) AS month,
  user_id,
  LAST_VALUE(balance) OVER (
    PARTITION BY DATE_TRUNC('month', date), user_id
    ORDER BY date
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS monthly_balance
FROM balances;
```

Two details matter here:

- **The `ROWS BETWEEN` part.** By default, the window stops at the current row, so `LAST_VALUE` returns each day's own balance and not the last one of the month.
- **`DISTINCT`.** `LAST_VALUE` returns a result for every row. Without `DISTINCT`, a month with more rows would count more in the average.

How to see average monthly balance for each user:

```sql
SELECT user_id, AVG(monthly_balance)
FROM (
  SELECT DISTINCT
    DATE_TRUNC('month', date) AS month,
    user_id,
    LAST_VALUE(balance) OVER (
      PARTITION BY DATE_TRUNC('month', date), user_id
      ORDER BY date
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS monthly_balance
  FROM balances
) AS monthly_balances
GROUP BY user_id;
```

You cannot apply an aggregation directly over a rank related function.
Here, you need a subquery or CTE to do this aggregation.
