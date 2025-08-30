# Real-Time-Ride-Sharing-System
A scalable, microservices-based backend system for a real-time ride-sharing platform, similar to Uber or Ola. This project is designed to demonstrate enterprise-grade skills in system design, microservices architecture, Kafka-based event-driven communication, and advanced Java concepts — following cloud-native and DevOps-ready best practices.

------

## 🧠 Project Objective

To simulate a real-world ride-sharing platform with features like:

- Rider and driver registration & login
- Real-time location tracking
- Ride request and driver matching
- Notifications on match
- Decentralized service communication using Kafka
- JWT-based secure authentication
- Dockerized microservices with cloud-ready deployment

  ------

  ## 🧱 Architecture Overview

User/Driver ──▶ API Gateway ──▶ Microservices
│
┌────────────┼────────────────────┐
▼ ▼ ▼
Rider Service Driver Service User Service
│ │ │
└────▶ Kafka (driver.location.updates)
│
┌───────▼──────────────┐
▼ ▼
Location Tracking Service Ride Matching Service
▼ │
└────▶ Kafka (ride.matched)
│
Notification Service

- **Kafka Topics**:
  - `driver.location.updates`
  - `ride.requests`
  - `ride.matched`

- **Databases**:
  - PostgreSQL for persistent data
  - Redis for caching driver location

---

## 🔧 Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17+ |
| Framework | Spring Boot, Spring Cloud |
| Auth | Spring Security + JWT |
| Messaging | Apache Kafka |
| API Gateway | Spring Cloud Gateway |
| Database | PostgreSQL |
| Cache | Redis |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Deployment Ready | AWS ECS / GCP GKE |

---

## 🔌 Microservices Breakdown

| Service | Description | Port |
|---------|-------------|------|
| `user-service` | Registration, login, and authentication (JWT) | 8081 |
| `driver-service` | Driver online/offline status, location updates | 8082 |
| `rider-service` | Rider requests ride | 8083 |
| `ride-matching-service` | Matches rider with nearest driver | 8084 |
| `location-tracker-service` | Stores and updates driver location | 8085 |
| `notification-service` | Sends email/SMS/log alerts | 8086 |
| `gateway-service` | Routes all external traffic to microservices | 8080 |

---

## 🐳 Docker Compose Setup

```bash
# Start Kafka, Redis, and PostgreSQL
docker-compose up -d
Docker containers:

postgres:15 → DB for user/ride data

redis:7 → Caching driver locations

cp-kafka and cp-zookeeper → Kafka broker for event streaming

📂 Folder Structure

ride-sharing-backend/
│
├── gateway-service/             # Spring Cloud Gateway
├── user-service/                # User management
├── driver-service/              # Driver-side logic
├── rider-service/               # Rider-side logic
├── ride-matching-service/       # Matching engine
├── location-tracker-service/    # Kafka consumer + Redis writer
├── notification-service/        # Consumes ride.matched events
├── common-lib/                  # Shared DTOs, config (optional)
├── docker-compose.yaml          # Local dev infra
└── README.md
🔐 Security
Passwords are hashed using BCrypt

JWT tokens are issued on successful login

Each microservice validates JWT token from Gateway

Role-based access: RIDER, DRIVER, ADMIN

📌 Features & Concepts Demonstrated
✅ Kafka-based real-time communication

✅ JWT authentication with Spring Security

✅ Microservices communication via Kafka and REST

✅ Redis caching for geo-based filtering

✅ Postgres + Dockerized databases

✅ Proper layered architecture with DTOs, services, repositories

✅ API gateway with route filtering

✅ Eventual consistency and distributed design patterns

🎯 Future Enhancements
✅ Payment Service (Simulated)

✅ Ride Cancellation + Timeout compensation (Saga Pattern)

✅ Admin panel with monitoring dashboard

✅ Cloud deployment using AWS ECS + Terraform

✅ Prometheus + Grafana for service metrics

💻 Local Development Instructions

# Clone the repository
git clone https://github.com/your-username/ride-sharing-backend.git
cd ride-sharing-backend

# Start Kafka, Redis, PostgreSQL
docker-compose up -d

# Build services individually
cd user-service
./mvnw spring-boot:run
Use Postman to test:

/api/auth/register

/api/auth/login

JWT-secured APIs

🤝 Contributions
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

📜 License
MIT License.

🙋‍♂️ Maintained by
Girish Rangaswamaiah
Java Developer | Microservices Architect | Cloud Enthusiast

