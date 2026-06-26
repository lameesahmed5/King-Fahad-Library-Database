# King Fahad National Library Database System

An end-to-end relational database management system project simulating the foundational administration layers of the King Fahad National Library in Saudi Arabia. This system manages books, visitors, library staff, authors, and publisher tracking pipelines.

## 1. Project Overview
Large-scale library management requires organized systems to control massive inventories, regulate borrowing lifecycles, and handle multiple relational tables. This system provides a fully functioning Oracle SQL backend optimized to manage internal relational workflows seamlessly, ensuring high performance and data integrity.

## 2. Technical Framework & Concepts
* **Database Platform:** Oracle SQL / SQL*Plus Framework
* **Core Concepts Covered:** Entity-Relationship Modeling (ERD), Data Normalization, Database Schemas, Referential Integrity (PK/FK Constraints), and Complex Subqueries.

---

## 3. Database Architecture & Design

### Entity-Relationship Diagram (ERD)
The operational ecosystem is built around core structural entities interconnected via specific relational parameters:
* **Entities:** `Employee`, `Customer`, `Author`, `Book`, `Publisher`.
* **Relationships:** Authors *write* Books, Publishers *publish* Books, Customers *borrow* Books, and Employees oversee inventory via *Stock* checking operations.

### Relational Schema Mapping
```sql
Employee (SSN, emp_name, emp_id)
Customer (cus_id, cus_name, phone_num, emp_SSN)
Author (author_id, auther_name, Email)
Book (ISBN, title, genre, date_of_release, author_id, cus_id, return_date)
Publisher (publisher_name, pub_phone_num, city, street, ZIP)
Publish (ISBN, publisher_name, price)
Stock (emp_SSN, ISBN)
