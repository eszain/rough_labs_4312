# Sprint 2 Feedback Response

Project: Public Transit Lost and Found System (Group 11)  
Course: EECS 4312, Fall 2026  
Document: doc/sprint3/sprint2-feedback.md  
Input: Official Sprint 2 Grading Feedback ([11_sprint2_marking.md](../../feedback/11_sprint2_marking.md))  
Date: November 19, 2026  

This document records our initial response to the eight priority corrections and section notes from the Sprint 2 marking assessment. Because we are at the start of Sprint 3, this record notes the immediate clarifications made to our baseline definitions and outlines the actions we plan to take during Sprint 3.

---

## 1. Summary of Feedback Responses

| ID | Topic | Grading Reference | Action Planned or Taken | Baseline Change |
| :--- | :--- | :--- | :--- | :--- |
| FB-01 | PR review diff and scope | Section 8.3, Priority 1 | PR #43 remains in history as evidence. For Sprint 3, we plan to stage all baseline, quality, and decision file edits on feature branches so pull requests show full file diffs and receive team reviews before merging. | No |
| FB-02 | Release scope and requirement counts | Section 5.3, 8.1, Priority 2 | Reconciled counts across documents. Baseline v2.0 contains 39 total requirements: 37 selected and 2 deferred (FR-010, FR-011). The first operational release contains 31 active requirements, with 6 items scheduled for later releases. We plan to keep this distinction consistent across Sprint 3. | Yes |
| FB-03 | Dependency decisions vs cycle counts | Section 7.2, Priority 3 | Noted that DD-01 and DD-02 resolved two actual circular dependencies, while DD-03, DD-04, and DD-05 represent dependency policy decisions. We plan to separate policy choices from cycle resolutions in our Sprint 3 documentation. | No |
| FB-04 | Legal basis for 90-day retention | Section 4.3, Priority 4 | Clarified that the 90-day retention window in QR-004 is a provisional team operational assumption rather than a statutory rule from MFIPPA. We plan to track this duration as an open policy uncertainty in our validation plan. | Yes |
| FB-05 | Piloting quantitative fit criteria | Section 4.2, 4.3, Priority 5 | We plan to prioritize QR-008, QR-010, QR-013, and QR-015 in our Sprint 3 validation work. During Phase A, we plan to derive test cases in requirements-tests.md and run pilot evaluations for candidate ranking and rate limiting. | No |
| FB-06 | QR-014 scope and conditional constraints | Section 4.1, Priority 6 | Clarified that QR-014 (contact permission) is a mandatory constraint for FR-012 (notifications) and FR-015 (clarification outreach) whenever automated contact channels are enabled. We plan to test this constraint during Phase A validation. | Yes |
| FB-07 | Separation of simulated decisions | Section 6.2, Priority 7 | Maintained explicit simulation labels on internal role-play negotiation records (ND-01 to ND-05). We plan to categorize operational policy parameters as requiring formal transit management approval before deployment. | No |
| FB-08 | GitHub state synchronization | Section 8.3, Priority 8 | Reconciled existing issues (#2 through #42) with v2.0 baseline titles. For Sprint 3, we plan to update GitHub issues, labels, and project boards incrementally as requirements evolve. | No |

---

## 2. Detailed Feedback Dispositions

### FB-01: Pull Request Review Process and Diff Scope
* Feedback received: PR #43 contained only github-sprint2-setup.md in its diff because other files were committed directly to main before the PR was created. Approvals were submitted with minimal review time and no inline discussion. Future baseline modifications must be visible in the PR diff and reviewed prior to merge.
* Action taken: PR #43 is preserved intact as historical evidence. As we start Sprint 3, our plan is to create feature branches for all document revisions, including baselines, quality requirements, traceability, and decisions. Pull requests will contain the full diff of all modified Markdown files, and we plan to require at least one substantive teammate review before merging into main.
* Affected artifacts: Repository workflow, future pull requests.
* Changes baseline: No.
* Evidence and links: [PR #43](https://github.com/EECS4312F26/eecs4312-project-group-11/pull/43), [Sprint 2 Marking Section 8.3](../../feedback/11_sprint2_marking.md).
* Unresolved aspects: None. This process rule applies to all Sprint 3 pull requests.

### FB-02: Reconciling Release Scope and Requirement Counts
* Feedback received: PR #43 stated 20 Must, 15 Should, 2 Could, and 2 Won't. This conflicted with prioritization.md, which classified 23 Must, 2 conditional Must, 11 Should, 1 Could, and 2 Won't. In addition, baseline-change-summary.md referred to all 37 selected requirements as first-release scope, whereas prioritization.md established an operational release increment of 31 items.
* Action taken: We reconciled the counting definitions across our documents. Baseline v2.0 contains 39 total requirements:
  - 37 selected baseline requirements: 2 business, 6 stakeholder, 14 functional, and 15 quality requirements.
  - 2 deferred functional requirements: FR-010 (courier dispatch) and FR-011 (payment gate), which remain in the baseline catalog but are deferred from the first release.
  - Initial operational release increment: 31 requirements (23 Must and 8 Should). Six selected baseline requirements (FR-006 urgent alerts, FR-008 processing guidance, FR-012 claim notifications, QR-008 portal availability, QR-010 response latency, and QR-013 candidate ranking usefulness) belong to the accepted product specification, but are scheduled for phase 2 operational deployment.
  - For Sprint 3, we plan to keep this distinction between baseline membership (37 items) and first-release operational scope (31 items) consistent across all new deliverables.
* Affected artifacts: [requirements-baseline-v2.md](../sprint2/requirements-baseline-v2.md), [prioritization.md](../sprint2/prioritization.md), [baseline-change-summary.md](../sprint2/baseline-change-summary.md).
* Changes baseline: Yes. Clarified baseline membership versus release scheduling in Section 1 of the requirements baseline.
* Evidence and links: [prioritization.md Section 2.2](../sprint2/prioritization.md#22-requirement-by-requirement-classification), [requirements-baseline-v2.md Section 1](../sprint2/requirements-baseline-v2.md#1-scope-and-metadata).
* Unresolved aspects: None. The counts are now reconciled.

### FB-03: Dependency Decisions vs Cycle Counts
* Feedback received: The PR description claimed that DD-01 through DD-05 resolved five dependency cycles. The dependency ledger in dependencies.md shows only two actual cycles, while DD-03, DD-04, and DD-05 are dependency policy choices.
* Action taken: We clarified the distinction in our documentation. The two actual circular dependencies are:
  - Cycle 1: Status lookup (SR-003) and claim review states (FR-003, FR-014), resolved by DD-01 through state decoupling.
  - Cycle 2: Courier dispatch (FR-010) and payment settlement (FR-011), resolved by DD-02 through the release gate rule.
  - Decisions DD-03, DD-04, and DD-05 represent dependency policy choices rather than cycle resolutions.
  - For Sprint 3, we plan to separate structural cycle breaks from policy decisions in our dependency registers.
* Affected artifacts: [dependencies.md](../sprint2/dependencies.md), [decisions.md](../sprint2/decisions.md).
* Changes baseline: No.
* Evidence and links: [dependencies.md Section 4](../sprint2/dependencies.md#4-structural-links), [decisions.md Section 2](../sprint2/decisions.md#2-dependency-decisions).
* Unresolved aspects: None.

### FB-04: Legal Basis for 90-Day Retention in QR-004
* Feedback received: Citing MFIPPA does not establish that a 90-day post-closure retention period is statutory. The 90-day limit is an unconfirmed team assumption.
* Action taken: We updated our notes on QR-004 to state that 90 calendar days is a team operational hypothesis aimed at balancing claimant inquiry windows against data minimization principles. MFIPPA requires reasonable retention rules, but the specific 90-day figure is not written in the statute. For Sprint 3, we plan to carry this 90-day window as an explicit policy uncertainty in our validation plan until official transit records schedules can be reviewed.
* Affected artifacts: [quality-requirements.md](../sprint2/quality-requirements.md), [requirements-baseline-v2.md](../sprint2/requirements-baseline-v2.md).
* Changes baseline: Yes. Clarified QR-004 uncertainty and rationale notes.
* Evidence and links: [quality-requirements.md Section 5.3](../sprint2/quality-requirements.md#qr-004--policy-based-personal-data-retention), Issue [#32](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/32).
* Unresolved aspects: Formal legal confirmation remains outside course resources. The 90-day figure is logged as an ongoing operational uncertainty for Sprint 3.

### FB-05: Piloting and Validating Quantitative Fit Criteria
* Feedback received: Fit criteria for availability (QR-008), latency (QR-010), ranking accuracy (QR-013), and rate limiting (QR-015) rely on analytical targets rather than measured performance.
* Action taken: As we start Sprint 3, we plan to designate these four requirements as primary targets in our Phase A validation work. Specifically, we plan to:
  - Formulate test cases in validation/requirements-tests.md for candidate ranking (QR-013) using a test fixture of 20 complete and 20 incomplete reports against a 100-item inventory database.
  - Derive rate limit verification procedures for QR-015 to test the 5-failure threshold in 15 minutes, while verifying that legitimate users on shared transit network addresses are not blocked.
  - Record the outcomes and any threshold adjustments in validation/validation-evidence.md.
* Affected artifacts: validation/validation-plan.md, validation/requirements-tests.md.
* Changes baseline: No.
* Evidence and links: [quality-requirements.md](../sprint2/quality-requirements.md), Issues [#23](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/23), [#36](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/36), [#39](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/39), [#41](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/41).
* Unresolved aspects: Full production load testing requires live infrastructure. Phase A validation plans to focus on test fixture evaluations and simulated concurrent requests.

### FB-06: Status and Binding of QR-014 (Optional-Contact Permission)
* Feedback received: Clarify whether QR-014 is inactive or conditional, and whether it constrains the clarification follow-up workflow in FR-015.
* Action taken: We clarified that QR-014 is an active, mandatory constraint whenever optional automated notifications (FR-012) or electronic clarification communications (FR-015) are enabled. If a user declines or withdraws contact permission for a given channel, the system cannot send automated messages through that channel. In those cases, clarification outreach must occur through approved alternative channels or direct in-person contact, and status tracking remains accessible through protected lookup (SR-003). In Sprint 3 Phase A, we plan to include this channel-permission check in our validation test suite.
* Affected artifacts: [requirements-baseline-v2.md](../sprint2/requirements-baseline-v2.md), [quality-requirements.md](../sprint2/quality-requirements.md), [dependencies.md](../sprint2/dependencies.md).
* Changes baseline: Yes. Added explicit constraint notes between QR-014 and FR-015.
* Evidence and links: [requirements-baseline-v2.md Section 2.4](../sprint2/requirements-baseline-v2.md#24-quality-requirements), Issue [#40](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/40).
* Unresolved aspects: None.

### FB-07: Separation of Simulated Team Decisions from Real Stakeholder Validation
* Feedback received: Negotiation records (ND-01 through ND-05) reflect internal student role-play simulations. The project needs to keep internal compromises distinct from decisions validated by actual transit authorities.
* Action taken: We confirmed that all negotiation documentation explicitly identifies participants as student team members adopting simulated roles. For Sprint 3, we plan to document policy parameters, such as in-person identification standards (FR-013) and supervisor resolution deadlines (FR-014), as operational policies that require formal administrative approval from transit operations before real deployment.
* Affected artifacts: [negotiation.md](../sprint2/negotiation.md), validation/validation-plan.md.
* Changes baseline: No.
* Evidence and links: [negotiation.md Section 1](../sprint2/negotiation.md#1-participants-and-format), [decisions.md Section 1](../sprint2/decisions.md#1-negotiation-decisions).
* Unresolved aspects: Real external stakeholders remain unavailable under course bounds. Phase A validation activities will continue to carry explicit simulation labels.

### FB-08: GitHub State Synchronization
* Feedback received: GitHub Issues and project boards must be maintained concurrently with document revisions rather than updated in batch at the end of the sprint.
* Action taken: We checked that all 40 active issues (#2 through #42) have correct titles and priority tags corresponding to Baseline v2.0. For Sprint 3, we plan to update GitHub issues, labels, and project boards incrementally as requirements are modified during Phase A and Phase B, avoiding end-of-sprint administration backlogs.
* Affected artifacts: GitHub Issues repository.
* Changes baseline: No.
* Evidence and links: [GitHub Issues Repository](https://github.com/EECS4312F26/eecs4312-project-group-11/issues).
* Unresolved aspects: Ongoing team discipline during Sprint 3 execution.
