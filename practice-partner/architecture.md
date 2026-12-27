# Practice Partner: architecture

One Spring Boot application serves both the API and the React front end, so there is one container to deploy and operate. Solid lines are built; dashed lines are designed but not built yet.

```mermaid
flowchart LR
    B["Phone or laptop browser"] -->|HTTPS| APP

    subgraph APP["Spring Boot application (one container)"]
        UI["React front end<br/>(static files)"]
        API["REST API<br/>/api/clients"]
        AUTH["OIDC sign-in<br/>and session"]
        PIPE["Note pipeline<br/>extract → draft → validate → review"]
    end

    AUTH -->|OIDC| IDP["Identity provider<br/>mock server today, Cognito planned"]
    API --> DB[("PostgreSQL<br/>client, audit_event")]
    PIPE -.->|planned| LLM["LLM provider<br/>via Spring AI"]
    PIPE -.->|planned| DB
```

## How a note will move through the app (designed)

```mermaid
stateDiagram-v2
    direction TB
    [*] --> NOTES_SUBMITTED
    NOTES_SUBMITTED --> EXTRACTED: LLM extracts facts
    EXTRACTED --> DRAFTED: LLM drafts SOAP note
    DRAFTED --> VALIDATED: LLM flags unsupported claims
    VALIDATED --> IN_REVIEW
    IN_REVIEW --> APPROVED: therapist approves
    IN_REVIEW --> DISCARDED: therapist discards
```

Each step saves its state, so a failed AI step can be retried from the last good one. Only the therapist can move a note to **APPROVED**.

## Technology stack

| Layer | Choice |
| --- | --- |
| Backend | Java 25, Spring Boot 4.2, Spring Security, Spring Data JPA |
| Frontend | React 19, TypeScript, Vite, built into the Spring Boot app |
| Database | PostgreSQL, schema versioned with Flyway |
| Sign-in | OIDC: mock server in development, Amazon Cognito planned |
| Development | GitHub Codespaces, Docker Compose |
| Planned | Spring AI, AWS ECS Fargate, Secrets Manager, CloudWatch, Terraform, GitHub Actions |

---

[← Practice Partner](overview.md) · © 2026 IKOI. All rights reserved.
