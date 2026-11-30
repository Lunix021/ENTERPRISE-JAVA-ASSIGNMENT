# Student Management System

A RESTful Student Management System developed using *Java, Spring Boot, Spring Data JPA, Spring Security, and MySQL*. This project provides APIs to manage student records and their associated courses, including CRUD operations, search functionality, pagination, and sorting.

## 🚀 Technologies Used

- *Java 21*
- *Spring Boot 4.1.1*
- *Spring Web MVC* – REST API development
- *Spring Data JPA* – Database operations
- *MySQL* – Relational database
- *Spring Security* – Authentication and authorization
- *Maven* – Dependency management
- *Jakarta Validation* – Input validation

## ✨ Features

- Add new student records.
- Retrieve all students and individual student details.
- Update existing student information.
- Delete student records.
- Search students by name and email.
- Search students using partial name matching.
- Pagination and sorting of student records.
- Manage courses associated with students.
- One-to-many relationship between Students and Courses.
- Input validation for student name and email.
- Global exception handling.
- HTTP Basic Authentication using Spring Security.

## 📁 Project Structure

```
Student-Management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       │
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       │
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

## ⚙️ Getting Started

### 1. Prerequisites

Make sure you have installed:

- Java JDK 21
- MySQL Server
- IntelliJ IDEA (recommended)
- Git

### 2. Clone the Repository

bash
git clone https://github.com/Lunix021/ENTERPRISE-JAVA-ASSIGNMENT.git


### 3. Create the Database

Open MySQL and execute:

sql
CREATE DATABASE studentdb;


### 4. Configure Database Connection

Update src/main/resources/application.properties:

properties
spring.application.name=student-management

server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=${APP_USERNAME}
spring.security.user.password=${APP_PASSWORD}


Set the environment variables DB_USERNAME, DB_PASSWORD, APP_USERNAME, and APP_PASSWORD before running the application.

### 5. Run the Application

Using Maven:

bash
mvn spring-boot:run


Or run StudentManagementApplication.java directly from IntelliJ IDEA.

The application will start at:

http://localhost:8081

## 🔗 API Endpoints

### Student APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /hello | Welcome message |
| GET | /student | Get sample student |
| GET | /students | Get all students |
| POST | /students | Add a new student |
| GET | /students/{id} | Get student by ID |
| PUT | /students/{id} | Update student |
| DELETE | /students/{id} | Delete student |

### Search APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /students/search/name/{name} | Search by exact name |
| GET | /students/search/name/contains/{keyword} | Search by partial name |
| GET | /students/search/email/{email} | Search by email |

### Pagination and Sorting

| Method | Endpoint | Description |
|---|---|---|
| GET | /students/page | Get paginated students |
| GET | /students/sort/name | Sort students by name |

Example:

text
http://localhost:8081/students/page?page=0&size=5


### Course APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /courses | Get all courses |
| POST | /students/{studentId}/courses | Add course to a student |

## 📝 Sample API Requests

### Add Student

*POST* /students

Request Body:

json
{
    "name": "Rahul Sharma",
    "email": "rahul@example.com"
}


### Update Student

*PUT* /students/1

Request Body:

json
{
    "name": "Rahul Kumar",
    "email": "rahul@example.com"
}


### Add Course to Student

*POST* /students/1/courses

Request Body:

json
{
    "courseName": "Java Programming",
    "credits": 4
}


## 🔐 Security

The application uses Spring Security with HTTP Basic Authentication.

- The /hello GET endpoint is publicly accessible.
- All other endpoints require authentication.
- Credentials are configured through environment variables.

## 👨‍💻 Author

*Gautam Kumar*

GitHub: [Lunix021](https://github.com/Lunix021)

---

⭐ If you find this project useful, consider giving it a star!
