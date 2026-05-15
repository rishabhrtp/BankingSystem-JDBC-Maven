# Banking System (Java + JDBC + MySQL + Maven)

A console-based Banking System project built using Java, JDBC, MySQL, and Maven.  
This project simulates real-world banking operations like account creation, OTP verification, deposits, withdrawals, and money transfer with transaction management.

---

## 🚀 Features

- Create Bank Account
- Aadhaar Validation
- PAN Validation
- Mobile Number Validation
- OTP Verification (Console Based Simulation)
- Deposit Money
- Withdraw Money
- Transfer Money (Transaction Handling)

---

## 🛠️ Tech Stack

- Java (Core Java)
- JDBC
- MySQL Database
- Maven
- Eclipse IDE

---

## 🗄️ Database Setup

Run the following SQL queries:

```sql
CREATE DATABASE bank_db;

USE bank_db;

CREATE TABLE account (
    acc_no INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    aadhaar VARCHAR(12) UNIQUE NOT NULL,
    pan VARCHAR(10) UNIQUE NOT NULL,
    mobile VARCHAR(10) UNIQUE NOT NULL,
    balance DOUBLE NOT NULL DEFAULT 0
);

📂 Project Structure
com.bank
 ├── DBConnection.java
 ├── Account.java
 ├── BankDAO.java
 ├── OTPService.java
 ├── Validation.java
 └── Main.java

⚙️ How to Run
Clone the repository
Import as Maven Project in Eclipse
Configure MySQL username & password in DBConnection.java
Run Main.java
Start banking operations

🧠 Concepts Used
JDBC CRUD Operations
PreparedStatement
ResultSet
Transaction Management (commit & rollback)
Data Validation
Modular Code Structure

👨‍💻 Author

Rishabh Kumar
Java Backend Developer (Learning Phase)

📌 Note

This project is for learning purposes only and OTP is simulated in console.
