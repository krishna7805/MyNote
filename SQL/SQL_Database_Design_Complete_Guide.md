# SQL & Database Design - Complete Revision Guide
## Relational Databases, Design Principles, Queries & Optimization

---

## Table of Contents
1. [Database Fundamentals](#database-fundamentals)
2. [Relational Database Concepts](#relational-database-concepts)
3. [Database Design & Normalization](#database-design--normalization)
4. [SQL - Data Definition Language (DDL)](#sql---data-definition-language-ddl)
5. [SQL - Data Manipulation Language (DML)](#sql---data-manipulation-language-dml)
6. [SQL - Querying (SELECT)](#sql---querying-select)
7. [Joins](#joins)
8. [Aggregation & Grouping](#aggregation--grouping)
9. [Subqueries & CTEs](#subqueries--ctes)
10. [Indexes & Performance](#indexes--performance)
11. [Transactions & ACID](#transactions--acid)
12. [Database Security](#database-security)
13. [Advanced Topics](#advanced-topics)

---

# Database Fundamentals

## What is a Database?

A **database** is an organized collection of structured data stored in a computer system, designed for efficient retrieval, storage, and management of information.

### Types of Databases

```
┌─────────────────────────────────────────┐
│          DATABASE TYPES                 │
├─────────────────────────────────────────┤
│                                         │
├─ Relational (SQL)                      │
│  ├─ MySQL                              │
│  ├─ PostgreSQL                         │
│  ├─ Oracle                             │
│  ├─ SQL Server                         │
│  └─ SQLite                             │
│                                         │
├─ NoSQL                                 │
│  ├─ Document (MongoDB)                 │
│  ├─ Key-Value (Redis)                  │
│  ├─ Graph (Neo4j)                      │
│  └─ Column-Family (Cassandra)          │
│                                         │
├─ Time-Series                           │
│  ├─ InfluxDB                           │
│  └─ Prometheus                         │
│                                         │
└─ Search Engines                        │
   └─ Elasticsearch                      │
```

### Why Relational Databases?

| Feature | Benefit |
|---------|---------|
| **Structured** | Data organized in tables with clear schema |
| **ACID Compliance** | Guaranteed data integrity and consistency |
| **Query Language** | Powerful SQL for complex queries |
| **Relationships** | Connect data across tables with foreign keys |
| **Transactions** | Atomic operations across multiple records |
| **Scalability** | Handle millions of records efficiently |
| **Security** | User authentication and authorization |

---

# Relational Database Concepts

## Tables, Rows, Columns

```
TABLE: users
┌────┬─────────┬──────────────────┬──────────┐
│ id │ name    │ email            │ age      │
├────┼─────────┼──────────────────┼──────────┤
│ 1  │ Alice   │ alice@example.com│ 28       │  ← ROW
│ 2  │ Bob     │ bob@example.com  │ 35       │  ← ROW
│ 3  │ Carol   │ carol@example.com│ 32       │  ← ROW
└────┴─────────┴──────────────────┴──────────┘
 ↓
COLUMN
```

### Key Concepts

**Column (Field):** Single attribute  
**Row (Record/Tuple):** Single instance of data  
**Table (Relation):** Collection of rows with same structure  
**Schema:** Structure definition of tables and columns

## Primary Key

A **unique identifier** for each row in a table.

```sql
-- Single column primary key
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

-- Composite primary key (multiple columns)
CREATE TABLE user_roles (
    user_id INT,
    role_id INT,
    PRIMARY KEY (user_id, role_id)
);

-- Auto-increment primary key
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);
```

**Characteristics:**
- ✅ Must be unique
- ✅ Cannot be NULL
- ✅ Identifies each row uniquely
- ✅ Only one per table (usually)

## Foreign Key

Links rows in one table to rows in another table.

```
TABLE: users
┌────┬──────────┐
│ id │ name     │
├────┼──────────┤
│ 1  │ Alice    │
│ 2  │ Bob      │
└────┴──────────┘

TABLE: orders
┌────┬───────────┬──────────┐
│ id │ user_id   │ amount   │
├────┼───────────┼──────────┤
│ 1  │ 1         │ $100     │  ← References user id=1 (Alice)
│ 2  │ 2         │ $250     │  ← References user id=2 (Bob)
│ 3  │ 1         │ $75      │  ← References user id=1 (Alice)
└────┴───────────┴──────────┘
         ↑
    FOREIGN KEY
```

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    amount DECIMAL(10, 2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Benefits:**
- ✅ Maintains referential integrity
- ✅ Prevents orphaned records
- ✅ Enables relationships between tables

## Relationships

### One-to-Many (1:N)
One user has many orders.

```
users (1) ──→ (∞) orders
       user_id
```

### Many-to-Many (M:N)
Students take many courses, courses have many students.

```
students (∞) ──→ (∞) courses
              student_course (junction table)
```

```sql
-- Junction table to implement M:N relationship
CREATE TABLE student_course (
    student_id INT,
    course_id INT,
    enrolled_date DATE,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

### One-to-One (1:1)
One user has one profile.

```
users (1) ──→ (1) user_profiles
```

---

# Database Design & Normalization

## Design Process

```
1. Requirements Analysis
   ↓ (Identify entities and relationships)
2. Conceptual Design
   ↓ (Entity-Relationship Diagram - ERD)
3. Logical Design
   ↓ (Relational schema - table structure)
4. Physical Design
   ↓ (Indexes, partitioning, optimization)
5. Implementation
   ↓ (Create database, load data)
6. Optimization
   (Monitor, tune, maintain)
```

## Entity-Relationship Diagram (ERD)

```
Example: E-Commerce Database

┌──────────────┐        ┌──────────────┐
│    users     │◄───────│    orders    │
├──────────────┤ 1    ∞ ├──────────────┤
│ id (PK)      │        │ id (PK)      │
│ name         │        │ user_id (FK) │
│ email        │        │ order_date   │
│ created_at   │        │ total_amount │
└──────────────┘        └──────────────┘
                               │
                               │ 1
                               │
                        ┌──────▼──────┐
                        │ order_items │ ∞
                        ├─────────────┤
                        │ id (PK)     │
                        │ order_id    │
                        │ product_id  │
                        │ quantity    │
                        │ price       │
                        └──────┬──────┘
                               │
                               │ ∞
                               │
        ┌──────────────────────┘
        │
        │ ∞
        │
┌───────▼──────┐
│   products   │
├──────────────┤
│ id (PK)      │
│ name         │
│ description  │
│ price        │
│ category_id  │
└──────────────┘
```

## Normalization

**Normalization** is the process of organizing database tables to minimize redundancy and improve data integrity.

### Normal Forms

#### 1NF - First Normal Form

**Rule:** Remove repeating groups. Each cell contains atomic (indivisible) values.

```
❌ NOT 1NF (repeating group)
┌────┬─────────┬──────────────────────────┐
│ id │ name    │ phone_numbers            │
├────┼─────────┼──────────────────────────┤
│ 1  │ Alice   │ 555-1111, 555-2222       │
│ 2  │ Bob     │ 555-3333                 │
└────┴─────────┴──────────────────────────┘

✅ 1NF (atomic values)
TABLE: users
┌────┬─────────┐
│ id │ name    │
├────┼─────────┤
│ 1  │ Alice   │
│ 2  │ Bob     │
└────┴─────────┘

TABLE: phone_numbers
┌────┬──────────────┐
│ id │ user_id      │ phone_number
├────┼──────────────┤
│ 1  │ 1            │ 555-1111
│ 2  │ 1            │ 555-2222
│ 3  │ 2            │ 555-3333
└────┴──────────────┘
```

#### 2NF - Second Normal Form

**Rules:** 
1. Must be in 1NF
2. All non-key attributes must depend on the entire primary key

```
❌ NOT 2NF (partial dependency)
TABLE: student_course
┌───────────┬───────────┬─────────────┐
│ student_id│ course_id │ instructor  │ (instructor depends only on course_id, not both)
└───────────┴───────────┴─────────────┘

✅ 2NF (remove partial dependency)
TABLE: student_course
┌───────────┬───────────┐
│ student_id│ course_id │
└───────────┴───────────┘

TABLE: courses
┌───────────┬─────────────┐
│ course_id │ instructor  │
└───────────┴─────────────┘
```

#### 3NF - Third Normal Form

**Rules:**
1. Must be in 2NF
2. Non-key attributes must depend only on the primary key (not on other non-key attributes)

```
❌ NOT 3NF (transitive dependency)
TABLE: orders
┌──────┬─────────┬──────────┬──────────────┐
│ id   │ user_id │ city     │ country      │ (country depends on city, not on id)
└──────┴─────────┴──────────┴──────────────┘

✅ 3NF (remove transitive dependency)
TABLE: orders
┌──────┬─────────┬──────────┐
│ id   │ user_id │ city_id  │
└──────┴─────────┴──────────┘

TABLE: cities
┌──────────┬──────────┬──────────┐
│ city_id  │ city     │ country  │
└──────────┴──────────┴──────────┘
```

### Denormalization

Sometimes we intentionally denormalize for **performance**.

```
Normalized (3NF) - More queries needed
user
  ↓ (join)
user_address
  ↓ (join)
cities

Denormalized - Fewer queries, more storage
user (with embedded city information)
```

**When to denormalize:**
- Read-heavy workloads
- Performance-critical queries
- Acceptable data redundancy

---

# SQL - Data Definition Language (DDL)

## CREATE TABLE

```sql
-- Basic table creation
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table with constraints
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    stock_quantity INT NOT NULL DEFAULT 0,
    category_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

-- Table with composite primary key
CREATE TABLE order_items (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

## Data Types

### Numeric

```sql
INT / INTEGER           -2,147,483,648 to 2,147,483,647
BIGINT                  -9,223,372,036,854,775,808 to ...
TINYINT                 -128 to 127 (often for boolean: 0 or 1)
DECIMAL(10, 2)          Exact decimal (10 total digits, 2 decimal places)
FLOAT / DOUBLE          Approximate floating point
```

### String

```sql
CHAR(50)                Fixed length (padded with spaces)
VARCHAR(255)            Variable length (up to 255)
VARCHAR(MAX)            Very long text
TEXT                    Large text (MySQL/PostgreSQL)
ENUM('M', 'F', 'O')     Limited options
JSON                    JSON data type
```

### Date/Time

```sql
DATE                    YYYY-MM-DD
TIME                    HH:MM:SS
DATETIME                YYYY-MM-DD HH:MM:SS
TIMESTAMP               Seconds since epoch (auto-updates)
YEAR                    4-digit year
```

### Boolean

```sql
BOOLEAN / BOOL          TRUE or FALSE (stored as 1 or 0)
```

## Constraints

```sql
-- NOT NULL - column must have value
name VARCHAR(100) NOT NULL

-- UNIQUE - all values must be different
email VARCHAR(100) UNIQUE

-- PRIMARY KEY - unique + not null + identifies row
id INT PRIMARY KEY

-- FOREIGN KEY - references another table
category_id INT FOREIGN KEY REFERENCES categories(id)

-- DEFAULT - default value if not specified
status VARCHAR(20) DEFAULT 'active'

-- CHECK - value must meet condition
age INT CHECK (age >= 0 AND age <= 150)

-- AUTO_INCREMENT - automatically increment
id INT AUTO_INCREMENT

-- Multiple constraints on one column
email VARCHAR(100) NOT NULL UNIQUE DEFAULT 'no-email@example.com'
```

## ALTER TABLE

```sql
-- Add column
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- Add column with constraints
ALTER TABLE users ADD COLUMN age INT CHECK (age > 0);

-- Modify column
ALTER TABLE users MODIFY COLUMN email VARCHAR(255) NOT NULL;

-- Drop column
ALTER TABLE users DROP COLUMN phone;

-- Rename column
ALTER TABLE users RENAME COLUMN old_name TO new_name;

-- Add constraint
ALTER TABLE users ADD CONSTRAINT UNIQUE (email);

-- Drop constraint
ALTER TABLE users DROP CONSTRAINT constraint_name;

-- Rename table
ALTER TABLE users RENAME TO app_users;
```

## DROP & TRUNCATE

```sql
-- DROP - removes table structure and data
DROP TABLE users;

-- TRUNCATE - removes all data but keeps structure (faster)
TRUNCATE TABLE users;

-- DROP with foreign key check
DROP TABLE orders CASCADE;  -- PostgreSQL (cascade deletes related records)
```

---

# SQL - Data Manipulation Language (DML)

## INSERT

```sql
-- Insert single row
INSERT INTO users (username, email, password_hash)
VALUES ('alice', 'alice@example.com', 'hashed_password_123');

-- Insert multiple rows
INSERT INTO users (username, email, password_hash)
VALUES 
    ('bob', 'bob@example.com', 'hashed_password_456'),
    ('carol', 'carol@example.com', 'hashed_password_789'),
    ('david', 'david@example.com', 'hashed_password_000');

-- Insert from another query
INSERT INTO users_archive
SELECT * FROM users WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);

-- Insert with DEFAULT
INSERT INTO products (name, price, category_id)
VALUES ('Widget', 29.99, 1);  -- created_at uses DEFAULT
```

## UPDATE

```sql
-- Update single row
UPDATE users
SET email = 'newemail@example.com'
WHERE id = 1;

-- Update multiple columns
UPDATE users
SET email = 'new@example.com', updated_at = NOW()
WHERE id = 5;

-- Update with calculation
UPDATE products
SET price = price * 1.1  -- 10% increase
WHERE category_id = 3;

-- Update multiple rows
UPDATE orders
SET status = 'shipped'
WHERE order_date < DATE_SUB(NOW(), INTERVAL 7 DAY);

-- Update with subquery
UPDATE users
SET status = 'premium'
WHERE id IN (
    SELECT user_id FROM orders
    GROUP BY user_id
    HAVING COUNT(*) > 5
);
```

## DELETE

```sql
-- Delete single row
DELETE FROM users WHERE id = 1;

-- Delete multiple rows
DELETE FROM orders WHERE status = 'cancelled';

-- Delete with condition
DELETE FROM users WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);

-- Delete all rows (keeps table structure)
DELETE FROM users;

-- Delete with subquery
DELETE FROM users
WHERE id IN (
    SELECT user_id FROM banned_users
);
```

---

# SQL - Querying (SELECT)

## Basic SELECT

```sql
-- Select all columns
SELECT * FROM users;

-- Select specific columns
SELECT id, username, email FROM users;

-- Select with alias
SELECT id AS user_id, username AS user_name FROM users;

-- Select distinct values (remove duplicates)
SELECT DISTINCT category_id FROM products;

-- Count distinct
SELECT COUNT(DISTINCT category_id) FROM products;
```

## WHERE Clause

```sql
-- Comparison operators
SELECT * FROM users WHERE age > 18;
SELECT * FROM users WHERE age = 30;
SELECT * FROM users WHERE age != 25;
SELECT * FROM products WHERE price < 100;
SELECT * FROM products WHERE price <= 50;

-- Logical operators
SELECT * FROM users WHERE age > 18 AND status = 'active';
SELECT * FROM users WHERE status = 'active' OR status = 'premium';
SELECT * FROM users WHERE NOT status = 'inactive';
SELECT * FROM users WHERE NOT (status = 'banned' OR status = 'suspended');

-- IN operator
SELECT * FROM users WHERE status IN ('active', 'premium', 'trial');
SELECT * FROM users WHERE id IN (1, 2, 3, 5, 8);

-- NOT IN
SELECT * FROM users WHERE status NOT IN ('banned', 'suspended');

-- BETWEEN
SELECT * FROM orders WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31';
SELECT * FROM products WHERE price BETWEEN 10 AND 100;

-- LIKE (pattern matching)
SELECT * FROM users WHERE email LIKE '%@gmail.com';      -- ends with
SELECT * FROM users WHERE username LIKE 'A%';             -- starts with
SELECT * FROM users WHERE username LIKE '%smith%';        -- contains
SELECT * FROM users WHERE username LIKE '_lice';          -- exactly 5 chars, ends with lice

-- IS NULL / IS NOT NULL
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;
```

## ORDER BY

```sql
-- Sort ascending
SELECT * FROM users ORDER BY username ASC;

-- Sort descending
SELECT * FROM users ORDER BY created_at DESC;

-- Sort by multiple columns
SELECT * FROM users ORDER BY age DESC, username ASC;

-- Sort by column number (not recommended in production)
SELECT id, username, email FROM users ORDER BY 2;  -- Sort by 2nd column
```

## LIMIT & OFFSET

```sql
-- Get first 10 rows
SELECT * FROM users LIMIT 10;

-- Get rows 11-20 (skip first 10)
SELECT * FROM users LIMIT 10 OFFSET 10;

-- Alternative syntax
SELECT * FROM users LIMIT 10, 10;  -- MySQL syntax

-- Pagination example (page 3, 25 rows per page)
SELECT * FROM users LIMIT 25 OFFSET 50;  -- (3-1) * 25 = 50
```

## CASE Statement

```sql
-- Simple CASE
SELECT 
    username,
    CASE status
        WHEN 'active' THEN 'Active User'
        WHEN 'premium' THEN 'Premium Member'
        WHEN 'trial' THEN 'Trial User'
        ELSE 'Inactive'
    END AS status_label
FROM users;

-- Searched CASE
SELECT 
    username,
    age,
    CASE
        WHEN age < 13 THEN 'Child'
        WHEN age < 18 THEN 'Teen'
        WHEN age < 65 THEN 'Adult'
        ELSE 'Senior'
    END AS age_group
FROM users;

-- CASE with aggregation
SELECT
    CASE
        WHEN age < 20 THEN 'Under 20'
        WHEN age < 40 THEN '20-40'
        WHEN age < 60 THEN '40-60'
        ELSE '60+'
    END AS age_range,
    COUNT(*) AS count
FROM users
GROUP BY age_range;
```

---

# Joins

## INNER JOIN

Returns rows where there's a match in both tables.

```
users           orders
┌────┐          ┌────┬─────────┐
│ 1  │◄────────│ 1  │ 1       │
│ 2  │◄────────│ 2  │ 2       │
│ 3  │         │ 3  │ 1       │
│ 4  │         └────┴─────────┘
└────┘
Only 1,2,3 are returned (4 has no orders)
```

```sql
SELECT u.username, o.order_date, o.total_amount
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- Implicit inner join (older syntax)
SELECT u.username, o.order_date
FROM users u, orders o
WHERE u.id = o.user_id;
```

## LEFT JOIN

Returns all rows from left table, matching rows from right table.

```
users (left)    orders (right)
┌────┐          ┌────┬─────────┐
│ 1  │◄────────│ 1  │ 1       │
│ 2  │◄────────│ 2  │ 2       │
│ 3  │         │ 3  │ 1       │
│ 4  │  (NULL) │    │ NULL    │ (no match for 4)
└────┘         └────┴─────────┘
All 4 users returned
```

```sql
SELECT u.username, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;

-- Shows all users even with 0 orders
```

## RIGHT JOIN

Returns all rows from right table, matching rows from left table.

```sql
SELECT u.username, o.order_date
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- All orders returned, even if user is deleted
```

## FULL OUTER JOIN

Returns all rows from both tables (MySQL doesn't support, use UNION instead).

```sql
-- MySQL workaround using UNION
SELECT u.username, o.order_date
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
UNION
SELECT u.username, o.order_date
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;
```

## CROSS JOIN

Cartesian product - every row from table 1 with every row from table 2.

```sql
-- Every user with every product
SELECT u.username, p.name
FROM users u
CROSS JOIN products p;

-- Result: 100 users × 50 products = 5000 rows
```

## Multiple Joins

```sql
SELECT 
    u.username,
    o.order_date,
    oi.quantity,
    p.name,
    p.price
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN order_items oi ON o.id = oi.order_id
INNER JOIN products p ON oi.product_id = p.id
WHERE o.order_date >= '2024-01-01'
ORDER BY o.order_date DESC;
```

## Self Join

Join table with itself.

```sql
-- Find employees and their managers
SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

# Aggregation & Grouping

## Aggregate Functions

```sql
-- COUNT - number of rows
SELECT COUNT(*) FROM users;                    -- 150
SELECT COUNT(*) FROM orders WHERE status = 'completed';  -- 45

-- SUM - total of numeric column
SELECT SUM(amount) FROM orders;                -- $50,000
SELECT SUM(quantity) FROM order_items WHERE product_id = 5;

-- AVG - average
SELECT AVG(price) FROM products;               -- $125.50
SELECT AVG(age) FROM users WHERE status = 'active';

-- MIN - minimum value
SELECT MIN(price) FROM products;               -- $9.99
SELECT MIN(created_at) FROM users;

-- MAX - maximum value
SELECT MAX(price) FROM products;               -- $999.99
SELECT MAX(age) FROM users;

-- String aggregation
SELECT GROUP_CONCAT(name, ', ') FROM categories;  -- MySQL
SELECT STRING_AGG(name, ', ') FROM categories;    -- PostgreSQL
```

## GROUP BY

```sql
-- Group by category
SELECT category_id, COUNT(*) AS product_count
FROM products
GROUP BY category_id;

-- Group by multiple columns
SELECT category_id, status, COUNT(*) AS count
FROM products
GROUP BY category_id, status;

-- Group with aggregation
SELECT 
    category_id,
    COUNT(*) AS product_count,
    AVG(price) AS avg_price,
    MIN(price) AS min_price,
    MAX(price) AS max_price
FROM products
GROUP BY category_id;

-- Group by date
SELECT 
    DATE(order_date) AS date,
    COUNT(*) AS order_count,
    SUM(total_amount) AS daily_revenue
FROM orders
GROUP BY DATE(order_date)
ORDER BY date DESC;
```

## HAVING

Filter groups (WHERE filters rows, HAVING filters groups).

```sql
-- Products with more than 10 sales
SELECT 
    product_id,
    COUNT(*) AS sale_count
FROM order_items
GROUP BY product_id
HAVING COUNT(*) > 10
ORDER BY sale_count DESC;

-- Categories with average price > $50
SELECT 
    category_id,
    AVG(price) AS avg_price
FROM products
GROUP BY category_id
HAVING AVG(price) > 50;

-- Users with more than 5 orders
SELECT 
    u.id,
    u.username,
    COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id
HAVING COUNT(o.id) > 5
ORDER BY order_count DESC;
```

---

# Subqueries & CTEs

## Subqueries in WHERE

```sql
-- Find users who placed orders
SELECT * FROM users
WHERE id IN (
    SELECT DISTINCT user_id FROM orders
);

-- Find products more expensive than average
SELECT * FROM products
WHERE price > (
    SELECT AVG(price) FROM products
);

-- Find high-value orders
SELECT * FROM orders
WHERE total_amount > (
    SELECT AVG(total_amount) FROM orders
) * 1.5;

-- Correlated subquery
SELECT u.username, (
    SELECT COUNT(*) FROM orders
    WHERE user_id = u.id
) AS order_count
FROM users u;
```

## Subqueries in FROM

```sql
-- Create derived table
SELECT * FROM (
    SELECT 
        user_id,
        COUNT(*) AS order_count,
        SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY user_id
) user_stats
WHERE order_count > 5;

-- Average spending by user
SELECT 
    user_id,
    AVG(avg_amount) AS overall_avg
FROM (
    SELECT 
        user_id,
        order_date,
        AVG(total_amount) OVER (PARTITION BY user_id) AS avg_amount
    FROM orders
) grouped_orders
GROUP BY user_id;
```

## Common Table Expressions (CTEs)

```sql
-- Simple CTE
WITH high_value_customers AS (
    SELECT 
        user_id,
        SUM(total_amount) AS lifetime_value
    FROM orders
    GROUP BY user_id
    HAVING SUM(total_amount) > 1000
)
SELECT u.username, hvc.lifetime_value
FROM users u
JOIN high_value_customers hvc ON u.id = hvc.user_id
ORDER BY hvc.lifetime_value DESC;

-- Multiple CTEs
WITH user_order_stats AS (
    SELECT 
        user_id,
        COUNT(*) AS order_count,
        AVG(total_amount) AS avg_amount
    FROM orders
    GROUP BY user_id
),
user_revenue_tier AS (
    SELECT 
        user_id,
        order_count,
        avg_amount,
        CASE
            WHEN avg_amount > 500 THEN 'Premium'
            WHEN avg_amount > 100 THEN 'Standard'
            ELSE 'Basic'
        END AS tier
    FROM user_order_stats
)
SELECT u.username, urt.tier, urt.order_count
FROM users u
JOIN user_revenue_tier urt ON u.id = urt.user_id
ORDER BY urt.order_count DESC;

-- Recursive CTE (category hierarchy)
WITH RECURSIVE category_tree AS (
    -- Base case
    SELECT id, name, parent_id, 0 AS level
    FROM categories
    WHERE parent_id IS NULL
    
    UNION ALL
    
    -- Recursive case
    SELECT c.id, c.name, c.parent_id, ct.level + 1
    FROM categories c
    JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT id, name, level FROM category_tree;
```

---

# Indexes & Performance

## What are Indexes?

An **index** is a data structure that speeds up data retrieval operations on a table.

```
Without Index:
SELECT * FROM users WHERE email = 'alice@example.com'
→ Must scan entire table (150,000 rows) - SLOW

With Index on email:
SELECT * FROM users WHERE email = 'alice@example.com'
→ Direct lookup (milliseconds) - FAST
```

## Types of Indexes

### Primary Key Index

```sql
-- Automatically created on primary key
CREATE TABLE users (
    id INT PRIMARY KEY,  -- Index created automatically
    username VARCHAR(100)
);
```

### Unique Index

```sql
CREATE UNIQUE INDEX idx_email ON users(email);

-- Or as constraint
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE  -- Unique index created
);
```

### Regular Index

```sql
-- Single column index
CREATE INDEX idx_username ON users(username);

-- Multi-column (composite) index
CREATE INDEX idx_user_status ON users(status, created_at);

-- Index on expression
CREATE INDEX idx_email_lower ON users(LOWER(email));
```

### Full-Text Index

```sql
CREATE FULLTEXT INDEX idx_search ON products(name, description);

-- Query with full-text search
SELECT * FROM products
WHERE MATCH(name, description) AGAINST('laptop' IN BOOLEAN MODE);
```

### Index Management

```sql
-- List indexes
SHOW INDEXES FROM users;
SELECT * FROM INFORMATION_SCHEMA.STATISTICS WHERE TABLE_NAME = 'users';

-- Drop index
DROP INDEX idx_email ON users;

-- Disable/enable index
ALTER TABLE users DISABLE KEYS;
ALTER TABLE users ENABLE KEYS;

-- Analyze index efficiency
ANALYZE TABLE users;
EXPLAIN SELECT * FROM users WHERE email = 'alice@example.com';
```

## Query Optimization

### EXPLAIN - Query Analysis

```sql
-- See execution plan
EXPLAIN SELECT * FROM users WHERE email = 'alice@example.com';

-- Detailed analysis
EXPLAIN FORMAT=JSON SELECT * FROM orders
WHERE user_id = 1 AND order_date > '2024-01-01';

-- Output interpretation:
-- type: system, const, eq_ref, ref, range, index, all
--   const/eq_ref/ref = good (using index)
--   range = okay (index range scan)
--   index/all = bad (full table/index scan)
-- key: which index is used (NULL = no index)
-- rows: estimated number of rows examined
```

### Optimization Techniques

```sql
-- ❌ SLOW - Full table scan
SELECT * FROM products WHERE price * 1.1 > 100;

-- ✅ FAST - Index can be used
SELECT * FROM products WHERE price > 90.91;

---

-- ❌ SLOW - Using function on indexed column
SELECT * FROM users WHERE YEAR(created_at) = 2024;

-- ✅ FAST - Use date range
SELECT * FROM users
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';

---

-- ❌ SLOW - NOT condition prevents index use
SELECT * FROM orders WHERE NOT status = 'pending';

-- ✅ FAST - Use positive condition
SELECT * FROM orders WHERE status != 'pending';

---

-- ❌ SLOW - LIKE with leading wildcard
SELECT * FROM users WHERE username LIKE '%alice%';

-- ✅ FASTER - LIKE without leading wildcard
SELECT * FROM users WHERE username LIKE 'alice%';

---

-- ❌ SLOW - OR condition may not use index
SELECT * FROM users
WHERE status = 'active' OR status = 'premium';

-- ✅ FASTER - Use IN
SELECT * FROM users WHERE status IN ('active', 'premium');
```

---

# Transactions & ACID

## ACID Properties

```
Atomicity    - Transaction all-or-nothing (commit or rollback)
Consistency  - Database moves from valid state to valid state
Isolation    - Concurrent transactions don't interfere
Durability   - Committed data survives failures
```

## Transaction Control

```sql
-- Start transaction
START TRANSACTION;
-- or
BEGIN;

-- Insert order
INSERT INTO orders (user_id, total_amount, status)
VALUES (1, 99.99, 'pending');

-- Get inserted order ID
SET @order_id = LAST_INSERT_ID();

-- Insert order items
INSERT INTO order_items (order_id, product_id, quantity, price)
VALUES (@order_id, 5, 2, 49.99);

-- Deduct from stock
UPDATE products SET stock_quantity = stock_quantity - 2
WHERE id = 5;

-- All succeeded, commit
COMMIT;

-- Or if something goes wrong
-- ROLLBACK;
```

## ROLLBACK

```sql
-- If transaction fails, rollback
BEGIN;
INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com');
-- Error occurred
ROLLBACK;  -- Insert is undone
```

## Savepoints

```sql
BEGIN;

INSERT INTO users (username, email)
VALUES ('alice', 'alice@example.com');

SAVEPOINT sp1;

INSERT INTO orders (user_id, total_amount)
VALUES (1, 99.99);

-- Error in next operation
INSERT INTO products (name, price) VALUES ('Widget', -10);  -- Invalid!

-- Rollback only to savepoint
ROLLBACK TO sp1;

-- Users table still has alice, but orders table change is undone
COMMIT;
```

## Isolation Levels

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Isolation levels (least to most strict)
READ UNCOMMITTED    - Dirty reads possible (see uncommitted changes)
READ COMMITTED      - Default, no dirty reads (most databases)
REPEATABLE READ     - Repeatable reads guaranteed
SERIALIZABLE        - Fully isolated (slowest)
```

---

# Database Security

## User Management

```sql
-- Create user
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'secure_password_123';

-- Create user from any host
CREATE USER 'app_user'@'%' IDENTIFIED BY 'secure_password';

-- Change password
ALTER USER 'app_user'@'localhost' IDENTIFIED BY 'new_password';

-- Drop user
DROP USER 'app_user'@'localhost';
```

## Privileges

```sql
-- Grant privileges
GRANT SELECT ON database.* TO 'app_user'@'localhost';
GRANT INSERT, UPDATE ON database.table TO 'app_user'@'localhost';
GRANT ALL PRIVILEGES ON database.* TO 'admin'@'localhost';

-- Revoke privileges
REVOKE UPDATE ON database.table FROM 'app_user'@'localhost';

-- View privileges
SHOW GRANTS FOR 'app_user'@'localhost';

-- Least privilege principle
-- Don't grant ALL PRIVILEGES to app users
-- Grant only what's needed:
GRANT SELECT, INSERT ON app_db.users TO 'app'@'localhost';
GRANT SELECT, INSERT, UPDATE ON app_db.orders TO 'app'@'localhost';
```

## Common Vulnerabilities

### SQL Injection

```sql
-- ❌ VULNERABLE
SELECT * FROM users WHERE username = '" + user_input + "';
-- If user_input = "' OR '1'='1", becomes:
-- SELECT * FROM users WHERE username = '' OR '1'='1';  (returns all!)

-- ✅ SAFE - Use prepared statements
PREPARE stmt FROM 'SELECT * FROM users WHERE username = ?';
EXECUTE stmt USING @username;
```

### Prepared Statements (Parameterized Queries)

```java
// Java example
String sql = "SELECT * FROM users WHERE username = ?";
PreparedStatement stmt = connection.prepareStatement(sql);
stmt.setString(1, username);  // Parameter safely handled
ResultSet rs = stmt.executeQuery();
```

### Encryption

```sql
-- Encrypt sensitive data
UPDATE users SET password_hash = SHA2(password, 256);

-- Use application-level encryption for PII
-- Database-level: MySQL Enterprise Encryption
SELECT AES_ENCRYPT(credit_card_number, 'encryption_key') FROM payments;

-- Hash passwords (never store plain text)
UPDATE users SET password_hash = BCRYPT(password);
```

---

# Advanced Topics

## Window Functions

Perform calculations across rows without collapsing them.

```sql
-- Row number
SELECT 
    username,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS rank
FROM employees;

-- Running total
SELECT 
    order_date,
    amount,
    SUM(amount) OVER (ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders;

-- Partition and rank
SELECT 
    department,
    username,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;

-- Lag/Lead (previous/next row)
SELECT 
    order_date,
    amount,
    LAG(amount) OVER (ORDER BY order_date) AS prev_amount,
    LEAD(amount) OVER (ORDER BY order_date) AS next_amount
FROM orders;
```

## Stored Procedures

Functions stored in database.

```sql
-- Create procedure
CREATE PROCEDURE get_user_orders(IN user_id INT)
BEGIN
    SELECT * FROM orders WHERE user_id = user_id;
END;

-- Call procedure
CALL get_user_orders(5);

-- Procedure with output
CREATE PROCEDURE get_user_stats(
    IN user_id INT,
    OUT order_count INT,
    OUT total_spent DECIMAL(10, 2)
)
BEGIN
    SELECT COUNT(*), SUM(total_amount)
    INTO order_count, total_spent
    FROM orders
    WHERE user_id = user_id;
END;

-- Trigger (automatically execute on event)
CREATE TRIGGER update_product_timestamp
AFTER UPDATE ON products
FOR EACH ROW
BEGIN
    UPDATE products SET updated_at = NOW() WHERE id = NEW.id;
END;
```

## Views

Virtual tables based on query results.

```sql
-- Create view
CREATE VIEW active_users AS
SELECT id, username, email
FROM users
WHERE status = 'active';

-- Query view
SELECT * FROM active_users;

-- Create view with aggregation
CREATE VIEW user_order_summary AS
SELECT 
    u.id,
    u.username,
    COUNT(o.id) AS order_count,
    SUM(o.total_amount) AS lifetime_value
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;

-- Drop view
DROP VIEW active_users;
```

## Replication & Backup

```sql
-- Backup database
mysqldump -u root -p database_name > backup.sql

-- Restore from backup
mysql -u root -p database_name < backup.sql

-- Backup specific table
mysqldump -u root -p database_name table_name > table_backup.sql

-- Binary log for point-in-time recovery
-- In my.cnf:
# log_bin = mysql-bin
# binlog_format = ROW
```

---

## Quick Reference

### Data Types Decision Tree

```
Numeric?
  ├─ Whole number? → INT, BIGINT, TINYINT
  ├─ Decimal? → DECIMAL (exact), FLOAT/DOUBLE (approximate)
  └─ Boolean? → TINYINT(1) or BOOLEAN

String?
  ├─ Fixed length (country code)? → CHAR(2)
  ├─ Variable (name, email)? → VARCHAR(255)
  ├─ Very long (article)? → TEXT, LONGTEXT
  └─ Limited options? → ENUM('M', 'F', 'O')

Date/Time?
  ├─ Date only? → DATE
  ├─ Time only? → TIME
  ├─ Both? → DATETIME, TIMESTAMP
  └─ Just year? → YEAR

Structured data?
  ├─ JSON? → JSON type
  └─ Binary? → BLOB

Unique requirement?
  └─ UUID? → CHAR(36) or BINARY(16)
```

### Performance Checklist

✅ Index frequently queried columns (WHERE, JOIN)  
✅ Index foreign keys  
✅ Avoid indexing low-cardinality columns (status, gender)  
✅ Use EXPLAIN to analyze queries  
✅ Denormalize for read-heavy workloads  
✅ Use appropriate data types (INT vs VARCHAR)  
✅ Avoid SELECT *  
✅ Use LIMIT to reduce results  
✅ Avoid functions on indexed columns  
✅ Use INNER JOIN instead of multiple WHERE conditions  
✅ Monitor query performance regularly  
✅ Archive old data  

### Best Practices

✅ Use normalization (at least 3NF)  
✅ Enforce referential integrity with foreign keys  
✅ Use appropriate constraints (NOT NULL, UNIQUE, CHECK)  
✅ Use transactions for multi-step operations  
✅ Encrypt sensitive data  
✅ Use prepared statements (prevent SQL injection)  
✅ Principle of least privilege for users  
✅ Regular backups  
✅ Document schema  
✅ Use meaningful table/column names  
✅ Use timestamps for created_at/updated_at  
✅ Avoid NULL in critical columns  
✅ Test queries before production  
✅ Monitor database performance  

---

## Summary

| Topic | Key Points |
|-------|-----------|
| **Design** | Normalization, ERD, relationships |
| **DDL** | CREATE, ALTER, DROP tables |
| **DML** | INSERT, UPDATE, DELETE data |
| **Queries** | SELECT, WHERE, ORDER BY, LIMIT |
| **Joins** | INNER, LEFT, RIGHT, CROSS, SELF |
| **Aggregation** | GROUP BY, HAVING, aggregate functions |
| **Subqueries** | IN, derived tables, CTEs |
| **Indexes** | Primary, unique, regular, full-text |
| **Performance** | EXPLAIN, optimization techniques |
| **Transactions** | ACID, COMMIT, ROLLBACK, isolation |
| **Security** | Users, privileges, prepared statements |
| **Advanced** | Window functions, stored procedures, views |

This complete SQL guide covers everything from basic concepts to advanced optimization!
