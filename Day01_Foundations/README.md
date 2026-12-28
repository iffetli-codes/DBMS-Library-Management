 Project Title:
University Library Management System (ULMS)

 1. Project Overview:
The University Library Management System is a database-based project designed to manage university library operations digitally.
It aims to organize books, members, physical book copies, borrowing activities, reservations, fines, and payments.
The system is designed around the actual requirements of a university library campus.
           ---------------------------------------------------------
 2. Project Objectives:
- Maintain organized book records.
- Manage student and teacher memberships.
- Track individual physical book copies.
- Search books by title, author, and subject.
- Identify book availability and physical location.
- Manage book issuing and returning.
- Maintain reservation records.
- Calculate overdue fines.
- Record payments.
- Generate useful library reports.
          --------------------------------------------------------
 3. System Users:
 A. Student Portal:
Students can:
- Search for books.
- Check book availability.
- View book locations.
- View their borrowed books.
- Check return deadlines.
- Reserve unavailable books.
- View outstanding fines.

 B. Librarian Desk:
Librarians can:
- Register library members.
- Add and update book records.
- Manage physical book copies.
- Issue and receive books.
- Manage reservations.
- Record fine payments.
- Identify misplaced books.

 C. Administrator Reports:
Administrators can:
- Manage library staff.
- Configure library policies.
- Monitor library operations.
- View borrowing statistics.
- Generate reports.
- Manage system permissions.
           ------------------------------------------------------------------

  4. Main Business Rules:
1. Every book must have a unique Book ID.
2. Every physical book copy must have a unique Copy ID.
3. Only registered members can borrow books.
4. A book copy cannot be issued to two members simultaneously.
5. Every borrowing transaction must have an issue date and due date.
6. Returned books must have an updated availability status.
7. Reservations must be associated with registered members.
8. Overdue fines are calculated according to the applicable library policy.
9. The proposed overdue fine is Rs. 5 per day.
10. Every physical book copy must have a recorded library location.
                 -------------------------------------------------------------

5. Physical Book Location:
The system will maintain a location hierarchy:

Library → Floor → Section → Shelf → Book Copy
Example:

- Floor: First Floor
- Section: Computer Science
- Shelf: CS-04
- Copy ID: BC-001
This feature will help members and librarians locate physical books.
         -----------------------------------------------------
6. Project Scope:
The project includes:

- Member Management
- Book Management
- Author Management
- Category Management
- Publisher Management
- Book Copy Management
- Location Management
- Circulation Management
- Reservation Management
- Fine Management
- Payment Management
- Staff Management
- Reports and Dashboard
      ----------------------------------------------------
 7. Technologies:
- Database: Oracle Database
- Development Platform: Oracle APEX
- Query Language: SQL
- Database Programming: PL/SQL
- Version Control: Git and GitHub
       --------------------------------------------------

8. Learning Objectives:
Through this project, we aim to understand:

- Database fundamentals
- Data organization
- Database relationships
- Entity Relationship Diagrams
- Database normalization
- SQL queries
- Joins and subqueries
- Views
- Stored procedures
- Triggers
- Database security
        -------------------------------------------------------
 9. Expected Outcome:
A structured University Library Management System that supports efficient library operations, organized database management, and reliable access to library information.

