# Lab 11: Change Impact, Alternatives and Regression Validation

Project: Public Transit Lost and Found System (Group 11)  
Course: EECS 4312, Fall 2026  
Date: November 26, 2026  
Team Members: Mohammad Zain Al Syed, Muhammad Sufyan, Anirudh Sundar, Zuhaib Khan  
Deliverable: labs/lab11/change-impact-regression.md

## 1. CR-INSTR-01 as received

> It refers to freezing a github checkpoint so they can revise the requirements (based on Mondays lecture). It is specified in the sprint 3 requirements (attached).

This is a process change: keep `requirements-baseline-v2.1-prechange` frozen, then revise through the Sprint 3 sequence to Baseline v3.0. It names no product behaviour. We assume (unconfirmed, ask the TA) that no product requirement is mandated. Candidate revisions below come from our own open items: the QR-004 90-day assumption (FB-04) and the FR-002 and FR-009 gaps (Lab 10 findings 3 and 1).

## 2. Activity A: Impact matrix

| Item | Direct or indirect | Impact | Reasoning |
| :--- | :--- | :--- | :--- |
| v2.1-prechange tag and v2.0 text | Direct | No change with rationale | Every v3.0 difference is measured against them. Revisions go in a new v3 file. |
| 39 baseline IDs and counts (37 / 39 / 31) | Direct | Revalidate | Each ID must be kept, modified, split or retired with a replacement link. FB-02 already caught one count mismatch. |
| Change summary, traceability.md, dependencies.md | Direct | Modify | One row per change. New links start at D-51. |
| GitHub CR issue and PR | Direct | Add | Linked to the affected issues, separate from Phase A. |
| QR-004 retention (90 days) | Indirect | Investigate | An unconfirmed team assumption and the likeliest revision. Conflicts with QR-001 (D-45). |
| QR-001 audit, QR-003 access | Indirect | Revalidate | Constrain 10 and 13 requirements. A retention or role change shifts both. |
| FR-003 ownership decision | Indirect | Revalidate | The hub. FR-014, BR-002, FR-005, FR-012, FR-015 require it, and FR-013, FR-010, FR-009, FR-011 follow through them. |
| FR-002 and QR-013 | Indirect | Investigate | No synonym handling is specified, and the 18-of-20 target is untested. |
| FR-009 and G-15 | Indirect | Investigate | Police handover relies on paper receipts. STK-08 has no interface. |
| FR-012, FR-015, QR-014 | Indirect | Revalidate | QR-014 binds both (FB-06). |
| FR-010, FR-011 (deferred) | Indirect | No change with rationale | Deferred together over the unresolved payment dependency. |
| UC-01 to UC-03, goal, domain and dependency models | Indirect | Revalidate | Added or retired IDs must appear in the models and scenarios, mainly UC-03. |
| AC2-* criteria, RT-001/003/006/008 | Indirect | Revalidate | Written against v2.1 wording. A reworded requirement can pass the old test while testing the wrong thing. |

## 3. Activity B: Propagation

D marks a direct link, S a second-order one. Chains 1 and 2 are conditional: they show where a revision would travel, and we have not decided to change QR-004 or FR-003.

```text
Chain 1: CR-INSTR-01 (D) -> QR-004 revision (D) -> QR-001 (S, D-45) -> FR-003 / FR-013 audit actions (S) -> UC-03 closed claim (S) -> retention test (S)
Chain 2: CR-INSTR-01 (D) -> FR-003 revision (D) -> FR-014 (S, D-14) -> BR-002 (S, D-16) -> FR-013 (S, D-17) -> QR-011 (S) -> AC2-FR-014 -> RT-006 (S)
Chain 3: CR-INSTR-01 (D) -> frozen tag (D) -> v3 baseline (D) -> change summary (D) -> traceability.md (S) -> regression-validation.md (S)
```

Trace links that must change:

* QR-004 to QR-001 (D-45): recorded as a conflict only. Add the resolution once the revision settles what an audit record keeps after deletion.
* FR-002 to QR-013: no link covers synonym handling. If added, give it a new ID with a D-51+ link.
* Retired or split IDs: only QR-002, CON-001 and CON-002 have successor links today. Every new retirement needs one.

## 4. Activity C: Alternatives

| Aspect | A: Evidence-triggered revision | B: Full baseline re-read |
| :--- | :--- | :--- |
| Idea | Revise only items with a recorded reason (QR-004, FR-002, FR-009). All other IDs carry over. | Re-confirm all 39 requirements against goals and quality scenarios. |
| Goals and value | Keeps G-14, G-22 and G-42 stable for the people relying on them. | Reopens negotiated conflicts C-01 to C-04 with no new evidence. |
| Scope and deadline | Small. Fits November 29. | Large. Competes with regression for the same three days. |
| Uncertainty | An unnoticed defect outside the list survives. | More new text means more untested statements. |
| Validation burden | Rerun tests on affected links. | Rerun everything and recheck all 117 links. |

Chosen: A, plus a read-only check of the four hubs (FR-003, QR-001, QR-003, QR-011) even if untouched. The hubs carry most propagation, so this covers most of B's benefit cheaply. The accepted risk is a defect outside the candidate list. If the TA releases a product-level bulletin, we revise that scope the same way and rerun the matrix.

## 5. Activity D: Regression checklist

| # | Recheck | Traces to | Failure would show |
| :--- | :--- | :--- | :--- |
| R1 | RT-001 duplicate-tag rejection | FR-001 | The item identity rule changed. Seven requirements depend on it. |
| R2 | RT-003 release blocked when Pending or Rejected | FR-003, BR-002 | A revised decision state let an unapproved claim reach release. |
| R3 | RT-006 two claimants, one phone | FR-014, FR-013, QR-011 | The dispute gate weakened. |
| R4 | RT-008 public payload scan, 24-case role matrix | QR-003, SR-005 | Private data leaked through a public response. |
| R5 | Retention clock test plus audit-content check | QR-004, QR-001, QR-016 | Data kept past the rule, or a disposal record that copies the removed data. |
| R6 | Consent matrix: none, granted, withdrawn, address change | QR-014, FR-012, FR-015 | A claimant contacted through a channel they declined. |
| R7 | ID and count reconciliation, 37 / 39 / 31 | All IDs | An ID vanished without a retirement record. |
| R8 | Trace links D-15, D-16, D-28, D-45 and all D-51+ | FR-003, BR-002, FR-014, QR-004 | A stale link, which would make the next impact analysis wrong. |

Test and criterion IDs are as cited in the Lab 10 intake.

## 6. TA sign-off

* Indirect effect challenged: ____________________
* Alternative challenged: ____________________
* TA name / initials: ____________________
