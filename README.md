# ESPRIT E-Learning Platform (WallStreetEnglish) — Microservices, DevOps & ML

> **PIDEV – 4SAE5 | Esprit School of Engineering (2025–2026)**  
> Distributed microservices authentication, user profile management, real-time security monitoring, automated CI/CD, and ML-driven personalization.

---

## Overview

This repository houses the core **Auth & User Management microservices** of the **WallStreetEnglish / ESPRIT E-Learning Platform**, built with **Spring Boot 3.5**, **Spring Cloud**, **Keycloak**, **RabbitMQ**, **WebSockets**, and **Docker/Kubernetes**, connected securely across environments via **Tailscale**.

Alongside the Angular frontend and an **XGBoost behavioral ML recommender**, the backend enforces zero-trust OAuth2/JWT authentication, real-time session governance, and automated quality gates through **Jenkins**, **JaCoCo**, and **SonarQube**.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Microservices** | Java 17+, Spring Boot `3.5.11-SNAPSHOT`, Spring Cloud `2023.0.3` (Eureka, OpenFeign), Spring Data JPA, WebFlux (`WebClient`) |
| **Identity & Security** | **Keycloak `24.0.5`**, Spring Security OAuth2 Resource Server, Nimbus JWKS `JwtDecoder`, RBAC (`ADMIN`, `TUTOR`, `STUDENT`) |
| **Messaging & Real-Time** | **RabbitMQ** (async login/logout event pipeline), **WebSockets** (`SimpleBrokerMessageHandler` for live security alerts) |
| **Database** | MySQL (production/containers), H2 in-memory DB (automated tests) |
| **Cluster & Networking** | Docker, Kubernetes (NodePort + internal service DNS), **Tailscale** (encrypted WireGuard mesh VPN across cluster & CI/CD nodes) |
| **CI/CD & Quality** | Jenkins Declarative Pipeline, Maven, JUnit 5, Mockito, AssertJ, JaCoCo, SonarQube |
| **Frontend & ML (Platform)** | Angular, 5 benchmarked ML models on 15 behavioral features (best: **XGBoost — 0.964 AUC-ROC, 0.771 F1**), Personalized Recommender |

---

## System & Cluster Architecture

```mermaid
flowchart LR
    subgraph External["Users & Remote Nodes (Tailscale WireGuard Mesh)"]
        User["Learner / Admin (Angular App)"]
        Dev["Developer / Jenkins CI Agent"]
        ML["ML Engine (XGBoost Recommender)"]
    end

    TS["Tailscale Encrypted Mesh VPN (Zero-Trust Private Tailnet)"]

    User -->|"HTTPS / NodePort"| TS
    Dev -->|"Private Tailnet Access"| TS
    User <-->|"Course Recommendations"| ML

    subgraph Cluster["Kubernetes / Docker Cluster"]
        Eureka["Eureka Service Discovery"]
        Auth["auth-service (Spring Boot)"]
        UMS["user-management-service (Spring Boot + WebSocket)"]
        KC["Keycloak 24 (OAuth2 / OIDC / JWKS)"]
        RMQ["RabbitMQ (LOGIN_QUEUE)"]
        DB1[("MySQL - Auth DB")]
        DB2[("MySQL - User Profile & LoginHistory DB")]

        TS --> Auth
        TS --> UMS
        TS --> KC

        Auth <-->|"Service Registration"| Eureka
        UMS <-->|"Service Registration"| Eureka

        Auth -->|"Token Exchange & Admin API"| KC
        Auth -->|"OpenFeign / WebClient Sync & Block Check"| UMS
        UMS -->|"JWKS Multi-Issuer JWT Validation"| KC
        UMS -->|"Role Update & Force Logout"| KC

        Auth -->|"Publish LoginEventMessage"| RMQ
        RMQ -->|"Consume Telemetry Events"| UMS
        UMS -.->|"Real-Time Security Alerts (/ws)"| User

        Auth --> DB1
        UMS --> DB2
    end
```

---

## Authentication, Role-Sync & Force-Logout Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Learner / Admin
    participant Auth as auth-service
    participant KC as Keycloak (myapp2)
    participant UMS as user-management-service
    participant RMQ as RabbitMQ (LOGIN_QUEUE)

    Note over User,RMQ: Login & Role-Sync Flow
    User->>Auth: POST /login (email, password)
    Auth->>KC: POST /protocol/openid-connect/token
    KC-->>Auth: access_token + refresh_token (JWT)
    Auth->>UMS: GET /api/users/check-blocked/{email}
    UMS-->>Auth: blocked = false
    Auth->>Auth: extractRoleFromJwt() (3-layer claims)
    Auth->>Auth: syncUserRoleIfNeeded() (reconcile DB vs JWT)
    Auth->>RMQ: Publish LoginEventMessage (IP, Browser, OS, Device)
    Auth-->>User: AuthResponse (JWT + effectiveRole)
    RMQ-->>UMS: Persist LoginHistory & push WebSocket alert

    Note over User,RMQ: Admin Role Change / Force Logout
    User->>UMS: POST /api/users/force-logout/{email}
    UMS->>KC: POST /admin/realms/myapp2/users/{id}/logout
    KC-->>UMS: Active sessions terminated
    UMS->>UMS: Record FORCED logout in LoginHistory
```

---

## Key Features & Engineering Highlights

### 1. Cluster-Aware Keycloak Security & Role Sync
- **Multi-Issuer `JwtDecoder` (`SecurityConfig`):** Validates JWT signatures against Keycloak's JWKS endpoint while supporting an explicit trusted-issuer allowlist (`localhost`, internal cluster DNS `keycloak:8080`, and Kubernetes NodePort), preventing token issuer mismatches across local, Docker, and Kubernetes environments.
- **3-Layer JWT Role Extraction (`AuthService.extractRoleFromJwt`):** Resolves business roles across `realm_access`, `resource_access`, and root `roles` claims with strict precedence (`ADMIN > TUTOR > STUDENT`).
- **Automatic Role-Drift Reconciliation (`syncUserRoleIfNeeded`):** Automatically synchronizes local database roles with live Keycloak JWT claims on login.
- **Instant Session Revocation (`KeycloakService` / `KeycloakAdminService`):** Updating a user's role (`updateUserRole`) preserves Keycloak system roles (`offline_access`, `uma_authorization`, default realm roles) and immediately terminates active Keycloak sessions (`logoutUserSessions`) so stale permissions cannot persist.

### 2. Event-Driven Security Monitoring & User Lifecycle
- **Async Telemetry (`RabbitMQ`):** `auth-service` publishes `LoginEventMessage` events (`LOGIN` / `LOGOUT` with `VOLUNTARY`, `TIMEOUT`, or `FORCED` types) to `LOGIN_QUEUE` for decoupled persistence in `user-management-service` (`LoginHistory`, `ProfileChangeHistory`).
- **Proxy-Aware Client Fingerprinting (`AuthService`):** Extracts real client IPs via `X-Forwarded-For` / `X-Real-IP` and parses browser, OS, and device type (`Desktop`, `Mobile`, `Tablet`) from `User-Agent`.
- **Admin Governance & Recovery (`UserProfileController`):**
  - Force-logout active users (`POST /api/users/force-logout/{email}`)
  - Block/unblock accounts with reason tracking (`POST /api/users/block/{email}`, `POST /api/users/unblock/{email}`)
  - Token-based account reactivation (`GET /api/users/reactivate/{token}`, `POST /api/users/reactivate-request`)
  - Live 24h security analytics (`GET /api/users/statistics`, `/active-sessions`, `/logins/suspicious-count`, `/recent-logins-formatted`)

### 3. Zero-Trust Cluster Networking with Tailscale
- Connects distributed Kubernetes cluster nodes, Jenkins CI/CD agents, and developer environments over an encrypted **Tailscale** WireGuard mesh (`tailnet`).
- Eliminates public exposure of internal ports (Jenkins, SonarQube, Keycloak admin, cluster NodePorts) while keeping remote deployment and multi-node communication seamless.

### 4. Machine Learning Personalization (Platform Integration)
- Benchmarked **5 ML models** across **15 learner behavioral features**.
- Best model: **XGBoost** achieving **0.964 AUC-ROC** and **0.771 F1**, powering a personalized course recommender integrated into the Angular frontend.

---

## CI/CD Pipeline Architecture

```mermaid
flowchart LR
    Git["GitHub Push"] -->|"Trigger"| J1["1. Checkout SCM"]
    J1 --> J2["2. Install Parent POM (mvn clean install -N)"]
    J2 --> J3["3. Test auth-service (187 tests + JDK 22 Agent Flag)"]
    J2 --> J4["4. Test user-management-service (mvn verify)"]
    J3 --> J5["5. JUnit & JaCoCo Reports"]
    J4 --> J5
    J5 --> J6["6. SonarQube Static Analysis"]
    J6 --> J7["7. Build Docker Images (auth-service & user-management-service)"]
    J7 -->|"Over Tailscale Mesh"| K8s["8. Kubernetes Cluster CD (Rolling Deploy)"]
```

1. **Checkout** — Pulls source code from GitHub.
2. **Install Parent POM** — `mvn clean install -N -B`
3. **Tests (`auth-service` & `user-management-service`)** — Runs `mvn clean verify -B` (including `187` passing tests in `auth-service` with JDK 22+ `-XX:+EnableDynamicAgentLoading` support for Mockito/ByteBuddy) and archives JUnit XML reports.
4. **SonarQube Analysis** — Uploads code quality metrics and JaCoCo coverage reports (`target/site/jacoco/jacoco.xml`) for both services.
5. **Build Docker Images** — Builds versioned images tagged with `${BUILD_NUMBER}` and `latest`:
   - `wallstreet/auth-service`
   - `wallstreet/user-management-service`

---

## Repository Structure

```text
Esprit-PiDev-4SAE5-2026-WallStreetEnglish-AuthProfile-MS-main/
├── pom.xml                                  # Parent Maven POM (english-school-platform)
├── README.md
└── microservices/
    ├── auth-service/                        # Registration, Keycloak OIDC login/logout, JWT extraction, RabbitMQ producer
    │   ├── Dockerfile
    │   └── pom.xml
    └── user-management-service/             # User profiles, LoginHistory, security monitor, WebSockets, Keycloak Admin sync
        ├── Dockerfile
        └── pom.xml
```

---

## Running Locally

### 1. Build & Run Tests
```bash
# From the project root (directory containing parent pom.xml)
./mvnw clean install -N -B
./mvnw clean verify -pl microservices/auth-service,microservices/user-management-service
```

### 2. Package & Rebuild Docker Containers
> Always re-package the Spring Boot JAR before rebuilding images, since the Dockerfiles copy the compiled artifact from `target/`.

```bash
./mvnw package -DskipTests
docker compose up -d --build
```

---

## Academic Context
- **Institution:** Esprit School of Engineering — Tunisia
- **Program:** PIDEV — 4SAE5 (2025–2026)
