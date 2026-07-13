# 🏥 Hospital Management System with Online Doctor Appointment Booking

## 📌 Project Overview

The **Hospital Management System** is a comprehensive SQL database project designed to simulate the daily operations of a modern hospital. It provides an efficient way to manage patients, doctors, appointments, prescriptions, billing, payments, room admissions, and hospital administration.

The primary objective of this project is to demonstrate the use of **SQL database design, relational modeling, normalization, and advanced SQL programming concepts** through a real-world application.

This project was built as a portfolio project to practice and demonstrate SQL skills commonly required for Data Analyst, Database Developer, and SQL Developer roles.

---

# 🎯 Objectives

* Design a normalized relational database.
* Manage patient and doctor information.
* Enable online appointment booking.
* Prevent duplicate appointment bookings.
* Store prescriptions and medicines.
* Generate patient bills.
* Record payment transactions.
* Manage room admissions.
* Produce analytical reports.
* Demonstrate advanced SQL concepts.

---

# 🚀 Features

## 👤 Patient Module

* Patient Registration
* Update Patient Details
* View Patient Profile
* Search Doctors
* Search Departments
* Book Doctor Appointment
* Cancel Appointment
* Reschedule Appointment
* View Appointment History
* View Prescriptions
* View Billing Details
* View Payment History

---

## 👨‍⚕️ Doctor Module

* Doctor Registration
* Department Assignment
* Manage Availability
* View Daily Appointments
* View Patient History
* Add Prescription
* Update Appointment Status

---

## 🏥 Administration Module

* Add Departments
* Add Doctors
* Manage Patients
* Manage Medicines
* Manage Rooms
* Manage Staff
* Generate Reports
* Manage Billing
* Manage Payments
* Track Hospital Revenue

---

# 🗂 Database Tables

| Table Name          | Description                 |
| ------------------- | --------------------------- |
| Departments         | Hospital departments        |
| Doctors             | Doctor information          |
| Patients            | Patient information         |
| Doctor_Availability | Doctor schedules            |
| Appointments        | Appointment booking records |
| Medicines           | Medicine inventory          |
| Prescriptions       | Prescribed medicines        |
| Billing             | Billing information         |
| Payments            | Payment records             |
| Rooms               | Hospital room details       |
| Admissions          | Patient admission records   |
| Staff               | Staff information           |
| Feedback            | Patient feedback            |

---

# 🧩 Entity Relationship

Departments

↓

Doctors

↓

Doctor Availability

↓

Appointments

↙️               ↘️

Patients       Billing

↓

Admissions

↓

Rooms

Appointments

↓

Prescriptions

↓

Medicines

Appointments

↓

Feedback

---

# 💻 Technologies Used

* MySQL 8.0
* SQL
* MySQL Workbench

---

# 📂 Project Structure

```
HospitalManagementSystem/
│
├── 01_Create_Database.sql
├── 02_Create_Tables.sql
├── 03_Insert_Data.sql
├── 04_Appointment_System.sql
├── 05_Basic_Queries.sql
├── 06_Advanced_Queries.sql
├── 07_Views.sql
├── 08_Stored_Procedures.sql
├── 09_Functions.sql
├── 10_Triggers.sql
├── 11_Transactions.sql
├── 12_Indexes.sql
├── 13_Reports.sql
├── README.md
└── ER_Diagram.png
```

---

# 🛠 Database Design

The project follows database normalization principles to reduce redundancy and improve data integrity.

Relationships include:

* One Department → Many Doctors
* One Doctor → Many Appointments
* One Patient → Many Appointments
* One Appointment → One Bill
* One Appointment → Many Prescriptions
* One Medicine → Many Prescriptions
* One Patient → Many Admissions
* One Room → Many Admissions

---

# 📊 SQL Concepts Covered

## Database Definition Language (DDL)

* CREATE DATABASE
* CREATE TABLE
* ALTER TABLE
* DROP TABLE
* TRUNCATE TABLE

---

## Database Manipulation Language (DML)

* INSERT
* UPDATE
* DELETE

---

## Database Query Language (DQL)

* SELECT
* WHERE
* DISTINCT
* ORDER BY
* GROUP BY
* HAVING
* LIMIT

---

## Aggregate Functions

* COUNT()
* SUM()
* AVG()
* MIN()
* MAX()

---

## String Functions

* CONCAT()
* LENGTH()
* UPPER()
* LOWER()
* SUBSTRING()

---

## Date Functions

* CURDATE()
* NOW()
* YEAR()
* MONTH()
* DAY()

---

## SQL Operators

* BETWEEN
* IN
* NOT IN
* LIKE
* IS NULL
* IS NOT NULL
* EXISTS
* NOT EXISTS
* ANY
* ALL

---

## Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* CROSS JOIN
* SELF JOIN

---

## Set Operators

* UNION
* UNION ALL
* INTERSECT *(SQL Server/PostgreSQL)*
* EXCEPT *(SQL Server/PostgreSQL)*

---

## Subqueries

* Single Row Subquery
* Multiple Row Subquery
* Correlated Subquery

---

## Advanced SQL

* Common Table Expressions (CTE)
* Window Functions
* CASE Statement
* Views
* Indexes
* Stored Procedures
* User Defined Functions
* Triggers
* Transactions
* COMMIT
* ROLLBACK
* SAVEPOINT

---

# 📈 Reports Generated

* Daily Appointment Report
* Doctor-wise Patient Report
* Department-wise Patients
* Revenue Report
* Monthly Revenue
* Top Doctors
* Top Prescribed Medicines
* Pending Payments
* Paid Bills
* Room Availability
* Patient Admission Report
* Feedback Report

---

# 🔐 Business Rules

* A doctor cannot be booked twice at the same date and time.
* Every appointment belongs to one patient.
* Every bill belongs to one appointment.
* Payment cannot exist without a bill.
* Medicine stock is reduced automatically after prescription generation.
* Every doctor belongs to one department.
* Every patient can book multiple appointments.

---

# 📋 Sample Functionalities

✔ Register Patient

✔ Register Doctor

✔ Manage Departments

✔ Book Appointment

✔ Cancel Appointment

✔ Reschedule Appointment

✔ View Doctor Availability

✔ Generate Prescription

✔ Generate Bill

✔ Record Payment

✔ Admit Patient

✔ Assign Room

✔ Generate Reports

---

# 📷 Screenshots

* Database Schema
* ER Diagram
* Tables
* SQL Queries
* Reports
* Stored Procedures
* Trigger Execution
* View Output

(Add screenshots here after running the project.)

---

# 📚 Learning Outcomes

Through this project, I learned:

* Relational Database Design
* Database Normalization
* Foreign Key Relationships
* SQL Query Optimization
* Complex Joins
* Subqueries
* Aggregate Functions
* Window Functions
* Transactions
* Stored Procedures
* Database Triggers
* Views
* Indexing
* Report Generation
* Real-world Database Modeling

---

# 🎯 Future Enhancements

* User Authentication
* Online Payment Gateway Integration
* Email Notifications
* SMS Appointment Reminders
* Doctor Dashboard
* Patient Dashboard
* Admin Dashboard
* REST API Integration
* Power BI Dashboard
* Python Backend Integration
* Mobile Application
* Hospital Analytics Dashboard

---

# 👨‍💻 Author

**TOGI CHAITANYA KUMAR**

B.Tech – Computer Science Engineering

SQL | MySQL | Python | Excel | Power BI | Data Analytics

---

# ⭐ If you found this project useful, consider giving it a Star!
