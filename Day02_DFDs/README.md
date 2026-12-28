Project
University Library Management System (ULMS)

 1. Introduction:

Data Flow Diagrams represent how information moves through the University Library Management System.

They help us understand the interaction between external users, system processes, and database storage.
     -------------------------------------
 2. External Entities:

1. Student
2. Teacher
3. Librarian
4. Administrator
        ---------------------------------------------------
3. Context Diagram:

The entire University Library Management System is represented as one main process.

 Data Inputs:
- Student registration information
- Teacher registration information
- Book search requests
- Book issue and return requests
- Reservation requests
- Book and staff information

Data Outputs:
- Book availability
- Book location information
- Borrowing details
- Return deadlines
- Reservation status
- Fine information
- Library reports
       ---------------------------------------------------------
 4. Level 0 DFD:

The system is divided into seven major processes:
1.0 Manage Members
2.0 Manage Books
3.0 Search Books
4.0 Manage Circulation
5.0 Manage Reservations
6.0 Manage Fines and Payments
7.0 Generate Reports

 Data Stores
D1: Member Records
D2: Book Records
D3: Book Copy Records
D4: Location Records
D5: Circulation Records
D6: Reservation Records
D7: Fine Records
D8: Payment Records
D9: Staff Records
    ------------------------------------------------------
 5. Level 1 DFD:

 Process 3.0: Search Books

Sub-processes:
3.1 Receive Search Request
3.2 Search Book Catalog
3.3 Check Book Copy Availability
3.4 Retrieve Physical Location
3.5 Display Search Results

 Process 4.0: Manage Circulation:

Sub-processes:
4.1 Verify Member
4.2 Check Borrowing Eligibility
4.3 Check Book Copy Availability
4.4 Record Book Issue
4.5 Calculate Due Date
4.6 Process Book Return
4.7 Update Book Copy Status
    --------------------------------------------------
 6. Expected Outcome:
These diagrams provide a visual understanding of the library system's data movement and major operations.
They will serve as a foundation for database design and implementation in Oracle APEX.

**Day 02: Data Flow Diagrams**
**Project: University Library Management System**
