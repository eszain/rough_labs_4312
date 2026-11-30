# Sprint 3 Progress Tracker: Group 11

Due tonight, Sunday November 29, 2026, 11:59 PM. Updated 8:00 PM.

## 0. Read this first (everyone)

Markers grade `main`, and nothing is merged into `main` yet. All remaining work goes through two pull requests:

| Pull request | Branch | What goes there | Reviewer |
|---|---|---|---|
| [#45 Phase A](https://github.com/EECS4312F26/eecs4312-project-group-11/pull/45) | `sprint3-phase-a` | Plan, feedback response, inspection and validation files, traceability | Zuhaib |
| [#46 Change response](https://github.com/EECS4312F26/eecs4312-project-group-11/pull/46) | `sprint3-change-v3` | CR-INSTR-01 record, impact analysis, Baseline v3.0, change summary, propagation model, models, regression validation, retrospective, AI-use record | Sufyan |

Rules:

1. Push only to the branch named in your task, never to `main`. On the GitHub website, pick the branch in the top-left branch menu first, then use "Add file" (Upload files or Create new file) and choose "Commit directly to the `<branch>` branch".
2. To create a file in a new folder on the website, type the full path in the file name box, for example `doc/sprint3/models/README.md`.
3. The validation folder is lowercase: `doc/sprint3/validation/`.
4. Never write "fixes #N", "closes #N" or "resolves #N" in a commit message. When the PR merges, GitHub would close that Issue, including the instructor's Issue #44.
5. Post in the group chat after every push.

CR-INSTR-01 is the instructor's [Issue #44](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/44): "Emergency custody transfer while the receiving depot is offline". Our recorded questions, provisional answers P-1 to P-8 and ambiguities are in `doc/sprint3/change/instructor-change-request.md`.

Already done, so don't redo: inspection report, defect log, peer inspection, validation plan and evidence, requirements tests RT-001 to RT-010 (Anirudh); impact analysis (Zuhaib); plan, feedback response, CR record, Baseline v3.0, change summary, folder fix, both PRs (Zain).

## 1. What each person does next

### Sufyan (abdullah998020-gif)

Task 1, by 9:30 PM: `doc/sprint3/traceability.md` on branch `sprint3-phase-a` (16 marks, the largest open item).
* Start from the Sprint 2 matrix (`doc/sprint2/traceability.md`) and extend it for every Must requirement (23 at v2.1). Columns: requirement, source or evidence, stakeholder or goal, scenario or use case, model, AC2/FIT2 criterion, validation activity (V-01 to V-04), requirements-based test (RT-001 to RT-010), defect (DEF-xxx), GitHub Issue.
* Inputs: `validation/requirements-tests.md` (each RT lists its linked requirements), `validation/validation-evidence.md` (what V-01 to V-04 covered), `defect-log.md`.
* Coverage, Handout §6.2: report all 8 indicators with numerator and denominator, and say what you excluded and why. Do not shrink a denominator to improve a percentage. The indicators are: % of accepted requirements with a source; % of high-priority FRs with acceptance criteria; % of important QRs with measurable fit criteria; % of high-priority requirements with validation evidence or a test; % of high-priority requirements linked to a goal; number of unresolved orphans; number of goals with no operationalized requirement; number of broken or questionable links found.
* Orphans and gaps, Handout §6.3: use the goal-trace table at the end of `inspection-report.md` (G-12, G-14, G-23, G-42 and G-43 are partial), the Lab 10 findings (G-15 police handover, QR-014 to FR-015, FR-002 to QR-013), DEF-009 (UC-04 used where UC-03 is meant), and requirements with no test at all (for example QR-008, QR-010 and QR-015). Gaps you find and explain earn marks; a perfect-looking matrix does not.
* Zain adds the v3.0 rows (FR-023 to FR-025 and the changed requirements) after #45 merges, so trace the v2.1 baseline.

Task 2, by 10:00 PM: `doc/sprint3/change/change-propagation.puml` and `change-propagation.svg` on branch `sprint3-change-v3` (4 marks). Use exactly these names, because the impact analysis already links to them.
* Draw how CR-INSTR-01 spreads: conditions C1 to C4, then the directly affected items (SR-004, FR-007, FR-013, SR-003, BR-002, QR-011, QR-001, QR-003 and the new FR-023 to FR-025), then the indirect ones (FR-012, QR-012, FR-014, QR-016, QR-004, FR-001 and others in impact analysis §3), then scenarios and models (UC-02, UC-03, staff-handling state machine), then acceptance criteria and tests (RT-002, RT-004, RT-005, RT-006, RT-011 to RT-014).
* Label each arrow with its reason or dependency ID (D-16, D-18, D-23, D-26, D-51 to D-56). Source: impact analysis §2, §3, §6.3 and §6.6.
* Export the SVG by pasting the source at plantuml.com or with the VS Code PlantUML extension.

Task 3, around 10:45 PM: review PR #46 once the regression file is in. Comment inline on specific lines of `requirements-baseline-v3.md` and `baseline-change-summary.md`, then approve.

`ai-use.md` has moved to Zain. Send Zain one line about any AI you used.

### Zuhaib (zuuhaaib)

Task 1, by 9:30 PM: models and scenarios in `doc/sprint3/models/` on branch `sprint3-change-v3`.
* `emergency-transfer-state.puml` and `.svg`: states In Transit, Received, Missing, Redirected and Custody Discrepancy, with the transitions and guards from FR-023 to FR-025 (authorized receiver records receipt; conflicting report opens a discrepancy; Claims Supervisor records a reasoned resolution).
* `README.md` listing the other model and scenario changes from your impact analysis §2 and §4:
  * domain model: a transfer batch (manifest) linking many items to one departure;
  * goal G-16 under G-10, beside G-13;
  * UC-02: the emergency-transfer flow, its missing, redirected and conflicting-receipt exceptions, and the emergency exemption for Exception 7a;
  * UC-03: the custody-confirmed precondition and the in-transit exception;
  * errata, with the historical diagrams kept as they are: DEF-009 (UC-04 means UC-03 in both Sprint 1 state machines; the dispute exit reads "Authorized supervisor records reasoned resolution"), DEF-011 (prototype screen 5 offers Approve, Reject and Request more information; the activity diagram gets a Pending Clarification branch), and the V-01 storyboard fixes (scenarios 1, 2, 4 and 6).

Task 2, by 10:30 PM: `doc/sprint3/validation/regression-validation.md` on branch `sprint3-change-v3` (lowercase folder).
* Cover every check in your impact analysis §6.6 and every check in the last column of `baseline-change-summary.md`. For each: what you rechecked, against which v3.0 text, the result (Passed, Failed or Needs Clarification) and the evidence.
* Define the new tests RT-011 to RT-014 with the Handout §5 fields. Rerun RT-002, RT-003, RT-004, RT-005, RT-006, RT-008 and RT-009 against v3.0.
* Cover the Handout §10.3 minimum: affected tests, changed quality requirements (QR-001, QR-003, QR-011, QR-012, QR-016), trace links (D-12, D-51 to D-56), scenarios and models, and new contradictions (recheck conflicts C-02 and C-04).
* Post in the chat when done, so Zain can copy the results into the change summary.

Task 3, now: decide whether D-51 is "FR-023 refines SR-004" or "FR-023 requires SR-004". The Sprint 2 ledger defines "refines" as adding no new obligation, and FR-023 adds several. Tell Zain, who updates v3.0 §7; you update impact analysis §6.3 if it changes.

Task 4, around 9:45 PM: review PR #45 once Sufyan's `traceability.md` is in. Comment inline on the plan, the feedback response and traceability, then approve.

### Anirudh (asxter)

Done, thank you. Optional, on branch `sprint3-phase-a`: one GitHub Issue per Major defect (DEF-001 to DEF-007, DEF-010, DEF-011), linked from `defect-log.md`; activity dates and participant names in the validation files; reconsider RT-007's status, since no frozen-corpus rankings exist. Backup reviewer for traceability if the fallback below is needed.

### Zain (eszain)

* [x] `doc/sprint3/retrospective.md` on `sprint3-change-v3` (`f3f72af`).
* [ ] `doc/sprint3/ai-use.md` on `sprint3-change-v3`.
* [ ] Apply Zuhaib's two regression notes to v3.0: record the UC-02 Exception 7a emergency exemption (§6 or the FR-023 row), and reword "until the instructor answers CQ-1 to CQ-6" in §1 and §6 to say the questions were recorded and not posted.
* [ ] Copy the regression results into the change summary's status column now (`regression-validation.md` is in).
* After traceability is in and Zuhaib approves: mark #45 "Ready for review", merge it, merge `main` into `sprint3-change-v3`, then add the v3.0 rows to `traceability.md`.
* After the regression file is in: copy its results into the change summary's status column, apply the D-51 decision, and mark #46 "Ready for review".
* After Sufyan approves: merge #46, tag `requirements-baseline-v3.0`, and check `main` one last time.

## 2. Timeline for tonight

| Time | What | Who |
|---|---|---|
| 9:30 PM | `traceability.md` pushed; models and README pushed | Sufyan; Zuhaib |
| 9:45 PM | Review and approve #45 | Zuhaib |
| 10:00 PM | `change-propagation.puml` and `.svg` pushed | Sufyan |
| 10:15 PM | Merge #45; merge `main` into the change branch; v3.0 trace rows | Zain |
| 10:30 PM | `regression-validation.md` pushed | Zuhaib |
| 10:45 PM | Review and approve #46 | Sufyan |
| 11:30 PM | Merge #46; tag `requirements-baseline-v3.0` | Zain |
| 11:45 PM | Final check of `main` | Zain |

Fallback: if `traceability.md` is not pushed by 10:00 PM, #45 merges without it, Sufyan pushes it to `sprint3-change-v3` instead, and Anirudh reviews it there.

## 3. Status of every deliverable

State at 8:00 PM: `main` at `be747d9`; `sprint3-phase-a` at `41243df`; `sprint3-change-v3` at `2d01f06`. No reviews yet.

| Required file | Rubric section (marks) | Status | Notes |
|---|---|---|---|
| sprint2-feedback.md | 1.1 (3) | [x] | On `sprint3-phase-a`. Its FB-02, FB-04 and FB-06 promises are delivered in Baseline v3.0. |
| sprint3-plan.md | 1.2 (3) | [x] | On `sprint3-phase-a`. |
| inspection-report.md | 2.1 (5) | [x] | Renamed by Anirudh. |
| defect-log.md | 2.3, 2.4 (9) | [~] | Dispositions final; no links yet to defect Issues or v3.0 changes (optional Anirudh task). |
| peer-inspection-received.md | 2.2 (4) | [x] | Peer decisions land in v3.0. |
| validation/validation-plan.md | 3.1 (4) | [x] | Optional: participant names. |
| validation/validation-evidence.md | 3.2, 3.4 (10) | [x] | Optional: activity dates. |
| validation/requirements-tests.md | 3.3 (4) | [~] | RT-001 to RT-010. RT-007's Ready status is debatable; RT-011 to RT-014 come with regression. |
| validation/regression-validation.md | 5.5 (3) | [x] | Zuhaib (`d2c7de2`, 8:22 PM). 43 checks: 33 pass, 0 fail, 1 needs clarification (RT-013 deadline, CQ-4), 1 not run (RT-014, FR-012 deferred), 8 open (6 wait for the models update; 2 are defect-log links and G-16 in the goal model). No new contradiction. |
| traceability.md | 4.1 to 4.3 (16) | [ ] | Sufyan, by 9:30 PM. Nothing pushed yet. |
| change/instructor-change-request.md | 5.1 (4) | [x] | On `sprint3-change-v3`. |
| change/impact-analysis.md | 5.2, 5.4 (13) | [x] | Zuhaib. Recommends Response B. |
| change/change-propagation.[puml + svg] | 5.3 (4) | [ ] | Sufyan, by 10:00 PM. |
| requirements-baseline-v3.md | 6.1 (6) | [x] | Zain (`2d01f06`). 40 selected, 42 total, 34 first release; FR-023 to FR-025 added; 21 requirements marked as changed. |
| baseline-change-summary.md | 6.1 | [x] | Zain (`2d01f06`). Statuses read "Pending" until regression runs. |
| models and scenarios | 6.3 (2) | [ ] | Zuhaib, by 9:30 PM. |
| retrospective.md | 7.1 (2) | [x] | Zain (`f3f72af`). All ten Handout §14 items, using the regression results. |
| ai-use.md | 7.2 (2) | [ ] | Zain, now (moved from Sufyan). |
| GitHub | 6.2 (4) | [~] | Tags v2.0 and v2.1-prechange; draft PRs #45 and #46 with reviewers; #46 references Issue #44 and the 28 affected requirement Issues. Missing: reviews, merges, the v3.0 tag. |

## 4. Marks

* Total raw marks: 100 (6% of the course grade).
* On `main` right now: about 31. If both PRs merged as they stand: about 63. Traceability (16), the propagation model (4), regression (part of 5.5 and 6.1), models (6.3), the retrospective and the AI record (7.x), and the reviews and tag (6.2) make up most of the rest.

| Rubric item | Max | Est. after merge | What full marks needs |
|---|---|---|---|
| 1.1 Feedback response | 3 | 3 | Done. |
| 1.2 Sprint 3 plan | 3 | 3 | Done. |
| 2.1 Internal inspection | 5 | 5 | Done. |
| 2.2 Peer inspection | 4 | 4 | Done. |
| 2.3 Defect identification | 5 | 5 | Done. |
| 2.4 Disposition and correction | 4 | 3 | Defect rows linked to Issues or v3.0 changes. |
| 3.1 Validation plan | 4 | 3 | Participant names. |
| 3.2 Validation evidence | 8 | 7 | Activity dates. |
| 3.3 Requirements-based tests | 4 | 3 | RT-011 to RT-014; RT-007 status. |
| 3.4 Effect of validation on baseline | 2 | 2 | Done. |
| 4.1 to 4.3 Traceability, coverage, orphans | 16 | 0 | Sufyan's file. |
| 5.1 Change capture | 4 | 4 | Done. |
| 5.2 Direct and indirect impact | 8 | 7 | The propagation model completes it. |
| 5.3 Propagation representation | 4 | 0 | Sufyan's PlantUML and SVG. |
| 5.4 Alternatives and recommendation | 5 | 5 | Done. |
| 5.5 Regression plan | 3 | 3 | Done in impact analysis §6.6; the regression file records results. |
| 6.1 Baseline v3.0 and history | 6 | 5 | Regression results in the change summary. |
| 6.2 GitHub change control | 4 | 2 | Inline reviews and approvals before merge; the v3.0 tag. |
| 6.3 Cross-artifact consistency | 2 | 0 | Models, traceability and tests consistent with v3.0. |
| 7.1 to 7.3 Retrospective, AI use, coherence | 6 | 0 | Retrospective, AI record, working links. |

## 5. Issue #44 response and v3.0 changes

| # | Required by Issue #44 | Status |
|---|---|---|
| 1 | Preserve the checkpoint; copy the request unchanged; link Issue #44; no duplicate Issue | Done |
| 2 | Ambiguous terms, questions and provisional interpretations before revising the baseline | Done; questions recorded, not posted |
| 3 | Direct and indirect impact with a propagation model | Impact analysis done; propagation model due 10:00 PM |
| 4 | Two credible responses compared; justified choice; decisions needing clarification | Done: Response B |
| 5 | Separate peer-reviewed PR; stable IDs and history; traceability; regression validation; then `requirements-baseline-v3.0` | In progress tonight |

v3.0 changes (the full list is in impact analysis §6.2 and §7, and in the change summary):

* Added: FR-023 Emergency departure record, FR-024 Post-restoration receipt reconciliation, FR-025 Custody-discrepancy resolution; all conditional Must, in the first release.
* Modified statements: FR-013 (custody confirmed at the releasing location), SR-003 (In Transit shown as delayed, plus the DEF-002 next action), FR-002 (staff selection creates the association), QR-004 (hold-release timing).
* Modified acceptance or fit criteria: BR-001, BR-002, FR-001, FR-007, FR-012, FR-014, FR-015, QR-001, QR-003 (role matrix), QR-011, QR-012, QR-014 (activation note), QR-016.
* Unchanged: SR-004. Retired: none. New: G-16, D-51 to D-56, RT-011 to RT-014. Revised: D-12.
* Counts: 37 to 40 selected, 39 to 42 in total, 31 to 34 in the first release.

## 6. Consistency checklist

* CR-INSTR-01 means Issue #44 everywhere; the earlier email appears only as history in the CR record §8.
* New IDs: FR-023 to FR-025 (FR-017 to FR-022 are taken in Sprint 1 evidence), G-16, D-51 to D-56, RT-011 onward.
* Counts everywhere: 40 selected, 42 total, 34 first release.
* RT IDs follow Anirudh's tests file; do not cite Lab 10's RT IDs.
* Provisional policies P-1 to P-8 stay labelled provisional.
* The folder is `doc/sprint3/validation/` in lowercase.
* The checkpoint tag `requirements-baseline-v2.1-prechange` on `5728de0` is never moved.
* No direct uploads to `main`; no closing keywords in commit messages.
* UC-03 is ownership verification everywhere (DEF-009).

## 7. Sprint 3 deliverables checklist (Handout Section 16)

* [x] Baseline v2.0 was preserved (`requirements-baseline-v2.0` tag)
* [~] Sprint 2 feedback was dispositioned (on `sprint3-phase-a`; needs merge)
* [~] Sprint 3 plan assigns substantive RE work to all members (on `sprint3-phase-a`; needs merge)
* [x] Internal inspection was completed
* [x] Cross-team peer inspection was completed
* [x] Significant defects are logged and dispositioned
* [x] At least three validation methods were used (four)
* [x] Validation includes important functional and quality requirements
* [x] At least eight requirements-based tests were derived (RT-001 to RT-010)
* [ ] Traceability was expanded to validation/test evidence (Sufyan)
* [ ] Coverage/orphan analysis was performed (Sufyan)
* [x] A pre-change checkpoint was tagged/preserved (verified in Issue #44)
* [~] The instructor change request was captured without rewriting it (needs merge)
* [~] Direct and indirect impact were analyzed before changing the baseline (needs merge)
* [~] At least two response alternatives were compared (needs merge)
* [ ] A change-propagation representation was produced (Sufyan)
* [~] Baseline v3.0 preserves requirement history (needs merge)
* [~] Regression validation was performed after the change (Zuhaib, `d2c7de2`; needs merge)
* [ ] GitHub Issues/PRs/links make the evolution reconstructable (reviews, merges)
* [ ] AI use, if any, was disclosed and verified (Zain)
* [~] The Sprint 3 retrospective was completed (Zain, `f3f72af`; needs merge)
* [ ] The final Baseline v3.0 tag/checkpoint exists (Zain)
