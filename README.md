# Renan Guedes Silveira
Backend developer from Brazil, building production-grade microservices and working toward a career move to the U.S. tech market.

I started in backend development working primarily with Java and Spring Boot, and over the past period I've been deliberately raising the bar on every project I ship — atomic commits, enforced test coverage, architecture decision records, and documentation that an engineering team could actually onboard from. The goal isn't just "projects that work," it's projects that read like they came out of a team that takes software seriously.

Currently focused on event-driven backend systems in Java/Kotlin (Spring Boot, Ktor), with Kafka, PostgreSQL, Redis, and Docker as the usual infrastructure. Recent work includes distributed transaction consistency patterns (Outbox, idempotency, DLQ), Kafka Streams real-time aggregation, and gRPC for internal service communication — the stack you find in fintech backends at scale.

## 🛠️ Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=for-the-badge&logo=kotlin&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

## 📌 Featured projects

| Project | Stack | What it demonstrates |
|---|---|---|
| [**payment-events-processor**](https://github.com/renangsilveira/payment-events-processor) | Java 21 · Spring Boot 3.4 · Kafka · Avro · gRPC · Resilience4j | Transactional Outbox Pattern, consumer-side idempotency, Dead Letter Queue, Kafka Streams hopping windows with Interactive Queries, circuit breaker, Prometheus + Grafana provisioned via docker-compose, Testcontainers CI |
| [**banking-ledger-api**](https://github.com/renangsilveira/banking-ledger-api) | Java 21 · Spring Boot 3 | Double-entry accounting ledger — concurrency-safe transfers, pessimistic locking with deadlock-safe ordering, money as integer cents |
| [**auth-service**](https://github.com/renangsilveira/auth-service) | Kotlin · Ktor | JWT auth with refresh token rotation, Redis-backed rate limiting |
| [**order-sync-service**](https://github.com/renangsilveira/order-sync-service) | Kotlin · Spring Boot | Order synchronization microservice with event-driven integration |

All projects follow the same engineering standard: Conventional Commits, 80% enforced test coverage (JaCoCo + Testcontainers), Architecture Decision Records, and full English documentation — built to be read by an engineering team, not just by me.

## 📫 Contact

- LinkedIn: [linkedin.com/in/renangsilveira](https://www.linkedin.com/in/renangsilveira/)
- Email: renangsilveira@gmail.com
