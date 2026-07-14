# 🛒 Secure E-Commerce Backend API

A production-ready **E-Commerce Backend REST API** built with **Java, Spring Boot, Spring Security, JWT Authentication, MySQL, Hibernate, and Maven**. The project demonstrates a clean layered architecture with secure authentication, product management, order management, and RESTful APIs.

---

## 🚀 Features

- 🔐 JWT Authentication & Authorization
- 👤 User Registration & Login
- 🛡️ Role-Based Access Control (Admin/User)
- 📦 Product Management (CRUD)
- 🛒 Order Management
- 🗄️ MySQL Database Integration
- ⚡ Spring Data JPA & Hibernate
- 📖 Swagger/OpenAPI Documentation
- ✅ Global Exception Handling
- 🏗️ Clean Layered Architecture
- 🌐 Simple Frontend (HTML, CSS & JavaScript)

---

# 🏗️ Project Architecture

```
com.ecommerce
│
├── config
│   └── SwaggerConfig
│
├── controller
│   ├── AuthController
│   ├── ProductController
│   ├── OrderController
│   └── UserController
│
├── dto
│   ├── LoginRequest
│   └── RegisterRequest
│
├── exception
│   ├── GlobalExceptionHandler
│   └── ResourceNotFoundException
│
├── model
│   ├── User
│   ├── Product
│   └── Order
│
├── repository
│   ├── UserRepository
│   ├── ProductRepository
│   └── OrderRepository
│
├── security
│   ├── JwtFilter
│   ├── JwtUtil
│   └── SecurityConfig
│
├── service
│   ├── AuthService
│   ├── UserService
│   ├── ProductService
│   └── OrderService
│
└── EcommerceApplication
```

---

# 🧰 Tech Stack

### Backend

- Java 25 (Compatible with Java 21+)
- Spring Boot 3.2
- Spring Security
- Spring Data JPA
- Hibernate

### Database

- MySQL

### Security

- JWT Authentication

### Documentation

- Swagger / OpenAPI

### Build Tool

- Maven

### Frontend

- HTML
- CSS
- JavaScript

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/Abhijit1617/Secure-Ecommerce-Backend.git

cd Secure-Ecommerce-Backend
```

---

## Configure Database

Create database

```sql
CREATE DATABASE ecommerce;
```

Update

```
src/main/resources/application.properties
```

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
```

---

## Run Application

```bash
mvn clean install

mvn spring-boot:run
```

---

# 🌍 Application URL

```
http://localhost:8080
```

---

# 📖 Swagger Documentation

```
http://localhost:8080/swagger-ui/index.html
```

---

# 🔐 Authentication Flow

1. Register User

```
POST /auth/register
```

2. Login

```
POST /auth/login
```

3. Copy JWT Token

4. Add Header

```
Authorization: Bearer YOUR_TOKEN
```

---

# 📦 REST APIs

## Authentication

| Method | Endpoint |
|---------|----------|
| POST | /auth/register |
| POST | /auth/login |

## Products

| Method | Endpoint |
|---------|----------|
| GET | /products |
| POST | /products |
| PUT | /products/{id} |
| DELETE | /products/{id} |

## Orders

| Method | Endpoint |
|---------|----------|
| POST | /orders |
| GET | /orders |
| GET | /orders/{id} |

## Users

| Method | Endpoint |
|---------|----------|
| GET | /users |
| GET | /users/{id} |

---

# 📁 Project Structure

```
src
 ├── main
 │    ├── java
 │    ├── resources
 │    └── static
 └── test
```

---

# 📂 Database Initialization

The project includes

```
data.sql
```

which automatically inserts sample records during startup.

---

# 🔒 Security

- Spring Security
- JWT Authentication
- Request Filtering
- Role-Based Authorization

---

# 🎯 Learning Outcomes

This project demonstrates:

- REST API Development
- JWT Authentication
- Spring Security
- Hibernate & JPA
- MySQL Integration
- Layered Architecture
- Exception Handling
- Swagger Documentation

---

# 🚀 Future Enhancements

- Docker Support
- Redis Cache
- Payment Gateway Integration
- Email Notifications
- Unit Testing (JUnit & Mockito)
- GitHub Actions CI/CD
- Refresh Token Authentication

---

# 👨‍💻 Author

**Abhijit Zade**

GitHub:
https://github.com/Abhijit1617

---

## ⭐ If you like this project, don't forget to Star this repository.

