# MedSecure: security design

MedSecure handles security findings and restricted intelligence, so its own design has to be defensible. The principle: **important rules are enforced by the database, not only by application code**, so one bug can't quietly break them. This page describes the approach at a high level.

## Built today

| Area | How it works |
| --- | --- |
| Sign-in | Local accounts with server-side sessions, an HttpOnly cookie and CSRF protection. Passwords stored as bcrypt hashes. |
| Access control | Three roles (analyst, reviewer, admin) plus a clearance level per user. A record above your clearance is treated as not found. |
| Organization isolation | Every business record belongs to an organization, and database keys make it impossible to link records from two organizations. The tests check this with two organizations. |
| Audit trail | Every important action is recorded with who did it, what changed, when, and the reason where one is given. The database rejects any change to an audit record. Reading restricted material is audited too. |
| No silent deletion | The application cannot delete records. Corrections are new records; a future purge process will need two people to approve it. |
| File integrity | Uploaded files are stored under their SHA-256 and their provenance fields can't be changed. Downloads are served as attachments with a sandboxing content policy, so uploaded files never run in the browser. |
| Least-privilege processing | The Python worker can only claim jobs and renew its own lease. It can't write business data; results go through the Java backend, which validates them. |
| Untrusted input | Files are processed in a separate, memory- and time-limited process, so a malformed file can't take down the worker. |
| Medical-device safety | No device-communication libraries (Bluetooth, NFC, USB or serial) are allowed in the code; CI fails if one appears. |

## Designed for later milestones

- Classification per report section, so material for internal analysts can't leak into an external release.
- AI output only ever stored as a proposal, with citations checked against the source text and access rules applied before anything reaches the model.
- Row-level security in PostgreSQL before any multi-organization deployment.

---

[← MedSecure](overview.md) · © 2026 IKOI. All rights reserved.
