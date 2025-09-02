# E-Commerce Microservices System (Spring Boot)

## Microservices Structure
- config-server
- eureka-server
- api-gateway
- user-service
- product-service
- order-service
- payment-service
- notification-service

## Technologies
- Spring Boot (latest)
- Spring Cloud (Eureka, Gateway, Config Server)
- Spring Security + JWT
- MySQL/PostgreSQL
- Kafka / RabbitMQ
- Redis
- Docker + Docker Compose
- JUnit + Postman

## How to Start
1. Build all services using Maven/Gradle.
2. Use Docker Compose to run all containers.
3. Each service has its own DB and can communicate via REST/Kafka/RabbitMQ.

---

Yeh project microservices architecture follow karta hai. Har service apni dependency, DB, aur configuration ke sath alag hai. Config/Eureka/Gateway shared services hain.
