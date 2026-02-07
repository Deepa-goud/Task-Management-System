# Task Management System (Spring Boot Backend)

## Overview
This project is a **backend Task Management System** built using **Spring Boot**.  
It provides secure REST APIs that allow authenticated users to manage their tasks.

The application focuses on backend development concepts such as authentication, authorization, database interaction, and clean layered architecture.

---

## Features
- User authentication using Spring Security
- Role-based access control (Admin / User)
- Create, view, update, and manage tasks
- Each task is associated with a specific user
- RESTful API design
- Database integration using Spring Data JPA
- In-memory H2 database for development and testing

---

## Tech Stack
- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA (Hibernate)
- H2 Database (development)
- Maven

---

## Project Architecture
The application follows a standard layered architecture:

- **Controller Layer** – Handles HTTP requests and exposes RESTful APIs  
- **Service Layer** – Contains the business logic of the application  
- **Repository Layer** – Manages database operations using Spring Data JPA  
- **Entity Layer** – Represents database tables and relationships  
- **Security Configuration** – Handles authentication and authorization  

---

## How to Run the Project

### Prerequisites
- Java 17 or higher
- Maven or Maven Wrapper

### Steps
1. Clone the repository  
2. Navigate to the project root directory  
3. Run the application using Maven Wrapper:


```bash
.\mvnw.cmd spring-boot:run
```

The application will start on:
http://localhost:8080

## Database

- Uses H2 in-memory database for development
- Database tables are automatically created at application startup
- Sample users and tasks are initialized automatically
- No manual database setup is required

## Security

- Spring Security is used for authentication
- Default form-based login is enabled
- API endpoints are protected and require authentication
- Unauthorized access to secured endpoints is restricted

## API Overview

- The application exposes secured REST APIs for managing users and their tasks
- APIs follow RESTful principles and can be tested using tools like Postman

## Purpose of This Project

- This project was developed to practice and demonstrate:
- Spring Boot backend development
- REST API design
- Authentication and authorization using Spring Security
- Database integration using JPA and Hibernate
- Real-world backend application structure

## Author

Bende Deepa