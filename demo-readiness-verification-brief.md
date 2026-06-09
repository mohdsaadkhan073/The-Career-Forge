# Demo Readiness Verification Brief

Student: Mohd Saad Khan

Assigned incident: D3-A

GitHub branch: Day-3

## 1. Readiness Decision

Choose one: 

- Ship
- Block
- Conditional

Decision: Ship

One-sentence reason: There were 3 errors, and all the three are fixed, and the main workflow finally runs properly

## 2. Critical Workflow Declared

Write the workflow you verified before fixing anything.

```text
1. Logged in using test credentials
2. Tested 'Logout' button, and logged in again
3. Tried Changing status, and verified status change
4. Verified the summary section by changing various statuses
5. Tested the 'Refresh' button and it worked
6. Tested analyze resume, which failed due to errors (3 errors I found later)
```

## 3. Before-Fix Evidence

Show exact evidence that proved the product was not ready or was risky.

This section is mandatory. If you only show the final working state, your submission is not reviewable.

| Evidence Type | Exact Evidence | What It Proved |
|---|---|---|
| Health/login/list | E4.1, E4.2 | It proved that, health check passed, and login is working properly, and candidates list is also appearing properly |
| Workflow failure | E1 (all E1s), E2 (all E2s), E3 (all E3s) | It proved that, workflow was failing due to env variables, missing API keys/providers, and incorrect folder name |
| Logs/API/UI state | E1.3, E2.3, E3.2, E4.3, E4.4 | 1. It proved that login was success full  <br>2. Health Check passed successfully <br>3. Workflow failed due to env variable 'ENABLE_RESUME_ANALYSIS' was set to false <br>4. Workflow failed again due to API/provider keys missing <br>5. Workflow failed again due to incorrect folder name |

## 4. Root Causes

Separate symptoms from root causes.

| Symptom | Root Cause | Evidence | Confidence |
|---|---|---|---|
| Analyze Resume button Failed and gave error as "Analysis failed: Resume analysis is disabled in this environment" | 'ENABLE_RESUME_ANALYSIS' was set to false in ./backend/.env file | E1.1, E1.2, E1.3 | 100% |
| Analyze Resume Button Failed again and gave error as "Analysis failed: Resume analysis provider is not configured for this environment" | 'AI_PROVIDER' & 'AI_SERVICE_KEY' was missing in ./backend/.env file | E2.1, E2.2, E2.3 | 100% |
| Analyze Resume Button Failed again and gave error as "Analysis failed: Resume source file could not be found for analysis" | The 'tmp' folder in ./backend/ was named incorrectly as 'data' | E3.1, E3.2, E3.3 | 100% |

``` text
All Evidences images are in the ./Evidence Folders, E1s, E2s and E3s are evidences for errors, and E4s are successfull working Evidences
```

## 5. Fixes Applied

List only meaningful fixes.

| Fix | Why This Fix | File/Config Touched | Verification |
|---|---|---|---|
| Changed the value of 'ENABLE_RESUME_ANALYSIS' to 'true' in ./backend/.env file | Because initially it was set to 'false' blocking the resume analyser | ./backend/.env | Verified by testing the analyser, the current error was solved and analyser was allowed to work |
| Changed the value of 'AI_PROVIDER' & 'AI_SERVICE_KEY' to 'mock' | Because the provider given in ./backend/src/routes.js was 'mock' and 'AI_PROVIDER' works with non-empty values | ./backend/.env | Tested the analyzer, the API issue was solved |
| Renamed the 'data' folder in ./backend/ folder to 'tmp' | The entire backend logic was written on a hard coded path as ".tmp/resumes/" | ./backend/data | Tested the analyzer, it finally works properly and screens the scores |

## 6. After-Fix Verification

Show the final workflow proof.

Do not submit isolated success screenshots. Show the workflow from recruiter action to trusted dashboard state.

| Check | Result | Evidence |
|---|---|---|
| `/health` | Passed | E4.1, E4.4 |
| Login | Passed | E4.2, E4.3 |
| Candidate list | Passed | E4.2 |
| Analyze Resume | Passed | E4.5, E4.6 |
| Score/signals visible | Passed | E4.5 |
| Status update | Passed | E4.7, E4.8 |
| Dashboard state | Passed | E4.2 |
| Refresh/reload sanity | Passed | E4.2 |

## 7. Remaining Risks

What could still fail after your fix?

- There may not be any logical failure, but the person who is using it, must configure env properly
- Chances or failures are there, if someone again renames folders

If you write "no risks," your viva must defend that claim with evidence.

## 8. AI / Founder Assumption Audit

Founder assumption you challenged:
``` text
Founter thought if health check passed, logging in successfully, then he considered it working, but the actual workflow which is analyzer was completely broken, that founder didnt took care, so if we shipped it in this state, then it would be completely useless for people using it
```

AI assistance used, if any:
No, no AIs were used in this process

How you verified instead of trusting it:
I actually followed the given guide, and executed the given workflow like an actual user, and tested every feature carefully, watched UI errors properly, understood backend logs, and went through code bases properly

## 9. Founder Update

Write the short update you would send before the demo.

```text
Please take care of .env files, so that no one changes that again, and all the folders must be named as they are now, no changes should be made in the folder names
```
