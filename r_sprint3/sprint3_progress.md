# Sprint 3 Progress Tracker: Group 11

Due: Sunday November 29, 2026, 11:59 PM. Evaluated against Handout Sections 1 to 16 and the Sprint 3 rubric. State: `main` at `be747d9` (asxter, Nov 29, 3:51 PM), plus two pushed branches that are not merged yet: `sprint3-phase-a` at `5e1ca83` and `sprint3-change-v3` at `6f1d496`.

Legend: [x] completed / ready · [~] substantial draft with open gaps · [ ] missing / not started

> CR-INSTR-01 is [Issue #44](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/44), published by the instructor on Nov 24 at 6:12 PM: "Emergency custody transfer while the receiving depot is offline". It is a product change. The earlier reading in this tracker and in Lab 11 (a process-only change, taken from the email about the Lab 10 checkpoint) is withdrawn.
>
> Markers assess `main` at the deadline. Work on the two branches counts only after its pull request merges.

## 1. File status (Handout Section 15)

| Required file | Rubric section (marks) | Status | Notes |
|---|---|---|---|
| sprint2-feedback.md | 1.1 (3) | [x] | Rewritten on `sprint3-phase-a`. Corrects the three false "baseline changed" claims and the six-requirement list (QR-012 and QR-014, not QR-010 and QR-013). FB-02, FB-04 and FB-06 promise edits in v3.0, so v3.0 must contain them. |
| sprint3-plan.md | 1.2 (3) | [x] | On `sprint3-phase-a`. Starts from Issue #44; records the missed Issue as a risk. |
| inspection-report.md | 2.1 (5) | [~] | Strong (Anirudh). Still saved as `inspection - report.md`, so links to `inspection-report.md` are broken. Rename. |
| defect-log.md (Handout §3.4) | 2.3, 2.4 (9) | [~] | 12 defects, all dispositions final. No links yet from rows to Issues or to the v3.0 change. |
| peer-inspection-received.md | 2.2 (4) | [~] | Complete. Follow-ups land in v3.0. |
| validation/validation-plan.md | 3.1 (4) | [~] | Done (Anirudh) but in `doc/sprint3/`, not `validation/`. Add the team member behind each simulated role. |
| validation/validation-evidence.md | 3.2, 3.4 (10) | [~] | Done (Anirudh). Wrong folder (its own links assume `validation/`). Add activity dates. |
| validation/requirements-tests.md | 3.3 (4) | [~] | Done by Anirudh (`be747d9`) as `doc/sprint3/requirements-test.md`: RT-001 to RT-010 with every Handout §5 field and a table showing the effect of validation on the baseline. Statuses: 8 Ready, RT-009 Needs Clarification, RT-010 Cannot Yet Be Tested. Open points: wrong folder and name; numbering differs from Lab 10; RT-007 (QR-013) is Ready although no frozen-corpus rankings exist; nothing tests Issue #44 yet. |
| validation/regression-validation.md | 5.5 (3) | [ ] | Missing. Must cover the Issue #44 change and the V&V corrections. |
| traceability.md (doc/sprint3) | 4.1, 4.2, 4.3 (16) | [ ] | Missing. Sprint 2 matrix is the base. |
| change/instructor-change-request.md | 5.1 (4) | [x] | On `sprint3-change-v3`. Copies Issue #44 unchanged (checked byte for byte), then 12 ambiguous terms, 6 clarification questions, 8 provisional interpretations, assumptions, impact boundary, change-control record, and the superseded email reading. No duplicate Issue, as #44 instructs. |
| change/impact-analysis.md | 5.2, 5.4 (13) | [ ] | Missing. Must analyse Issue #44. Lab 11 analysed the wrong scope and only helps with the V&V-correction part. |
| change/change-propagation.[puml + svg] | 5.3 (4) | [ ] | Missing. |
| requirements-baseline-v3.md | 6.1 (6) | [ ] | Missing. Written after the impact analysis. |
| baseline-change-summary.md | 6.1 | [ ] | Missing. |
| retrospective.md | 7.1 (2) | [ ] | Missing. The missed Issue #44 is the obvious indirect-impact surprise and process lesson. |
| ai-use.md | 7.2 (2) | [ ] | Missing. Disclose AI use for Labs 10 and 11, this tracker, the plan, the feedback rewrite and the CR record. |
| models (errata or updates) | 6.3 | [ ] | DEF-009, DEF-011 and the V-01 and V-03 annotations, plus whatever Issue #44 needs (likely an in-transit state in the staff-handling model and a transfer batch in the domain model). |
| GitHub | 6.2 | [~] | Tags v2.0 and v2.1-prechange exist. Both branches pushed; no pull requests yet. Issue #44 has no labels. The repo has no `change:instructor` or `defect:` labels yet. |

## 2. Marks breakdown and current standing

* Total raw marks: 100 (scaled to 6% of course grade).
* Estimated now on `main`: about 31 / 100. After both branches merge: about 40. The remaining 60 depend on the impact analysis, traceability, Baseline v3.0 and regression validation landing tonight.

| Rubric item | Max | Est. after merge | What full marks needs |
|---|---|---|---|
| 1.1 v2.0 preserved, feedback response | 3 | 3 | Holds only if v3.0 contains the FB-02, FB-04 and FB-06 edits. |
| 1.2 Sprint 3 plan | 3 | 3 | Done. |
| 2.1 Internal inspection | 5 | 4 | Rename the file. |
| 2.2 Peer inspection | 4 | 3 | Peer decisions visibly landing in v3.0. |
| 2.3 Defect identification | 5 | 5 | Done. |
| 2.4 Disposition and correction | 4 | 3 | Corrections applied in v3.0; each defect row linked to its Issue or commit. |
| 3.1 Validation plan | 4 | 3 | Move into `validation/`; name participants. |
| 3.2 Validation evidence | 8 | 7 | Move into `validation/`; add dates. |
| 3.3 Requirements-based tests | 4 | 3 | Move and rename; reconsider RT-007's status; add tests for Issue #44. |
| 3.4 Effect of validation on baseline | 2 | 1 | The tests file already separates confirmed from proposed changes; v3.0 must apply the proposed ones. |
| 4.1 to 4.3 Traceability, coverage, orphans | 16 | 0 | Full chain for Must requirements; 8 indicators with denominators; orphan analysis. |
| 5.1 Change capture | 4 | 4 | Done. Posting the clarification questions on #44 strengthens it. |
| 5.2 Direct and indirect impact | 8 | 0 | Issue #44 through goals, FR/QR, assumptions, data, interfaces, scenarios, models, acceptance criteria and tests. |
| 5.3 Propagation representation | 4 | 0 | PlantUML source and SVG export, with reasons on the links. |
| 5.4 Alternatives and recommendation | 5 | 0 | Two credible responses, a justified choice, decisions needing clarification. |
| 5.5 Regression plan | 3 | 0 | Scope derived from the impact analysis. |
| 6.1 Baseline v3.0 and history | 6 | 0 | Stable IDs, retired IDs kept, change summary with all Handout §10.2 fields. |
| 6.2 GitHub change control | 4 | 1 | Defect Issues; links from #44 to affected requirement Issues; two reviewed PRs; `v3.0` tag. |
| 6.3 Cross-artifact consistency | 2 | 0 | See §5. |
| 7.1 to 7.3 Retrospective, AI use, coherence | 6 | 0 | Retrospective items in Handout §14; AI disclosure; consistent IDs and links. |

## 3. CR-INSTR-01 (Issue #44) and the remaining work

### What Issue #44 asks for

* Scenario: an intake depot is evacuated and its items are moved while the receiving depot cannot access the system. Departure is not evidence of receipt.
* Conditions: (1) record authorized departure with items, last confirmed custodian, intended destination, actor and time, and keep in-transit separate from received; (2) an unconfirmed transfer must not make the destination ready for pickup or allow release there; (3) after service returns, an authorized receiver reconciles receipt, missing items or a destination change without rewriting history; (4) duplicate or conflicting receipt reports get an explicit, accountable outcome, and existing identity, dispute and release restrictions still apply.
* Open on purpose: who is responsible during an unconfirmed transfer; what happens to pickup appointments and queued notices; what minimum evidence can be captured offline and who resolves contradictions. Propose and justify, or ask; do not invent authoritative answers.
* Required response and status:

| # | Required step | Status |
|---|---|---|
| 1 | Preserve the checkpoint; copy the request unchanged into the CR record; link Issue #44; no duplicate Issue | Done on `sprint3-change-v3` |
| 2 | Ambiguous terms, questions and provisional interpretations before revising the baseline | Done in the CR record; questions drafted for a comment on #44 (`r_sprint3/issue-44-comment-draft.md`), not posted |
| 3 | Direct and indirect impact through goals, FR/QR, assumptions, interfaces and data, scenarios, models, acceptance criteria and tests, with a propagation model | Not started (Zuhaib, Sufyan) |
| 4 | Two credible responses compared; justified choice; decisions needing clarification | Not started (Zuhaib) |
| 5 | Separate peer-reviewed PR; stable IDs and history; traceability; regression validation; then `requirements-baseline-v3.0` | Not started (Zain, Zuhaib, Sufyan) |

### Work remaining in priority order

1. Impact analysis of Issue #44 (13 marks, and it gates v3.0 and regression). Two credible responses to compare: (A) extend the existing custody requirements (SR-004, FR-007, QR-011) with in-transit, reconciliation and discrepancy rules; (B) add a separate emergency-transfer capability with new IDs (batch manifest, offline capture) and leave SR-004 for routine handovers. Use the CR record's provisional interpretations P-1 to P-8 as the starting policy.
2. Propagation model (4 marks): PlantUML from CR-INSTR-01 through goals, requirements, models, acceptance criteria and tests.
3. traceability.md (16 marks).
4. File moves and renames, so links work after merge.
5. Baseline v3.0 and the change summary, after step 1.
6. Regression validation, with new tests for Issue #44 (from RT-011).
7. Open both PRs, review, merge Phase A first, then the change PR, then tag `requirements-baseline-v3.0`. Everything must be on `main` before 11:59 PM.
8. Retrospective and AI-use record.

### v3.0 revision set (input to the impact analysis and the baseline)

The Issue #44 rows are proposals that the impact analysis must confirm or change.

| Source | Requirement / artifact | v3.0 action |
|---|---|---|
| Issue #44 condition 1 | SR-004, FR-007, domain model, staff-handling state machine, UC-02 | Batch departure with authorizer, last confirmed custodian, intended destination, actor and time; In Transit kept separate from received. |
| Issue #44 condition 2 | SR-003, BR-002, FR-013, FR-012, QR-012 | No ready-for-pickup status and no release at the destination while unconfirmed; queued Ready for Pickup notices suppressed or replaced. |
| Issue #44 condition 3 | SR-004, QR-001, FR-009 | Reconciliation after service returns (received, missing, redirected), appended rather than rewritten; missing items go to a named owner. |
| Issue #44 condition 4 | QR-011, FR-014 pattern | An identical repeat has no second effect; a conflict opens a discrepancy that blocks release until a reasoned resolution. |
| Issue #44 open questions | P-1 to P-8 in the CR record | Kept labelled as provisional in v3.0 unless the instructor answers. |
| Issue #44 tests | New RT-011 onward | In-transit release block, reconciliation with a missing item, conflicting receipts. |
| DEF-001 | BR-001, AC2-BR-001 | Independent search for report and item after linking. |
| DEF-002, V-02, peer 3 | SR-003, FR-015, AC2-SR-003 | Claimant sees what to provide and an approved reply route; the prompt does not reveal the private detail. |
| DEF-003, V-04, peer 5 | FR-014, FR-015 | Split FR-014's acceptance into release block and timeliness; one shared business-calendar rule, values Needs Clarification. |
| DEF-005, V-01 | FR-001, G-12 | Frontline walkthrough; resume by existing tag. |
| DEF-006, peer 1 | FR-002, D-12 | Staff selection creates the association. |
| V-04 cases 1 and 2 | FR-012, QR-012, QR-014 | History shows delivery unknown, then the retry suppressed. |
| V-04 case 8 | QR-004 | Process material within 24 hours of a hold ending after its deadline; the 90 days stay Needs Clarification (DEF-004). |
| DEF-009, V-03 | Sprint 1 state machines | Errata (UC-04 means UC-03); dispute exit relabelled; transfer state shows the last confirmed custodian. Combine with the Issue #44 model change. |
| DEF-011, V-01 | Prototype screen 5, activity diagram, storyboard | Request more information / Pending Clarification; storyboard fixes. |
| DEF-004, DEF-007 | QR-004, BR-002 | Needs Clarification; record as open (RT-009, RT-010). |
| DEF-010, DEF-012 | FR-010, FR-011 models | Deferred with courier and payment. |
| DEF-008 | FR-002, QR-013 | Confirmed; present FR-002 with FIT2-QR-013. |
| FB-02, FB-04, FB-06 | Counts, QR-004 note, QR-014 activation | The edits the feedback file promises. |

## 4. Four-person workload division and assigned responsibilities

Anirudh has written Section 2, the validation plan and evidence, and the tests, so his remaining load stays light. The propagation model moves from Zuhaib to Sufyan, because Zuhaib's impact analysis is now the real Issue #44 analysis. Proposed times for today: Stage 2 by 8:00 PM, Stage 3 by 10:30 PM, merge and tag by 11:30 PM.

Everyone: push to the two branches, not to `main`. On the GitHub website, choose the branch in the branch menu before "Add file", then "Upload files". Phase A files go to `sprint3-phase-a`; change files go to `sprint3-change-v3`.

### Member 1: Mohammad Zain Al Syed (eszain)
* [x] sprint3-plan.md and sprint2-feedback.md (`sprint3-phase-a`).
* [x] change/instructor-change-request.md (`sprint3-change-v3`). No new Issue: #44 is the record.
* [ ] Post the clarification questions on Issue #44 (`r_sprint3/issue-44-comment-draft.md`). After the impact analysis, comment again listing the affected requirement Issues.
* [ ] Open both pull requests now and request reviews (Zuhaib for Phase A, Sufyan for the change PR).
* [ ] requirements-baseline-v3.md and baseline-change-summary.md (Stage 3, after the impact analysis), including the FB-02, FB-04 and FB-06 edits, plus the v3.0 rows in traceability.md once Phase A has merged.
* [ ] After the Phase A PR merges, merge `main` into `sprint3-change-v3` so the change PR shows only change files. (`main` was already merged into `sprint3-phase-a` at `a0a06c7` to bring in requirements-test.md.)
* [ ] Merge, tag `requirements-baseline-v3.0`, retrospective, final consistency pass.

### Member 2: Muhammad Sufyan (abdullah998020-gif)
* [ ] traceability.md (Rubric 4.1 to 4.3, 16 marks), Stage 2, on `sprint3-phase-a`. Must requirements through AC2/FIT2, RT, validation activity, defect and Issue; 8 coverage indicators with denominators; orphan analysis from the inspection goal trace and Lab 10 findings.
* [ ] change/change-propagation.puml and .svg (Rubric 5.3, 4 marks), Stage 2, on `sprint3-change-v3`. Start from the CR record's impact boundary. `plantuml.jar` is in `4312_assignments/a2/`.
* [ ] ai-use.md (Rubric 7.2), Stage 3.
* Reviews: the change PR; requirements-tests.md.

### Member 3: Anirudh Sundar (asxter), reduced load
* [x] Inspection, defect log, peer decisions, validation plan and evidence, RT-001 to RT-010.
* [ ] On `sprint3-phase-a`: rename `inspection - report.md` to `inspection-report.md`; move `validation-plan.md`, `validation-evidence.md` and `requirements-test.md` into `doc/sprint3/validation/`, renaming the last to `requirements-tests.md`. Add dates and participants to the validation files. Consider marking RT-007 Cannot Yet Be Tested until frozen-corpus rankings exist.
* [ ] One Issue per Major defect (DEF-001 to 007, 010, 011), linked from the defect log.

### Member 4: Zuhaib Khan (zuuhaaib)
* [ ] change/impact-analysis.md (Rubric 5.2, 5.4, 13 marks), Stage 2, on `sprint3-change-v3`. Analyse Issue #44 first, then the V&V corrections. Cover all 12 categories in Handout §9.3, compare responses A and B from §3, and list the decisions needing the instructor's clarification (CQ-1 to CQ-6).
* [ ] validation/regression-validation.md (Rubric 5.5, 3 marks), Stage 3, after v3.0: rerun RT-002, RT-004, RT-005 and RT-006; add RT-011 onward for Issue #44; recheck the hubs FR-003, BR-002, FR-013, QR-001, QR-003, QR-011; recheck conflicts C-02 and C-04.
* Review: the Phase A PR.

## 5. Cross-artifact consistency checklist

* CR-INSTR-01 means Issue #44 everywhere. The email quote appears only as history in CR record §8. Lab 11 stays as a lab record; Sprint 3 documents must not cite its process-only reading.
* File locations: `inspection-report.md`; `validation/validation-plan.md`; `validation/validation-evidence.md`; `validation/requirements-tests.md`. The plan, feedback and CR record already link to these paths.
* RT IDs: use the numbering in Anirudh's tests file (RT-001 to RT-010). Lab 10 used different meanings for RT-001, RT-003, RT-006 and RT-008; leave Lab 10 as history and do not cite its RT IDs in Sprint 3 documents. New tests start at RT-011.
* Feedback promises: FB-02 (three counts in v3.0 §1), FB-04 (QR-004 assumption label and hold-release rule), FB-06 (QR-014 activation rule and the FR-012 acceptance example) must all appear in v3.0.
* Checkpoint: `requirements-baseline-v2.1-prechange` on `5728de0`, verified in Issue #44. Do not move it.
* PR discipline: no more direct uploads to `main`.
* Validation versus defects: cite validation findings as V-0x in the change summary (the tests file already does this).
* Requirement counts: 37 selected, 39 with deferred, 31 first release, restated in v3.0 with the delta. New requirements for Issue #44, if any, take new IDs.
* Stable IDs: no renumbering; new dependency links from D-51.
* UC references: UC-03 is ownership verification everywhere (DEF-009).

## 6. Sprint 3 deliverables checklist (Handout Section 16)

* [x] Baseline v2.0 was preserved (`requirements-baseline-v2.0` tag)
* [~] Sprint 2 feedback was dispositioned (rewritten on `sprint3-phase-a`; needs merge)
* [~] Sprint 3 plan assigns substantive RE work to all members (on `sprint3-phase-a`; needs merge)
* [x] Internal inspection was completed
* [x] Cross-team peer inspection was completed
* [x] Significant defects are logged and dispositioned (corrections pending in v3.0)
* [x] At least three validation methods were used (four)
* [x] Validation includes important functional and quality requirements
* [x] At least eight requirements-based tests were derived (RT-001 to RT-010; wrong folder and name)
* [ ] Traceability was expanded to validation/test evidence
* [ ] Coverage/orphan analysis was performed
* [x] A pre-change checkpoint was tagged/preserved (`requirements-baseline-v2.1-prechange`, verified in Issue #44)
* [~] The instructor change request was captured without rewriting it (Issue #44 copied unchanged on `sprint3-change-v3`; needs merge)
* [ ] Direct and indirect impact were analyzed before changing the baseline
* [ ] At least two response alternatives were compared
* [ ] A change-propagation representation was produced
* [ ] Baseline v3.0 preserves requirement history
* [ ] Regression validation was performed after the change
* [ ] GitHub Issues/PRs/links make the evolution reconstructable
* [ ] AI use, if any, was disclosed and verified
* [ ] The Sprint 3 retrospective was completed
* [ ] The final Baseline v3.0 tag/checkpoint exists
