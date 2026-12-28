
University Library Management System (ULMS)

 1. Introduction

An Entity Relationship Diagram (ERD) represents the structure of a database by showing entities, their attributes, primary keys, foreign keys, and relationships.
The ERD of our University Library Management System represents the major data components required to manage university library operations.

2. Database Entities
The system contains 14 main entities:

1. MEMBERS
2. STAFF
3. BOOKS
4. AUTHORS
5. BOOK_AUTHORS
6. CATEGORIES
7. PUBLISHERS
8. BOOK_COPIES
9. LOCATIONS
10. CIRCULATION
11. RESERVATIONS
12. FINE_TYPES
13. FINES
14. PAYMENTS
       ----------------------------------------------------
 3. Primary Keys:
Each entity has a primary key to uniquely identify its records.
Examples:
- member_id in MEMBERS
- book_id in BOOKS
- author_id in AUTHORS
- copy_id in BOOK_COPIES
- circulation_id in CIRCULATION
        ---------------------------------------------------
 4. Foreign Keys:

Foreign keys establish relationships between database tables.

Examples:
- category_id connects BOOKS with CATEGORIES.
- publisher_id connects BOOKS with PUBLISHERS.
- book_id connects BOOK_COPIES with BOOKS.
- location_id connects BOOK_COPIES with LOCATIONS.
- member_id connects CIRCULATION with MEMBERS.
- fine_id connects PAYMENTS with FINES.
    -------------------------------------------------
 5. Database Relationships:
One-to-Many (1:M)

Examples:
- One category can contain multiple books.
- One publisher can publish multiple books.
- One book can have multiple physical copies.
- One member can have multiple circulation records.
- One location can contain multiple book copies.

Many-to-Many (M:N):
BOOKS and AUTHORS have a many-to-many relationship.
A book can have multiple authors, and an author can write multiple books.
This relationship is resolved through the BOOK_AUTHORS junction table.

 One-to-One (1:1)
The design does not require a mandatory one-to-one relationship.
A circulation record may generate zero or one fine.

 6. Important Design Decisions:
- Students and teachers are maintained in the MEMBERS table using member_type.
- Individual physical copies are maintained separately in BOOK_COPIES.
- Each physical copy has a location.
- BOOK_AUTHORS resolves the many-to-many relationship.
- Circulation maintains borrowing and returning history.
- Fines and payments are maintained separately.
- Fine rates are maintained in FINE_TYPES.
      ------------------------------------------------
 7. Expected Outcome:
The ERD provides a structured foundation for implementing the University Library Management System using Oracle Database and Oracle APEX.
It will be used for relational schema development, normalization, SQL table creation, and database implementation.

**Day 03 Status:** ERD Design  
**Project:** University Library Management System
