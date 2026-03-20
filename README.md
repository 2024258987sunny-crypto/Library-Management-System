# Library-Management-System

Library Management System
 Project Description
The Library Management System is a web-based application developed using Java (Servlets & JSP) and PostgreSQL to efficiently manage library operations. The system follows the MVC architecture and uses JDBC for database connectivity.
It allows administrators to manage books, users, and transactions, while students can search for books, issue them, and return them. The application maintains real-time book availability and records all transactions, ensuring smooth and organized library management.
The system also implements session-based authentication, role-based access control, and ensures data integrity through relational database design.
 Key Features
 User Management
User registration and login system


Role-based access (Admin / Student)


Session-based authentication


 Book Management
Add, update, and delete books


View all available books


Track book quantity and availability


 Issue & Return System
Issue books to users


Return books with status update


Automatic update of available quantity


Search Functionality
Search books by title or author


Fast retrieval using SQL queries


 Transaction Tracking
Maintain records of issued and returned books


Track issue date and return date


 Fine Calculation
Calculate fine for late returns


Based on due date logic


 Security & Architecture
Session management for login/logout


MVC architecture (Servlet → DAO → JSP)


Use of PreparedStatements to prevent SQL injection


 Database Features
Relational schema using PostgreSQL


Foreign key constraints for data integrity


Efficient queries using joins

 Tech Stack – Library Management System
 Programming Language
Java (Core Java)


 Web Technologies
JSP (JavaServer Pages)


Servlets


HTML, CSS, JavaScript


 Database
PostgreSQL


 Database Connectivity
JDBC (Java Database Connectivity)


 Architecture
MVC (Model-View-Controller) Architecture


 Server
Apache Tomcat


 Tools & IDE
 IntelliJ IDEA


pgAdmin (for PostgreSQL management)
