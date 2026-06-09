# Failure Propagation Analysis

Student: Mohd Saad Khan
Variant ID: D2-A

## 1. Origin Failure

What most likely failed first?

Evidence:

- PostgreSQL candidate status writes slowed to 3.5s to 7.8s, far above the normal 80ms to 250ms.
- The log shows "DB write latency high table=candidate_status duration_ms=5100" before later commit and cache messages.
- The system reported "Candidate status record not committed yet" and "pending_commit" while retries and duplicate shortlist warnings appeared.

Confidence level:

High

## 2. Propagation Chain

```text
Origin failure: candidate_status database write / commit latency spike
  -> shortlist action remains uncommitted and appears delayed
System effect: recruiter retries and duplicate action suspicion increase, cache and dashboard read stale or pending state
  -> notification queue receives late status events and analytics misses committed-status matching
Downstream symptom: late portal updates, duplicate shortlist counts, dashboard lag, notification delay
  -> user / business impact: recruiters lose confidence, candidates see contradictory status, hiring lead gets unreliable shortlist numbers
```

## 3. Symptom Separation

| Symptom | Direct Cause | Downstream From | Evidence |
| --- | --- | --- | --- |
| Shortlist action appears delayed | Slow candidate_status write / commit | Origin failure | DB latency 3.5s to 7.8s; "status not committed yet" |
| Duplicate shortlist count | Recruiter retry after delayed save | Slow commit path | Retry started, then "Duplicate shortlist action suspected" |
| Notification delay | Notification event waits on committed status | Uncommitted write backlog | Notification requested before commit; queue delay 132s |
| Dashboard lag / mismatch | Redis and fallback reads see stale or pending state | Slow commit plus cache sync lag | "cache_status=shortlisted db_status=pending_commit" |

## 4. Business Damage

Who is affected first?

Recruiters and candidates are affected first because the action itself is slow and status is unclear.

What gets worse if no one acts?

Duplicate shortlist actions, contradictory candidate status, unreliable dashboard counts, and growing notification backlog will continue to compound until the deadline.

What evidence proves the impact?

- Retry rate rose from 1.5% to 13.6%.
- Duplicate shortlist reports rose from 1-2 per hour to 39 per hour.
- Notification delay rose from 5s to 20s up to 70s to 150s.
- Dashboard lag rose to 1 minute to 4 minutes.

## 5. Final Propagation Judgment

In 5 lines or less, explain how one failure became a system problem.

The first failure was a slow PostgreSQL candidate status write/commit path. Recruiters clicked shortlist, but the action stayed pending long enough to trigger retries and duplicate attempts. Cache reads, dashboard sync, notification dispatch, and analytics all consumed stale or incomplete state. That turned one slow write into contradictory user-facing status and unreliable reporting.
