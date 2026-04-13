# 🚀 AI-Powered Fitness App (Advanced Microservices + AI System)

A **production-grade microservices-based fitness application** built using **Spring Boot, Spring Cloud, Event-Driven Architecture, and AI (Google Gemini)**.

---

# 📌 Project Overview

This project demonstrates a **real-world distributed system** where:

* Users register & authenticate securely (Keycloak)
* Activities are tracked and stored
* Events are processed asynchronously
* AI generates personalized fitness recommendations

👉 Designed to showcase **enterprise-level backend architecture for interviews**

---

# 🏗️ Architecture Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e8cccceb-e210-4be0-a423-1509d1b5190d" />


---

# 🧠 What I Built 

I designed and implemented a **complete microservices ecosystem** with:

* API Gateway for routing & security
* User Service for authentication & validation
* Activity Service for tracking workouts
* AI Service for intelligent recommendations
* RabbitMQ for async communication
* Eureka for service discovery
* Config Server for centralized configs

---

# ⚙️ Tech Stack

### Backend

* Java 23
* Spring Boot 3
* Spring Cloud
* Spring WebFlux
* MongoDB

### Microservices

* Eureka Server
* API Gateway
* Config Server

### Messaging

* RabbitMQ

### Security

* Keycloak (OAuth2 + JWT)

### AI

* Google Gemini API

### Frontend

* React + Vite

---

# 📂 Project Structure


fitness-app-microservices/
├── gateway/
├── userservice/
├── activityservice/
├── aiservice/
├── configserver/
├── eureka/
├── fitness-app-frontend/


---

# 🔥 Step-by-Step Development (Deep Explanation)

## 1️⃣ Designed Architecture

* Decided microservices separation:

    * User
    * Activity
    * AI
* Defined async flow using messaging

---

## 2️⃣ Created Eureka Server

* Enabled service registration
* Avoided hardcoded URLs
* Used logical service names

---

## 3️⃣ Built Config Server

* Externalized configs
* Managed environment-based configs

---

## 4️⃣ Developed API Gateway

* Central entry point
* JWT authentication using Keycloak
* Route mapping for services

---

## 5️⃣ Implemented User Service

* Register user
* Validate user API
* MongoDB integration

---

## 6️⃣ Built Activity Service

* Track fitness activities
* Validate user via WebClient
* Store activity in MongoDB

```java
userServiceWebClient.get()
.uri("/api/users/{userId}/validate", userId)
```

---

## 7️⃣ Integrated RabbitMQ (Event Driven)

* Configured exchange, queue, routing key
* Published activity events

```java
rabbitTemplate.convertAndSend(exchange, routingKey, activity);
```

---

## 8️⃣ Developed AI Service

* Consumes events using @RabbitListener
* Processes activity data
* Calls Gemini API

---

## 9️⃣ Integrated Google Gemini AI

* Generates personalized recommendations
* Based on activity patterns

---

## 🔟 Database Design

* MongoDB collections:

    * users
    * activities
    * recommendations

---

# 🔄 End-to-End Flow (Step-by-Step)

1. User sends request → Gateway
2. Gateway authenticates via Keycloak
3. Request routed to Activity Service
4. Activity Service validates user
5. Activity stored in MongoDB
6. Event published to RabbitMQ
7. AI Service consumes event
8. Gemini generates recommendation
9. Recommendation stored in DB

---

# ⚡ Advanced Concepts Used

## ✅ Microservices Design

* Loose coupling
* Independent scaling

## ✅ Event-Driven Architecture

* Async processing
* Fault tolerance

## ✅ Reactive Communication

* WebClient (non-blocking)

## ✅ Security

* OAuth2 with Keycloak
* Token-based authentication

## ✅ Distributed System Patterns

* API Gateway Pattern
* Service Discovery Pattern
* Centralized Configuration

---

# 🚀 How to Run

## Step 1: Start Infra

* MongoDB
* RabbitMQ
* Keycloak

---

## Step 2: Start Services

1. Config Server
2. Eureka Server
3. API Gateway
4. User Service
5. Activity Service
6. AI Service
7. Frontend


# 🔐 Authentication

Authorization: Bearer <JWT_TOKEN>

---

# 💡 Key Points

* Implemented **event-driven microservices**
* Used **RabbitMQ for decoupling**
* Integrated **AI (Gemini) into backend system**
* Applied **Spring Cloud ecosystem**
* Built **secure & scalable architecture**

---

# 📈 Future Enhancements

* Kubernetes deployment
* CI/CD pipeline
* Redis caching
* Notification service
* Real-time analytics

---

# 👨‍💻 Author

Ayush
Java Backend Developer | Microservices | AI Integration

---
