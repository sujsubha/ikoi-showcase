# MedSecure: technical design

## Key engineering decisions

1. **One writer for business data.** Only the Java backend writes business tables. The Python worker returns results, and Java validates, stores and audits them. One write path means one place for validation, access control and audit.
2. **A job queue inside PostgreSQL, not a message broker.** Jobs are rows claimed with `FOR UPDATE SKIP LOCKED`, with leases, retries with backoff, and a sweeper for crashed workers. That's durable and transactional with no extra infrastructure, which suits a small, independently developed project.
3. **Rules enforced by the database.** Insert-only audit, no deletes, immutable file provenance and organization-consistent keys are enforced by PostgreSQL constraints, triggers and privileges, and tested directly in SQL.
4. **Corroboration is computed, not asserted** *(designed, M3)*. Three articles quoting one report count as one source. Independence is worked out from report lineage, source ownership and shared evidence, and the analyst sees why.

## How it's tested

CI on `main` (GitHub Actions; run on 2026-12-14 for the merge of pull request #1, and checked again on 2026-12-26). All five checks passed:

| Check | What it covers | Result |
| --- | --- | --- |
| Database rules (PostgreSQL 18) | Migrations plus SQL tests: insert-only audit, no deletes, immutable artifacts, organization-consistent keys, worker limited to claiming and renewing leases, crash recovery | Passed |
| Backend (PostgreSQL 18, Testcontainers) | 8 integration tests: organization isolation, clearance, idempotent upload, job result accepted once, replays, conflicts, stale leases, invalid results, worker authentication | Passed |
| Worker | Python unit tests: result digest, outcome rules, retry on timeout, file integrity check | Passed |
| Frontend | TypeScript type-check and production build | Passed |
| Security checks | No device-communication libraries; secret scanning | Passed |

**Not tested yet:** the worker's real database and HTTP code (the backend tests stand in for the worker), and a full end-to-end run of all four services.

## Code samples

**Claiming the next job safely.** Many workers can call this at once. `FOR UPDATE SKIP LOCKED` lets each one take a different job without waiting, and the job gets a fresh lease token that proves who holds it.

```sql
UPDATE processing_job j
   SET state = 'RUNNING',
       lease_owner = p_worker,
       lease_token = p_lease_token,
       lease_expires_at = now() + make_interval(secs => j.lease_seconds),
       attempts = j.attempts + 1,
       started_at = COALESCE(j.started_at, now())
 WHERE j.id = (
           SELECT q.id
             FROM processing_job q
            WHERE q.state = 'QUEUED'
              AND q.available_at <= now()
              AND q.job_type = ANY (p_job_types)
            ORDER BY q.priority, q.created_at
            LIMIT 1
              FOR UPDATE SKIP LOCKED)
RETURNING j.id, j.job_type, j.payload, j.attempts, j.lease_token;
```

*(Shortened excerpt from a PostgreSQL function; the full version returns more columns.)*

**Accepting a result exactly once.** The job row is locked first. A repeat of the same result is a harmless replay; a different result for a finished job is rejected and audited; a result from an expired lease is stale.

```java
LockedJob job = lock(jobId).orElseThrow(() -> ApiException.notFound("Job"));
boolean finished = List.of("SUCCEEDED", "PARTIAL", "FAILED").contains(job.state());
boolean sameLease = s.leaseToken().equals(job.leaseToken());

if (finished && sameLease) {
    if (digest.equals(job.resultDigest())) {
        return new Accepted(jobId, job.state(), true, null);            // replayed duplicate
    }
    audit.bySystem(job.organizationId(), "JOB_RESULT_CONFLICT", "processing_job", jobId,
                   Map.of("resultDigest", Map.of("old", String.valueOf(job.resultDigest()), "new", digest)),
                   "different result for a finished attempt");
    return new Accepted(jobId, job.state(), false, "RESULT_CONFLICT");
}
if (!"RUNNING".equals(job.state()) || !sameLease || s.attempt() != job.attempts()) {
    return new Accepted(jobId, job.state(), false, "STALE_LEASE");
}
```

*Code samples © 2026 IKOI. All rights reserved. Shown for review only; not licensed for reuse.*

---

[← MedSecure](overview.md) · © 2026 IKOI. All rights reserved.
