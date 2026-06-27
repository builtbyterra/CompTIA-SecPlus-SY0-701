# SQL Injection
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
SQL injection (SQLi) is one of the most dangerous and widespread web application vulnerabilities. It allows attackers to manipulate database queries by inserting malicious SQL code into user-supplied input fields. This video explains how SQL injection works, its variants, real-world impact, and defenses.

## Key Topics Covered

### What Is SQL Injection?
- A web application vulnerability where **user-supplied input is incorporated directly into a SQL query** without proper sanitization.
- The attacker inserts SQL code into an input field (login form, search box, URL parameter).
- The database executes the malicious SQL as part of the query.
- Result: Unauthorized data access, data manipulation, authentication bypass, or even OS command execution.

### How SQL Works (Brief Background)
- Web apps typically use SQL databases (MySQL, PostgreSQL, Microsoft SQL Server, Oracle).
- Example of a normal query: A login form sends a username and password to the database:
  ```sql
  SELECT * FROM users WHERE username = 'alice' AND password = 'secret123';
  ```
- If the user is found, login succeeds. Simple and normal.

### How SQL Injection Works

#### Classic Example – Authentication Bypass
An attacker enters `' OR '1'='1` as the username and anything as the password.

The query becomes:
```sql
SELECT * FROM users WHERE username = '' OR '1'='1' AND password = 'anything';
```
- `'1'='1'` is always TRUE.
- The query returns all users — the attacker is logged in as the first user (often an admin).

#### Example – Extracting Data
An attacker enters a malicious value into a search field:
```sql
' UNION SELECT username, password FROM users --
```
The query now unions the results with the users table, returning all usernames and passwords.

#### Commenting Out Code
- In SQL, `--` or `#` (in MySQL) starts a comment — everything after is ignored.
- Attackers use this to comment out the rest of a query (e.g., the password check).

### Types of SQL Injection

#### In-Band SQLi (Most Common)
- Results are returned directly in the application's response.
- **Error-based:** Application reveals database error messages containing query information.
- **Union-based:** Uses UNION to add extra SELECT statements and retrieve data from other tables.

#### Blind SQLi
- The application doesn't directly show query results or errors.
- Attacker infers information based on the application's behavior.
- **Boolean-based:** "Does the query return True or False?" — attacker asks yes/no questions about the database.
- **Time-based:** Uses `SLEEP()` or `WAITFOR DELAY` — if the response is delayed, a condition is true. Very slow but works even when no output is visible.

#### Out-of-Band SQLi
- Uses a different channel (e.g., DNS or HTTP requests) to exfiltrate data.
- Useful when the application doesn't show results and timing attacks are too slow.
- Less common; requires specific database features.

### Impact of SQL Injection
- **Authentication bypass** – Log in without valid credentials.
- **Data extraction** – Dump entire databases (usernames, passwords, PII, financial data).
- **Data manipulation** – INSERT, UPDATE, DELETE records.
- **Schema discovery** – Map the database structure.
- **Privilege escalation** – Abuse database admin accounts.
- **OS command execution** – In some configurations (e.g., SQL Server `xp_cmdshell`), execute OS commands.
- **Pivoting** – Use the database server as a foothold to attack other systems.

### Real-World Examples
- **Sony Pictures (2011)** – SQL injection used to exfiltrate 1 million user accounts.
- **Heartland Payment Systems (2008)** – Largest known credit card data breach at the time; SQL injection was the initial vector.

### Defenses Against SQL Injection

#### Prepared Statements (Parameterized Queries) — PRIMARY DEFENSE
- Instead of building queries by concatenating user input, use parameterized queries.
- The SQL structure is defined first; user input is passed as separate parameters (never interpreted as SQL code).
- The database driver handles proper escaping.
- **Example (Python with parameterized query):**
  ```python
  cursor.execute("SELECT * FROM users WHERE username = %s AND password = %s", (username, password))
  ```
  No matter what the user enters, it's treated as a data value, never as SQL code.

#### Stored Procedures
- Pre-compiled SQL code stored in the database.
- When parameterized properly, stored procedures prevent SQLi by separating code from data.

#### Input Validation and Escaping
- Validate input type, length, and format.
- Escape special characters (single quotes, etc.) — though parameterized queries are better.

#### Least Privilege for Database Accounts
- The application's database account should have only the minimum necessary permissions.
- If the app only reads data, the DB account should not have INSERT/UPDATE/DELETE permissions.
- The app DB account should never have access to sensitive tables it doesn't need.

#### Web Application Firewall (WAF)
- Inspects HTTP traffic and blocks requests containing known SQLi patterns.
- Not a substitute for proper code fixes — WAFs can be bypassed.
- Provides a useful additional layer.

#### Error Handling
- Never display detailed database error messages to users.
- Errors reveal database type, table names, and query structure — goldmine for attackers.
- Log errors server-side; show generic messages to users.

#### Security Testing
- Regularly test applications with SQLi scanners (SQLmap, Burp Suite).
- Include SQLi testing in penetration tests and code reviews.

## Why This Topic Matters
SQL injection is perennially one of the top vulnerabilities (OWASP Top 10) and is heavily tested on Security+. The primary defense — parameterized queries — is a critical concept. Exam questions may ask you to identify SQLi from a scenario, distinguish between in-band and blind SQLi, or choose the best defense (parameterized queries > WAF > input escaping).
