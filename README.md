# rgpvWebHook

Spring Boot project to solve RGPV SQL assignment questions. Automatically generates webhook, selects SQL query based on Reg. No., saves solution.sql, and submits the final query to API.

# RGPV SQL Spring Boot Solver

## 📌 Project Description
This project is a Spring Boot application that solves the SQL assignment questions given in the RGPV Question Paper.  
The application:
1. Calls the **generateWebhook API** with student details.
2. Chooses the correct SQL query based on the **last two digits of Reg. No.** (odd → Question 1, even → Question 2).
3. Saves the query into `output/solution.sql`.
4. Submits the query to the generated webhook using the provided `accessToken`.

---

## ⚙️ Technologies Used
- Java 17
- Spring Boot 3.x
- Maven
- MySQL (for schema & testing)

---

## 🗄 Database Setup
Run these scripts in MySQL to create schema and insert sample data:

```sql
CREATE DATABASE rgpv_db;
USE rgpv_db;

CREATE TABLE DEPARTMENT (
    DEPARTMENT_ID INT PRIMARY KEY,
    DEPARTMENT_NAME VARCHAR(50) NOT NULL
);

CREATE TABLE EMPLOYEE (
    EMP_ID INT PRIMARY KEY,
    FIRST_NAME VARCHAR(50) NOT NULL,
    LAST_NAME VARCHAR(50) NOT NULL,
    DOB DATE NOT NULL,
    GENDER VARCHAR(10),
    DEPARTMENT INT,
    CONSTRAINT fk_dept FOREIGN KEY (DEPARTMENT)
        REFERENCES DEPARTMENT(DEPARTMENT_ID)
);

CREATE TABLE PAYMENTS (
    PAYMENT_ID INT PRIMARY KEY,
    EMP_ID INT,
    AMOUNT DECIMAL(10,2) NOT NULL,
    PAYMENT_TIME DATETIME NOT NULL,
    CONSTRAINT fk_emp FOREIGN KEY (EMP_ID)
        REFERENCES EMPLOYEE(EMP_ID)
);
git pull origin main --allow-unrelated-histories
git push -u origin main
