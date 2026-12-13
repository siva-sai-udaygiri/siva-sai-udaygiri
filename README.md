# Hi, I'm Siva Sai Udayagiri 👋

I'm a Full Stack Java Engineer with 6+ years of experience, specializing in backend engineering, Spring Boot microservices, distributed systems, REST APIs, and cloud-based application development.

My primary technology stack includes Java, Spring Boot, React, Angular, PostgreSQL, Apache Kafka, and AWS. I also work with Python and Go for backend application development.

I hold a Master's degree in Computer Science from the University of Dayton and focus on building reliable, scalable, secure, and maintainable software.

## Technical Skills

### Java and Backend Engineering

Java, Spring Boot, Spring Security, Spring MVC, Spring Data JPA, Hibernate, Spring WebClient, REST APIs, GraphQL, gRPC, Protocol Buffers, Maven

### Microservices and Distributed Systems

Microservices Architecture, Apache Kafka, Event-Driven Architecture, Transactional Outbox, Idempotency, Distributed Locking, Optimistic Locking, Webhooks, Dead Letter Topics, Exponential Backoff, Payment Reconciliation

### Application Security

Spring Security, Keycloak, OAuth2, JWT, Role-Based Access Control, Client Credentials, PKCE

### Frontend Engineering

React, Angular, TypeScript, JavaScript, React Router, Angular Router, Reactive Forms, HTML, CSS, SCSS, Vite

### Databases and Caching

PostgreSQL, MySQL, Redis, SQL, Flyway, Database Design, Transaction Management

### Additional Programming Languages

Python, Go

### Cloud and Infrastructure

AWS, Amazon S3, Amazon Bedrock, Docker, Docker Compose, Nginx

### Testing and Software Quality

JUnit, Mockito, MockMvc, Testcontainers, Unit Testing, Integration Testing, Regression Testing, API Testing, End-to-End Testing

### Development Tools and CI/CD

Git, GitHub, IntelliJ IDEA, Postman, Maven, Jenkins, GitHub Actions

## Featured Project — Policy Pulse

Policy Pulse is a full-stack insurance management platform consisting of four independently maintained Java Spring Boot microservices and a React TypeScript frontend.

The project demonstrates backend-heavy full-stack development, distributed systems, event-driven communication, financial payment processing, application security, cloud storage, and automated testing.

### System Architecture

```mermaid
flowchart TD
    UI[React TypeScript UI] -->|REST| P[Policy Service]
    UI -->|GraphQL| C[Customer Service]
    UI -->|REST| B[Billing Service]
    UI -->|REST| N[Notification Service]

    P --> PDB[(PostgreSQL)]
    C --> CDB[(PostgreSQL)]
    B --> BDB[(PostgreSQL)]
    N --> NDB[(PostgreSQL)]

    P --> S3[Amazon S3]
    B <-->|Payments and Webhooks| S[Stripe]
    B --> R[Redis]

    P -->|Policy Events| K[Apache Kafka]
    B -->|Payment Events| K
    K --> N

    C -->|REST| P
    N -->|GraphQL| C
    GC[Internal gRPC Client] -->|gRPC| N

    UI <-->|Authentication| KC[Keycloak]
```

### Project Repositories

| Repository | Technologies and Responsibilities |
|---|---|
| [Policy Service](https://github.com/siva-sai-udaygiri/policy-pulse-api) | Java, Spring Boot, REST, PostgreSQL, Amazon S3, Kafka |
| [Billing Service](https://github.com/siva-sai-udaygiri/policy-pulse-billing-service) | Stripe, Transactional Outbox, Redis, Kafka, Payment Reconciliation |
| [Customer Service](https://github.com/siva-sai-udaygiri/policy-pulse-customer-service) | GraphQL, Batch Resolvers, WebClient, OAuth2 |
| [Notification Service](https://github.com/siva-sai-udaygiri/policy-pulse-notification-service) | Kafka, gRPC, Idempotency, Dead Letter Topics, Retry Mechanisms |
| [React UI](https://github.com/siva-sai-udaygiri/policy-pulse-ui) | React, TypeScript, REST, GraphQL, Docker, Nginx |

### Engineering Highlights

- Independent microservices and database ownership.
- REST, GraphQL, gRPC, and Kafka communication.
- Transactional outbox for reliable event publishing.
- Redis-based distributed locking.
- Optimistic locking and concurrent database operations.
- Event deduplication and idempotent processing.
- Stripe payment integration and asynchronous webhooks.
- Payment reconciliation and failure recovery.
- Kafka dead-letter topics and exponential backoff.
- OAuth2 authentication and role-based authorization.
- PostgreSQL integration testing using Testcontainers.
- Containerized local microservices environment.
- Automated build and testing workflows.

## Education

- Master's degree in Computer Science — University of Dayton
- Bachelor's degree in Computer Science — Jawaharlal Nehru Technological University Hyderabad (JNTUH)

## Current Focus

- Full Stack Java Engineering
- Advanced Spring Boot and Microservices Architecture
- Distributed Systems and System Design
- Backend Performance and Reliability
- AWS Cloud Architecture
- Kubernetes and Container Orchestration
- Python and Go Backend Development
- AI, LLM, and MCP Application Integration
- Open-Source Software Contributions

## Contact

- GitHub: [siva-sai-udaygiri](https://github.com/siva-sai-udaygiri)
- LinkedIn: [Siva Sai Udayagiri](https://www.linkedin.com/in/sivasai-u/)
- Email: [sivasai.udayagiri11@gmail.com](mailto:sivasai.udayagiri11@gmail.com)
