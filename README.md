# ✈️ TripSync

### **Smart Group Travel Planning & Expense Management Platform**

<p align="center">
  <strong>Plan Together. Travel Better. Split Smarter.</strong>
</p>

<p align="center">
  A modern backend application built to simplify group travel planning, collaboration, itinerary management, and shared expense tracking.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=openjdk" alt="Java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-Framework-6DB33F?style=for-the-badge&logo=springboot" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge&logo=redis" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker" alt="Docker" />
</p>

---

## **📌 About the Project**

**TripSync** is a group travel management platform designed to help travelers organize their trips — from planning and collaboration to expense tracking and settlement.

Planning a trip with friends or family often involves scattered messages, confusing itineraries, shared expenses, and difficulty tracking who paid for what.

TripSync brings these activities together in one organized platform.

The application provides REST APIs for managing:

- Trips and trip members
- Invitations and collaboration
- Itineraries and activities
- Shared expenses and settlements
- Travel documents
- Notifications and user management

The project focuses on building a **secure, maintainable, and scalable backend** using modern Java and Spring Boot technologies.

---

## **🌟 Key Features**

### **🔐 Authentication & Security**

- User registration and login
- JWT-based authentication
- Protected REST API endpoints
- Role-based access control
- Secure password handling

### **🧳 Trip Management**

- Create, view, update, and manage trips
- Manage trip members
- Assign member roles
- Organize trip information in one place

### **🤝 Collaboration & Invitations**

- Invite users to join trips
- Manage invitation status
- Collaborate with trip members
- Support shared trip planning

### **🗺️ Itinerary Management**

- Create trip itineraries
- Add activities and schedules
- Update planned activities
- Organize travel plans day by day

### **💰 Expense Management**

- Record shared trip expenses
- Split expenses among members
- Track member balances
- Calculate who owes whom
- Manage settlements between travelers

### **📄 Document Management**

- Upload trip-related documents
- Store travel documents
- Download documents when needed

### **🔔 Notifications**

- Trip-related notifications
- Invitation notifications
- Updates for important trip activities

### **🛠️ Admin Management**

- Administrative user operations
- User account management
- Admin-level API access

---

## **💡 Why TripSync?**

| **Problem** | **TripSync Solution** |
|---|---|
| Trip details are scattered | Centralized trip management |
| Members cannot track plans easily | Shared itinerary management |
| Expense calculations become confusing | Expense splitting and balance tracking |
| Invitations are difficult to manage | Invitation management APIs |
| Travel documents get lost | Document upload and download |
| Payments are difficult to settle | Settlement management |

---

## **🧰 Technology Stack**

| **Technology** | **Purpose** |
|---|---|
| **Java** | Backend programming language |
| **Spring Boot** | Application framework |
| **Spring Security** | API security |
| **JWT** | Token-based authentication |
| **Spring Data JPA** | Database access |
| **MySQL** | Relational database |
| **Flyway** | Database schema versioning |
| **Redis** | Caching |
| **Swagger / OpenAPI** | API documentation |
| **Maven** | Dependency management and build |
| **Docker** | Application containerization |
| **Docker Compose** | Multi-container development setup |

---

## **🏗️ Architecture & Project Structure**

TripSync follows a **feature-based modular architecture**, keeping related controllers, services, repositories, DTOs, and entities organized by business domain.

```text
TripSync/
│
├── .mvn/
│
├── src/
│   ├── main/
│   │   ├── java/com/tripsync/
│   │   │   ├── auth/
│   │   │   ├── common/
│   │   │   ├── config/
│   │   │   ├── document/
│   │   │   ├── expense/
│   │   │   ├── invitation/
│   │   │   ├── itinerary/
│   │   │   ├── notification/
│   │   │   ├── settlement/
│   │   │   ├── trip/
│   │   │   └── user/
│   │   │
│   │   └── resources/
│   │       ├── application.properties
│   │       └── db/migration/
│   │
│   └── test/
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── pom.xml
├── mvnw
└── mvnw.cmd
```

### **Architecture Highlights**

- Modular package structure
- Separation of controller, service, and repository layers
- DTO-based request and response handling
- Centralized exception handling
- Database migration management
- Container-ready application structure

---

## **📚 API Documentation**

TripSync uses **Swagger UI / OpenAPI** to provide interactive API documentation.

### **Local Swagger UI**

[Open Swagger UI](http://localhost:8081/swagger-ui/index.html)

### **OpenAPI Specification**

[View OpenAPI JSON](http://localhost:8081/v3/api-docs)

> These links work when TripSync is running locally on port `8081`. Update the links with your live API domain after deployment.

---

## **🐳 Run with Docker**

TripSync includes Docker configuration for containerized development.

### **Prerequisites**

- Docker Desktop
- Git
- Java version compatible with the project
- Required environment variables

### **1. Clone the Repository**

```bash
git clone https://github.com/anish529/TripSync.git
cd TripSync
```

### **2. Configure Environment Variables**

Create a `.env` file in the project root.

```env
DB_URL=jdbc:mysql://localhost:3306/tripsync_db
DB_USERNAME=root
DB_PASSWORD=your_database_password

JWT_SECRET=your_long_random_jwt_secret
RESEND_API_KEY=your_resend_api_key
```

Use the exact environment variable names required by your application configuration.

**Never commit your `.env` file or real credentials to GitHub.**

### **3. Start the Application**

```bash
docker compose up --build
```

### **4. Stop the Application**

```bash
docker
