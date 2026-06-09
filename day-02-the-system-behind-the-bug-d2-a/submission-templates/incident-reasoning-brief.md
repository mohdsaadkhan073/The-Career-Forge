# Day 2 Incident Reasoning Brief

Name: Mohd Saad Khan
College: Vidyalankar Polytechnic
Branch / Year: CO4KA
Variant ID: D2-A

## 1. Founder Assumption

What did the founder assume?

The founder assumed notifications or recruiter actions were the main issue and should be fixed first.

Was the assumption correct, partially correct, or misleading?

Misleading.

Why?

The visible problems are real, but they are downstream of slow candidate status writes and delayed commits. Fixing the notification layer first would not stop duplicate shortlist actions or restore source-of-truth correctness.

## 2. Competing Hypotheses

Evaluate at least two plausible causes.

| Hypothesis | Evidence Supporting It | Evidence Against It | Accept / Reject / Modify |
|---|---|---|---|
| Notification queue is root cause | Notification delay is extreme and noisy; candidates report late emails | Queue delay appears after status is still uncommitted; write latency is already high | Reject as root cause; accept as downstream symptom |
| Recruiters are double-clicking actions | Duplicate shortlist complaints and retry rate increased | Retry is triggered after delayed save; logs show uncommitted status and DB latency first | Modify: double-clicking is a reaction to delay, not the origin |
| Dashboard cache is stale | Dashboard lag and cache mismatch are visible | Cache mismatch occurs while db_status is still pending_commit | Reject as root cause; treat as lagging consumer |

## 3. Origin Failure

What most likely failed first?

Slow PostgreSQL candidate status write / commit latency on the shortlist flow.

Confidence:

- High
- Medium
- Low

High

Why this confidence level?

The earliest hard evidence is the DB latency spike, followed immediately by uncommitted-status warnings, retry behavior, duplicate shortlist suspicion, and cache mismatch. That ordering is stronger than the later notification or dashboard symptoms.

Evidence:

- E1: "WARN DB write latency high table=candidate_status duration_ms=5100"
- E2: "WARN Candidate status record not committed yet candidate_id=c_2209"
- E3: "WARN Recruiter action retry started" and "ERROR Duplicate shortlist action suspected"

## 4. Symptom vs Root Cause Table

| Reported Issue | Root Cause / Downstream Effect | Evidence |
|---|---|---|
| Recruiter actions not updating | Slow DB commit path | DB latency 3.5s to 7.8s; action accepted but not committed |
| Duplicate shortlist actions | Retry caused by delayed status save | retry started; duplicate shortlist suspected |
| Notification delays | Notification queue waits on committed status | notification requested before commit; queue delay 132s |
| Candidate status mismatch | Redis / UI reading pending or stale state | cache_status=shortlisted db_status=pending_commit |
| Dashboard lag | Downstream cache and dashboard sync delay | dashboard sync delayed; lag up to 4 minutes |
| Analytics inconsistency | Missing committed-status event pairing | analytics missing matching candidate_status_committed event |

## 5. Failure Propagation Chain

Write the chain clearly.

```text
Origin failure: candidate_status write / commit latency spike in PostgreSQL
  -> Affected component: recruiter retry logic and idempotency boundary
  -> Affected component: Redis status cache, dashboard sync, notification queue, analytics events
  -> User-facing symptom: delayed shortlist confirmation, duplicate counts, stale status, late notifications
  -> Business impact: unreliable shortlist totals before the deadline and risk of contradictory candidate records
```

## 6. First 15-Minute Incident Actions

If you had only 15 minutes to reduce damage, what would you do first?

| Action | Why Now | Risk Reduced | Tradeoff |
|---|---|---|---|
| Pause or rate-limit duplicate shortlist submissions | Stops compounding duplicate writes immediately | Duplicate shortlist damage | Recruiter speed drops briefly |
| Protect the candidate_status write path and verify commit health | Fixes the source-of-truth bottleneck first | Contradictory status and retries | Notifications and dashboard stay behind |
| Keep notifications and analytics secondary while backlog clears | These are downstream from correctness | Noise and reporting churn | Some visible delays remain |

## 7. What I Would Not Fix Immediately

| Delayed Work | Why Delay | Risk Accepted |
|---|---|---|
| Notification optimization | Does not fix the write bottleneck | Late candidate emails for a short period |
| Analytics cleanup | Not part of user correctness first | Temporary reporting mismatch |

## 8. Tradeoff Ownership

What tradeoff are you accepting in your chosen priority?

Temporary delay in notifications and dashboard freshness in exchange for preserving a single correct shortlist decision per candidate.

Who is helped first?

Recruiters and candidates who need a trustworthy status change.

Who still experiences pain temporarily?

Hiring operations and reporting users will still see lag until the backlog clears.

## 9. AI / Assumption Challenge

AI, founder, or my first instinct suggested:

The problem was mainly notifications or recruiter double-clicking.

Evidence confirmed / rejected it:

Rejected as root cause because the DB write latency spike appears first and the later symptoms are all downstream of pending commit state.

What changed my mind:

The logs show uncommitted candidate status, retry behavior, cache mismatch, and analytics gaps before notification delay becomes the visible issue.

## 10. Final Incident Judgment

In 5 lines or less, summarize what happened and what should be stabilized first.

The shortlist flow hit a PostgreSQL write/commit latency spike, so status changes stayed pending too long. Recruiters retried, which created duplicate shortlist pressure and exposed stale cache, dashboard, and notification behavior. The first stabilization target is the candidate status write path and idempotent retry handling. Notifications and analytics should wait until the source-of-truth path is reliable.

## Final Checklist

- [x] I challenged the founder assumption.
- [x] I evaluated at least two hypotheses.
- [x] I separated symptoms from root cause.
- [x] I cited exact evidence.
- [x] I explained first 15-minute actions.
- [x] I named what I would delay.
- [x] I explained tradeoffs.
- [x] I included AI / assumption verification.
