# Lab 10 Summary (Quick Prep)

Project: Public Transit Lost and Found System (Group 11)  
Course: EECS 4312 (Software Requirements Engineering), Fall 2026  
Date: November 19, 2026

---

## 1) What was done for Baseline v2.1 and sprint2-feedback.md

Before Lab 10, the team prepared a formal pre-change checkpoint so the baseline could be frozen before any instructor-issued change request. The Git tag `requirements-baseline-v2.1-prechange` was created on branch `main`, targeting commit `5728de0`, and was set before the 4:00 PM checkpoint requirement.

The purpose of this checkpoint was to preserve a stable baseline state so the team could prove that no requirement edits were made in response to CR-INSTR-01 before the official intake process. The baseline remained frozen at 37 selected requirements and 2 deferred functional requirements (FR-010 and FR-011), with no premature modifications to scenarios or models.

The file `doc/sprint3/sprint2-feedback.md` documents how Sprint 2 marking feedback was addressed. It records eight feedback dispositions, including the major clarifications that are most relevant for Sprint 3:

- The team separated baseline membership from release scheduling and clarified that the accepted baseline includes more requirements than the first operational release scope.
- The team clarified that the 90-day retention value is currently a policy assumption, not a confirmed statutory duration directly specified by MFIPPA.
- The team clarified that contact-permission constraints apply not only to notifications but also to clarification outreach behavior.
- The team distinguished true dependency-cycle resolutions from general policy decisions.

Together, the pre-change tag and the Sprint 2 feedback response provide continuity evidence for Sprint 3 and support Lab 10's checkpoint discipline requirement.

---

## 2) What to bring for "Bring the current traceability matrix/graph and validation evidence"

For Lab 10, this instruction means you should be ready to show the actual source artifacts that demonstrate traceability and validation, not only a short statement saying they exist.

In practice, bring these materials open and ready:

- The current traceability matrix document from Sprint 2 (`doc/sprint2/traceability.md`) so the TA can inspect requirement-to-artifact links.
- The dependency and relationship view (`doc/sprint2/dependencies.md`) and relevant models from Sprint 1/Sprint 2, which together function as the graph-style traceability support.
- The validation-linked references used in your audit narrative, including requirements-based test references and acceptance/fit criteria references.

In the current Lab 10 intake draft, these are already referenced in Activity A through explicit acceptance-criterion and validation-test links for FR-001, FR-003, FR-014, and QR-003. During lab, the expectation is that you can navigate those references live, explain each trace chain, and defend why the links are meaningful.

---

## 3) Change-intake summary by section

### Section 1: Pre-Change Checkpoint Confirmation

This section confirms that the baseline was frozen before change intake. It identifies the checkpoint tag, commit target, timing, and scope status. It also states that no baseline content was altered in anticipation of the incoming change request. This protects process integrity and satisfies the "no premature edits" rule.

### Section 2: Activity A - Traceability Audit

This section samples three high-priority functional requirements and one quality requirement and demonstrates complete trace chains from source evidence and stakeholder intent through scenarios, models, acceptance/fit criteria, validation tests, and issue tracking.

The sampled requirements include core custody intake behavior, ownership-decision recording behavior, dispute-lock release behavior, and authorization/privacy control behavior. The write-up uses requirement statements directly and explains how each requirement is operationalized and validated across artifacts.

### Section 3: Activity B - Orphan and Coverage Audit

This section identifies and explains three important coverage-risk areas:

- A boundary gap where police liaison activity is represented administratively but not integrated through a direct system interface.
- A consent-constraint linkage gap that was clarified through Sprint 2 feedback corrections.
- A quality-versus-function semantics gap where a ranking-performance target may require additional functional specification detail.

This section is valuable because it does not pretend the traceability is perfect; it uses traceability to reveal meaningful risk and justify corrective direction.

### Section 4: Activity C - Change-Request Intake Placeholder

This section is intentionally not pre-filled because CR-INSTR-01 must be captured after release. It establishes the correct structure to complete in lab: verbatim change capture, ambiguity identification, assumption logging, clarification questions, and an initial impact boundary.

The key method rule is preserved here: analyze and bound impact first, and do not edit baseline requirements during intake.

### Section 5: TA Verification and Sign-Off

This final section is the in-lab control checkpoint where TA verification, timestamp, and authorization state are recorded. It closes the intake record and confirms whether the team is authorized to proceed into formal change impact analysis.

---

## Final quick takeaway

Lab 10 is not about implementing a solution. It is about proving requirements control discipline before change: freeze baseline, show traceability and validation evidence, identify coverage risks, and intake the instructor change analytically before editing the baseline.
