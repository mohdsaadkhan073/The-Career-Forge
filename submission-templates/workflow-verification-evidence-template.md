# Workflow Verification Evidence

Student: Mohd Saad Khan
Variant ID: D3-A

## Critical Workflow Declared Before Fixes

```text
Recruiter selects candidate
-> clicks Analyze Resume
-> sees score and signals
-> updates candidate status
-> dashboard reflects the result
```

## Before-Fix Evidence

| Step                      | Expected Behavior                                                               | Actual Behavior                                                                   | Evidence Link / Note |
| ------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------- |
| Select candidate          | Recruiter should be able to view and select a candidate from the candidate list | Candidate list loaded successfully and candidate could be selected without issues | E4.2                 |
| Analyze resume            | System should analyze the selected candidate's resume and generate results      | Resume analysis completed successfully after fixes were applied                   | E4.5, E4.6           |
| Review score/signals      | Recruiter should be able to view generated score and analysis signals           | Score and signals were displayed correctly on the dashboard                       | E4.5                 |
| Update status             | Recruiter should be able to change candidate status and save it                 | Status update worked successfully and changes were reflected immediately          | E4.7, E4.8           |
| Dashboard reflects result | Dashboard should show updated candidate information, scores, and status         | Dashboard displayed the latest analysis results and updated status correctly      | E4.2, E4.5, E4.8     |

## After-Fix Verification

| Step                      | Passed? | Evidence Link / Note |
| ------------------------- | ------- | -------------------- |
| Select candidate          | Yes     | E4.2                 |
| Analyze resume            | Yes     | E4.5, E4.6           |
| Review score/signals      | Yes     | E4.5                 |
| Update status             | Yes     | E4.7, E4.8           |
| Dashboard reflects result | Yes     | E4.2, E4.5, E4.8     |

## Remaining Risk

What still needs monitoring before a real pilot?
Any type of folder name change and env configurations