
# Student Management System – Spring Framework

## Project Overview
The Student Management System is a console-based Java application developed using the Spring Framework. It helps manage student records through basic CRUD (Create, Read, Update, Delete) operations.

This project demonstrates Spring Core concepts, including Dependency Injection, Inversion of Control (IoC), Bean Configuration, and Constructor Injection.

## Technologies Used
- Java 17
- Spring Framework 6.1.14
- Spring Core / Spring Context
- Maven
- Eclipse IDE

## Project Structure

```text
student-management-spring/
│
├── src/
│   └── main/
│       └── java/
│           └── com/training/student/
│               ├── config/
│               │   └── AppConfig.java
│               ├── model/
│               │   └── Student.java
│               ├── repository/
│               │   ├── StudentRepository.java
│               │   └── InMemoryStudentRepository.java
│               ├── service/
│               │   └── StudentService.java
│               └── Main.java
│
├── pom.xml
└── README.md
```

## Features

1. Add Student – Register new student details.
2. View Students – Display all registered students.
3. Search Student – Search student details using Student ID.
4. Update Student – Update existing student information.
5. Delete Student – Remove student records.
6. Input Validation – Validate student ID, name, email, course, and age.
7. Duplicate Validation – Prevent duplicate student IDs and email addresses.

## Student Details
- Student ID
- Full Name
- Email
- Course
- Age

## Spring Framework Concepts

- Inversion of Control (IoC)
- Dependency Injection (DI)
- Constructor Injection
- Java-based Configuration using @Configuration
- Bean Creation using @Bean
- Spring ApplicationContext

## How to Run the Project

1. Clone or download the repository.
2. Open the project in Eclipse IDE.
3. Make sure Java 17 and Maven are configured.
4. Update Maven dependencies.
5. Open `Main.java`.
6. Run the application as a Java Application.
7. Select the required option from the console menu.

## Maven Dependency

The project uses the Spring Context dependency:

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.1.14</version>
</dependency>
```

## Application Menu

```text
===== STUDENT MANAGEMENT SYSTEM =====

1. Add Student
2. View Students
3. Search Student
4. Update Student
5. Delete Student
6. Exit
```

## Data Storage
Student records are stored temporarily in an in-memory ArrayList. Data will be lost when the application is restarted.

## Author
Developed as part of Assignment 2 – Spring Framework Training.

## Conclusion
This project demonstrates the implementation of a Student Management System using Core Java and Spring Framework. It provides practical knowledge of layered architecture, CRUD operations, and Spring Dependency Injection.
