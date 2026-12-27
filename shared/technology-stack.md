# Technology stack

Both products share one stack on purpose: one set of skills, tools and security practices to maintain.

| Layer | Practice Partner | MedSecure |
| --- | --- | --- |
| Backend | Java 25, Spring Boot 4.2 (one application) | Java 21, Spring Boot 4.1 (one application) |
| Processing | — | Python 3.13 worker (background jobs) |
| Frontend | React 19, TypeScript, Vite | React 19, TypeScript, Vite |
| Database | PostgreSQL, Flyway migrations | PostgreSQL 18, Flyway migrations |
| Sign-in | OIDC (mock server in development; Amazon Cognito planned) | Local accounts with server-side sessions |
| Tests | JUnit, Testcontainers, Vitest, Testing Library | JUnit, Testcontainers, SQL rule tests, Python unit tests |
| CI | Planned (GitHub Actions) | GitHub Actions, five checks on every pull request |
| Local environment | GitHub Codespaces, Docker Compose | Docker Compose |
| Hosting | Planned: AWS ECS Fargate, Terraform | Not deployed (local only) |
| AI | Planned: Spring AI for LLM calls | Designed only; no AI code yet |

Neither product uses Kubernetes, a message broker or a separate vector database. Each new piece of infrastructure has to earn its place, and both projects record that rule in their decision records.

---

[← Back to the showcase](../README.md) · © 2026 IKOI. All rights reserved.
