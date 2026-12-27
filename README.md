# IKOI

**Software Engineering · Applied AI · Cybersecurity**

## IKOI — Software & AI Projects

IKOI develops software applications focused on healthcare-related and wellness workflows, where safety, privacy, and responsible data handling are important considerations.

The projects are early-stage and developed independently, with AI coding tools supporting implementation, testing, debugging, and documentation. See [How IKOI Products Are Built](how-it-was-built.md) for more about the development approach.

This repository serves as the public project portfolio, featuring product overviews, architecture, technology choices, and selected screenshots. Application source code is maintained in separate private repositories and can be shared upon request.

## Projects

| Project | Showcase content | Source code |
| --- | --- | --- |
| [Practice Partner](practice-partner/overview.md) | [Overview](practice-partner/overview.md), [architecture](practice-partner/architecture.md), [technical design](practice-partner/technical-design.md), screenshots | [Source repository](https://github.com/sujsubha/ikoi-practice-partner) (private, access on request) |
| [MedSecure](medsecure/overview.md) | [Overview](medsecure/overview.md), [architecture](medsecure/architecture.md), [security design](medsecure/security-design.md), [technical design](medsecure/technical-design.md), screenshots | [Source repository](https://github.com/sujsubha/ikoi-medsecure) (private, access on request) |

<table>
<tr>
<td width="220"><a href="practice-partner/overview.md"><img src="practice-partner/screenshots/clients-list.png" width="200" alt="Practice Partner client list on a phone-width screen"></a></td>
<td>

### [Practice Partner](practice-partner/overview.md)

AI-assisted application for massage and wellness practitioners: quick post-session notes become a structured SOAP note that the practitioner reviews and approves.

*Java · Spring Boot · React · TypeScript · PostgreSQL · LLMs (planned)*

</td>
</tr>
<tr>
<td width="220"><a href="medsecure/overview.md"><img src="medsecure/screenshots/upload-verified.png" width="200" alt="MedSecure upload and verification screen"></a></td>
<td>

### [MedSecure](medsecure/overview.md)

Connected medical-device cybersecurity and threat-intelligence platform. Uses a **simulated** continuous glucose monitor (CGM-100); no real devices, no patient data.

*Java · Spring Boot · Python · FastAPI · React · TypeScript · PostgreSQL*

</td>
</tr>
</table>

## Architecture & technology

- Practice Partner: [architecture diagram](practice-partner/architecture.md)
- MedSecure: [architecture diagram](medsecure/architecture.md)
- [Technology stack for both products](shared/technology-stack.md)

## Screenshots

These show the real React front ends with **made-up data**, served by a small mock API; the back ends were not running when they were taken. Each product page has its own.

| Practice Partner | MedSecure |
| --- | --- |
| <img src="practice-partner/screenshots/clients-list.png" width="260" alt="Client list"> | <img src="medsecure/screenshots/upload-verified.png" width="420" alt="Upload verified"> |

## Engineering highlights

- **Human approval is part of the design, not just the UI.** In Practice Partner, an AI draft can never become a record without an approval event. This is designed; the AI pipeline isn't built yet. ([details](practice-partner/technical-design.md))
- **The database enforces the rules.** MedSecure's audit trail can't be changed, records can't be deleted, and data can't be linked across organizations, all enforced by PostgreSQL itself. ([details](medsecure/security-design.md))
- **Background work without extra infrastructure.** MedSecure runs a Java + Python job queue inside PostgreSQL, with leases and exactly-once result handling, so no message broker is needed. ([details](medsecure/technical-design.md))
- **AI output is only ever a proposal.** Both designs keep AI out of decisions: it drafts, a person accepts. Neither product calls an AI model yet.

## Development status

| | Practice Partner | MedSecure |
| --- | --- | --- |
| **Built** | Sign-in, client list, database schema, container image definition | Platform foundation: sign-in, roles, organization isolation, audit trail, file storage, Java + Python job queue. Passes CI on PostgreSQL 18 |
| **Next** | Cloud hosting on AWS and a CI/CD pipeline (designed, not yet built) | Device inventory for the simulated CGM-100 (next milestone) |
| **Planned** | AI note pipeline, session history, evaluation set | SBOM and vulnerability matching, threat intelligence, reporting, AI-assisted analysis |

---

© 2026 IKOI. All rights reserved. The code samples in this repository are copyright IKOI and shown for review only; they are not licensed for reuse.
