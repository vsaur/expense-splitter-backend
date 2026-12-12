# Expense Splitter & Settlement App

A full-stack Splitwise-style app. Create a group, add friends, log shared expenses, and see who owes whom. Built with Spring Boot and a plain HTML/CSS/JS frontend.

**Live demo:** [chimerical-dusk-b4b5f4.netlify.app](https://chimerical-dusk-b4b5f4.netlify.app)
**Backend API:** [expense-splitter-backend-production-9309.up.railway.app](https://expense-splitter-backend-production-9309.up.railway.app)

## Features

- Register and log in with **JWT** authentication
- Create groups like "Goa Trip" or "Flat Expenses" and add members by email
- Add an expense and it is **split equally** among the selected members; the payer's own share is marked settled automatically
- A Settlements tab shows who owes whom, and each person can settle their own debt in one click
- Every endpoint is protected by Spring Security, and only group members can see a group's data

## Architecture

```mermaid
flowchart LR
    FE[Frontend - HTML/CSS/JS on Netlify] -->|REST + JWT| F[JwtAuthenticationFilter]
    F --> C[Controllers: Auth, Group, Expense, Settlement]
    C --> S[Services]
    S --> R[Repositories - Spring Data JPA]
    R --> DB[(MySQL)]
    S -.configured.-> RD[(Redis)]
```

Backend layers: **controller** (HTTP) → **service** (business logic) → **repository** (database). DTOs keep request and response shapes separate from entities, and a global exception handler maps errors to clean 400/403/404/409 responses.

## Login flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as AuthController
    participant J as JwtUtil
    participant F as JwtAuthenticationFilter
    U->>A: POST /api/auth/login (email, password)
    A->>A: check BCrypt hash
    A->>J: generate token (24h expiry)
    A-->>U: JWT
    U->>F: any request with Authorization: Bearer token
    F->>J: validate token
    F-->>U: request continues, or 401
```

## Data model

```mermaid
erDiagram
    USER ||--o{ GROUP_MEMBER : joins
    GROUP ||--o{ GROUP_MEMBER : has
    GROUP ||--o{ EXPENSE : contains
    USER ||--o{ EXPENSE : paid_by
    EXPENSE ||--o{ EXPENSE_SPLIT : divided_into
    USER ||--o{ EXPENSE_SPLIT : owes
    EXPENSE_SPLIT {
        decimal amountOwed
        boolean isSettled
    }
```

Five tables: `users`, `expense_groups`, `group_members`, `expenses`, `expense_splits`. The split table is what drives settlements: each row says "this user owes this amount for this expense, settled or not".

## Tech stack

Java 17, Spring Boot 3, Spring Security + JWT (jjwt), BCrypt, Spring Data JPA / Hibernate, MySQL 8, Redis (configured), Maven, Docker, HTML/CSS/JavaScript. Backend on Railway, frontend on Netlify.

## Project structure

```
src/main/java/com/saurav/expensesplitter/
├── controller/   Auth, Group, Expense, Settlement
├── service/      business logic
├── repository/   Spring Data JPA interfaces
├── model/        User, Group, GroupMember, Expense, ExpenseSplit
├── dto/          request and response objects
├── security/     JwtUtil, JwtAuthenticationFilter, SecurityConfig, PasswordConfig
└── exception/    global handler + custom exceptions
frontend/         login, register, dashboard and group pages
```

## Run it locally

```bash
# Redis
docker run -d -p 6379:6379 redis

# MySQL
CREATE DATABASE expense_splitter;

# set DB_URL, DB_USERNAME, DB_PASSWORD (or edit application.properties), then:
mvn spring-boot:run
```

Backend runs on `http://localhost:8080`. Open `frontend/index.html` in a browser, register, and start a group.

## Things I want to improve next

- Real **debt simplification** (reduce A→B, B→C to A→C) across a whole group
- Use Redis for caching group balances
- Locking on settle-up so a split cannot be settled twice by concurrent requests
- Unit and integration tests
