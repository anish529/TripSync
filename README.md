\# ✈️ TripSync

\### Smart Group Travel Planning \& Expense Management Platform



<p align="center">

&#x20; <strong>Plan Together. Travel Better. Split Smarter.</strong>

</p>



<p align="center">

&#x20; A modern backend application built to make group travel planning, collaboration, itinerary management, and shared expense tracking simple and organized.

</p>



<p align="center">

&#x20; <img src="https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge\&logo=openjdk" alt="Java"/>

&#x20; <img src="https://img.shields.io/badge/Spring%20Boot-Framework-6DB33F?style=for-the-badge\&logo=springboot" alt="Spring Boot"/>

&#x20; <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge\&logo=mysql" alt="MySQL"/>

&#x20; <img src="https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge\&logo=redis" alt="Redis"/>

&#x20; <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge\&logo=docker" alt="Docker"/>

</p>



\---



\## 📌 About the Project



\*\*TripSync\*\* is a group travel management platform designed to help travelers organize trips from planning to settlement.



Planning a trip with friends or family often involves scattered messages, confusing itineraries, shared expenses, and difficulty tracking who paid for what.



TripSync brings these activities into one organized system.



The application provides REST APIs for managing trips, members, invitations, itineraries, expenses, settlements, documents, and notifications.



The project focuses on building a \*\*secure, maintainable, and scalable backend\*\* using modern Java and Spring Boot technologies.



\---



\## 🌟 Key Features



\### 🔐 Authentication \& Security

\- User registration and login

\- JWT-based authentication

\- Protected REST API endpoints

\- Role-based access control

\- Secure password handling



\### 🧳 Trip Management

\- Create, view, update, and manage trips

\- Manage trip members

\- Assign member roles

\- Organize trip information in one place



\### 🤝 Collaboration \& Invitations

\- Invite users to join trips

\- Manage invitation status

\- Collaborate with trip members

\- Support shared trip planning



\### 🗺️ Itinerary Management

\- Create trip itineraries

\- Add activities and schedules

\- Update planned activities

\- Organize travel plans day by day



\### 💰 Expense Management

\- Record shared trip expenses

\- Split expenses among members

\- Track member balances

\- Calculate who owes whom

\- Manage settlements between travelers



\### 📄 Document Management

\- Upload trip-related documents

\- Store travel documents

\- Download documents when needed



\### 🔔 Notifications

\- Trip-related notifications

\- Invitation notifications

\- Updates for important trip activities



\### 🛠️ Admin Management

\- Administrative user operations

\- User account management

\- Admin-level API access



\---



\## 💡 Why TripSync?



| Problem | TripSync Solution |

|---|---|

| Trip details are scattered | Centralized trip management |

| Members cannot track plans easily | Shared itinerary management |

| Expense calculations become confusing | Expense splitting and balance tracking |

| Invitations are difficult to manage | Invitation management APIs |

| Travel documents get lost | Document upload and download |

| Payments are difficult to settle | Settlement management |



\---



\## 🧰 Technology Stack



| Technology | Purpose |

|---|---|

| \*\*Java\*\* | Backend programming language |

| \*\*Spring Boot\*\* | Application framework |

| \*\*Spring Security\*\* | API security |

| \*\*JWT\*\* | Token-based authentication |

| \*\*Spring Data JPA\*\* | Database access |

| \*\*MySQL\*\* | Relational database |

| \*\*Flyway\*\* | Database schema versioning |

| \*\*Redis\*\* | Caching |

| \*\*Swagger / OpenAPI\*\* | API documentation |

| \*\*Maven\*\* | Dependency management and build |

| \*\*Docker\*\* | Application containerization |

| \*\*Docker Compose\*\* | Multi-container development setup |



\---



\## 🏗️ Architecture \& Project Structure



TripSync follows a \*\*feature-based modular architecture\*\*, keeping related controllers, services, repositories, DTOs, and entities organized by business domain.



```text

TripSync/

│

├── .mvn/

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



\### Architecture Highlights



\- Modular package structure

\- Separation of controller, service, and repository layers

\- DTO-based request and response handling

\- Centralized exception handling

\- Database migration management

\- Container-ready application structure



\---



\## 📚 API Documentation



TripSync uses \*\*Swagger UI / OpenAPI\*\* to provide interactive API documentation.



\### Local Swagger UI



\[Open Swagger UI](http://localhost:8081/swagger-ui/index.html)



\### OpenAPI Specification



\[View OpenAPI JSON](http://localhost:8081/v3/api-docs)



> These links work when TripSync is running locally on port `8081`. After deployment, replace them with your live API domain.



\---



\## 🐳 Run with Docker



TripSync includes Docker configuration for containerized development.



\### Prerequisites



\- Docker Desktop

\- Git

\- Java version compatible with the project

\- Required environment variables



\### Clone the Repository



```bash

git clone https://github.com/YOUR\_USERNAME/TripSync.git

cd TripSync

```



\### Configure Environment Variables



Create a `.env` file in the project root.



```env

DB\_URL=jdbc:mysql://localhost:3306/tripsync\_db

DB\_USERNAME=root

DB\_PASSWORD=your\_database\_password



JWT\_SECRET=your\_long\_random\_jwt\_secret

RESEND\_API\_KEY=your\_resend\_api\_key

```



Use the exact environment variable names required by your configuration.



\*\*Never commit your `.env` file or real credentials to GitHub.\*\*



\### Start the Application



```bash

docker compose up --build

```



\### Stop the Application



```bash

docker compose down

```



To remove containers and database volumes:



```bash

docker compose down -v

```



> Warning: Removing volumes may permanently delete local database data.



\---



\## 💻 Run Locally



On Windows, open the project terminal and run:



```powershell

.\\mvnw.cmd spring-boot:run

```



Build the application:



```powershell

.\\mvnw.cmd clean package

```



Run tests:



```powershell

.\\mvnw.cmd test

```



Make sure MySQL, Redis, and the required environment variables are configured before starting the application.



\---



\## 🔒 Security Practices



TripSync is designed with security-focused backend practices:



\- JWT-based authentication

\- Protected API endpoints

\- Environment-based configuration for secrets

\- Password hashing

\- Role-based authorization

\- Centralized error handling

\- Separation of public and protected operations



Sensitive configuration such as database credentials, JWT secrets, and API keys should be provided through environment variables rather than committed source files.



\---



\## 🚀 Engineering Highlights



This project demonstrates practical backend engineering concepts:



\- RESTful API development

\- Modular backend design

\- Authentication and authorization

\- Relational database modeling

\- Database schema migrations

\- Caching integration

\- Docker-based development

\- API documentation

\- Configuration management

\- Exception handling



\---



\## 🗺️ Project Roadmap



Potential improvements and future enhancements:



\- \[ ] Complete automated unit and integration testing

\- \[ ] Improve test coverage with JUnit and Mockito

\- \[ ] Add CI/CD pipeline using GitHub Actions

\- \[ ] Deploy backend with production database and Redis

\- \[ ] Add email verification and password recovery

\- \[ ] Add trip analytics and spending reports

\- \[ ] Add travel budget recommendations

\- \[ ] Build a React-based frontend

\- \[ ] Add cloud document storage

\- \[ ] Add monitoring and application health dashboards



\---



\## 👨‍💻 Developer



\*\*Anish Kumar Prajapati\*\*



Java Backend Developer | Spring Boot | REST APIs | MySQL | Docker



I enjoy building practical software projects, learning backend engineering, and improving my skills in Java, Spring Boot, database design, and application security.



\### Connect with Me



\- GitHub: \[Anish529](https://github.com/anish529)

\- LinkedIn: Add your LinkedIn profile URL here



\---



<p align="center">

&#x20; <strong>Built with Java, Spring Boot, and a passion for backend development.</strong>

</p>



<p align="center">

&#x20; ⭐ If you find this project interesting, consider giving it a star!

</p>



