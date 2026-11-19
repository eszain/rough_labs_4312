# EECS4312 Lab 10
**EECS4312 Software Requirements Engineering**  
**York University - Fall 2026**  

## Pre-Change Checkpoint, Traceability Audit & Change-Request Intake
**Thursday, November 19, 2026**  
**Thursday 4:00-5:00 PM**  

* **Project connection:** Sprint 3 required pre-change checkpoint; CR-INSTR-01 released after checkpoint
* **Lab grading:** 10 raw marks, scaled to nominal 1%

## Learning objectives
* Demonstrate that the pre-change baseline is frozen and traceable.
* Identify orphaned or weakly connected artifacts.
* Read a change request analytically before editing requirements.

## Before the lab
* The required `requirements-baseline-v2.1-prechange` checkpoint/tag must exist by 4:00 PM as specified in the Sprint 3 handout.
* Bring the current traceability matrix/graph and validation evidence.

## In-lab schedule

| Time | Activity |
| :--- | :--- |
| 0-12 min | TA checkpoint verification and traceability sampling. |
| 12-25 min | Orphan/coverage audit. |
| 25-32 min | Instructor/TA releases CR-INSTR-01 after the checkpoint is verified. |
| 32-48 min | Change-request intake: ambiguities, assumptions, questions, direct impact candidates. |
| 48-57 min | Initial impact boundary without editing the baseline. |
| 57-60 min | TA sign-off. |

## Activities

### Activity A: Traceability audit
Sample at least three high-priority requirements and one quality requirement. Verify credible backward traceability and meaningful forward links to scenarios/models/acceptance or validation evidence.

### Activity B: Orphans
Identify at least three possible orphan/coverage problems, or explicitly justify why a sampled category is well covered.

### Activity C: Change-request intake
After CR-INSTR-01 is released, do not immediately edit the baseline. List unclear terms, new assumptions, questions for the change authority, directly affected goals/requirements, and likely second-order areas to investigate.

## Lab checkpoint / deliverable
Commit `labs/lab10/change-intake.md` containing checkpoint/tag confirmation, sampled trace chains, orphan findings, CR ambiguities/questions, and an initial impact boundary. Baseline edits belong to the later change-analysis process, not this intake step.

## TA sign-off
TA verifies the checkpoint first, then releases/authorizes the change request. Teams that change the baseline before preserving the checkpoint risk both project and lab consequences.

## General lab rule
Lab activities are designed to be completed primarily during the scheduled hour. Unless the TA states otherwise, the concise checkpoint artifact should be committed/submitted by 6:00 PM on the lab day. The lab grade is separate from the semester-project grade even when the artifact later becomes project evidence.