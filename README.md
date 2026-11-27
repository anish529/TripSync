<div align="center">

# ✈️ TripSync

**Smart Group Travel Planning & Expense Management Platform**

*Plan Together. Travel Better. Split Smarter.*

A modern backend application built with **Java** and **Spring Boot** to simplify group travel planning, collaboration, itinerary management, and shared expense tracking.

[![Java](https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Framework-6DB33F?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge&logo=redis)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker)](https://www.docker.com/)

</div>

---

## 📌 About the Project

Planning a trip with friends or family often involves scattered messages, confusing itineraries, shared expenses, and difficulty tracking who paid for what. **TripSync** brings these workflows together into one organized, scalable REST API platform.

### What TripSync Manages
- **Trips & Members:** Create trips, organize details, and assign member roles.
- **Invitations & Collaboration:** Invite travelers and manage invitation workflows.
- **Itineraries & Activities:** Structure day-by-day travel schedules.
- **Shared Expenses & Settlements:** Record expenses, split costs, track balances, and settle payments.
- **Travel Documents:** Upload, store, and retrieve important trip files.
- **Notifications & Admin:** Deliver timely trip updates and manage platform users.

---

## 🌟 Key Features

### 🔐 Authentication & Security
- User registration and login
- Stateless JWT-based authentication
- Protected REST API endpoints with role-based access control
- Secure password hashing and handling

### 🧳 Trip & Collaboration Management
- Create, view, update, and manage trips and trip members
- Assign member roles within trips
- Send invitations and track invitation statuses for seamless collaboration

### 🗺️ Itinerary & Document Management
- Build day-by-day trip itineraries and manage scheduled activities
- Upload, store, and download trip-related travel documents

### 💰 Expense & Settlement Management
- Record shared trip expenses and split costs among members
- Track individual member balances and compute who owes whom
- Manage and record settlements between travelers

### 🔔 Notifications & Administration
- Automated notifications for invitations and important trip updates
- Administrative APIs for user account operations and platform management

---

## 💡 Why TripSync?

| Challenge | TripSync Solution |
| :--- | :--- |
| Trip details are scattered across chats | Centralized trip and member management |
| Members struggle to track daily plans | Shared, day-by-day itinerary management |
| Expense calculations become confusing | Automated expense splitting and balance tracking |
| Invitations are difficult to coordinate | Dedicated invitation management APIs |
| Travel documents get lost | Centralized document upload and download |
| Payments are hard to reconcile | Clear settlement calculation and tracking |

---

## 🧰 Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Java | Core backend programming language |
| **Framework** | Spring Boot | REST API development and application framework |
| **Security** | Spring Security & JWT | API security and token-based authentication |
| **Persistence** | Spring Data JPA & MySQL | Relational database access and data storage |
| **Migrations** | Flyway | Versioned database schema migrations |
| **Caching** | Redis | High-speed caching layer |
| **API Docs** | Swagger / OpenAPI | Interactive API documentation |
| **Build & DevOps** | Maven, Docker, Docker Compose | Dependency management and containerized deployment |

---

## 🏗️ Architecture & Project Structure

TripSync follows a **feature-based modular architecture**, organizing controllers, services, repositories, DTOs, and entities by business domain for maintainability and scalability.

```text
TripSync/
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/com/tripsync/
│   │   │   ├── auth/            # Authentication & JWT security
│   │   │   ├── common/          # Shared utilities & exception handling
│   │   │   ├── config/          # Application & security configurations
│   │   │   ├── document/        # Travel document upload/download
│   │   │   ├── expense/         # Shared expenses & splitting logic
│   │   │   ├── invitation/      # Trip invitations & status tracking
│   │   │   ├── itinerary/       # Day-by-day schedules & activities
│   │   │   ├── notification/    # Trip & invitation alerts
│   │   │   ├── settlement/      # Balance reconciliation & settlements
│   │   │   ├── trip/            # Core trip & member management
│   │   │   └── user/            # User profiles & admin management
│   │   └── resources/
│   │       ├── application.properties
│   │       └── db/migration/    # Flyway SQL migration scripts
│   └── test/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── mvnw
├── mvnw.cmd
└── pom.xml
```

### Architecture Highlights
- **Modular Domain Packages:** Clean separation of concerns across business features.
- **Layered Design:** Distinct controller, service, and repository layers.
- **DTO Pattern:** Decoupled API request/response contracts from database entities.
- **Centralized Exception Handling:** Consistent error responses across all endpoints.
- **Database Versioning:** Automated schema evolution via Flyway migrations.
- **Container-Ready:** Preconfigured `Dockerfile` and `docker-compose.yml`.

---

## 📚 API Documentation

TripSync uses **Swagger UI / OpenAPI** for interactive API exploration and testing. When running locally on port `8081`, access the documentation at:

- **Swagger UI:** [`http://localhost:8081/swagger-ui.html`](http://localhost:8081/swagger-ui.html)
- **OpenAPI JSON Spec:** [`http://localhost:8081/v3/api-docs`](http://localhost:8081/v3/api-docs)

> *Note: Update these URLs with your live domain once deployed to production.*

---

## 🐳 Getting Started with Docker

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (with Docker Compose)
- [Git](https://git-scm.com/)
- Java (compatible with the version specified in `pom.xml`, if running locally outside Docker)

### 1. Clone the Repository

```bash
git clone [https://github.com/anish529/TripSync.git](https://github.com/anish529/TripSync.git)
cd TripSync
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory of the project:

```env
DB_URL=jdbc:mysql://localhost:3306/tripsync_db
DB_USERNAME=root
DB_PASSWORD=your_database_password

JWT_SECRET=your_long_random_jwt_secret
RESEND_API_KEY=your_resend_api_key
```

> ⚠️ **Security Note:** Ensure the variable names match your `application.properties` and `docker-compose.yml` configuration. Never commit your `.env` file or real credentials to GitHub.

### 3. Start the Application

Build the images and start the containers:

```bash
docker compose up --build
```

### 4. Stop the Application

Stop and remove the running containers:

```bash
docker compose down
```

To also remove persistent volumes (such as database storage):

```bash
docker compose down -v
```
