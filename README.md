# TaskSphere - Full-Stack Java & React Web Application

A Task Management Web Application built using Spring Boot (Java) and React, designed to cover the core skills expected from a Full-Stack Java Developer.

This project is structured to reflect real-world backend architecture, REST API design, security, database modeling, and frontend integration.

Backend
Java 17, Spring Boot, Spring Web (REST APIs), Spring Data JPA (Hibernate), Spring Security + JWT Authentication, PostgreSQL, Maven, Lombok, Swagger / OpenAPI

Frontend
React (Vite), JavaScript (ES6+), Axios, React Router, Basic CSS / Tailwind (optional)

Tools & Practices
Git & GitHub, RESTful API design, Layered architecture, DTO pattern, Global exception handling, Pagination & filtering, Role-based authorization

Project Features
**Authentication & Authorization**
User registration & login
Password hashing
JWT-based authentication
Role-based access (USER, ADMIN)

**Project Management**
Create, update, delete projects
Assign users to projects
Project-level access control

**Task Management**
Create tasks under projects
Assign tasks to users
Task status tracking (TODO, IN_PROGRESS, DONE)
Due dates & priorities
Task comments

**Advanced Backend Concepts**
DTO ↔ Entity mapping
Validation (@Valid)
Global exception handling
Pagination & sorting
Auditing (createdAt, updatedAt)

BACKEND ARCHITECTURE
com.example.tasksphere
├── config        // Security, Swagger configs
├── controller   // REST controllers
├── service      // Business logic
├── repository   // JPA repositories
├── entity       // JPA entities
├── dto          // Request/Response DTOs
├── mapper       // DTO ↔ Entity mappers
├── exception    // Custom exceptions & handlers
└── util

API Documentation
Once the backend is running, Swagger UI will be available at:
http://localhost:8080/swagger-ui.html

