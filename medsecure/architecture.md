# MedSecure: architecture

A Java backend is the only part that writes business data. A Python worker does the processing work and hands results back. PostgreSQL is both the database and the job queue, so there's no message broker to run.

```mermaid
flowchart LR
    B["Browser<br/>React + TypeScript"] -->|"session cookie, CSRF"| FE["Web server<br/>serves the UI, forwards /api"]
    FE --> BE

    subgraph BE["Java backend (Spring Boot)"]
        ID["Identity and access"]
        AUD["Audit"]
        ART["Artifacts"]
        JOB["Jobs and result handling"]
    end

    BE -->|"reads and writes"| DB[("PostgreSQL 18<br/>data + job queue")]
    BE -->|"stores files by SHA-256"| FS[("Artifact storage")]

    W["Python worker<br/>FastAPI health endpoint"] -->|"claims jobs, renews leases"| DB
    W -->|"reads files (read-only)"| FS
    W -->|"submits results"| JOB
```

## What happens when a file is uploaded

1. The backend stores the file under its SHA-256, records it, writes an audit event and queues a job, all in one database transaction.
2. The worker claims the job with a time-limited lease and keeps renewing it while it works.
3. It processes the file in a separate, resource-limited process (today: re-checking the file's hash).
4. It submits the result with its lease token and a digest of the result.
5. The backend validates the result against a shared JSON Schema and accepts it exactly once. If a worker crashes, a sweeper puts the job back in the queue.

## Technology stack

| Layer | Choice |
| --- | --- |
| Backend | Java 21, Spring Boot 4.1, Spring Security, Spring JDBC |
| Worker | Python 3.13, FastAPI (health only), psycopg 3, jsonschema |
| Frontend | React 19, TypeScript, Vite, served by nginx |
| Database | PostgreSQL 18, Flyway migrations |
| Contracts | OpenAPI 3.1 for the API; JSON Schema for job results, shared by Java and Python |
| Local environment | Docker Compose, four services |
| CI | GitHub Actions: database rules, backend, worker, frontend, security checks |

---

[← MedSecure](overview.md) · © 2026 IKOI. All rights reserved.
