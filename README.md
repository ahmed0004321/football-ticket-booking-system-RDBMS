# ⚽ Football Ticket Booking System — SQL Assignment

A relational database project simulating a football ticket booking platform, covering **ERD design**, **table relationships**, and **intermediate-to-advanced SQL queries**. This README serves as a quick-reference guide to every concept covered, so you can revisit this repo and instantly recall what was practiced here.

---

## 📌 Project Summary

The system models three core entities:

| Table | Purpose |
|---|---|
| **Users** | Football fans and ticket managers using the platform |
| **Matches** | Tournament fixtures with pricing and availability status |
| **Bookings** | Transactional records linking a user to a match (ticket purchase) |

---

## 🗂️ Database Schema

### 1. Users Table
| Column | Type | Constraint |
|---|---|---|
| `user_id` | SERIAL | PRIMARY KEY |
| `full_name` | VARCHAR(50) | NOT NULL |
| `email` | VARCHAR(50) | NOT NULL, UNIQUE |
| `role` | VARCHAR(50) | CHECK (`Ticket Manager` / `Football Fan`) |
| `phone_number` | VARCHAR(20) | nullable |

### 2. Matches Table
| Column | Type | Constraint |
|---|---|---|
| `match_id` | SERIAL | PRIMARY KEY |
| `fixture` | VARCHAR(150) | NOT NULL |
| `tournament_category` | VARCHAR(100) | NOT NULL |
| `base_ticket_price` | DECIMAL(10,2) | CHECK (>= 0) |
| `match_status` | VARCHAR(20) | CHECK (`Available` / `Selling Fast` / `Sold Out` / `Postponed`) |

### 3. Bookings Table
| Column | Type | Constraint |
|---|---|---|
| `booking_id` | SERIAL | PRIMARY KEY |
| `user_id` | INT | FOREIGN KEY → Users(user_id), `ON DELETE SET NULL` |
| `match_id` | INT | FOREIGN KEY → Matches(match_id), `ON DELETE SET NULL` |
| `seat_number` | VARCHAR(10) | nullable |
| `payment_status` | VARCHAR(20) | CHECK (`Pending` / `Confirmed` / `Cancelled` / `Refunded`) |
| `total_cost` | DECIMAL(10,2) | NOT NULL, CHECK (>= 0) |

---

## 🔗 Entity Relationships (ERD)

| Relationship | Cardinality | Explanation |
|---|---|---|
| Users → Bookings | **1-to-Many** | One fan can make many bookings across the season |
| Matches → Bookings | **1-to-Many** | A single match can have thousands of bookings |
| Bookings → (User, Match) | **Many-to-1** | Each booking row links to exactly one user and one match |

**ERD must include:** Primary Keys (PK), Foreign Keys (FK), relationship cardinality (Crow's Foot notation), and status fields (`payment_status`, `match_status`).

---

## 🧠 SQL Concepts Covered

This project intentionally exercises the following SQL topics — useful as a checklist when revising:

### 1. Database Definition Language (DDL)
- `CREATE TABLE`, `DROP TABLE IF EXISTS`
- `SERIAL` auto-incrementing primary keys
- `PRIMARY KEY` constraints
- `FOREIGN KEY` constraints with referential actions (`ON DELETE SET NULL`)
- `UNIQUE` constraints
- `CHECK` constraints (enumerated values, non-negative numeric ranges)
- `NOT NULL` vs nullable columns

### 2. Data Manipulation Language (DML)
- `INSERT INTO ... VALUES` (bulk seeding sample data)

### 3. Filtering & Pattern Matching
- `WHERE` with multiple conditions (`AND`, `OR`)
- `LIKE` / `ILIKE` — case-sensitive vs case-insensitive pattern matching
- Wildcard patterns: `'Tanvir%'` (starts with), `'%Haque'` (ends with/contains)

### 4. NULL Handling
- `IS NULL` to detect missing values
- `COALESCE()` to substitute a default/fallback value for NULLs
- Column aliasing with `AS` to label derived/computed columns meaningfully

### 5. JOINs
- `INNER JOIN` — combining rows that have matches in both tables (e.g., bookings with valid users and matches)
- `LEFT JOIN` — preserving all rows from the left table even when there's no match on the right (e.g., listing fans who haven't booked anything yet)
- `FULL JOIN` — preserving unmatched rows from **both** sides (conceptually related, useful to know the distinction from LEFT JOIN)
- Joining **across three tables** in a single query

### 6. Aggregation & Subqueries
- `AVG()` aggregate function
- Subqueries in a `WHERE` clause (e.g., filtering rows above the average of all rows)
- Difference between a **main query** and a **subquery**, and when to prefer a subquery over a JOIN

### 7. Sorting & Pagination
- `ORDER BY ... DESC` for sorting results
- `LIMIT` to cap the number of returned rows
- `OFFSET` to skip a number of rows (pagination, "skip the top result" patterns)

### 8. Relational Integrity Concepts (Theory)
- Role of Foreign Keys in preventing orphaned/invalid references
- Why aggregate functions (`COUNT`, `AVG`, etc.) can't be used directly in `WHERE` — and how `HAVING` solves this
- Why Primary Keys forbid `NULL` despite guaranteeing uniqueness
- Behavior of `LEFT JOIN` when the right-side table has no matching rows
- Choosing between a subquery and a JOIN

---

## 📂 Query Reference

| # | Concept Focus | What It Does |
|---|---|---|
| 1 | `WHERE` + `AND` | Available Champions League matches |
| 2 | `LIKE` / `ILIKE` | Case-insensitive name search (prefix & contains) |
| 3 | `IS NULL` + `COALESCE` | Flags bookings missing a payment status |
| 4 | `INNER JOIN` (×2) | Combines booking, user, and match details |
| 5 | `LEFT JOIN` | Lists all users, including those with zero bookings |
| 6 | Subquery + `AVG()` | Bookings priced above the average total cost |
| 7 | `ORDER BY` + `LIMIT` + `OFFSET` | Pagination — 2nd and 3rd most expensive matches |

> Full query file: [`QUERY.sql`](./QUERY.sql)

---

## 🛠️ Tech Stack

- **Database:** PostgreSQL-flavored SQL (`SERIAL`, `ILIKE`, `COALESCE` are Postgres-specific)
- **ERD Tool:** Lucidchart / Draw.io
- **Submission components:** ERD link, SQL queries, theory viva video

---

## 📚 Quick-Revision Cheat Sheet

```
DDL          → CREATE, DROP, ALTER, CONSTRAINTS (PK, FK, UNIQUE, CHECK)
DML          → INSERT, UPDATE, DELETE, SELECT
Filtering    → WHERE, AND/OR, LIKE/ILIKE
NULL logic   → IS NULL, IS NOT NULL, COALESCE
Joins        → INNER, LEFT, RIGHT, FULL
Aggregates   → COUNT, AVG, SUM, MIN, MAX (+ GROUP BY / HAVING)
Subqueries   → Nested SELECT inside WHERE/FROM/SELECT
Pagination   → ORDER BY, LIMIT, OFFSET
Integrity    → PK uniqueness + NOT NULL, FK referential integrity
```

---

## 📄 License & Attribution

Template authored by **Oasif Ahmed Rikto**. This repository is a learning exercise for practicing relational database design and SQL querying — not intended for production use.