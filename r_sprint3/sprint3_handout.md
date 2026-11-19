# EECS4312 - Software Requirements Engineering | Requirements Sprint 3 | Fall 2026
## Course Project - Requirements Sprint 3: Verification, Validation, Traceability & Change Impact

* **Course code:** EECS4312
* **Institution:** York University
* **Term:** Fall 2026
* **Sprint period:** November 9-29, 2026
* **Requirements Sprint 3 due:** Sunday, November 29, 2026, 11:59 PM
* **Weight:** 6% of final course grade
* **Submission:** GitHub Classroom team repository
* **Scheduled project-support lab(s):** November 12, November 19, November 26
* **Pre-change checkpoint:** Thursday, November 19, 2026, 4:00 PM.
* **Instructor change request:** CR-INSTR-01 is released at/after the November 19 lab once the checkpoint is confirmed.

---

## PREFACE
Requirements Sprint 2 produced a reasoned Requirements Baseline v2.0: requirements were connected to goals, quality expectations were made measurable, conflicts were analyzed, and priorities were negotiated.

Sprint 3 asks two different questions:
* Can we demonstrate that the requirements are sufficiently clear, consistent, testable, traceable, and fit for their intended purpose?

and then:
* When an important external change occurs, can we determine what must change without losing control of the requirements baseline?

This sprint therefore focuses on four core Requirements Engineering capabilities:
1. **verification** - checking the quality and internal consistency of requirements and models;
2. **validation** - checking whether the requirements represent the intended problem and stakeholder goals;
3. **traceability** - making the relationships among evidence, goals, requirements, models, acceptance criteria, tests, decisions, and changes visible;
4. **change impact analysis** - determining the direct and indirect consequences of a significant change before revising the baseline.

The sprint includes an instructor-issued change request released only after your team has completed the pre-change verification/validation checkpoint. You are expected to use the goals, quality requirements, priorities, dependencies, and traceability created in earlier sprints to reason about this change.

This is not a programming sprint. A team should not respond to the instructor change request by immediately modifying the prototype or implementing code. The required sequence is:
`understand the change -> analyze impact -> compare alternatives -> make a decision -> update requirements -> re-validate affected areas.`

---

## 1. SPRINT 2 CONTINUITY

### 1.1 Preserve Baseline v2.0
Before beginning substantive Sprint 3 work, preserve the final Sprint 2 baseline with a Git tag such as:
```text
requirements-baseline-v2.0
```
Do not rewrite history by silently editing the Sprint 2 baseline after marking. Requirements evolution is part of the evidence for this course.

### 1.2 Respond to Sprint 2 feedback
Create:
```text
doc/sprint3/sprint2-feedback.md
```
For each important instructor/TA comment, record:
* feedback received;
* action taken;
* affected requirement(s) or artifact(s);
* whether the issue changes the baseline;
* link to the relevant Issue, commit, pull request, or file where practical;
* unresolved feedback and a reasoned explanation.

Do not simply copy comments. Show what changed because of the feedback.

### 1.3 Review unresolved uncertainty
Review the Sprint 2 retrospective and identify unresolved items such as:
* weak or assumption-heavy requirements;
* low-confidence requirements;
* unresolved goal conflicts;
* questionable quality thresholds;
* ambiguous terminology;
* missing trace links;
* highly connected requirements that may create change risk.

These should become verification/validation priorities in Sprint 3.

---

## 2. SPRINT 3 PLAN AND TWO-PHASE STRUCTURE
Create:
```text
doc/sprint3/sprint3-plan.md
```
Sprint 3 has two phases.

### Phase A - Verification and Validation
Before the instructor change request is released, your team must:
* inspect the requirements baseline;
* perform the required validation activities;
* derive requirements-based validation tests;
* repair significant defects discovered;
* strengthen traceability;
* prepare a pre-change checkpoint.

### Phase B - Instructor Change Request and Impact Analysis
After the checkpoint, the instructor/TA will release an instructor change request. Your team must then:
* capture the change as a controlled requirement-change artifact;
* analyze direct and indirect impact;
* compare alternative responses;
* decide what to change and why;
* update affected requirements and artifacts;
* perform regression validation;
* produce Requirements Baseline v3.0.

Your Sprint 3 plan must include
* participants;
* sprint goal;
* internal verification responsibilities;
* peer-inspection responsibilities;
* validation activities and owners;
* traceability/coverage responsibilities;
* pre-change checkpoint target date;
* change-impact-analysis responsibilities;
* final review responsibilities;
* internal deadlines;
* expected risks or blockers.

Every team member must have substantive Requirements Engineering work.

---

## 3. REQUIREMENTS VERIFICATION AND INSPECTION
Create:
```text
doc/sprint3/inspection-report.md
```
The purpose of requirements verification is to ask whether the specification and supporting models are well formed and internally defensible before asking whether they are the right requirements.

### 3.1 Verification criteria
Your inspection should check for at least the following defect types:
* ambiguity;
* omission;
* inconsistency;
* contradiction;
* non-atomic/compound requirements;
* unverifiable or unmeasurable statements;
* infeasible or unjustified requirements;
* terminology inconsistency;
* incorrect or hidden assumptions;
* duplicated requirements;
* premature design constraints;
* missing source/rationale;
* missing acceptance criteria;
* missing dependencies;
* broken trace links;
* conflict between models and textual requirements;
* conflict between functional and quality requirements.

### 3.2 Internal inspection
Each team must conduct a structured internal inspection.

For a team of four, suggested roles are:
* **moderator** - keeps the inspection focused;
* **reader** - walks the team through the selected requirement or artifact;
* **author/analyst** - explains intent but does not dominate the discussion;
* **recorder** - logs defects and decisions.

For teams of three, roles may be combined.

The internal inspection should examine the entire baseline at a reasonable level and examine a selected set of important requirements in depth.

As a guideline, inspect in depth:
* all business requirements;
* all high-priority stakeholder requirements;
* approximately 10-15 high-priority or high-risk functional requirements;
* all important quality requirements;
* at least two major models;
* important goal-to-requirement and requirement-to-acceptance links.

### 3.3 Cross-team peer inspection
During the scheduled Sprint 3 lab/tutorial, each team will inspect a selected package from another team assigned by the instructor/TA.

Prepare a compact inspection package containing:
* project/problem summary;
* selected goals and stakeholders;
* 10-15 important requirements;
* 3-5 quality requirements;
* one important model;
* selected acceptance criteria;
* enough traceability information for the peer team to understand the relationships.

Do not require another team to review your entire repository.

Record peer findings separately from your own findings.

### 3.4 Defect log
For each significant defect, record:
* defect ID, e.g. DEF-001;
* source: internal inspection / peer inspection / model consistency check / other;
* affected requirement(s) or artifact(s);
* defect category;
* severity: Critical / Major / Minor;
* explanation;
* proposed correction;
* disposition: Accepted / Rejected / Deferred / Needs Clarification;
* rationale for disposition;
* link to the resulting change where applicable.

**Severity guidance**
* **Critical** - the defect could cause the team to build/validate the wrong system, makes an essential requirement impossible to interpret, or creates a major contradiction.
* **Major** - the defect materially reduces correctness, completeness, testability, or consistency.
* **Minor** - the defect affects clarity or maintainability but does not substantially change meaning.

A long defect list is not automatically good. Strong work identifies meaningful defects and dispositions them intelligently.

---

## 4. REQUIREMENTS VALIDATION
Create:
```text
doc/sprint3/validation/validation-plan.md
doc/sprint3/validation/validation-evidence.md
```
Verification asks whether the requirements are written and structured well. Validation asks whether they represent a defensible understanding of the intended system and stakeholder goals.

Because this course does not require access to real external stakeholders, validation evidence may include simulation, public/domain evidence, prototype walkthroughs, scenario analysis, and model-based reasoning. However, simulated evidence must be labeled honestly.

### 4.1 Required validation methods
Use at least three different validation methods. At least one must involve a prototype or scenario walkthrough, and at least one must involve a consistency or requirements-derived test technique.

Possible methods include:
* scenario walkthrough;
* use-case walkthrough;
* low-fidelity prototype walkthrough;
* role-play from stakeholder viewpoints;
* model walkthrough;
* requirements-based test derivation;
* acceptance-criteria review;
* checklist-based review;
* assumptions challenge;
* comparison with public/domain documentation;
* consistency analysis across models and text;
* conflict review among stakeholder goals;
* quality-threshold challenge.

### 4.2 Validation scope
As a guideline, validation should cover:
* at least 12-15 important functional/stakeholder requirements;
* at least 6 important quality requirements;
* at least 3 assumptions or low-confidence requirements;
* at least 2 requirements involved in a known conflict/trade-off;
* the principal end-to-end scenario or workflow;
* at least one important model.

### 4.3 Validation plan
For each planned activity, record:
* validation objective;
* requirements/artifacts being validated;
* method;
* participants/roles;
* evidence source;
* expected outcome;
* pass/fail or decision criteria where meaningful;
* limitations of the method.

### 4.4 Validation evidence
For each completed activity, record:
* date/activity ID;
* requirements/artifacts examined;
* findings;
* identified defects or concerns;
* assumptions exposed;
* decisions made;
* baseline changes resulting from the activity;
* unresolved questions.

Do not report only that a meeting occurred. Report what the activity changed or confirmed.

---

## 5. REQUIREMENTS-BASED VALIDATION TESTS
Create:
```text
doc/sprint3/validation/requirements-tests.md
```
Derive at least 8 meaningful validation/acceptance tests from important requirements.

These are not unit tests and do not require implementation. They are structured tests of whether the specified behavior or quality criterion could be demonstrated.

For each test include:
* test ID, e.g. RT-001;
* linked requirement(s);
* purpose;
* preconditions;
* input/stimulus;
* operating conditions;
* expected result;
* measurable threshold where applicable;
* trace to acceptance criterion/quality fit criterion;
* status: Ready / Needs Clarification / Cannot Yet Be Tested;
* explanation for any requirement that cannot yet be tested.

A requirement that cannot be tested may reveal a requirements defect. Do not hide this result.

---

## 6. TRACEABILITY AND COVERAGE
Create/update:
```text
doc/sprint3/traceability.md
```
Sprint 3 expands traceability from a set of references into a tool for validation and change analysis.

### 6.1 Required trace relationships
Important requirements should trace, where applicable, through the following chain:
```text
Evidence/Source
-> Stakeholder/Goal
-> Requirement
-> Scenario/Use Case
-> Model
-> Acceptance Criterion / Fit Criterion
-> Validation Evidence / Requirements Test
-> GitHub Issue
```
Not every requirement needs every link. The links should be meaningful, not decorative.

### 6.2 Coverage analysis
Report at least the following coverage indicators:
* percentage of accepted requirements with a source/rationale;
* percentage of high-priority functional requirements with acceptance criteria;
* percentage of important quality requirements with measurable fit criteria;
* percentage of high-priority requirements with validation evidence or a requirements-based test;
* percentage of high-priority requirements connected to at least one stakeholder goal;
* number of unresolved orphan requirements;
* number of goals with no operationalized requirement;
* number of broken or questionable trace links discovered.

Do not manipulate the denominator to make percentages look better. Explain exclusions.

### 6.3 Orphan and gap analysis
Identify and discuss:
* requirements with no convincing source or goal;
* goals with no supporting requirement;
* acceptance criteria that cannot be traced to a requirement;
* tests that do not validate an accepted requirement;
* quality requirements not connected to relevant functions/scenarios;
* model elements that are not supported by the baseline.

Traceability is useful when it reveals problems. A perfect-looking matrix with no detected issues may deserve less confidence than a careful analysis that discovers and corrects gaps.

---

## 7. PRE-CHANGE CHECKPOINT
Before the instructor change request is released, your team must complete Phase A and create a stable checkpoint. For Fall 2026, this checkpoint is required by Thursday, November 19 at 4:00 PM, before the lab begins.

Create a Git tag such as:
```text
requirements-baseline-v2.1-prechange
```
This checkpoint should reflect corrections from verification and validation before the external change is introduced.

The instructor/TA may verify that this checkpoint exists before releasing the change request.

Do not begin inventing your own instructor change request. Wait for the official change bulletin.

---

## 8. INSTRUCTOR-ISSUED CHANGE REQUEST
For Fall 2026, the instructor/TA will issue a project-specific or project-adapted change request at or immediately after the Thursday, November 19 lab, once the pre-change checkpoint has been confirmed.

Record it in:
```text
doc/sprint3/change/instructor-change-request.md
```
and create a GitHub Issue labeled, for example:
```text
change:instructor
```
Assign it a stable identifier:
```text
CR-INSTR-01
```

### 8.1 Preserve the change request
Do not rewrite the instructor's change request to make it easier.

If something is genuinely ambiguous or incompatible with your system:
1. record the ambiguity;
2. ask for clarification if appropriate;
3. state any provisional interpretation;
4. continue only with assumptions clearly marked.

The ability to detect that a change request is incomplete is part of Requirements Engineering.

### 8.2 Do not immediately edit the baseline
Before changing requirements, complete the impact analysis described in the next section.

---

## 9. CHANGE IMPACT ANALYSIS
Create:
```text
doc/sprint3/change/impact-analysis.md
doc/sprint3/change/change-propagation.[source/export]
```
The purpose of impact analysis is to determine the consequences of a proposed change before committing to a new baseline.

### 9.1 Direct impact
Identify directly affected:
* business/stakeholder goals;
* functional requirements;
* quality requirements;
* constraints;
* assumptions;
* scenarios/use cases;
* models;
* acceptance criteria;
* requirements-based tests;
* priorities;
* external interfaces;
* data requirements.

### 9.2 Indirect impact
Use your dependency and traceability information to identify second-order consequences.

Examples:
* a privacy change may alter data retention, audit requirements, deletion workflows, test evidence, and reporting;
* a performance change may affect architecture assumptions, quality thresholds, external-service constraints, and prioritization;
* a role-policy change may affect access-control requirements, scenarios, models, and acceptance tests;
* an external-system change may invalidate several functional requirements that depend on it.

Do not stop after finding only the requirements that mention the changed concept directly.

### 9.3 Impact categories
Your analysis should explicitly consider:
* functionality;
* quality attributes;
* stakeholder goals;
* data/information;
* external systems/interfaces;
* constraints/policy;
* privacy/security/safety where applicable;
* scenarios/workflows;
* models;
* validation evidence/tests;
* priorities/dependencies;
* project scope.

### 9.4 Change propagation representation
Provide a graph, matrix, or another clear representation showing how the change propagates through important requirements and artifacts.

A useful representation might show:
```text
CR-INSTR-01
-> G-04
-> FR-012
-> QR-006
-> UC-03
-> MODEL-STATE-01
-> AC-14
-> RT-006
```
The representation should help a reviewer understand why items are affected.

### 9.5 Alternative responses
Before choosing a solution, describe at least two plausible requirements responses to the change.

For each alternative consider:
* stakeholder value;
* affected goals;
* quality trade-offs;
* scope consequences;
* dependency consequences;
* assumptions;
* risks/uncertainties;
* compatibility with existing priorities.

The alternatives are requirements alternatives, not implementation architectures unless architecture is directly constrained by the requirements.

### 9.6 Recommended response
State the team's recommended response and explain:
* why it is preferred;
* which requirements will be added/modified/retired;
* which goals or priorities change;
* what uncertainty remains;
* which validation activities must be repeated.

Simple voting is not sufficient rationale.

---

## 10. CHANGE CONTROL AND BASELINE v3.0
After completing the impact analysis, implement the approved requirements changes through a controlled pull request.

Create/update:
```text
doc/sprint3/requirements-baseline-v3.md
doc/sprint3/baseline-change-summary.md
doc/sprint3/traceability.md
```

### 10.1 Preserve stable requirement IDs
Do not renumber the entire baseline.
* If FR-014 is retired, keep FR-014 as retired with rationale.
* If a requirement is replaced, record the replacement link.
* If a change creates a new requirement, assign a new ID.

### 10.2 Change summary
For every significant change from the pre-change checkpoint, record:
* requirement/artifact ID;
* change type: Added / Modified / Split / Merged / Reprioritized / Retired / Rejected;
* reason;
* triggering source: inspection / validation / instructor change / other;
* affected trace links;
* validation status after the change.

### 10.3 Regression validation
After making the change, revisit the affected area.

At minimum:
* re-run/review affected requirements-based tests;
* re-check changed quality requirements;
* re-check important trace links;
* re-check affected scenarios/models;
* confirm that the change did not introduce new contradictions.

Document this in:
```text
doc/sprint3/validation/regression-validation.md
```

### 10.4 Create Baseline v3.0 tag
After the Sprint 3 baseline pull request has been reviewed and merged, create:
```text
requirements-baseline-v3.0
```

---

## 11. GITHUB REQUIREMENTS MANAGEMENT
GitHub should make the reasoning and history reconstructable.

### 11.1 Suggested labels
Add or use labels such as:
* `defect:ambiguity`
* `defect:omission`
* `defect:inconsistency`
* `defect:unverifiable`
* `defect:assumption`
* `validation:planned`
* `validation:passed`
* `validation: failed`
* `validation:needs-clarification`
* `change:instructor`
* `impact:direct`
* `impact:indirect`
* `baseline:v2.1-prechange`
* `baseline:v3`

You may use equivalent labels if the meaning is clear.

### 11.2 Required GitHub change-control evidence
At minimum, Sprint 3 should include:
* Issue(s) or equivalent records for significant defects;
* the instructor change request Issue;
* links from the change request to affected requirement Issues;
* a pull request for important Phase A verification/validation corrections;
* a separate pull request for the instructor change response and Baseline v3.0;
* peer review by another team member before merging;
* meaningful commit/PR descriptions;
* baseline tags/checkpoints.

One branch per requirement is not required.

### 11.3 Do not delete rejected evidence
Rejected defects, retired requirements, and superseded decisions should remain visible when useful for reconstructing history.

---

## 12. PROTOTYPE USE IN SPRINT 3
A major prototype expansion is not required.

Modify the prototype only if doing so helps:
* validate a scenario;
* expose ambiguity;
* compare alternatives;
* validate a quality requirement;
* understand the instructor change;
* demonstrate why a requirement must change.

Document any such use in the validation evidence.

A visually polished prototype does not compensate for weak verification, traceability, or impact analysis.

---

## 13. AI USE IN SPRINT 3
Update:
```text
doc/sprint3/ai-use.md
```
AI tools may be used, with disclosure, for activities such as:
* suggesting possible ambiguity/defect candidates;
* proposing trace links for human review;
* generating candidate validation questions;
* proposing possible impacts of the instructor change;
* checking consistency of requirement wording;
* suggesting test cases.

AI must not be treated as:
* a real stakeholder;
* authoritative validation evidence;
* proof that a requirement is correct;
* a substitute for team impact analysis;
* justification for an invented requirement.

For substantive AI use, record:
* tool used;
* purpose;
* relevant prompt or summary;
* useful output;
* rejected/incorrect output;
* how the output was verified;
* resulting requirement decision, if any.

The course's institutional academic-integrity/AI policy always takes precedence.

---

## 14. SPRINT 3 RETROSPECTIVE
Create:
```text
doc/sprint3/retrospective.md
```
Address:
* participants;
* what verification/validation technique was most useful and why;
* the most serious defect discovered;
* one requirement that changed significantly and why;
* whether your traceability/dependency work actually helped with the instructor change;
* where traceability was missing or excessive;
* what surprised the team about indirect change impact;
* what should continue in Sprint 4;
* what should stop or change;
* the most important unresolved requirements uncertainty entering Sprint 4.

The retrospective should analyze the RE process, not merely report that the team communicated well.

---

## 15. REQUIRED DELIVERABLES
A typical Sprint 3 submission should contain:

```text
doc/sprint3/
  sprint2-feedback.md
  sprint3-plan.md
  inspection-report.md
  peer-inspection-received.md
  validation/
    validation-plan.md
    validation-evidence.md
    requirements-tests.md
    regression-validation.md
  traceability.md
  change/
    instructor-change-request.md
    impact-analysis.md
    change-propagation.[source/export]
  requirements-baseline-v3.md
  baseline-change-summary.md
  retrospective.md
  ai-use.md
models/
  [updated model exports/source if changed]
```
In addition, GitHub should contain the related Issues, labels, pull requests, links, and baseline tags.

---

## 16. SUBMISSION CHECKLIST
Before submission, confirm:
* Baseline v2.0 was preserved.
* Sprint 2 feedback was dispositioned.
* Sprint 3 plan assigns substantive RE work to all members.
* Internal inspection was completed.
* Cross-team peer inspection was completed.
* Significant defects are logged and dispositioned.
* At least three validation methods were used.
* Validation includes important functional and quality requirements.
* At least eight requirements-based tests were derived.
* Traceability was expanded to validation/test evidence.
* Coverage/orphan analysis was performed.
* A pre-change checkpoint was tagged/preserved.
* The instructor change request was captured without rewriting it.
* Direct and indirect impact were analyzed before changing the baseline.
* At least two response alternatives were compared.
* A change-propagation representation was produced.
* Baseline v3.0 preserves requirement history.
* Regression validation was performed after the change.
* GitHub Issues/PRs/links make the evolution reconstructable.
* AI use, if any, was disclosed and verified.
* The Sprint 3 retrospective was completed.
* The final Baseline v3.0 tag/checkpoint exists.

---

## 17. MARKING
Requirements Sprint 3 is worth 6% of the final course grade.

The detailed marking rubric emphasizes:
* verification and defect analysis;
* validation evidence;
* requirements-based tests;
* traceability and coverage;
* impact analysis of the instructor-issued change;
* change-control discipline;
* quality and coherence of Baseline v3.0.

A submission that contains many documents but little evidence of actual requirements reasoning will not receive a high mark.

The most important question for Sprint 3 is:
> Can another engineer reconstruct why the baseline changed, what evidence supported the change, and what else was affected?
````[cite: 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50]