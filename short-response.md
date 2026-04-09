# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**
A data type is a label that you put on a column which tells Postgres what kind of value is allowed to be stored there, things like `TEXT`, `INT`, `NUMERIC`, or `BOOLEAN`. It matters because it affects what you can actually do with the data, and how you store it. For example if you stored a price column as `TEXT` instead of `NUMERIC`, calling `SUM`(price) would throw an error, as well as if you tried inputting something. The type you use is part of the **contract** your table makes, it tells Postgres what the data actually means.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.
**Your answer:**
A constraint is a **strict rule** that must be followed for any data being inserted into a database, and Postgres will reject any INSERT or UPDATE that violates it.

For example `NOT NULL` would make it so when any data that is being inserted into a data table it has to have a value, meaning that these columns cannot be left empty when updating or inserting new data into the **database**.

Another example is if you give a data value that represents a users username `USERNAME`, the constraint UNIQUE enforces that no two rows can have the same value in that column. So if you had a username column with `UNIQUE` on it, no more than one user could ever share the same username.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**
`WHERE` is used to filter individual rows **before** any grouping happens. `HAVING` is used to filter groups **after** aggregation.

Both can be used in the same query but they have to follow clause order in the list below starting from top to bottom.

```sql
WHERE    row-level condition
GROUP BY column
HAVING   group-level condition
```

`WHERE` would be first, it would filter out the rows,then `GROUP BY` groups whatever rows remain, and finally `HAVING` filters those groups down further.

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**
A seed file is a `.sql` file that has your `DROP`, `CREATE`, and `INSERT` statements all in one place so you can **build and populate your entire database from scratch** just by running it. It matters on a team because without it every developer would have to manually run SQL to set up their local database and they would all end up with slightly different data making bugs nearly impossible to reproduce. With a seed file everyone just runs it and they are all working from the **exact same state**.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT customer_name, SUM(total) AS total_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
