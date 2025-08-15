# Employee Database App #

A beginner-friendly yet professional **Java JDBC** console application for managing employee records in a MySQL database.  
This project implements **CRUD operations** (Create, Read, Update, Delete) using PreparedStatement to ensure security and prevent SQL injection.

## 📸 Sample Output  ##
![Sample Output](output.png)

##  Features  ##
- **Add Employee** — Insert a new record with name, department, and salary.
- **View All Employees** — Display all records in a clean table format.
- **Update Employee** — Modify existing employee details by ID.
- **Delete Employee** — Remove an employee record by ID.
- **MySQL Integration** — Uses JDBC with PreparedStatement for secure queries.
- **Beginner-Friendly** — Simple menu-driven interface.
  
##  Tech Stack  ##
- **Language:** Java 17+
- **Database:** MySQL
- **Library:** MySQL Connector/J (JDBC Driver)
- **IDE/Tools:** MySQL Workbench, Command Prompt/Terminal

##  Setup & Installation  ##

### 1. **Install MySQL**  ###
- Download from [MySQL Downloads](https://dev.mysql.com/downloads/installer/).
- During installation, set a username (default: root) and password.

### 2. **Create Database & Table** ###
Run the following in MySQL Workbench or MySQL CLI:
```sql
CREATE DATABASE IF NOT EXISTS employee_db;
USE employee_db;

CREATE TABLE IF NOT EXISTS employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(100) NOT NULL,
    salary DOUBLE NOT NULL
);
```
### 3. **Download MySQL Connector/J** ###
- Download JAR
- Place the .jar file in the lib folder.

### 4. **Configure Database Credentials** ###
- Inside EmployeeDatabaseApp.java, update:
```java
private static final String USER = "root"; // your MySQL username
private static final String PASS = "your_password"; // your MySQL password
```

##  How to Compile & Run  ##
Step 1 — Compile
```bash
cd src
javac -cp ".;../lib/mysql-connector-j-9.4.0.jar" EmployeeDatabaseApp.java
```
Step 2 — Run
```bash
java -cp ".;../lib/mysql-connector-j-9.4.0.jar" EmployeeDatabaseApp
```

##  How to Compile & Run  ##
1. Add Employee
2. View All Employees
3. Update Employee
4. Delete Employee
0. Exit


##  Future Improvements  ##
- Input validation for edge cases
- Colored console output for better UI
- Export employees to CSV
- Search by department or name
