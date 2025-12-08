# 📘 Spring Boot + GraphQL

## 📚 Overview

This project demonstrates how to build a GraphQL API using **Spring Boot**, including relational data management, API security, and different implementation approaches.  
The system models **Book** and **Author** entities with a **many-to-one** relationship and exposes full CRUD operations through GraphQL **queries** and **mutations**.

The project contains multiple feature branches to help you learn step-by-step.

---

## ✨ Features

### 🔹 `feature/v1-graphql-book-crud`
- CRUD operations for **Book** using **static in-memory data**.
- No database integration.
- Simple and beginner-friendly GraphQL schema and resolvers.

---

### 🔹 `feature/v2-spring-data`
- CRUD operations for **Book** and **Author** using **Spring Data JPA**.
- Data persisted in **PostgreSQL**.
- GraphQL schema supports relational mapping.
- Includes advanced features:
  - Pagination & sorting of books.
  - Fetch book by ID.
  - Retrieve author with their books.
  - Create/update/delete books.
  - Dynamic resolution of the `author` field via `authorId`.

---

### 🔹 `feature/v3-spring-security-jwt`
This branch adds **authentication and authorization** using Spring Security.  
It includes **two main security approaches**:

#### 🔐 3.1 Basic Authentication
- Secure GraphQL endpoints using **Basic Auth** (username + password).
- Custom `UserDetailsService` implementation.
- In-memory or database-backed user loading.

#### 🔑 3.2 JWT (JSON Web Token) Authentication
- Stateless authentication using **JWT**.
- Login mutation returns a signed JWT token.
- Requests must include the token in the `Authorization` header.
- Includes:
  - JWT generation  
  - JWT validation  
  - Security filters  
  - Protected GraphQL endpoints  

This version demonstrates how to integrate **Spring Security + JWT** with GraphQL in a clean, scalable way.

---

## 🛠 Technologies Used

- **Spring Boot** – Backend framework  
- **GraphQL** – Query language and schema-based API design  
- **PostgreSQL** – Relational database  
- **pgAdmin** – Database GUI  
- **Docker Compose** – PostgreSQL + pgAdmin orchestration  
- **Spring Security** – Authentication and authorization  
- **JWT** – Token-based stateless authentication  
