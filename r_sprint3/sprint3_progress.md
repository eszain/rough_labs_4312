# Sprint 3 Progress Tracker: Group 11

Due tonight, Sunday November 29, 2026, 11:59 PM. Updated 10:58 PM.

## Final state, 11:48 PM

* #46 merged into `main` at 11:47 PM (`791ef94`), after Muhammad's approval at 11:35 PM with two inline comments. #45 merged at 11:05 PM (`8dcc74b`).
* Annotated tag `requirements-baseline-v3.0` on `791ef94`, pushed. Tags on GitHub: v1.0, v2.0, v2.1-prechange, v3.0.
* `main` holds every Handout §15 file: `doc/sprint3/` (plan, feedback, inspection, defect log, peer inspection, traceability, Baseline v3.0, change summary, retrospective, AI use), `change/` (CR record, impact analysis, propagation model), `validation/` (plan, evidence, tests, regression) and `models/`.
* Estimated score: about 88 / 100. `ai-use.md` stays as is, following the instructor's guidance.
* Do not push to `main` after 11:59 PM.

## Update 11:16 PM: final steps and re-scored rubric

PR #46 is mergeable at `e56cd59`; Muhammad re-reviews it at about 11:20 PM.

### Before Muhammad approves (do now)

* `ai-use.md` has five entries (AI-01 to AI-05). It does not yet disclose AI help with Baseline v3.0, the change summary, the retrospective, the v3.0 traceability rows or the PR texts, and each teammate's own AI use (impact analysis, regression, models, validation, traceability, propagation) should have a line too. Rubric 7.2 gives 0 for undisclosed substantive AI use. Add the missing entries before Muhammad's final approval, so his review covers them.

### After Muhammad approves

| # | Step | Who | By |
|---|---|---|---|
| 1 | Check that his approval is newer than the last commit on #46 | Zain | 11:25 |
| 2 | Mark #46 "Ready for review" and merge it with a merge commit | Zain | 11:30 |
| 3 | Create the annotated tag `requirements-baseline-v3.0` on that merge commit and push it | Zain | 11:32 |
| 4 | Open `main` on GitHub: every Sprint 3 file present, links working, both tags visible | Zain | 11:40 |
| 5 | Stop. Push nothing to `main` after 11:59 PM | Everyone | 11:59 |

### Rubric re-score (assuming #46 merges and the tag exists)

| Rubric item | Max | Est. | Why, and what could lose marks |
|---|---|---|---|
| 1.1 Feedback response, v2.0 preserved | 3 | 3 | Past-tense actions linked to commits; false claims corrected; v2.0 tag intact. |
| 1.2 Sprint 3 plan | 3 | 2 to 3 | Complete, but it says it was consolidated on November 29. |
| 2.1 Internal inspection | 5 | 5 | Roles, three passes, all 39 requirements, models and goals. |
| 2.2 Peer inspection | 4 | 4 | Package, verbatim findings, evaluated decisions that land in v3.0. |
| 2.3 Defect identification | 5 | 5 | 12 project-specific defects across categories. |
| 2.4 Disposition and correction | 4 | 3 | Corrections reach v3.0, models, traceability and tests; defect rows still do not link to Issues or commits. |
| 3.1 Validation plan | 4 | 4 | Four methods, scope, criteria and limitations. |
| 3.2 Validation evidence | 8 | 7 | Analytical, honest about simulation; no activity dates. |
| 3.3 Requirements-based tests | 4 | 3 to 4 | 14 tests with full fields; untestable ones flagged (RT-010, RT-014); RT-007 marked Ready without corpus rankings. |
| 3.4 Effect of validation on baseline | 2 | 2 | Changes cite V-01, V-02 and V-04. |
| 4.1 Traceability structure | 8 | 6 to 7 | Must requirements traced end to end, plus v3.0 rows. |
| 4.2 Coverage metrics | 4 | 3 | All 8 indicators with denominators; mostly 100%, which can look too clean. |
| 4.3 Orphan and gap analysis | 4 | 3 | Real gaps found and explained. |
| 5.1 Change capture | 4 | 4 | Issue #44 copied unchanged, ambiguities, questions, provisional interpretations, no duplicate. |
| 5.2 Direct and indirect impact | 8 | 7 | Every category; indirect paths through D-links. |
| 5.3 Propagation representation | 4 | 4 | PlantUML and SVG, 35 labelled links from the change to tests. |
| 5.4 Alternatives and recommendation | 5 | 5 | Three responses compared; B justified; decisions needing clarification. |
| 5.5 Regression plan | 3 | 3 | Scope follows the impact analysis; 45 checks recorded. |
| 6.1 Baseline v3.0 and history | 6 | 5 to 6 | Stable IDs, history kept, change summary with regression results. |
| 6.2 GitHub change control | 4 | 3 | Two separate PRs, reviews before merge, #44 linked to 28 Issues, v3.0 tag; lost ground from direct uploads to `main` earlier, no defect Issues, Issues for FR-023 to FR-025 not created. |
| 6.3 Cross-artifact consistency | 2 | 1 to 2 | Models, traceability and tests match v3.0; Lab 10 RT numbering differs. |
| 7.1 Retrospective | 2 | 2 | All ten Handout §14 items, analytical. |
| 7.2 AI use and verification | 2 | 0 to 2 | 2 only if the missing AI entries are added before merge. |
| 7.3 Overall coherence | 2 | 1 to 2 | Consistent IDs and working links; a large amount of same-day work. |
| **Total** | **100** | **about 85 to 93** | Point estimate about 88 if `ai-use.md` is completed; about 86 if it is not. |

## Update 11:08 PM

* Done: steps 1 to 7. #45 merged into `main` (`8dcc74b`) after Zuhaib's approval; `main` merged into `sprint3-change-v3` (`2eb9463`); v3.0 fixes and regression results in the change summary (`a0a2abb`); FR-023 to FR-025 added to `traceability.md` (`e56cd59`); #46 description updated.
* Next: step 8. Muhammad re-reviews #46 now. His 10:26 PM approval predates the latest commits and had no inline comments, so he should leave one or two inline comments on `requirements-baseline-v3.md` or `baseline-change-summary.md`, then approve again.
* Then step 9: Zain merges #46 and tags `requirements-baseline-v3.0`, by 11:45 PM at the latest.

## 0. Where we were (10:58 PM)

Markers grade `main`, and nothing is merged into `main` yet. Everything is written; what remains is fixes, approvals, two merges and the tag.

| Pull request | Branch head | Review state | Mergeable |
|---|---|---|---|
| [#45 Phase A](https://github.com/EECS4312F26/eecs4312-project-group-11/pull/45) | `sprint3-phase-a` at `c33c657` | Zuhaib commented (2 inline comments on the plan), not yet approved | Yes (draft) |
| [#46 Change response](https://github.com/EECS4312F26/eecs4312-project-group-11/pull/46) | `sprint3-change-v3` at `4c56791` | Muhammad approved at 10:26 PM, with no inline comments | Yes (draft) |

Rules still apply: push only to the branches, never to `main`; no "fixes #N" or "closes #N" in commit messages.

## 1. Final checklist, in order (about 60 minutes)

| # | Step | Who | By |
|---|---|---|---|
| 1 | Rename `doc/sprint3/traceability .md` (it has a space) to `traceability.md` on `sprint3-phase-a`; the handout path and our links need it | Zain | 11:05 |
| 2 | Fix the two lines in `sprint3-plan.md` that Zuhaib flagged on #45 (lines 39 and 65): the propagation model is Muhammad's, and Zuhaib did the models and scenarios. Reply "fixed" to both comments | Zain | 11:08 |
| 3 | Approve #45 after steps 1 and 2 are pushed, with a short note on what was checked | Zuhaib | 11:12 |
| 4 | Mark #45 "Ready for review", merge it, then merge `main` into `sprint3-change-v3` | Zain | 11:15 |
| 5 | v3.0 fixes from Zuhaib's regression notes: D-51 becomes "FR-023 requires SR-004" (§7, the FR-023 row, the SR-004 note "extended by"); mention the UC-02 Exception 7a emergency exemption; reword "until the instructor answers CQ-1 to CQ-6" in §1 and §6 to "recorded and not posted" | Zain | 11:25 |
| 6 | Change summary: replace "Pending" with the regression results (41 pass, RT-013 Needs Clarification on the deadline, RT-014 not run because FR-012 is deferred), and match the D-51 wording | Zain | 11:30 |
| 7 | Optional if time allows: add FR-023 to FR-025 rows to `traceability.md` | Zain | 11:35 |
| 8 | Re-review #46 after steps 5 and 6: leave one or two inline comments on `requirements-baseline-v3.md` or the change summary, then approve again. The current approval predates these edits and has no inline comments, which is the Sprint 2 problem | Muhammad, or Anirudh if Muhammad is unavailable | 11:40 |
| 9 | Mark #46 "Ready for review", merge it, tag `requirements-baseline-v3.0` on the merge commit, push the tag | Zain | 11:45 |
| 10 | Open `main` on GitHub and check that every Sprint 3 file is there and the links work | Zain | 11:55 |

Fallback: if no approval arrives by 11:45, merge anyway rather than miss the deadline, and say so in the PR description. An unmerged branch is worth nothing to the marker.

## 2. What came in since 8:00 PM

* Zuhaib (`b73917c`, 10:06 PM): models and scenarios in `doc/sprint3/models/` (emergency-transfer state model, domain model v3, G-16 goal model, all PlantUML with real SVG exports, plus a README covering UC-02, UC-03 and the DEF-009 and DEF-011 errata). He set D-51 to "requires" in the impact analysis and reran regression.
* Regression now: 45 checks, 41 pass, 0 fail, 1 Needs Clarification (RT-013 deadline, CQ-4), 1 not run (RT-014, FR-012 deferred), 2 open (D-51 wording in v3.0, and defect-log rows not yet linked to v3.0 changes). No new contradiction. Models and scenarios: 7 of 7 pass.
* Muhammad (10:00 to 10:22 PM): `change/change-propagation.puml` and `.svg` (real export) and `ai-use.md` on `sprint3-change-v3`; `traceability .md` on `sprint3-phase-a` (matrix for Must requirements, Should and deferred summary, all 8 coverage indicators with denominators, orphan and gap analysis). Approved #46.
* Anirudh (10:25 PM): updated `validation/requirements-tests.md`.
* Zuhaib reviewed #45 with two inline comments about ownership lines in the plan.

## 3. Status of every deliverable

| Required file | Rubric (marks) | Status | Notes |
|---|---|---|---|
| sprint2-feedback.md | 1.1 (3) | [x] | #45 |
| sprint3-plan.md | 1.2 (3) | [~] | #45. Two ownership lines to fix (step 2). |
| inspection-report.md | 2.1 (5) | [x] | #45 |
| defect-log.md | 2.3, 2.4 (9) | [~] | On `main`. Rows not linked to v3.0 changes (regression open item). |
| peer-inspection-received.md | 2.2 (4) | [x] | On `main`. |
| validation/validation-plan.md | 3.1 (4) | [x] | #45 |
| validation/validation-evidence.md | 3.2, 3.4 (10) | [x] | #45 |
| validation/requirements-tests.md | 3.3 (4) | [x] | #45; updated by Anirudh at 10:25 PM. |
| validation/regression-validation.md | 5.5 (3) | [x] | #46. 41 of 45 checks pass, none fail. |
| traceability.md | 4.1 to 4.3 (16) | [~] | #45, saved as `traceability .md` (rename, step 1). No FR-023 to FR-025 rows yet (optional step 7). |
| change/instructor-change-request.md | 5.1 (4) | [x] | #46 |
| change/impact-analysis.md | 5.2, 5.4 (13) | [x] | #46; D-51 now "requires". |
| change/change-propagation.puml + .svg | 5.3 (4) | [x] | #46 |
| requirements-baseline-v3.md | 6.1 (6) | [~] | #46. Three small fixes (step 5). |
| baseline-change-summary.md | 6.1 | [~] | #46. Statuses still "Pending" (step 6). |
| models/ (state, domain, goal model, README) | 6.3 (2) | [x] | #46 |
| retrospective.md | 7.1 (2) | [x] | #46 |
| ai-use.md | 7.2 (2) | [x] | #46, written by Muhammad. |
| GitHub | 6.2 (4) | [~] | Two PRs with reviewers; one approval, one comment-only review. Missing: final approvals, merges, the v3.0 tag. |

## 4. Marks

* On `main` right now: about 31 / 100.
* After steps 1 to 10: roughly 85 to 90. The main risks are no merge before 11:59 PM, approvals without inline comments (6.2), and the remaining v3.0 and change-summary fixes (6.1, 6.3).

## 5. Consistency checklist for the last edits

* D-51 reads "FR-023 requires SR-004" everywhere: impact analysis, v3.0 §7, the FR-023 row and the change summary.
* Counts: 40 selected, 42 total, 34 first release.
* Paths: `doc/sprint3/traceability.md` (no space) and `doc/sprint3/validation/` (lowercase).
* CR-INSTR-01 means Issue #44; questions CQ-1 to CQ-6 were recorded and not posted.
* The tag `requirements-baseline-v3.0` goes on the merge commit of #46, after #45.

## 6. Sprint 3 deliverables checklist (Handout Section 16)

* [x] Baseline v2.0 was preserved
* [~] Sprint 2 feedback was dispositioned (needs merge)
* [~] Sprint 3 plan assigns substantive RE work to all members (needs merge)
* [x] Internal inspection was completed
* [x] Cross-team peer inspection was completed
* [x] Significant defects are logged and dispositioned
* [x] At least three validation methods were used
* [x] Validation includes important functional and quality requirements
* [x] At least eight requirements-based tests were derived
* [~] Traceability was expanded to validation/test evidence (needs rename and merge)
* [~] Coverage/orphan analysis was performed (needs merge)
* [x] A pre-change checkpoint was tagged/preserved
* [~] The instructor change request was captured without rewriting it (needs merge)
* [~] Direct and indirect impact were analyzed before changing the baseline (needs merge)
* [~] At least two response alternatives were compared (needs merge)
* [~] A change-propagation representation was produced (needs merge)
* [~] Baseline v3.0 preserves requirement history (needs merge)
* [~] Regression validation was performed after the change (needs merge)
* [~] GitHub Issues/PRs/links make the evolution reconstructable (needs approvals and merges)
* [~] AI use, if any, was disclosed and verified (needs merge)
* [~] The Sprint 3 retrospective was completed (needs merge)
* [ ] The final Baseline v3.0 tag/checkpoint exists
