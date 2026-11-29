# Sprint 3 Progress Tracker: Group 11

Due: Sunday November 29, 2026, 11:59 PM. Evaluated against Handout Sections 1 to 16 and the Sprint 3 rubric as of commit `873e181` (asxter, Nov 28).

Legend: [x] completed / ready · [~] substantial draft with open gaps · [ ] missing / not started

## 1. File status (Handout Section 15)

| Required file | Rubric section (marks) | Status | Notes |
|---|---|---|---|
| sprint2-feedback.md | 1.1 (3) | [~] | Exists (Zain, `5728de0`). Most actions say "we plan to". FB-02, FB-04 and FB-06 say "Changes baseline: Yes", but `5728de0` only added this file, and the `v2.1-prechange` tag has no doc/sprint2 diff from `v2.0`. Those edits never landed. Either land them in v3.0 and link the commit, or change the claim. |
| sprint3-plan.md | 1.2 (3) | [ ] | Missing. Must cover all 11 items in Handout §2. |
| inspection-report.md | 2.1 (5) | [~] | Strong (Anirudh): four roles, three passes, all 39 requirements, 8 models, 23 goals. Saved as `inspection - report.md`, so the defect log's link to `inspection-report.md` is broken. Rename. |
| defect-log.md (Handout §3.4) | 2.3, 2.4 (9) | [~] | 12 project-specific defects, each in its own category (omission, ambiguity, unsupported assumption, model conflict, trace error and others). 7 rows still read "Proposed disposition for team review" (DEF-001, 004, 005, 009, 010, 011, 012). No correction has propagated yet, and no row links to a resulting change or Issue. |
| peer-inspection-received.md | 2.2 (4) | [~] | Package, verbatim feedback and decisions are all there. Follow-ups are not yet applied anywhere. |
| validation/validation-plan.md | 3.1 (4) | [ ] | Missing. |
| validation/validation-evidence.md | 3.2, 3.4 (10) | [ ] | Missing. Largest single block of marks in Phase A. |
| validation/requirements-tests.md | 3.3 (4) | [ ] | Missing. Lab 10 already cites RT-001, RT-003, RT-006 and RT-008 by meaning and links to this file, so those links are broken. |
| validation/regression-validation.md | 5.5 (3) | [ ] | Missing. Lab 11 R1 to R8 is a usable draft. |
| traceability.md (doc/sprint3) | 4.1, 4.2, 4.3 (16) | [ ] | Missing. Sprint 2 matrix (63.7 KB) is the base. |
| change/instructor-change-request.md | 5.1 (4) | [ ] | Missing. The instructor's email reply is quoted in Lab 11. |
| change/impact-analysis.md | 5.2, 5.4 (13) | [ ] | Missing. Lab 11 is a draft, but its revision list (QR-004, FR-002, FR-009) predates the defect log. |
| change/change-propagation.[puml + svg] | 5.3 (4) | [ ] | Missing. Lab 11 chains are text only. |
| requirements-baseline-v3.md | 6.1 (6) | [ ] | Missing. |
| baseline-change-summary.md | 6.1 | [ ] | Missing. |
| retrospective.md | 7.1 (2) | [ ] | Missing. |
| ai-use.md | 7.2 (2) | [ ] | Missing. AI was used for Labs 10 and 11 and for this tracker, so disclose it. |
| models (errata or updates) | 6.3 | [ ] | DEF-009 (UC-04 caption) and DEF-011 (prototype has no Pending Clarification) are accepted but not fixed. |
| Tags | 1.1, 6.2 | [~] | `requirements-baseline-v2.0` and `v2.1-prechange` exist. `v2.1-prechange` is the frozen checkpoint the instructor's reply refers to (see §3). `v3.0` does not exist yet. |

## 2. Marks breakdown and current standing

* Total raw marks: 100 (scaled to 6% of course grade).
* Estimated marks secure now: about 16 / 100. Almost everything secured is Section 2, from Anirudh's inspection work. Lab 10 and Lab 11 content is not marked unless it is moved into doc/sprint3.

| Rubric item | Max | Now (est.) | What full marks needs |
|---|---|---|---|
| 1.1 v2.0 preserved, feedback response | 3 | 1 | Past-tense actions linked to real commits. Fix the three false "baseline changed" claims. |
| 1.2 Sprint 3 plan | 3 | 0 | Plan with all four members, checkpoint date, internal deadlines and risks. |
| 2.1 Internal inspection | 5 | 4 | Rename the file. Note in the plan when the inspection happened. |
| 2.2 Peer inspection | 4 | 3 | Show the five peer decisions landing in v3.0 or as linked Issues. |
| 2.3 Defect identification | 5 | 5 | Done. |
| 2.4 Disposition and correction | 4 | 2 | Final dispositions, corrections applied in v3.0, each row linked to its commit/Issue. |
| 3.1 Validation plan | 4 | 0 | At least 3 methods, scope as in Handout §4.2, criteria and limits. |
| 3.2 Validation evidence | 8 | 0 | Findings that confirm, change or reject requirements. Simulation labelled. |
| 3.3 Requirements-based tests | 4 | 0 | At least 8 RTs with every Handout §5 field. Untestable ones flagged, not hidden. |
| 3.4 Effect of validation on baseline | 2 | 0 | Each validation finding mapped to a v3.0 change or a "confirmed" note. |
| 4.1 Traceability structure | 8 | 0 | Full chain for Must requirements through RT and Issue. |
| 4.2 Coverage metrics | 4 | 0 | All 8 indicators with stated denominators and exclusions. |
| 4.3 Orphan and gap analysis | 4 | 0 | Reuse the inspection's goal trace and the Lab 10 findings. |
| 5.1 Change capture | 4 | 0 | Verbatim email, ambiguities, assumptions, `change:instructor` Issue. |
| 5.2 Direct and indirect impact | 8 | 0 | All 12 categories in Handout §9.3, using D-links and the defect log. |
| 5.3 Propagation representation | 4 | 0 | PlantUML source and SVG export. |
| 5.4 Alternatives and recommendation | 5 | 0 | Two credible alternatives plus what is added, modified or retired. |
| 5.5 Regression plan | 3 | 0 | Scope derived from the impact analysis, not "retest everything". |
| 6.1 Baseline v3.0 and history | 6 | 0 | Stable IDs, retired IDs kept, change summary with all Handout §10.2 fields. |
| 6.2 GitHub change control | 4 | 1 | Defect Issues, CR Issue, two separate reviewed PRs, `v3.0` tag. |
| 6.3 Cross-artifact consistency | 2 | 0 | See §5. |
| 7.1 Retrospective | 2 | 0 | All 10 items in Handout §14. |
| 7.2 AI use | 2 | 0 | Tool, prompts, rejected output, verification. |
| 7.3 Coherence | 2 | 0 | Consistent IDs and working links. |

## 3. Work remaining in priority order

Ordered by marks at stake and by what other work depends on.

1. requirements-tests.md first. Traceability, validation evidence and regression all cite RT IDs. Keep the Lab 10 meanings: RT-001 duplicate tag (FR-001), RT-003 release blocked when Pending or Rejected (FR-003), RT-006 two claimants for one phone (FR-014), RT-008 public payload scan (QR-003).
2. Validation plan and evidence (12 marks). Do not invent pilot results. If the QR-013 ranking pilot or the QR-015 rate-limit test was not run, mark the RT "Cannot Yet Be Tested" and say why. The rubric rewards that.
3. Instructor change request and impact analysis (17 marks). Treat CR-INSTR-01 as the controlled revision of the frozen baseline. The revision set is the accepted defects plus the unlanded Sprint 2 feedback items. Lab 11's QR-004/FR-002/FR-009 list should be replaced with this set.
4. traceability.md (16 marks). Extend the Sprint 2 matrix rather than rebuilding it.
5. Baseline v3.0 and change summary (6 marks plus consistency). Apply only what the impact analysis recommends.
6. Regression validation, retrospective, ai-use, plan, feedback rewrite.
7. GitHub: Issues, labels, the two PRs with real reviews, then tag `requirements-baseline-v3.0` after the merge.

### CR-INSTR-01 and the baseline

The instructor's reply, to be quoted word for word in instructor-change-request.md, impact-analysis.md and Lab 11:

> It refers to freezing a github checkpoint so they can revise the requirements (based on Mondays lecture). It is specified in the sprint 3 requirements (attached).

What this means for the baseline:

* `requirements-baseline-v2.1-prechange` (`5728de0`, Nov 19, before 4:00 PM) is the frozen checkpoint and the "before" state for every Sprint 3 change. Do not move or re-tag it.
* At the freeze, the baseline was v2.0 unchanged plus sprint2-feedback.md. No requirement was edited before the freeze, which is what the reply asks for.
* All revisions happen after the freeze, in a new requirements-baseline-v3.md on the `sprint3-change-v3` branch. requirements-baseline-v2.md stays untouched.
* baseline-change-summary.md measures every change from the `v2.1-prechange` tag. Each row names CR-INSTR-01 as the change authority and the defect, peer finding or feedback item (DEF-xxx, peer 1 to 5, FB-xx) as the triggering source.
* The reply names no product behaviour. Record that as the ambiguity in instructor-change-request.md. State the interpretation (a controlled revision of the frozen baseline driven by the inspection and validation findings) and mark it as an assumption until the TA confirms.
* Handout §7 expected V&V corrections before the tag. The timeline answers that: no corrections existed at the freeze, and every one of them lands in v3.0 with a traceable source.
* After the v3 PR merges, tag `requirements-baseline-v3.0`. The tags v2.0, v2.1-prechange and v3.0 then show the whole history.

### v3.0 revision set (input to impact analysis and the baseline)

| Source | Requirement / artifact | v3.0 action |
|---|---|---|
| DEF-001 | BR-001, AC2-BR-001 | Modify acceptance: independent search for report and item after linking. |
| DEF-002, peer 3 | SR-003, AC2-SR-003 | Modify acceptance: next action for Pending Clarification, positive verification case. |
| DEF-003, peer 5 | FR-014, FR-015 | Split FR-014's acceptance into release block and timeliness. One shared business-calendar rule. Calendar values stay Needs Clarification. |
| DEF-005 | FR-001, G-12 | Modify acceptance: frontline walkthrough, optional detail added later. |
| DEF-006, peer 1 | FR-002, D-12 | Modify: staff selection creates the association. New link D-51 if needed. |
| DEF-009 | Sprint 1 state machines | Errata note: UC-04 means UC-03. Keep originals visible. |
| DEF-011 | Prototype screen 5, activity diagram | Add Request more information / Pending Clarification branch. |
| DEF-004, DEF-007 | QR-004, BR-002 | Needs Clarification. Record as open, no wording change. |
| DEF-010, DEF-012 | FR-010, FR-011 models | Deferred with FR-010/FR-011. Keep visible. |
| FB-02, FB-04, FB-06 | Counts, QR-004 note, QR-014 to FR-015 | Land the edits the feedback file already claims. |

## 4. Four-person workload division and assigned responsibilities

Anirudh already authored Section 2 (18 marks), so he gets the lightest new load. His remaining work reuses files he wrote. The internal times are a proposal for today: Stage 1 by 2:00 PM, Stage 2 by 6:00 PM, Stage 3 by 9:30 PM, merge and tag by 11:00 PM.

### Member 1: Mohammad Zain Al Syed (eszain)
* Author responsibilities:
  * sprint3-plan.md (Rubric 1.2, 3 marks). Stage 1. Give the timeline: freeze on Nov 19 (`v2.1-prechange`), inspection and peer review by Nov 28, revisions in v3.0, matching the instructor's reply.
  * sprint2-feedback.md rewrite (Rubric 1.1, 3 marks). Stage 1. Past tense, linked to commits.
  * change/instructor-change-request.md and the `change:instructor` Issue linked to affected requirement Issues (#2, #6, #7, #9, #28, #29) (Rubric 5.1, 4 marks). Stage 1.
  * requirements-baseline-v3.md and baseline-change-summary.md (Rubric 6.1, 6 marks). Stage 3, after the impact analysis.
  * Both PRs (`sprint3-phase-a`, `sprint3-change-v3`), labels, and the `requirements-baseline-v3.0` tag (Rubric 6.2, 4 marks).
  * retrospective.md (Rubric 7.1, 2 marks) and the final consistency pass in §5 (Rubric 6.3, 7.3).
* Peer review: impact-analysis.md (Zuhaib), validation-evidence.md (Sufyan).

### Member 2: Muhammad Sufyan (abdullah998020-gif)
* Author responsibilities:
  * validation/requirements-tests.md (Rubric 3.3, 4 marks). Stage 1, first task. At least 8 RTs. Suggested additional tests: SR-001 incomplete report, SR-003 next action, SR-004 pending custody, FR-015 overdue clarification (Needs Clarification, DEF-003), QR-004 retention clock (Needs Clarification, DEF-004), QR-013 ranking pilot, QR-014 consent matrix, QR-015 rate limit.
  * validation/validation-plan.md (Rubric 3.1, 4 marks). Stage 2. Suggested methods: UC-03 scenario walkthrough with the prototype (surfaces DEF-011), requirements-based test derivation, assumptions challenge on QR-004, QR-008, QR-013 and QR-015 (FB-05), model-to-text consistency check (DEF-009, 010, 012), conflict review of C-02 (FR-013 against FR-014 and FR-015).
  * validation/validation-evidence.md (Rubric 3.2, 3.4, 10 marks). Stage 2. Each activity states what it confirmed or changed.
  * ai-use.md (Rubric 7.2, 2 marks). Stage 3.
* Peer review: requirements-baseline-v3.md (Zain), regression-validation.md (Zuhaib).

### Member 3: Anirudh Sundar (asxter), reduced load
* Author responsibilities:
  * Finish Section 2. Stage 1. Rename `inspection - report.md` to `inspection-report.md`, settle the 7 proposed dispositions with the team, open one Issue per Major defect with `defect:*` labels, and add the Issue and v3.0 commit links to each defect row (Rubric 2.4).
  * traceability.md for Sprint 3 (Rubric 4.1 to 4.3, 16 marks). Stage 2. Extend the Sprint 2 matrix with RT, validation activity and CR columns for the Must requirements. Calculate the 8 coverage indicators. Base the orphan analysis on the inspection's goal trace (G-12, G-14, G-23, G-42, G-43 partial) and Lab 10 findings 1 to 3.
* Peer review: requirements-tests.md (Sufyan).

### Member 4: Zuhaib Khan (zuuhaaib)
* Author responsibilities:
  * change/impact-analysis.md (Rubric 5.2, 5.4, 13 marks). Stage 2. Build from his Lab 11 file, swap in the §3 revision set, and cover all 12 categories in Handout §9.3 (functionality, quality, goals, data, interfaces, policy, privacy, scenarios, models, tests, priorities, scope). Recommendation must list what is added, modified or retired.
  * change/change-propagation.puml and .svg (Rubric 5.3, 4 marks). Stage 2. `plantuml.jar` is in `4312_assignments/a2/`.
  * validation/regression-validation.md (Rubric 5.5, 3 marks). Stage 3, after v3.0. Update Lab 11 R1 to R8 to the new revision set: rerun RT for BR-001, SR-003, FR-001, FR-002, FR-014, FR-015 and their neighbours through D-links (FR-003, BR-002, FR-013, QR-003, QR-014). Record the C-02 and C-04 contradiction recheck.
* Peer review: baseline-change-summary.md (Zain), traceability.md (Anirudh).

## 5. Cross-artifact consistency checklist

* File name: `inspection - report.md` must become `inspection-report.md`. The defect log already links to the new name.
* Feedback claims: FB-02, FB-04 and FB-06 claim baseline edits that the tags show never happened. Fix in v3.0 or reword.
* Checkpoint: `v2.1-prechange` is the freeze the instructor described. Every v3.0 change is diffed against it, and every document cites it by the same tag name. Do not move the tag.
* PR discipline: every Sprint 3 file so far went straight to main through "Add files via upload". That is the exact problem FB-01 promised to stop. Everything from now on goes through the two branches with an inline review.
* RT IDs: RT-001, 003, 006 and 008 keep the meanings used in Lab 10. New tests continue from RT-009 or fill the gaps consistently.
* Requirement counts: 37 selected, 39 with deferred, 31 first release. v3.0 must restate them with the delta.
* Stable IDs: no renumbering. New dependency links start at D-51. Retired IDs stay with a replacement link.
* UC references: UC-03 is ownership verification everywhere (DEF-009).
* CR wording: the same verbatim email text in the change request, impact analysis and Lab 11.

## 6. Sprint 3 deliverables checklist (Handout Section 16)

* [x] Baseline v2.0 was preserved (`requirements-baseline-v2.0` tag)
* [~] Sprint 2 feedback was dispositioned (exists; claims need fixing)
* [ ] Sprint 3 plan assigns substantive RE work to all members
* [x] Internal inspection was completed
* [x] Cross-team peer inspection was completed
* [~] Significant defects are logged and dispositioned (7 dispositions still proposed)
* [ ] At least three validation methods were used
* [ ] Validation includes important functional and quality requirements
* [ ] At least eight requirements-based tests were derived
* [ ] Traceability was expanded to validation/test evidence
* [ ] Coverage/orphan analysis was performed
* [x] A pre-change checkpoint was tagged/preserved (`requirements-baseline-v2.1-prechange` at `5728de0`, Nov 19, before 4:00 PM)
* [ ] The instructor change request was captured without rewriting it
* [ ] Direct and indirect impact were analyzed before changing the baseline
* [ ] At least two response alternatives were compared
* [ ] A change-propagation representation was produced
* [ ] Baseline v3.0 preserves requirement history
* [ ] Regression validation was performed after the change
* [ ] GitHub Issues/PRs/links make the evolution reconstructable
* [ ] AI use, if any, was disclosed and verified
* [ ] The Sprint 3 retrospective was completed
* [ ] The final Baseline v3.0 tag/checkpoint exists
