# Smart Service Finder (SSF) – Backend 🚀

**A Microservices-Based Service Marketplace Backend Built with Java & Spring Boot**

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Microservices-blue)
![MySQL](https://img.shields.io/badge/Database-MySQL-blue)
![Apache Kafka](https://img.shields.io/badge/Message%20Broker-Apache%20Kafka-black)
![Docker](https://img.shields.io/badge/Containerization-Docker-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Overview

Smart Service Finder (SSF) is a full-stack service marketplace platform designed to connect customers with local service providers.

The backend is built using **Java, Spring Boot, and Spring Cloud Microservices Architecture**, with independent services responsible for authentication, user management, service provider management, bookings, reviews, and notifications.

The system follows a distributed architecture where services communicate through REST APIs and asynchronous event-driven messaging using Apache Kafka.

It also incorporates service discovery, centralized configuration, API Gateway routing, JWT-based authentication, and Docker-based containerization.

**The primary goal is to build a scalable, modular, and maintainable backend system that demonstrates real-world enterprise application development practices.**

## ✨ Key Features

- **Microservices Architecture:** Independently organized services with clearly defined responsibilities.
- **JWT Authentication:** Secure user authentication and token-based authorization.
- **Role-Based Access Control:** Separate access permissions for USER and PROVIDER roles.
- **Service Discovery:** Dynamic service registration and discovery using Netflix Eureka.
- **API Gateway:** Centralized request routing through Spring Cloud Gateway.
- **Inter-Service Communication:** Synchronous communication using REST APIs and OpenFeign.
- **Event-Driven Architecture:** Asynchronous communication using Apache Kafka.
- **Booking Management:** Handles service booking and booking lifecycle operations.
- **Provider Management:** Supports service provider profiles and service-related operations.
- **Review & Rating:** Enables customers to submit reviews and ratings.
- **Notification Management:** Handles event-driven notifications.
- **Fault Tolerance:** Uses Resilience4j for handling service communication failures.
- **Centralized Configuration:** Manages application configurations using Spring Cloud Config Server.
- **Containerization:** Docker and Docker Compose for running the backend services together.

## 🏗️ System Architecture

The backend follows a distributed microservices architecture where each service handles a specific business responsibility.

```text
                    ┌──────────────────────┐
                    │    React Frontend    │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    API Gateway       │
                    │  Spring Cloud        │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼─────────────────┐
              │                │                 │
              ▼                ▼                 ▼
       ┌────────────┐   ┌────────────┐    ┌────────────┐
       │ Auth       │   │ User       │    │ Provider   │
       │ Service    │   │ Service    │    │ Service    │
       └────────────┘   └────────────┘    └────────────┘
              │                │                 │
              └────────────────┼─────────────────┘
                               │
              ┌────────────────┼─────────────────┐
              │                │                 │
              ▼                ▼                 ▼
       ┌────────────┐   ┌────────────┐    ┌──────────────┐
       │ Booking    │   │ Review     │    │ Notification │
       │ Service    │   │ Service    │    │ Service      │
       └────────────┘   └────────────┘    └──────────────┘
              │                │                 │
              └────────────────┼─────────────────┘
                               │
                         ┌─────▼─────┐
                         │  Apache   │
                         │  Kafka    │
                         └─────|─────┘
                               |
                ┌──────────────▼─────────────┐
                │       MySQL Database       │
                └──────────────-─────────────┘
             
```

*Conceptual architecture diagram showing the major backend components and communication technologies.*

## 🧩 Microservices

The backend consists of 10 independent microservice modules.

| Microservice | Responsibility |
|---|---|
| Eureka Server | Service registration and discovery |
| API Gateway | Centralized routing and request handling |
| Config Server | Centralized configuration management |
| Auth Service | Authentication, JWT generation and authorization |
| User Service | Customer registration and user management |
| Provider Service | Service provider management and profiles |
| All Services | Service-related operations and management |
| Booking Service | Booking creation and lifecycle management |
| Review Service | Customer reviews and ratings |
| Notification Service | Notification processing and delivery |

Each microservice is developed as a separate Spring Boot application and participates in the overall distributed system.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Backend Framework | Spring Boot 3.x |
| Microservices | Spring Cloud |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway |
| Centralized Configuration | Spring Cloud Config Server |
| Security | Spring Security, JWT |
| Authorization | Role-Based Access Control |
| Inter-Service Communication | OpenFeign, REST APIs |
| Fault Tolerance | Resilience4j |
| Messaging | Apache Kafka |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Build Tool | Maven |
| Containerization | Docker |
| Orchestration | Docker Compose |
| Version Control | Git, GitHub |

## 🔐 Security & Authentication

Security is implemented using Spring Security and JSON Web Tokens (JWT).

The authentication system supports two primary user roles:

- **USER:** Customers who can discover services, book providers, and manage their bookings.
- **PROVIDER:** Service providers who can manage their profiles and service-related operations.

### Authentication Flow

1. A user submits their login credentials.
2. The Auth Service validates the credentials.
3. Upon successful authentication, a JWT token is generated.
4. The frontend stores the authentication token.
5. Subsequent requests include the JWT in the Authorization header.
6. The backend validates the token and determines the user's role.
7. Authorized requests are forwarded to the appropriate microservice.

**Additional Security Implementation:**
- JWT-based stateless authentication.
- Role-based authorization using Spring Security.
- Protected API endpoints.
- User context propagation through request headers such as `X-User`.
- Centralized request routing through the API Gateway.

## 🔄 Inter-Service Communication

The system uses two primary communication mechanisms.

### 1. Synchronous Communication – REST & OpenFeign

REST APIs and Spring Cloud OpenFeign are used when a service needs an immediate response from another service.

Benefits:
- Declarative REST clients using OpenFeign.
- Simplified communication between services.
- Reduced boilerplate HTTP client code.
- Centralized communication through service discovery where configured.

### 2. Asynchronous Communication – Apache Kafka

Apache Kafka is used for event-driven communication between services.

Instead of requiring services to communicate directly for every operation, events can be published to Kafka topics and consumed independently.

**Implemented Kafka topics include:**

| Kafka Topic | Purpose |
|---|---|
| `user.registered` | User registration events |
| `Booking-Topic` | Booking-related events |
| `Review-Topic` | Review-related events |
| `email-status` | Email notification status events |

This approach helps reduce direct dependencies between services and supports asynchronous processing.

## 🗄️ Database

**MySQL** is used as the primary relational database.

The backend uses Spring Data JPA and Hibernate for database interactions.

Key database responsibilities include:

- User and authentication-related data.
- Service provider information.
- Service-related records.
- Booking information.
- Reviews and ratings.
- Notification records.

The application uses relational database capabilities to maintain structured business data and relationships.

## 📁 Project Structure

```text
backend/
│
├── eureka-server/
│
├── api-gateway/
│
├── config-server/
│
├── auth-service/
│
├── user-service/
│
├── provider-service/
│
├── all-services/
│
├── booking-service/
│
├── review-service/
│
├── notification-service/
│
├── docker-compose.yml
│
├── .gitignore
│
└── README.md
```

*Each microservice contains its own Spring Boot application, source code, dependencies, and configuration files.*

## ⚙️ Prerequisites

Before running the backend, make sure you have the following installed:

- Java Development Kit (JDK) 17
- Docker Desktop
- Docker Compose
- Git
- Maven (if running services locally outside Docker)

## 🚀 Getting Started

Follow these steps to run the backend locally.

### 1. Clone the Repository

```bash
git clone https://github.com/RajdeepSinghChouhan/Smart-Service-finder-MICROSERVICES.git
```

### 2. Navigate to the Backend Directory

```bash
cd Smart-Service-finder-MICROSERVICES/backend
```

### 3. Configure Environment Variables

Before starting the services, verify the application configurations.

Make sure the required configuration values are available, including:

- MySQL database credentials.
- Database connection URLs.
- Kafka broker configuration.
- JWT secret key.
- Service ports and configuration properties.

**Important:** Never commit production credentials, database passwords, or JWT secrets to a public repository.

### 4. Start All Microservices Using Docker Compose

Make sure Docker Desktop is running.

Execute:

```bash
docker compose up -d
```

This starts the services defined in the backend's Docker Compose configuration.

### 5. Verify Running Containers

```bash
docker compose ps
```

To view application logs:

```bash
docker compose logs -f
```

To view logs for a particular service:

```bash
docker compose logs -f service-name
```

### 6. Stop All Services

```bash
docker compose down
```

This stops and removes the containers created by the Compose configuration.

## 🧪 API Testing

Backend REST APIs can be tested using:

- Postman
- Swagger UI (if enabled in the respective services)

For authenticated endpoints, include the JWT token in the request header:

```http
Authorization: Bearer <your-jwt-token>
```

For protected requests, ensure the user has the appropriate role and permissions.

## 🔗 Related Repositories

| Component | Repository |
|---|---|
| Main Project | [Smart Service Finder](https://github.com/RajdeepSinghChouhan/Smart-Service-finder-MICROSERVICES) |
| Backend | [Backend Repository Folder](https://github.com/RajdeepSinghChouhan/Smart-Service-finder-MICROSERVICES/tree/main/backend) |
| Frontend | [Frontend Repository Folder](https://github.com/RajdeepSinghChouhan/Smart-Service-finder-MICROSERVICES/tree/main/frontend) |

## 🎯 Learning Outcomes

Building Smart Service Finder helped me gain practical experience in:

- Designing and developing a microservices-based backend application.
- Implementing JWT authentication and role-based authorization.
- Building RESTful APIs using Spring Boot.
- Implementing service discovery using Netflix Eureka.
- Configuring centralized API routing using Spring Cloud Gateway.
- Managing inter-service communication using OpenFeign.
- Implementing asynchronous event-driven communication using Apache Kafka.
- Handling service communication failures using Resilience4j.
- Working with MySQL, Spring Data JPA, and Hibernate.
- Containerizing and running multiple microservices using Docker Compose.

## 🔮 Future Enhancements

Potential improvements planned for the project:

- Implement comprehensive automated testing.
- Introduce centralized logging and monitoring.
- Improve distributed tracing and observability.
- Strengthen service resilience and fault handling.
- Implement CI/CD automation.
- Explore cloud deployment and scalability improvements.

## 👨‍💻 Author

**Rajdeep Chouhan**

Java Full Stack Developer | Spring Boot | Microservices | React

- GitHub: [RajdeepSinghChouhan](https://github.com/RajdeepSinghChouhan)
- LinkedIn: [Connect with me on LinkedIn](https://www.linkedin.com/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Java, Spring Boot, Spring Cloud, and a passion for backend engineering.**
