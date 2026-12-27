# MedSecure

**Medical-device cybersecurity and threat-intelligence platform.**

> MedSecure uses a **simulated** device, the CGM-100 continuous glucose monitor. It does not connect to or control any real medical device, and it holds no patient data. It is a cybersecurity analysis prototype, not a clinical or certified product.

## The problem

Connected medical devices depend on firmware, wireless links, mobile apps, cloud services and third-party components. Security teams see these through separate tools: a scanner alert or a CVE match alone doesn't show whether a specific device version is affected, reachable or exploitable. Threat intelligence has a similar problem, because three articles repeating one report can look like independent confirmation.

**Who it's for:** medical-device product security engineers, vulnerability management and threat intelligence analysts.

**The goal:** connect device context, assessment evidence and external intelligence in one traceable workflow, where every conclusion links back to its evidence.

## Scope and status

| Capability | Status |
| --- | --- |
| Secure file ingestion: upload, SHA-256 integrity, classification, idempotent retries | **Built** |
| Identity and access control: sign-in with sessions, roles, clearance levels, organization isolation | **Built** |
| Auditability: tamper-resistant audit trail, including reads of restricted material | **Built** |
| Asynchronous processing: Java + Python job queue with leases and crash recovery | **Built** |
| Java and Python service architecture | **Built** |
| Device inventory for the simulated CGM-100, with two firmware versions | **Next milestone** (M1) |
| Device data ingestion: SBOMs and scanner results, vulnerability matching with CVSS, EPSS and KEV | **Designed** (M2) |
| Threat intelligence: claims, independent corroboration, hypotheses, classified reports | **Designed** (M3) |
| AI-assisted extraction and drafting, always as reviewable proposals | **Designed** (M3), no AI code yet |
| Remediation tracking and retesting | **Planned** (M4) |

The built foundation passes CI on PostgreSQL 18. The full app has not yet been run end to end in Docker Compose.

## Screenshots

<img src="screenshots/sign-in.png" width="420" alt="MedSecure sign-in form">

<img src="screenshots/upload-verified.png" width="560" alt="Upload page showing a made-up file, its SHA-256 and a succeeded verification job">

*The real React front end with made-up data, served by a mock API. After upload, a background job re-checks the file's SHA-256 and reports the result.*

## Technology

Java 21 · Spring Boot 4.1 · Spring Security · Python 3.13 · FastAPI · psycopg · React 19 · TypeScript · Vite · PostgreSQL 18 · Flyway · Docker Compose · GitHub Actions

## More

- [Architecture](architecture.md)
- [Security design](security-design.md)
- [Technical design: decisions, testing and code samples](technical-design.md)
- [How IKOI products are built](../how-it-was-built.md)
- Source: [private repository](https://github.com/sujsubha/ikoi-medsecure), access on request

---

[← Back to the showcase](../README.md) · © 2026 IKOI. All rights reserved.
