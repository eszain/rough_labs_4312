# EECS4312 - Software Requirements Engineering

## Course Project - Requirements Sprint 4: Final Requirements Package & Professional Communication

* **Course code:** EECS4312
* **Institution:** York University
* **Term:** Fall 2026
* **Sprint period:** November 30–December 9, 2026
* **Requirements Sprint 4 due:** Wednesday, December 9, 2026, 11:59 PM
* **Final Requirements Package weight:** 6% of final course grade
* **Recorded Presentation weight:** 3% of final course grade
* **Total Sprint 4 contribution:** 9% of final course grade
* **Submission:** GitHub Classroom team repository + recorded presentation link
* **Scheduled project-support lab(s):** December 3
* **Recorded presentation due:** Wednesday, December 9, 2026, 11:59 PM.
* **Confidential peer evaluation due:** Wednesday, December 9, 2026, 11:59 PM.

## PREFACE

Requirements Sprint 3 produced Requirements Baseline v3.0 after verification, validation, traceability analysis, and an instructor-issued change request.

Sprint 4 is deliberately different from the earlier stages. You are not being asked to introduce a new requirements technique or produce a large new collection of artifacts. Instead, you must demonstrate that the work from the entire semester can be transformed into a coherent professional requirements package that another engineer could understand, audit, and continue to use.

The central question is:

> Can another software professional understand what system should be built, why the requirements exist, which requirements matter most, what evidence supports them, how they were validated, and how they evolved?

Sprint 4 therefore focuses on:

1. **integration** - turning separate sprint artifacts into one coherent final package;
2. **consistency** - ensuring requirements, models, priorities, tests, traceability, and GitHub state agree;
3. **professional specification** - producing a course-adapted ISO/IEC/IEEE 29148-inspired requirements specification;
4. **final baselining** - establishing Requirements Baseline v4.0 while preserving history;
5. **handoff readiness** - ensuring another engineer can navigate and use the repository;
6. **professional communication** - explaining the most important Requirements Engineering decisions in a recorded presentation.

This is not a documentation-cleanup sprint in which teams merely combine old files or improve formatting. The final package must reflect the best current understanding of the project and must visibly incorporate justified lessons from Sprints 0-3.

## 1. SPRINT 3 CONTINUITY

### 1.1 Preserve Baseline v3.0

Before substantive Sprint 4 changes begin, preserve the final Sprint 3 baseline with the Git tag:

`requirements-baseline-v3.0`

Do not rewrite Sprint 3 history after marking.

### 1.2 Respond to Sprint 3 feedback

Create:

`doc/sprint4/sprint3-feedback.md`

For each significant instructor/TA comment, record:

* feedback received;
* action taken;
* affected requirement(s) or artifact(s);
* whether the change affects Baseline v4.0;
* relevant Issue, commit, pull request, or file link;
* unresolved feedback and rationale.

### 1.3 Identify unresolved project uncertainty

Review the Sprint 3 retrospective, validation evidence, defect log, and change-impact analysis. Identify any remaining:

* low-confidence requirements;
* unresolved assumptions;
* open requirements questions;
* deferred defects;
* unresolved stakeholder conflicts;
* unvalidated quality thresholds;
* traceability gaps;
* known limitations in the project evidence.

Do not hide remaining uncertainty. Professional Requirements Engineering makes uncertainty visible.

Record these items in:

`doc/sprint4/unresolved-issues-register.md`

Each item should include an owner/status and a recommendation for what a future team should do next.

## 2. SPRINT 4 FINALIZATION PLAN

Create:

`doc/sprint4/finalization-plan.md`

The plan must include:

* participants;
* Sprint 4 goal;
* ownership of major final-specification sections;
* consistency-audit responsibilities;
* traceability audit responsibilities;
* repository/handoff review responsibilities;
* presentation responsibilities;
* peer-review assignments;
* internal deadlines;
* final merge/tag target;
* expected risks or blockers.

Every team member must perform substantive Requirements Engineering work. Dividing the project so that one person writes the final document while everyone else records presentation slides is not acceptable.

## 3. FINAL CONSISTENCY AUDIT

Create:

`doc/sprint4/final-consistency-audit.md`

Before producing the final specification, perform a structured audit across the entire requirements package.

The goal is not to find as many cosmetic issues as possible. The goal is to identify places where different artifacts communicate different engineering truths.

### 3.1 Required audit dimensions

Check at minimum:

**Requirements identity and status**

* stable IDs are used consistently;
* accepted, rejected, retired, replaced, and deferred requirements have correct status;
* no retired requirement silently reappears as active;
* no active requirement exists only in a document but not in the requirements-management record.

**Scope and terminology**

* final scope matches the active baseline;
* stakeholder names and roles are consistent;
* glossary terms are used consistently;
* assumptions and constraints are not presented as verified facts.

**Goals and rationale**

* important requirements still support relevant goals;
* changed requirements retain meaningful rationale;
* rejected or retired requirements have reconstructable reasons.

**Functional and quality requirements**

* quality requirements constrain the functions/scenarios they are intended to constrain;
* measurable thresholds are not contradicted elsewhere;
* acceptance criteria do not conflict with the final requirement statement.

**Models**

* context, domain, behavioral, and goal models agree with the final baseline;
* model elements that no longer exist in the system are removed or clearly marked historical;
* model terminology matches the final specification.

**Traceability and validation**

* high-priority requirements have meaningful backward and forward traceability;
* validation/test evidence refers to the current requirement version;
* changed requirements have appropriate regression-validation evidence;
* important traceability gaps are either fixed or documented as known limitations.

**GitHub state**

* Issue status and labels agree with the final specification;
* closed Issues are not incorrectly treated as active requirements;
* change-request links remain navigable;
* important pull requests/reviews and baseline tags are preserved.

### 3.2 Audit result format

For each significant inconsistency, record:

* audit item ID, e.g. `AUD-001`;
* affected artifacts/requirements;
* inconsistency description;
* severity: Critical / Major / Minor;
* correction made;
* evidence/link;
* final status.

A strong final audit may legitimately find few problems if the earlier sprints were maintained carefully. Marks are based on quality and credibility of the audit, not the number of issues found.

## 4. REQUIREMENTS BASELINE v4.0 - FINAL BASELINE

The final baseline must represent the team's best defensible understanding at the end of the course.

Create:

`doc/sprint4/final/requirements-baseline-v4.md`

After review and merge, create the Git tag:

`requirements-baseline-v4.0-final`

### 4.1 Stable IDs and history

Do not renumber requirements to make the final specification look tidy.

If FR-014 was retired in Sprint 3, it remains retired. If it was replaced by FR-031 and FR-032, the history should remain reconstructable.

### 4.2 Minimum baseline information

Every active requirement should provide, either directly or through linked metadata:

* stable ID;
* requirement statement;
* requirement type;
* source/evidence category;
* stakeholder/goal served;
* rationale;
* priority;
* confidence where still relevant;
* acceptance/fit criterion;
* dependencies/relationships;
* validation status/evidence;
* GitHub Issue link;
* current status.

The final baseline should not be inflated merely to reach a large requirement count. A smaller set of precise, justified, traceable requirements is preferable to a large set of weak statements.

## 5. FINAL PROFESSIONAL REQUIREMENTS SPECIFICATION

Create a final integrated requirements specification using the supplied template:

`doc/sprint4/final/final-requirements-specification.md`

Export a readable final PDF as:

`doc/sprint4/final/final-requirements-specification.pdf`

The structure is inspired by contemporary Requirements Engineering practice and ISO/IEC/IEEE 29148, but this course submission is not claimed to be a certified standards-compliant specification.

### 5.1 Required specification structure

#### 1. Document control and executive summary

Include:

* project/product name;
* document version;
* baseline identifier;
* team members;
* document purpose;
* short executive summary;
* intended audience;
* revision history.

#### 2. Problem, business context, and scope

Include:

* problem statement;
* business/system objectives;
* in-scope capabilities;
* explicitly out-of-scope items;
* product/system boundary;
* major existing-system or environment assumptions.

#### 3. Stakeholders and goals

Include:

* important stakeholder groups;
* primary needs/goals;
* important stakeholder conflicts or tensions;
* relationship between major goals and requirements.

Do not reproduce every persona page unless it is genuinely useful. Summarize what is necessary and link to detailed supporting artifacts.

#### 4. System context, assumptions, dependencies, and constraints

Include:

* final context model;
* external actors/systems;
* assumptions;
* dependencies;
* business/policy/technical constraints;
* important external interfaces.

#### 5. Requirements conventions and organization

Explain:

* requirement ID scheme;
* requirement types;
* status values;
* priority scheme;
* evidence/source categories;
* how traceability is represented;
* where the authoritative requirements-management record is located.

#### 6. Business and stakeholder requirements

Present the final business and stakeholder-level requirements, with enough rationale and traceability to explain why they exist.

#### 7. Functional/system requirements

Present the final functional/system requirements in a clear organization.

Do not simply dump GitHub Issues into the document. Organize requirements by capability, domain area, scenario, feature group, or another justified structure.

#### 8. Quality requirements

Present measurable quality requirements and their relevant quality characteristics.

For important quality requirements, make the measurement/fit criterion clear, including operating conditions where needed.

#### 9. Data and external-interface requirements

Include where applicable:

* important data entities/information needs;
* data retention or privacy constraints;
* external services/interfaces;
* input/output expectations;
* interoperability constraints.

#### 10. Scenarios, use cases, and behavioral expectations

Include a concise set of the most important scenarios/use cases needed to understand the system behavior.

Do not include every intermediate scenario artifact if it adds no final value.

#### 11. Requirements models

Include selected final models that materially improve understanding, such as:

* context model;
* domain/conceptual model;
* behavioral model;
* goal model.

Every model included should answer a useful engineering question.

#### 12. Prioritization and release scope

Summarize:

* final priority scheme;
* most important prioritization decisions;
* proposed Priority Set / first plausible release scope;
* important trade-offs and why they were resolved as they were.

This is a requirements-scope statement, not a promise that a production release was implemented.

#### 13. Verification and validation summary

Summarize:

* inspection activities;
* significant defects discovered;
* validation methods used;
* key requirements changed because of validation;
* requirements-based test/fit-criterion evidence;
* remaining validation limitations.

#### 14. Traceability summary

Explain the traceability approach and provide or link to the final traceability matrix/graph.

Highlight a few representative end-to-end chains such as:

`Evidence -> Goal -> Requirement -> Scenario -> Model -> Acceptance/Fit Criterion -> Validation/Test`

#### 15. Requirements evolution and change history

Summarize the most important changes across Baselines v1.0-v4.0.

Include the instructor change request and explain its most important direct and indirect effects.

Do not reproduce every commit.

#### 16. Open issues, residual uncertainty, and future work

Summarize:

* unresolved assumptions;
* deferred requirements;
* low-confidence items;
* validation gaps;
* known requirements risks;
* recommended next elicitation/validation actions.

#### Appendices

Use appendices only for supporting information that would otherwise interrupt the main specification, for example:

* glossary;
* extended traceability table;
* selected detailed use cases;
* supplementary models;
* validation test catalogue.

### 5.2 Final specification quality expectations

The final specification should be:

* internally consistent;
* navigable;
* concise enough to be usable;
* detailed enough to support downstream design/test planning;
* traceable;
* explicit about assumptions;
* professional in terminology and presentation;
* free of obsolete sprint instructions and duplicated intermediate material.

A long document is not automatically a strong document.

## 6. FINAL TRACEABILITY AND VALIDATION SUMMARY

Update/create:

* `doc/sprint4/final/final-traceability.md`
* `doc/sprint4/final/final-validation-summary.md`

### 6.1 Final traceability

The final traceability artifact should make it practical to answer questions such as:

* Why does this requirement exist?
* Which stakeholder or goal does it serve?
* Which quality requirements constrain it?
* Which scenario/model clarifies it?
* How was it validated?
* Which requirement-based test or fit criterion applies?
* Was it affected by the instructor change request?

### 6.2 Final validation summary

Do not repeat the entire Sprint 3 validation report. Summarize:

* what was validated;
* strongest evidence;
* major requirement changes caused by validation;
* residual validation gaps;
* any requirement still accepted despite limited evidence, with rationale.

## 7. REQUIREMENTS EVOLUTION SUMMARY

Create:

`doc/sprint4/final/requirements-evolution-summary.md`

The purpose is to show that requirements were engineered and evolved, not simply written once.

Select approximately 6-10 important examples from the semester. For each, show where appropriate:

* original candidate requirement or need;
* significant baseline version(s);
* evidence/analysis that caused change;
* priority or quality changes;
* validation findings;
* effects of the instructor change request;
* final state;
* lesson learned.

At least one example should demonstrate a requirement that was rejected, retired, split, merged, or substantially rewritten.

## 8. FINAL REPOSITORY AND HANDOFF REVIEW

Create:

`doc/sprint4/final-repository-checklist.md`

The final repository should be usable as a professional handoff package.

### 8.1 README

Update the root `README.md` so that a new reader can quickly understand:

* what problem the project addresses;
* project scope;
* where the final requirements specification is located;
* where the final baseline is located;
* how requirements are represented in GitHub;
* where models, traceability, validation, and prototype artifacts are located;
* how to view the recorded presentation if appropriate;
* what the repository does not claim to contain.

### 8.2 Repository hygiene

Remove or clearly separate:

* duplicate temporary exports;
* obsolete screenshots;
* abandoned working files;
* unexplained copies such as `final2.pdf` or `latest-final-really-final.md`.

Do not delete historical sprint evidence required to reconstruct requirements evolution.

### 8.3 Handoff test

A reader unfamiliar with your project should be able to answer, within a reasonable time:

1. What problem does the system address?
2. Who are the main stakeholders?
3. What is in and out of scope?
4. What are the highest-priority requirements?
5. What are the most important quality requirements?
6. Where did the requirements come from?
7. How were important requirements validated?
8. What changed because of CR-INSTR-01?
9. What remains uncertain?
10. Which document represents the final approved course baseline?

If these questions are difficult to answer, improve the repository navigation before submission.

## 9. AI USE AND FINAL HUMAN REVIEW

Update:

`doc/sprint4/ai-use.md`

The course policy remains unchanged: AI output is untrusted analytical input, not stakeholder evidence.

For substantive AI use, record:

* tool used;
* purpose;
* relevant prompt or task summary;
* output used;
* output rejected;
* how the team verified the result.

Sprint 4 requires a human final review of the final specification. A team may not submit an AI-generated synthesis without checking it against the authoritative baseline, GitHub history, validation evidence, and project decisions.

If no substantive AI is used, state this explicitly.

## 10. FINAL PROJECT RETROSPECTIVE

Create:

`doc/sprint4/final/project-retrospective.md`

This is a Requirements Engineering retrospective, not merely a teamwork reflection.

Address:

* Which elicitation technique was most useful and why?
* Which assumption was most consequential?
* Which model produced the most useful new information?
* Which quality requirement was hardest to make measurable?
* Which prioritization or negotiation decision was hardest?
* Which validation method changed your understanding most?
* Did traceability actually help during the instructor change request? Give evidence.
* Which requirement changed most across the semester and why?
* What would you do differently if requirements work began again?
* What remaining uncertainty would you investigate first?

Also include a short team-process reflection, but the primary emphasis must remain Requirements Engineering.

## 11. RECORDED FINAL PRESENTATION - 10-12 MINUTES

Submit a link in:

`doc/sprint4/presentation/video-link.md`

Do not commit a very large video file directly to the GitHub repository unless specifically instructed.

### 11.1 Participation

Every team member must speak meaningfully in the recording.

A team member who appears only for an introduction or conclusion has not demonstrated meaningful participation.

### 11.2 Required presentation content

Your 10-12 minute presentation should tell a coherent Requirements Engineering story. It should include:

1. **Problem and scope** - What problem are you solving, and what is explicitly outside scope?
2. **Stakeholders and goals** - Who matters, and what goals drove the requirements?
3. **Key requirements** - Highlight a small number of representative high-value functional requirements.
4. **Quality requirements** - Present at least two important measurable quality requirements.
5. **One important model** - Explain what engineering question the model helped answer.
6. **One difficult trade-off/negotiation** - Show competing interests and the resulting decision.
7. **Validation insight** - Show at least one requirement that was clarified, changed, or rejected because of validation.
8. **Instructor change request** - Explain one meaningful direct-to-indirect impact chain.
9. **Prototype as validation evidence** - Briefly show how the prototype helped investigate a requirement or workflow. This is not a feature demo.
10. **Final traceability/evolution** - Show one requirement from evidence or goal through validation/change to its final state.
11. **Lessons learned** - State the most important Requirements Engineering lesson from the project.

### 11.3 Presentation quality

The presentation should:

* focus on reasoning rather than reading the specification aloud;
* use readable visuals;
* avoid showing large unreadable tables for long periods;
* identify requirement IDs when discussing important examples;
* remain within 10-12 minutes;
* have understandable audio;
* make clear which claims are evidence, assumptions, simulation, or team decisions.

A polished video cannot compensate for weak Requirements Engineering content.

## 12. CONFIDENTIAL PEER EVALUATION

Each student must submit the course-provided confidential peer evaluation by the Sprint 4 deadline.

Peer evaluation is used to identify exceptional imbalances in contribution. It does not create a separate team mark.

The instructor may adjust an individual's team-project component where there is credible evidence of significantly unequal contribution. GitHub activity may be considered as supporting evidence, but commit counts alone are not a valid measure of Requirements Engineering contribution.

## 13. REQUIRED SPRINT 4 SUBMISSION STRUCTURE

At minimum, the repository should contain:

```
doc/sprint4/
  sprint3-feedback.md
  finalization-plan.md
  final-consistency-audit.md
  unresolved-issues-register.md
  final-repository-checklist.md
  ai-use.md
  final/
    requirements-baseline-v4.md
    final-requirements-specification.md
    final-requirements-specification.pdf
    final-traceability.md
    final-validation-summary.md
    requirements-evolution-summary.md
    project-retrospective.md
    models/
      [final selected models]
  presentation/
    video-link.md
```

Earlier sprint folders and GitHub Issue/PR history must remain available.

## 14. REQUIRED GITHUB EVIDENCE

Before submission, ensure that:

* Baseline v3.0 remains tagged;
* final baseline changes are made through a meaningful pull request;
* another team member reviews the final-baseline PR;
* important audit corrections can be traced to commits/Issues where practical;
* active requirement Issues agree with Baseline v4.0;
* rejected/retired/replaced requirements retain history;
* CR-INSTR-01 and its affected requirements remain linked;
* the final tag `requirements-baseline-v4.0-final` is created after the final PR is merged;
* the root README points clearly to the final package.

GitHub is part of the requirements evidence trail, not merely a file upload location.

## 15. FINAL SUBMISSION CHECKLIST

Before the deadline, verify:

* [ ] Sprint 3 feedback has been addressed or explicitly deferred.
* [ ] Final consistency audit is complete.
* [ ] Unresolved uncertainty is documented honestly.
* [ ] Baseline v4.0 uses stable requirement IDs.
* [ ] Final specification is integrated rather than copied from old sprint files.
* [ ] Functional and quality requirements agree with acceptance/fit criteria.
* [ ] Models reflect the final baseline.
* [ ] Traceability links refer to current artifacts.
* [ ] Validation summary reflects actual evidence.
* [ ] Instructor change-request effects are visible in final history.
* [ ] Final repository is easy to navigate.
* [ ] Final baseline PR has been reviewed and merged.
* [ ] `requirements-baseline-v4.0-final` tag exists.
* [ ] Final specification PDF opens correctly.
* [ ] Recorded video is 10-12 minutes and accessible to the teaching team.
* [ ] Every team member speaks meaningfully in the video.
* [ ] `ai-use.md` is complete.
* [ ] Each student submits the confidential peer evaluation.

## 16. MARKING

Sprint 4 has two separately assessed components:

* **Final Requirements Package:** 6%
* **Recorded Final Presentation:** 3%

Detailed marking rubrics are provided separately.

The final submission is evaluated primarily on the quality of Requirements Engineering reasoning, integration, consistency, evidence, traceability, and professional handoff - not on document length, UI polish, or programming sophistication.