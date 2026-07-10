# 🎬 BookMyShow Backend Application

A robust **RESTful Movie Ticket Booking Backend** built using **Java, Spring Boot, Spring Data JPA, Hibernate, and MySQL**. The application provides APIs for managing movies, theaters, shows, bookings, users, and payments while following a clean layered architecture and RESTful design principles.

---

## 🚀 Features

- 🎥 Movie Management (Create, Update, Delete, Fetch)
- 🏢 Theater Management
- 🎭 Screen Management
- 🎬 Show Management
- 💺 Seat Management
- 👤 User Management
- 🎟️ Movie Ticket Booking
- 💳 Payment Management
- ✅ Request Validation using Jakarta Validation
- ⚠️ Global Exception Handling
- 📦 DTO-Based Request & Response Handling
- 🗄️ Database Integration using Spring Data JPA & Hibernate
- 🔗 RESTful APIs following Layered Architecture

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3 |
| ORM | Hibernate |
| Persistence | Spring Data JPA |
| Database | MySQL |
| Build Tool | Maven |
| API Testing | Postman |
| IDE | IntelliJ IDEA |

---

## 📂 Project Structure

```
src
├── main
│   ├── java
│   │   └── com.cfs.bms
│   │       ├── controller
│   │       ├── dto
│   │       ├── exception
│   │       ├── model
│   │       ├── repository
│   │       ├── service
│   │       └── BmsApplication.java
│   └── resources
│       └── application.properties
└── test
```

---

## 🏗️ Architecture

The application follows a **Layered Architecture**:

```
Client
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
   │
   ▼
MySQL Database
```

---

## 📌 REST APIs

### 🎥 Movies

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/movies` | Create Movie |
| GET | `/api/movies` | Get All Movies |
| GET | `/api/movies/{id}` | Get Movie By ID |

---

### 🎟️ Bookings

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/bookings` | Book Tickets |
| GET | `/api/bookings/{id}` | Get Booking Details |

> More APIs for Users, Shows, Theaters, Screens, Seats, and Payments can be added as the project evolves.

---

## 🗄️ Database Configuration

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3307/bms_db?createDatabaseIfNotExist=true
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## ▶️ Getting Started

### Clone the Repository

```bash
git clone https://github.com/mohdsaifalam7/BookMyShow-Backend.git
```

### Navigate to Project

```bash
cd BookMyShow-Backend
```

### Build the Project

```bash
mvn clean install
```

### Run the Application

```bash
mvn spring-boot:run
```

Application runs on:

```
http://localhost:8081
```

---

## 🧪 API Testing

You can test APIs using:

- Postman
- Thunder Client
- cURL

Example:

```
GET http://localhost:8081/api/movies
```

---

## 📸 Screenshots

> Add screenshots here after testing.

### Application Running

```
(Add Screenshot)
```

### Movies API

```
(Add Screenshot)
```

### Booking API

```
(Add Screenshot)
```

### Database Tables

```
(Add Screenshot)
```

---

## ✨ Key Highlights

- RESTful API Development
- Layered Architecture
- DTO Pattern
- Spring Data JPA
- Hibernate ORM
- CRUD Operations
- Exception Handling
- Request Validation
- MySQL Integration
- Clean Code Principles

---

## 🚀 Future Enhancements

- 🔐 Spring Security + JWT Authentication
- 📖 Swagger/OpenAPI Documentation
- 🐳 Docker Support
- 📄 Pagination & Sorting
- 🔍 Search & Filter APIs
- ⭐ Movie Reviews & Ratings
- 📧 Email Notifications
- 💳 Payment Gateway Integration
- 📊 Admin Dashboard
- ⚡ Redis Caching

---

## 👨‍💻 Author

**Mohammad Saif Alam**

📧 Email: **mohdsaifalam7@gmail.com**

🔗 LinkedIn: https://www.linkedin.com/in/mohdsaifalam7

💻 GitHub: https://github.com/mohdsaifalam7

🧩 LeetCode: https://leetcode.com/u/mohdsaifalam7/

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.

---

**Built with ❤️ using Java & Spring Boot**
