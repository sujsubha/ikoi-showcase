# How it was built

IKOI's products are built by a single developer, part-time, with heavy use of AI coding tools. This page sets out which parts the developer did and which parts the AI did.

## Developer role: product owner, architect and reviewer

**Decided by the developer**

- **The products and their limits.** What each product is for, who it serves and what is out of scope, written down as a product brief or PRD before any code. For example, Practice Partner v0.1 excludes diagnosis, voice and client intake; MedSecure never controls a device and uses only a simulated one.
- **The architecture decisions.** These are recorded as decision records (Practice Partner) and ADRs (MedSecure). Examples:
    - one application and one database instead of microservices;
    - a fixed AI pipeline instead of agents;
    - human approval enforced in the data model;
    - synthetic data only.
- **MedSecure's foundation decisions.** The eight platform-foundation decisions:
    - local sign-in with server-side sessions;
    - organization-level tenancy;
    - UUIDv7 keys;
    - PostgreSQL 18;
    - three classification levels;
    - what the audit trail records;
    - no ordinary deletion;
    - separation of duties.

  Seven design clarifications were also sent back before the architecture was approved, for example that corroboration must account for source ownership and shared evidence, not just article lineage.
- **The working rules for AI tools.** Every change on a branch with a pull request, tests with every change, no secrets in code, synthetic data only. These are in each project's instructions file.

**Reviewed by the developer**

- Every change reaches `main` through a pull request that the developer merges.
- CI results are checked before merging. In MedSecure, the first CI run caught a test-setup bug, which was fixed on the branch before the merge was approved.
- Each pull request's diff is read on GitHub, and some checks have been run in a codespace. More hands-on testing there is planned as the products grow.
- Almost all the code is written by AI, with occasional small changes by hand.

## How AI coding tools were used

**Claude** (Anthropic), mainly through **Claude Code**, works as a pair programmer and technical writer under the developer's direction.

| Work | Who |
| --- | --- |
| Product goals, scope and priorities | Developer |
| Architecture and design decisions | Developer, often choosing between options the AI laid out with their trade-offs |
| Reviewing documents as one system and finding gaps | AI, with the developer deciding what to accept |
| Writing documentation from agreed decisions | AI, reviewed by the developer |
| Writing code and tests | AI, reviewed and merged by the developer |
| Running CI and fixing failures | AI, with the developer approving each merge |
| This showcase | AI, from the developer's brief, checked against the code and reviewed before publishing |

**Evidence in the repositories:**
- Practice Partner commits carry `Co-Authored-By: Claude` trailers, and its development container installs Claude Code.
- MedSecure's commits and pull request are marked as generated with Claude Code.

**Rules the AI is held to.** It must not:
- invent results;
- use real client or patient data;
- commit secrets;
- claim compliance the code doesn't meet.

Tests, CI and the developer's review are how this is checked.

**Other AI tools.** ChatGPT, Gemini and other assistants are also used for brainstorming, research and second-opinion checks. The code and documents in the repositories were written with Claude.

---

[← Back to the showcase](README.md) · © 2026 IKOI. All rights reserved.
