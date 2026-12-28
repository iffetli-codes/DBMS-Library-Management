# Day 4 — Database Normalization

## 1. Introduction

Database normalization is the process of organizing data into well-structured tables to reduce data redundancy and improve data integrity.

The main purpose of normalization is to:
- Reduce duplicate data.
- Maintain data consistency.
- Avoid insertion, update, and deletion anomalies.
- Establish proper relationships between tables.

## 2. First Normal Form (1NF)

A table is in First Normal Form (1NF) when:

- Each column contains atomic (single) values.
- There are no repeating groups.
- Each row can be uniquely identified.

### Example

An unnormalized library record might store multiple books in one field:

| Member_ID | Member_Name | Borrowed_Books |
|---|---|---|
| 101 | Ali | Database, Programming |

This violates 1NF because Borrowed_Books contains multiple values.

To achieve 1NF, each book is stored in a separate row:

| Member_ID | Member_Name | Borrowed_Book |
|---|---|---|
| 101 | Ali | Database |
| 101 | Ali | Programming |

Now each field contains a single value.

## 3. Second Normal Form (2NF)

A table is in Second Normal Form (2NF) when:

- It is already in 1NF.
- Every non-key attribute depends on the whole primary key, not just part of it.

### Example

Consider a BOOK_AUTHORS table:

| Book_ID | Author_ID | Book_Title | Author_Name |
|---|---|---|---|
| 1 | 10 | Database Systems | Ahmed |
| 1 | 11 | Database Systems | Sara |

The combined primary key is (Book_ID, Author_ID).

However:
- Book_Title depends only on Book_ID.
- Author_Name depends only on Author_ID.

These are partial dependencies.

### Solution

Separate the information into three tables:

**BOOKS**

| Book_ID | Book_Title |
|---|---|
| 1 | Database Systems |

**AUTHORS**

| Author_ID | Author_Name |
|---|---|
| 10 | Ahmed |
| 11 | Sara |

**BOOK_AUTHORS**

| Book_ID | Author_ID |
|---|---|
| 1 | 10 |
| 1 | 11 |

Now each non-key attribute depends on the complete key of its respective table.

## 4. Third Normal Form (3NF)

A table is in Third Normal Form (3NF) when:

- It is already in 2NF.
- It has no transitive dependencies.

A transitive dependency occurs when a non-key attribute depends on another non-key attribute instead of directly depending on the primary key.

### Example

Consider this BOOKS table:

| Book_ID | Book_Title | Category_ID | Category_Name |
|---|---|---|---|
| 1 | Database Systems | 5 | Computer Science |
| 2 | Programming Basics | 5 | Computer Science |

Here:
- Book_ID determines Category_ID.
- Category_ID determines Category_Name.

Therefore, Category_Name indirectly depends on Book_ID.

### Solution

Separate the data into two tables:

BOOKS

| Book_ID | Book_Title | Category_ID |
|---|---|---|
| 1 | Database Systems | 5 |
| 2 | Programming Basics | 5 |

CATEGORIES

| Category_ID | Category_Name |
|---|---|
| 5 | Computer Science |

Category_ID acts as a foreign key in BOOKS.

Now the transitive dependency is removed.
     -------------------------------------------------
 5. Normalization in Our University Library Management System
Our project uses separate tables to organize information properly.

Examples:
- MEMBERS stores member information.
- BOOKS stores book information.
- AUTHORS stores author information.
- BOOK_AUTHORS resolves the many-to-many relationship between books and authors.
- CATEGORIES stores category information separately.
- PUBLISHERS stores publisher information separately.
- BOOK_COPIES stores individual physical copies of books.
- CIRCULATION stores borrowing and returning records.
This structure helps reduce duplication and maintain data integrity.
    ------------------------------------------------------
 6. Benefits of Normalization
1. Reduces data redundancy.
2. Improves data consistency.
3. Prevents data anomalies.
4. Makes database maintenance easier.
5. Establishes organized relationships between tables.
     ------------------------------------------
7. Conclusion
Database normalization is an important part of relational database design. By applying 1NF, 2NF, and 3NF, our University Library Management System maintains organized data, reduces unnecessary duplication, and improves data integrity.
