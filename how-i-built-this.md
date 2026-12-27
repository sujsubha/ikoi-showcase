# How I built this

I build IKOI's products alone, part-time, and I use AI coding tools heavily. This page is straight about which parts I did and which parts the AI did.

## My role: product owner, architect and reviewer

**What I decided**

- **The products and their limits.** What each product is for, who it serves and what is out of scope, written down as a product brief or PRD before any code. For example, Practice Partner v0.1 excludes diagnosis, voice and client intake; MedSecure never controls a device and uses only a simulated one.
- **The architecture decisions.** These are recorded as decision records (Practice Partner) and ADRs (MedSecure). Examples:
    - one application and one database instead of microservices;
    - a fixed AI pipeline instead of agents;
    - human approval enforced in the data model;
    - synthetic data only.
- **MedSecure's foundation decisions.** I chose the eight platform-foundation decisions myself:
    - local sign-in with server-side sessions;
    - organization-level tenancy;
    - UUIDv7 keys;
    - PostgreSQL 18;
    - three classification levels;
    - what the audit trail records;
    - no ordinary deletion;
    - separation of duties.

  I also sent back seven design clarifications before approving the architecture, for example that corroboration must account for source ownership and shared evidence, not just article lineage.
- **The working rules for AI tools.** Every change on a branch with a pull request, tests with every change, no secrets in code, synthetic data only. These are in each project's instructions file.

**What I reviewed**

- Every change reached `main` through a pull request that I merged.
- CI results before merging. In MedSecure, the first CI run caught a test-setup bug, which was fixed on the branch before I approved the merge.

> **[To confirm, Sujith]** How you review a pull request (for example, reading the diff or running the app in your codespace), and anything you wrote or changed by hand.

## How I used AI coding tools

I used **Claude** (Anthropic), mainly through **Claude Code**, as a pair programmer and technical writer working under my direction.

| Work | Who |
| --- | --- |
| Product goals, scope and priorities | Me |
| Architecture and design decisions | Me, often choosing between options the AI laid out with their trade-offs |
| Reviewing documents as one system and finding gaps | AI, with me deciding what to accept |
| Writing documentation from agreed decisions | AI, reviewed by me |
| Writing code and tests | AI, reviewed and merged by me |
| Running CI and fixing failures | AI, with me approving each merge |
| This showcase | AI, from my brief, checked against the code and reviewed by me before publishing |

**Evidence in the repositories:**
- Practice Partner commits carry `Co-Authored-By: Claude` trailers, and its development container installs Claude Code.
- MedSecure's commits and pull request are marked as generated with Claude Code.

**What I hold the AI to.** It must not:
- invent results;
- use real client or patient data;
- commit secrets;
- claim compliance the code doesn't meet.

Tests, CI and my review are how I check that.

> **[To confirm, Sujith]** Any other AI tools you used (for example ChatGPT or GitHub Copilot), and anything above that doesn't match how you worked.

---

[← Back to the showcase](README.md) · © 2026 IKOI. All rights reserved.
