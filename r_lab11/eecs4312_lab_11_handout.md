# EECS4312: Software Requirements Engineering

## Lab 11: Change Impact, Alternatives & Regression Validation

**York University – Fall 2026**

* **Date:** Thursday, November 26, 2026 (4:00–5:00 PM)
* **Project Connection:** Sprint 3 due Sunday, November 29, 2026
* **Lab Grading:** 10 raw marks, scaled to nominal 1%

## Learning Objectives

* Distinguish direct from indirect change effects.
* Compare plausible requirements-level responses before selecting one.
* Plan regression validation for changed and neighboring requirements.

## Before the Lab

* Bring `CR-INSTR-01`, your initial impact analysis, dependency relationships, and relevant tests/validation evidence.

## In-Lab Schedule

| Time | Activity |
| ----- | ----- |
| **0–15 min** | Direct/indirect impact matrix. |
| **15–28 min** | Change-propagation graph or chain. |
| **28–40 min** | Compare at least two plausible response alternatives. |
| **40–52 min** | Regression-validation plan and affected trace links. |
| **52–60 min** | TA challenge/sign-off. |

## Activities

### Activity A – Impact Matrix

Consider effects on goals, stakeholder requirements, functional requirements, quality requirements, assumptions, constraints, data/interfaces, scenarios, models, acceptance criteria, tests, priorities, and dependencies.

### Activity B – Propagation

Build at least one chain such as:

$$
\text{CR} \rightarrow \text{goal} \rightarrow \text{FR} \rightarrow \text{QR} \rightarrow \text{scenario} \rightarrow \text{acceptance criterion/test}
$$

Identify which links are direct and which are second-order.

### Activity C – Alternatives

Compare at least two credible responses to the change request. Evaluate stakeholder value, goals, quality trade-offs, scope, dependencies, uncertainty, and validation burden.

### Activity D – Regression Validation

Identify at least four previously valid items that must be rechecked after the change and explain why.

## Lab Checkpoint / Deliverable

Commit `labs/lab11/change-impact-regression.md` with:

* The impact matrix
* Propagation chain/graph
* Two alternatives
* Chosen response with rationale
* Regression-validation checklist

### TA Sign-off

TA challenges one indirect effect and one alternative to ensure the analysis is not merely a restatement of the change request.

## General Lab Rule

Lab activities are designed to be completed primarily during the scheduled hour. Unless the TA states otherwise, the concise checkpoint artifact should be committed/submitted by **6:00 PM** on the lab day.

The lab grade is separate from the semester-project grade even when the artifact later becomes project evidence.