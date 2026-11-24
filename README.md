<h1 align="center">Srimannarayana Varma Racha</h1>

<p align="center">
  <b>Java Full-Stack &amp; AI Software Engineer</b><br/>
  Hyderabad, Telangana, India
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/srimannarayana-varma-racha-baa013442/">LinkedIn</a> ·
  <a href="mailto:srimannarayanavarmaracha@gmail.com">Email</a>
</p>

---

## About

I design and build backend-centric web applications and AI-enabled systems with
**Java 21, Spring Boot, Kafka, PostgreSQL, Redis, and React**. My work centers on
correctness under concurrency, resilient service design, and database performance,
with every project tested, containerized, and reproducible with a single command.

---

## Featured Projects

### [Distributed Rate Limiter & API Gateway](https://github.com/srimannarayanavarmaracha/distributed-rate-limiter-gateway)
A rate-limiting gateway that enforces limits atomically across instances.
- Token Bucket and Sliding Window algorithms implemented as atomic Redis Lua scripts
- Automatic in-memory failover when Redis is unavailable
- Burst and load behavior validated with `k6`; React console for monitoring
- **Stack:** Java 21, Spring Boot, Redis (Lua), PostgreSQL, React, TypeScript, Docker

### [Enterprise RAG & Citation AI Copilot](https://github.com/srimannarayanavarmaracha/enterprise-rag-ai-copilot)
A retrieval-augmented assistant that answers from enterprise documents with source citations.
- Hybrid vector (`pgvector`) and lexical retrieval
- Stateless JWT authentication with Spring Security
- Server-Sent Events for real-time token streaming
- Pluggable LLM providers through Spring AI
- **Stack:** Java 21, Spring Boot, Spring AI, PostgreSQL, React, Docker

### [Event-Driven Order & Inventory Platform](https://github.com/srimannarayanavarmaracha/event-driven-order-platform)
A multi-module microservices platform built for consistency and fault tolerance.
- Idempotency keys and the Transactional Outbox pattern for reliable messaging
- Optimistic locking with `@Version` to prevent lost updates
- Kafka dead-letter queue for failure handling
- PostgreSQL index optimization for query performance
- **Stack:** Java 21, Spring Boot, Spring Cloud Gateway, Kafka, PostgreSQL, React, Docker

---

## Technical Skills

| Area | Technologies |
| :--- | :--- |
| **Backend** | Java (8–21), Spring Boot, Spring Cloud Gateway, Spring Security (JWT), Spring Data JPA, Hibernate, REST APIs |
| **Messaging & Caching** | Apache Kafka, Redis (Lua scripting) |
| **AI Engineering** | Spring AI, RAG, hybrid vector/lexical search, SSE streaming, `pgvector` |
| **Frontend** | React, TypeScript, JavaScript (ES6+), HTML5, CSS3 |
| **Data** | PostgreSQL, MySQL |
| **Testing & DevOps** | JUnit 5, Docker / Docker Compose, GitHub Actions, Maven, Git, Postman |

---

## Engineering Principles

- **Correctness first:** atomic state transitions and idempotent API design
- **Resilience:** graceful fallback paths and failure isolation
- **Quality:** unit, concurrency, and integration tests run in GitHub Actions CI
- **Reproducibility:** one-command local setup with Docker Compose
