# Sprint 3 Progress Tracker: Group 11

Due: Sunday November 29, 2026, 11:59 PM. Evaluated against Handout Sections 1 to 16 and the Sprint 3 rubric.

State at the last check: `main` at `be747d9` (nothing merged yet); `sprint3-phase-a` at `a467c8b` (Anirudh's renames and moves, 6:15 PM); `sprint3-change-v3` at `195c587` (Zuhaib's impact analysis, 6:26 PM). No pull requests are open yet.

Legend: [x] completed / ready · [~] substantial draft with open gaps · [ ] missing / not started

> CR-INSTR-01 is [Issue #44](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/44): "Emergency custody transfer while the receiving depot is offline". The clarification questions are recorded in the CR record and were not posted, because no answer could arrive before the deadline.
>
> Markers assess `main` at the deadline. Work on the two branches counts only after its pull request merges.

## 1. File status (Handout Section 15)

| Required file | Rubric section (marks) | Status | Notes |
|---|---|---|---|
| sprint2-feedback.md | 1.1 (3) | [x] | On `sprint3-phase-a`. Promises v3.0 edits for FB-02, FB-04 and FB-06. FB-02's counts are now 40 selected and 34 first release (impact analysis §4). |
| sprint3-plan.md | 1.2 (3) | [x] | On `sprint3-phase-a`. |
| inspection-report.md | 2.1 (5) | [x] | Renamed correctly by Anirudh (`a467c8b`). |
| defect-log.md (Handout §3.4) | 2.3, 2.4 (9) | [~] | All dispositions final. No links yet to defect Issues or to the v3.0 change. |
| peer-inspection-received.md | 2.2 (4) | [~] | Complete. Follow-ups land in v3.0. |
| validation/validation-plan.md | 3.1 (4) | [~] | Moved, but into `doc/sprint3/Validation/` with a capital V. All links expect `validation/`. Participants still not named. |
| validation/validation-evidence.md | 3.2, 3.4 (10) | [~] | Same folder-case problem. Activity dates still missing. |
| validation/requirements-tests.md | 3.3 (4) | [~] | Moved as `Validation/requirements-test.md`. Links expect `validation/requirements-tests.md`. RT-007 is Ready although no frozen-corpus rankings exist. |
| validation/regression-validation.md | 5.5 (3) | [ ] | Zuhaib, after v3.0. Impact analysis §6.6 already lists the scope (RT-011 to RT-014, reruns of RT-002, RT-004, RT-005, RT-006, and more). |
| traceability.md (doc/sprint3) | 4.1, 4.2, 4.3 (16) | [ ] | Sufyan. Nothing pushed yet. |
| change/instructor-change-request.md | 5.1 (4) | [x] | On `sprint3-change-v3`. |
| change/impact-analysis.md | 5.2, 5.4 (13) | [x] | Zuhaib (`195c587`). Strong: every §9.1 and §9.3 category, indirect paths through D-links, responses A, B and C compared, recommends B with reasons, decisions needing clarification, regression scope, and §7 for the V&V corrections. Spot-checked: FR-017 to FR-022 are taken in Sprint 1 evidence, G-16 is free, UC-02 Exception 7a exists. |
| change/change-propagation.[puml + svg] | 5.3 (4) | [ ] | Sufyan. The impact analysis already links to both files. |
| requirements-baseline-v3.md | 6.1 (6) | [ ] | Zain. Unblocked: impact analysis §6.2 and §7 list every change. |
| baseline-change-summary.md | 6.1 | [ ] | Zain. Unblocked. |
| models and scenarios | 6.3 (2) | [ ] | From impact analysis §2 and §4: staff-handling state machine (In Transit, Received, Missing, Redirected), domain model (transfer batch), goal model (G-16), UC-02 emergency-transfer flow with three exceptions, UC-03 custody precondition, plus the DEF-009 and DEF-011 errata. Proposed owner: Zuhaib, who is free until v3.0 exists. |
| retrospective.md | 7.1 (2) | [ ] | Zain, at the end. |
| ai-use.md | 7.2 (2) | [ ] | Sufyan. |
| GitHub | 6.2 (4) | [~] | Tags v2.0 and v2.1-prechange exist. Branches pushed; no PRs; no defect Issues; no `change:` or `defect:` labels. Old PRs #1 and #30 from earlier sprints are still open (harmless). |

## 2. Marks breakdown and current standing

* Total raw marks: 100 (scaled to 6% of course grade).
* Estimated now on `main`: about 31. If both branches merged as they stand: about 56. The rest depends on traceability, the propagation model, Baseline v3.0, regression validation, models, the retrospective and the AI record.

| Rubric item | Max | Est. after merge | What full marks needs |
|---|---|---|---|
| 1.1 Feedback response | 3 | 3 | v3.0 must contain the FB-02, FB-04 and FB-06 edits. |
| 1.2 Sprint 3 plan | 3 | 3 | Done. |
| 2.1 Internal inspection | 5 | 5 | Done (renamed). |
| 2.2 Peer inspection | 4 | 3 | Peer decisions visibly landing in v3.0. |
| 2.3 Defect identification | 5 | 5 | Done. |
| 2.4 Disposition and correction | 4 | 3 | Corrections applied in v3.0; defect rows linked to Issues or commits. |
| 3.1 Validation plan | 4 | 3 | Folder case fixed; participants named. |
| 3.2 Validation evidence | 8 | 7 | Folder case fixed; dates added. |
| 3.3 Requirements-based tests | 4 | 3 | Folder and name fixed; RT-007 status reconsidered; RT-011 to RT-014 added for Issue #44. |
| 3.4 Effect of validation on baseline | 2 | 1 | v3.0 applies the proposed changes. |
| 4.1 to 4.3 Traceability, coverage, orphans | 16 | 0 | Sufyan's file. |
| 5.1 Change capture | 4 | 4 | Done. |
| 5.2 Direct and indirect impact | 8 | 7 | Done; the propagation model completes it. |
| 5.3 Propagation representation | 4 | 0 | Sufyan's PlantUML and SVG. |
| 5.4 Alternatives and recommendation | 5 | 5 | Done. |
| 5.5 Regression plan | 3 | 3 | Impact analysis §6.6; regression-validation.md records the results. |
| 6.1 Baseline v3.0 and history | 6 | 0 | Zain's v3.0 and change summary. |
| 6.2 GitHub change control | 4 | 1 | Two reviewed PRs; change PR description referencing #44 and the affected requirement Issues; defect Issues; `v3.0` tag. |
| 6.3 Cross-artifact consistency | 2 | 0 | Models, scenarios, traceability and tests consistent with v3.0. |
| 7.1 to 7.3 Retrospective, AI use, coherence | 6 | 0 | Retrospective items in Handout §14; AI disclosure; working links. |

## 3. Issue #44 and the remaining work

### Required team response (from Issue #44)

| # | Required step | Status |
|---|---|---|
| 1 | Preserve the checkpoint; copy the request unchanged; link Issue #44; no duplicate Issue | Done |
| 2 | Ambiguous terms, questions and provisional interpretations before revising the baseline | Done; questions recorded, not posted |
| 3 | Direct and indirect impact with a propagation model | Impact analysis done; propagation model missing (Sufyan) |
| 4 | Two credible responses compared; justified choice; decisions needing clarification | Done: Response B recommended |
| 5 | Separate peer-reviewed PR; stable IDs and history; traceability; regression validation; then `requirements-baseline-v3.0` | In progress |

### Work remaining in priority order

1. Fix the folder case on `sprint3-phase-a`: `Validation/` to `validation/`, and `requirements-test.md` to `requirements-tests.md`. This fixes 9 links in 3 files, and it must happen before Zuhaib creates `validation/regression-validation.md` on the other branch. Otherwise `main` gets two folders that differ only in case, which breaks Windows checkouts.
2. Open both pull requests as drafts, so the reviews and the PR trail start now.
3. Baseline v3.0 and the change summary (Zain), following impact analysis §6.2 and §7. Edit SR-003, FR-014, FR-001 and the state machine once each, combining the Issue #44 change with the overlapping corrections.
4. traceability.md and the propagation model (Sufyan).
5. Models and scenarios update (Zuhaib, now).
6. After v3.0: regression-validation.md (Zuhaib), with RT-011 to RT-014 and the reruns in impact analysis §6.6; the v3.0 rows in traceability.md.
7. Merge `sprint3-phase-a`, merge `main` into `sprint3-change-v3`, merge the change PR, tag `requirements-baseline-v3.0`. Everything on `main` before 11:59 PM.
8. Retrospective (Zain) and AI-use record (Sufyan).

### v3.0 changes (authoritative list: impact analysis §6.2 and §7)

* Added: FR-023 Emergency departure record; FR-024 Post-restoration receipt reconciliation; FR-025 Custody-discrepancy resolution. All conditional Must, in the first release.
* Modified statements: FR-013 (custody confirmed at the releasing location); SR-003 (In Transit shown as delayed with a next action, combined with DEF-002).
* Modified acceptance or fit criteria: BR-002, FR-007, QR-011, QR-001, QR-012, QR-016; QR-003 role matrix gains departure authorizer, authorized receiver and discrepancy resolver; UC-02 Exception 7a gets an emergency exemption.
* Unchanged: SR-004 (routine handovers). Retired: none.
* Goals and links: G-16 added under G-10; D-51 to D-56 added.
* Counts: 37 to 40 selected, 31 to 34 first release, 39 to 42 including deferred.
* V&V corrections, as listed in impact analysis §7: DEF-001, DEF-002, DEF-003, DEF-005, DEF-006, V-04 cases 1 and 2, V-04 case 8, DEF-009, DEF-011; open items DEF-004 and DEF-007; deferred DEF-010 and DEF-012; DEF-008 confirmed; FB-02, FB-04, FB-06.

## 4. Four-person workload division and assigned responsibilities

Everyone pushes to the two branches, not to `main`. On the GitHub website, choose the branch in the top-left menu first. Phase A files go to `sprint3-phase-a`; everything about the change goes to `sprint3-change-v3`. Proposed times: Stage 2 by 8:00 PM, Stage 3 by 10:30 PM, merge and tag by 11:30 PM.

### Member 1: Mohammad Zain Al Syed (eszain)
* [x] sprint3-plan.md and sprint2-feedback.md (`sprint3-phase-a`).
* [x] change/instructor-change-request.md (`sprint3-change-v3`); questions recorded, not posted.
* [ ] Fix the `Validation/` folder case and the tests file name on `sprint3-phase-a`.
* [ ] Open both pull requests as drafts. Reviewers: Zuhaib for Phase A, Sufyan for the change PR. The change PR description references Issue #44 and each affected requirement Issue.
* [ ] requirements-baseline-v3.md and baseline-change-summary.md on `sprint3-change-v3`, now.
* [ ] After Phase A merges: merge `main` into `sprint3-change-v3`; add the v3.0 rows to traceability.md.
* [ ] Merge, tag `requirements-baseline-v3.0`, retrospective, final consistency pass.

### Member 2: Muhammad Sufyan (abdullah998020-gif)
* [ ] traceability.md on `sprint3-phase-a` (Rubric 4.1 to 4.3, 16 marks): Must requirements through AC2/FIT2, RT, validation activity, defect and Issue; 8 coverage indicators with denominators; orphan analysis from the inspection's goal trace and the Lab 10 findings.
* [ ] change/change-propagation.puml and .svg on `sprint3-change-v3` (Rubric 5.3, 4 marks). Base it on impact analysis §2, §3 and §6.3; the analysis already links to both files.
* [ ] ai-use.md.
* Nothing pushed yet. Check in with him first.

### Member 3: Anirudh Sundar (asxter), reduced load
* [x] Inspection, defect log, peer decisions, validation plan and evidence, RT-001 to RT-010, renames and moves.
* [ ] Optional: one Issue per Major defect, linked from the defect log; dates and participants in the validation files; reconsider RT-007's status.

### Member 4: Zuhaib Khan (zuuhaaib)
* [x] change/impact-analysis.md.
* [ ] Now: models and scenarios update on `sprint3-change-v3`, following impact analysis §2 and §4. Suggested: an emergency-transfer state model in PlantUML and SVG (In Transit, Received, Missing, Redirected, discrepancy), the transfer batch in the domain model, G-16, the UC-02 emergency flow and the UC-03 custody precondition, with the DEF-009 and DEF-011 errata.
* [ ] After v3.0: validation/regression-validation.md with RT-011 to RT-014 and the reruns listed in impact analysis §6.6.

## 5. Cross-artifact consistency checklist

* Folder and file names: `doc/sprint3/validation/` in lowercase, and `requirements-tests.md`. All current links use these.
* CR-INSTR-01 means Issue #44 everywhere; the email appears only as history in CR record §8.
* New requirement IDs are FR-023 to FR-025 (FR-017 to FR-022 are taken in Sprint 1 evidence). New goal G-16. New links D-51 to D-56. New tests from RT-011.
* Counts in v3.0 §1: 40 selected, 42 including deferred, 34 first release. These replace the FB-02 counts.
* Provisional policies P-1 to P-8 stay labelled provisional wherever FR-023 to FR-025 use them.
* RT IDs follow Anirudh's tests file; do not cite Lab 10's RT IDs in Sprint 3 documents.
* Feedback promises (FB-02, FB-04, FB-06) appear in v3.0.
* Checkpoint `requirements-baseline-v2.1-prechange` on `5728de0` is never moved.
* No more direct uploads to `main`.
* UC-03 is ownership verification everywhere (DEF-009).

## 6. Sprint 3 deliverables checklist (Handout Section 16)

* [x] Baseline v2.0 was preserved (`requirements-baseline-v2.0` tag)
* [~] Sprint 2 feedback was dispositioned (on `sprint3-phase-a`; needs merge)
* [~] Sprint 3 plan assigns substantive RE work to all members (on `sprint3-phase-a`; needs merge)
* [x] Internal inspection was completed
* [x] Cross-team peer inspection was completed
* [x] Significant defects are logged and dispositioned (corrections pending in v3.0)
* [x] At least three validation methods were used (four)
* [x] Validation includes important functional and quality requirements
* [x] At least eight requirements-based tests were derived (RT-001 to RT-010; folder case and name to fix)
* [ ] Traceability was expanded to validation/test evidence
* [ ] Coverage/orphan analysis was performed
* [x] A pre-change checkpoint was tagged/preserved (verified in Issue #44)
* [~] The instructor change request was captured without rewriting it (on `sprint3-change-v3`; needs merge)
* [~] Direct and indirect impact were analyzed before changing the baseline (impact analysis on `sprint3-change-v3`; needs merge)
* [~] At least two response alternatives were compared (impact analysis §5; needs merge)
* [ ] A change-propagation representation was produced
* [ ] Baseline v3.0 preserves requirement history
* [ ] Regression validation was performed after the change
* [ ] GitHub Issues/PRs/links make the evolution reconstructable
* [ ] AI use, if any, was disclosed and verified
* [ ] The Sprint 3 retrospective was completed
* [ ] The final Baseline v3.0 tag/checkpoint exists
