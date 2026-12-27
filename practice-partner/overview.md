# Practice Partner

**AI-assisted application for massage and wellness practitioners.**

## The problem

After a session, a massage therapist has a few minutes and a head full of observations. Writing a complete, consistent SOAP note (Subjective, Objective, Assessment, Plan) takes longer than the gap allows, so notes get written late, written thin, or skipped. That makes the next session with the same client harder to plan.

**Who it's for:** solo massage therapists, starting with one user (the founder, a practising massage therapist).

**The goal:** the therapist types quick notes; the app drafts a structured SOAP note; the therapist edits and approves it. The AI drafts; the therapist decides.

## Scope and status

| Capability | Status |
| --- | --- |
| Sign-in through an identity provider (OIDC) | **Built** (mock sign-in server in development) |
| Client list | **Built** |
| Database schema with an audit log table | **Built** |
| Container image definition (runs as a non-root user) | **Built** |
| Cloud hosting on AWS (ECS Fargate, Cognito, Terraform) and a CI/CD pipeline | **Designed**, not yet built |
| LLM-powered workflow: notes → extracted facts → SOAP draft → validation → review | **Designed**, not yet built |
| Treatment summaries and SOAP documentation with mandatory approval | **Designed**, not yet built |
| Per-client session history, to help prepare the next session | **Designed**, not yet built |
| Evaluation set of 20–30 synthetic notes that gates releases | **Planned** |
| Client intake | **Future idea**, outside the v0.1 plan |

No AI code exists yet; the first AI milestone is M3. All data is synthetic.

## Screenshot

<img src="screenshots/clients-list.png" width="320" alt="Client list on a phone-width screen showing four made-up names">

*The real client list page at phone width. Made-up names, served by a mock API for the screenshot.*

## Technology

Java 25 · Spring Boot 4.2 · Spring Security (OIDC) · React 19 · TypeScript · Vite · PostgreSQL · Flyway · Docker · planned: Spring AI, AWS ECS Fargate, Cognito, Terraform, GitHub Actions

## More

- [Architecture](architecture.md)
- [Technical design: decisions, testing and code samples](technical-design.md)
- [How IKOI products are built](../how-it-was-built.md)
- Source: [private repository](https://github.com/sujsubha/ikoi-practice-partner), access on request

---

[← Back to the showcase](../README.md) · © 2026 IKOI. All rights reserved.
