
# Employee Management System - Spring Boot

A backend REST API application built using **Spring Boot** that manages employee records with complete CRUD (Create, Read, Update, Delete) operations.

This project demonstrates building RESTful APIs using Spring Boot, Spring Data JPA, Hibernate, and H2 Database.

## 🚀 Features

* Create a new employee
* Retrieve all employees
* Retrieve employee details by ID
* Update employee information
* Delete an employee
* Database integration using JPA/Hibernate
* RESTful API architecture

## 🛠️ Tech Stack

* Java 25
* Spring Boot 4.1.0
* Spring Data JPA
* Hibernate ORM
* H2 Database
* Maven
* REST APIs
* IntelliJ IDEA

## 📂 Project Structure

```
EmployeeManagementSystem
│
├── src/main/java/com/janani/employeemanagementsystem
│   │
│   ├── controller
│   │   └── EmployeeController.java
│   │
│   ├── entity
│   │   └── Employee.java
│   │
│   ├── repository
│   │   └── EmployeeRepository.java
│   │
│   └── EmployeeManagementSystemApplication.java
│
├── src/main/resources
│   └── application.properties
│
└── pom.xml
```

## 🔗 API Endpoints

### Get All Employees

```
GET /employees
```

Example Response:

```json
[
  {
    "id": 1,
    "name": "Janani S",
    "email": "janani123@gmail.com",
    "department": "Java Backend",
    "salary": 75000
  }
]
```

---

### Get Employee By ID

```
GET /employees/{id}
```

Example:

```
GET /employees/1
```

---

### Create Employee

```
POST /employees
```

Request Body:

```json
{
    "name": "Janani S",
    "email": "janani123@gmail.com",
    "department": "Java Backend",
    "salary": 75000
}
```

---

### Update Employee

```
PUT /employees/{id}
```

Example:

```
PUT /employees/1
```

Request Body:

```json
{
    "name": "Janani S",
    "email": "janani@gmail.com",
    "department": "Backend Development",
    "salary": 80000
}
```

---

### Delete Employee

```
DELETE /employees/{id}
```

Example:

```
DELETE /employees/1
```

## ⚙️ How to Run the Application

### Clone Repository

```bash
git clone https://github.com/janani-s-d-8/employee-management-system-springboot.git
```

### Navigate to Project Folder

```bash
cd employee-management-system-springboot
```

### Run Application

Using Maven:

```bash
mvn spring-boot:run
```

The application will start at:

```
http://localhost:8080
```

## 🗄️ Database

This project uses H2 in-memory database.

H2 Console:

```
http://localhost:8080/h2-console
```

Database URL:

```
jdbc:h2:mem:employee_db
```

## 📌 Future Enhancements

* Add Service Layer architecture
* Add DTO pattern
* Add global exception handling
* Add validation using Spring Boot Validation
* Add MySQL/PostgreSQL database support
* Add Spring Security with JWT authentication
* Add unit testing using JUnit and Mockito

## 👩‍💻 Author

**Janani S D**

GitHub:
https://github.com/janani-s-d-8
