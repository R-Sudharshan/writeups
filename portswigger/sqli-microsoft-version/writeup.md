# SQL Injection Attack: Querying the Database Type and Version on MySQL and Microsoft

## Lab Overview

This lab contains a SQL Injection vulnerability in the product category filter.

The objective is to determine the database type and version being used by the application. Unlike the Oracle version of this lab, the backend database is either MySQL or Microsoft SQL Server.

To solve the lab, we use a UNION-based SQL Injection attack to retrieve version information directly from the database.

---

## What is SQL Injection?

SQL Injection occurs when user input is inserted into a SQL query without proper validation.

Consider a query such as:

```sql
SELECT product_name
FROM products
WHERE category = 'Gifts'
```

If user input is concatenated directly into the query, an attacker may be able to inject additional SQL statements and manipulate the database query.

---

## Initial Request Analysis

While browsing products, the category filter was intercepted using Burp Suite and sent to Repeater for testing.

![Initial Request Sent to Repeater](images/1.jpg)

The category parameter appears to influence the backend SQL query, making it a potential injection point.

---

## Understanding UNION Attacks

The SQL `UNION` operator combines the results of multiple `SELECT` statements.

Example:

```sql
SELECT username FROM users
UNION
SELECT employee_name FROM employees
```

If we can inject our own `SELECT` statement using UNION, we may be able to retrieve information from the database and display it within the application's response.

---

## Determining the Number of Columns

For a UNION attack to succeed, the injected query must return the same number of columns as the original query.

To verify the column count, the following payload was used:

```sql
' UNION SELECT NULL,NULL#
```

The application responded successfully, confirming that the query returns two columns.

![Column Count Verification](images/2.jpg)

This tells us:

* UNION injection is working.
* The original query returns two columns.
* Our injected query must also return two columns.

---

## Why Use NULL?

When determining the number of columns, we often use:

```sql
NULL
```

because it is compatible with most data types.

Instead of guessing whether a column expects text, numbers, or another data type, we use NULL as a placeholder.

Example:

```sql
UNION SELECT NULL,NULL
```

This allows us to focus on identifying the correct column count before extracting useful data.

---

## Why Does the Payload Start With a Single Quote?

The application is likely executing a query similar to:

```sql
SELECT *
FROM products
WHERE category='Gifts'
```

Our payload begins with:

```sql
'
```

to terminate the existing string and allow us to append our own SQL code.

---

## Why Is # Used Instead of -- ?

In MySQL, the `#` symbol starts a comment.

Example:

```sql
SELECT *
FROM products
WHERE category=''
UNION SELECT NULL,NULL#
```

Everything after the `#` is ignored by the database.

This prevents the remaining portion of the original query from causing syntax errors.

Different databases use different comment styles:

```text
Oracle      -> --
MySQL       -> #
SQL Server  -> --
```

For this lab, the payload using `#` worked successfully.

---

## Retrieving the Database Version

After confirming the column count, the next step was to retrieve version information.

The following payload was used:

```sql
' UNION SELECT @@version,NULL#
```

![Database Version Retrieved](images/3.jpg)

The version string was displayed in the application's response, successfully solving the lab.

---

## Understanding @@version

Both MySQL and Microsoft SQL Server provide a built-in system variable called:

```sql
@@version
```

This variable contains information about the database version.

Example:

```sql
SELECT @@version
```

Possible outputs include:

```text
MySQL Community Server 8.x
```

or

```text
Microsoft SQL Server 2022
```

This makes `@@version` an excellent target when attempting to identify the backend database.

---

## Why Is There a Comma in the Payload?

Our payload contains:

```sql
SELECT @@version,NULL
```

The comma separates the selected columns.

Example:

```sql
SELECT column1, column2
```

In our payload:

* First column = @@version
* Second column = NULL

Since we previously discovered that two columns are required, we provide two columns in our UNION query.

---

## Why Do URLs Contain + Instead of Spaces?

SQL queries normally contain spaces:

```sql
UNION SELECT @@version,NULL
```

However, URLs cannot safely transmit spaces.

The browser converts spaces into:

```text
+
```

or

```text
%20
```

For example:

```sql
UNION SELECT @@version,NULL#
```

becomes:

```http
UNION+SELECT+@@version,NULL#
```

Before execution, the web server converts the `+` symbols back into spaces.

---

## Final Payload

```sql
' UNION SELECT @@version,NULL#
```

This payload:

1. Closes the original string.
2. Injects a UNION query.
3. Retrieves version information using `@@version`.
4. Uses `NULL` to satisfy the second column requirement.
5. Comments out the remainder of the original query using `#`.

---

## Key Takeaways

* SQL Injection allows attackers to manipulate backend SQL queries.
* UNION attacks combine the results of multiple SELECT statements.
* The number of columns in both queries must match.
* NULL is commonly used when identifying column counts.
* MySQL uses `#` as a comment character.
* `@@version` is a built-in variable that reveals database version information.
* The comma separates columns in a SELECT statement.
* Spaces in URLs are commonly encoded as `+`.

The lab is solved when the output of `@@version` is displayed within the application's response.

