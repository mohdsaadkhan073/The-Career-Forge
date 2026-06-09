# Incident Prioritization Artifact

Student: Mohd Saad Khan
Variant ID: D2-A

## 1. First Stabilization Priority

What should be stabilized first?

Stabilize the candidate status write / commit path and stop duplicate shortlist retries from creating extra actions.

Why this first?

It is the source-of-truth path. If the database commit is slow or unclear, every other system starts lying or reacting late. Correctness matters more than visible freshness here.

Evidence:

- PostgreSQL write latency is 3.5s to 7.8s and the logs show "record not committed yet".
- Duplicate shortlist reports and retry rate jumped sharply, showing the delay is causing extra actions.

## 2. Delay List

| Work To Delay | Why Delay It | Risk Accepted |
| --- | --- | --- |
| Analytics reconciliation | Does not fix user correctness first | Reports may stay inconsistent for now |
| Dashboard freshness tuning | Dashboard is downstream of source-of-truth integrity | Recruiters may see stale counts temporarily |

## 3. First 15-Minute Plan

| Minute Window | Action | Risk Reduced | Tradeoff |
| --- | --- | --- | --- |
| 0-5 | Pause or rate-limit repeated shortlist submissions and retries on the affected flow | Stops duplicate writes and compounding damage | Recruiter throughput slows briefly |
| 5-10 | Inspect and protect the candidate_status write path, commit queue, and DB saturation | Restores source-of-truth reliability | Some notifications and dashboard updates stay delayed |
| 10-15 | Re-enable only idempotent shortlist handling and confirm single committed status per candidate | Reduces duplicate shortlist risk | Visibility remains slightly stale until backlog clears |

## 4. Stakeholder Impact

Who benefits from this priority?

Recruiters, candidates, and the hiring lead benefit because the decision becomes trustworthy again.

Who still experiences pain temporarily?

Users will still see delayed notifications and stale dashboard counts until the backlog clears.

## 5. Final Priority Defense

Defend the priority in 5-7 lines.

The first job is to protect the source of truth, not the loudest symptom. A slow candidate_status commit is causing retries, duplicates, stale cache reads, delayed notifications, and bad analytics. Fixing notifications first would only make the system look better while the underlying correctness problem continues. Short-term slowdown is acceptable if it prevents double shortlists and contradictory status. Once the write path is stable, the cache, dashboard, and notification backlog can catch up safely.
