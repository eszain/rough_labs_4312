# Lab 10: Pre-Change Checkpoint, Traceability Audit, and Change-Request Intake

Project: Public Transit Lost and Found System (Group 11)  
Course: EECS 4312 (Software Requirements Engineering), Fall 2026  
Date: November 19, 2026  
Team Members: Mohammad Zain Al Syed, Muhammad Sufyan, Anirudh Sundar  
Repository: EECS4312F26/eecs4312-project-group-11  
Deliverable: labs/lab10/change-intake.md  

---

## 1. Pre-Change Checkpoint Confirmation

* Tag name: `requirements-baseline-v2.1-prechange`
* Repository target commit: `5728de0` (on branch `main`)
* Tag timestamp: November 19, 2026, before 4:00 PM
* Baseline status: Frozen. The pre-change baseline comprises 37 selected requirements (2 business, 6 stakeholder, 14 functional, and 15 quality requirements) and 2 deferred functional requirements (FR-010 and FR-011).
* Scope of v2.1 corrections: Commit `5728de0` added [doc/sprint3/sprint2-feedback.md](../../doc/sprint3/sprint2-feedback.md), resolving the 8 priority corrections from Sprint 2 grading feedback (reconciling 37 baseline members vs 31 first-release operational requirements, qualifying the 90-day retention rule as a provisional team policy assumption, and binding QR-014 contact permission to FR-015 clarification outreach).
* Change discipline confirmation: No baseline requirements, scenarios, or models have been altered to anticipate or accommodate the upcoming change request. All requirements remain in their frozen pre-change state pending formal change-request intake.

---

## 2. Activity A: Traceability Audit

We sample three high-priority functional requirements and one quality requirement. Each chain demonstrates backward traceability to evidence and stakeholder goals, and forward traceability to scenarios, models, acceptance criteria, validation tests, and tracking issues.

### Sample 1: FR-001 (Accountable Found-Item Intake)

* Priority: Must
* Requirement statement: The system shall allow authorized frontline staff to create a recovered-item record bound to a unique physical tag, initial custodian, intake location, and intake time.
* Backward traceability:
  - Origin / Evidence: Elicitation finding `ELIC-02 SYS-01` (station intake paper logs) and simulated walkthrough `S-02` (unconfirmed custody transfers across shifts).
  - Stakeholder / Goal: Frontline Operators (STK-02) and Station CSAs (STK-03); Goal `G-12` (Accountable shift intake within 45 seconds) under `G-10` (Custody accountability).
  - Business Requirement: Refines `BR-001` (Authoritative recovery records).
* Forward traceability:
  - Scenario / Use Case: [UC-02 Frontline Recovered Property Intake and Custody Handover](../../doc/sprint1/scenarios-use-cases.md#uc-02-frontline-recovered-property-intake-and-custody-handover), Main Success Scenario steps 1 to 3.
  - Behavioral and Domain Models: Domain Model ([Domain_Model.drawio.png](../../doc/sprint1/models/Domain_Model.drawio.png)) shows the `FoundItem` entity bound to `BarcodeTag` and `Custodian`; Behavioral Model Staff Handling ([Behavioral_Model_Staff_Handling.drawio.png](../../doc/sprint1/models/Behavioral_Model_Staff_Handling.drawio.png)) models the initial binding event.
  - Acceptance Criterion: `AC2-FR-001` in [doc/sprint2/traceability.md](../../doc/sprint2/traceability.md). Verifies unique tag binding, rejection of active duplicate tags, and immutable preservation of initial custodian and timestamp upon subsequent detail enrichment.
  - Validation Evidence / Test: Test scenario `RT-001` in [doc/sprint3/validation/requirements-tests.md](../../doc/sprint3/validation/requirements-tests.md). Validates system rejection when an operator scans an already registered barcode tag.
  - GitHub Tracking: Issue [#7](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/7).

### Sample 2: FR-003 (Recorded Ownership Decision)

* Priority: Must
* Requirement statement: The system shall require an authorized Claims Officer to record Approved, Rejected, or Pending Clarification for an item-claim association with actor, timestamp, and a reason before using that decision in release authorization.
* Backward traceability:
  - Origin / Evidence: Simulated elicitation `S-03` (competing claims and unrecorded officer notes) and decision `D-004` (separating algorithmic candidate ranking from legal release authorization).
  - Stakeholder / Goal: Claims Officers (STK-04) and Claimants (STK-01); Goal `G-22` (Authorized property release) and Goal `G-23` (Fair claim review with right to clarify).
  - Business Requirement: Direct prerequisite for `BR-002` (Authorized property release).
* Forward traceability:
  - Scenario / Use Case: [UC-03 Central Ownership Verification and Property Return](../../doc/sprint1/scenarios-use-cases.md#uc-03-central-ownership-verification-and-property-return), Main Success Scenario steps 3 to 5.
  - Behavioral and Goal Models: Behavioral Model Ownership Verification ([Behavioral_Model_Ownership_Verification.drawio.png](../../doc/sprint1/models/Behavioral_Model_Ownership_Verification.drawio.png)) shows transitions between Candidate, Pending Clarification, Approved, and Rejected; Goal Model ([Goal-Model.png](../../doc/sprint2/models/Goal-Model.png)) links G-22 directly to staff decision logging.
  - Acceptance Criterion: `AC2-FR-003` in [doc/sprint2/traceability.md](../../doc/sprint2/traceability.md). Asserts rejection of decision submissions lacking an officer ID or justification; confirms only an Approved decision state enables the in-person release workflow (FR-013).
  - Validation Evidence / Test: Test scenario `RT-003` in [doc/sprint3/validation/requirements-tests.md](../../doc/sprint3/validation/requirements-tests.md). Tests that attempting counter release for a claim in Pending Clarification or Rejected state blocks completion.
  - GitHub Tracking: Issue [#10](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/10).

### Sample 3: FR-014 (Disputed-Claim Release Block)

* Priority: Must
* Requirement statement: When authorized staff record two or more unresolved claims to the same item as competing, the system shall block release until an authorized supervisor records a reasoned resolution of that dispute, within 3 business days of the dispute being recorded.
* Backward traceability:
  - Origin / Evidence: Elicitation interview `S-03`, goal analysis decision `GA-02` (replacing automatic similarity score locks with explicit officer dispute triggers), and Sprint 1 grading feedback finding F1.
  - Stakeholder / Goal: Claims Officers (STK-04) and Claims Supervisors (STK-05); Goal `G-22` (Authorized release) and Goal `G-23` (Fair review).
  - Negotiation Origin: Negotiation decision `ND-02` in [doc/sprint2/negotiation.md](../../doc/sprint2/negotiation.md) establishing the 3-business-day supervisor turnaround limit.
* Forward traceability:
  - Scenario / Use Case: [UC-03 Central Ownership Verification and Property Return](../../doc/sprint1/scenarios-use-cases.md#uc-03-central-ownership-verification-and-property-return), Exception Flow 3b (Competing claims lock).
  - Dependency Model: Structural links `D-15`, `D-16`, and `D-28` in [doc/sprint2/dependencies.md](../../doc/sprint2/dependencies.md) showing FR-014 acting as a mandatory gate for BR-002 and FR-013.
  - Acceptance Criterion: `AC2-FR-014` in [doc/sprint2/traceability.md](../../doc/sprint2/traceability.md). Asserts that recording a second competing claim immediately locks both in-person pickup (FR-013) and remote dispatch (FR-010); verifies that standard Claims Officers cannot lift the lock without Supervisor role authorization.
  - Validation Evidence / Test: Test scenario `RT-006` in [doc/sprint3/validation/requirements-tests.md](../../doc/sprint3/validation/requirements-tests.md). Simulates two distinct claimants claiming the same high-value mobile phone; confirms release is blocked for both claimants until formal supervisor adjudication.
  - GitHub Tracking: Issue [#28](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/28).

### Sample 4: QR-003 (Authorized Access and Private Disclosure)

* Priority: Must
* ISO 25010 Characteristic: Security (Confidentiality and Authorization)
* Requirement statement: The system shall authorize each request against the user's current role and permitted records. Claimants shall access private claims only after authentication or verification of control over the registered contact channel. Staff shall access only records permitted for their assigned duties. Public responses shall contain only approved catalogue fields and redacted images.
* Backward traceability:
  - Origin / Evidence: Baseline v1.0 `R-021`, Conflict `C-01` (balancing public catalog browsing against protecting distinguishing marks), and Change `CH-07` (restricted public field allowlist).
  - Stakeholder / Goal: Passengers (STK-01), Claims Officers (STK-04), and Privacy Officer (STK-06); Goal `G-42` (Permitted use of private information) and Goal `G-22` (Authorized release).
  - Negotiation Origin: Negotiation decision `ND-01` in [doc/sprint2/negotiation.md](../../doc/sprint2/negotiation.md).
* Forward traceability:
  - Scenario / Use Case: [UC-01 Passenger Lost Item Reporting and Tracking](../../doc/sprint1/scenarios-use-cases.md#uc-01-passenger-lost-item-reporting-and-tracking) (status lookup authorization) and [UC-03](../../doc/sprint1/scenarios-use-cases.md#uc-03-central-ownership-verification-and-property-return) (role permission check).
  - Context and Quality Constraint Models: Context Model ([Context_Model.drawio.png](../../doc/sprint1/models/Context_Model.drawio.png)) delineating passenger versus staff boundaries; Quality Constraint Matrix in [doc/sprint2/dependencies.md](../../doc/sprint2/dependencies.md) showing QR-003 constraining 8 functional endpoints.
  - Fit Criterion: `FIT2-QR-003` in [doc/sprint2/quality-requirements.md](../../doc/sprint2/quality-requirements.md#qr-003--authorized-access-and-private-disclosure). Exercises the role/action matrix across 24 test cases; asserts zero disclosure of serial numbers, unique scratches, or personal contact data on public API endpoints.
  - Validation Evidence / Test: Test scenario `RT-008` in [doc/sprint3/validation/requirements-tests.md](../../doc/sprint3/validation/requirements-tests.md). Automated payload scan asserting that public search responses contain only approved category, date, and general description fields.
  - GitHub Tracking: Issue [#16](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/16).

---

## 3. Activity B: Orphan and Coverage Audit

We evaluate three specific areas of our traceability graph to identify potential coverage gaps, missing links, or unoperationalized requirements, and document how our baseline addresses them.

### Finding 1: Traceability Gap Between Goal G-15 (Final Disposition) and Police Liaison Operations
* Identified issue: Goal `G-15` requires accountable disposition for items that cannot be returned to passengers, including transfer to municipal police services for suspected stolen property or weapons. While `FR-009` requires logging police badge numbers and acknowledgment references, the police liaison authority (`STK-08`) possesses no direct interface or electronic handover endpoint in our system boundary.
* Analysis and justification: Physical handover to police is conducted in person at the central facility. The system captures the event as an administrative disposition record backed by physical receipt documentation. Creating an automated API connection to municipal police records was determined to be out of scope in our Vision and Scope document (Section 5, police investigations and external justice IT systems). The trace link from G-15 to FR-009 is sound for internal inventory accountability, but the external police verification loop relies on manual document references rather than automated data exchange.

### Finding 2: Missing Constraint Link Between QR-014 (Contact Consent) and FR-015 (Clarification Follow-Up)
* Identified issue: In Baseline v2.0, `QR-014` (permission for optional contact) was formally mapped to automated status notifications (`FR-012`), but was omitted from the dependency ledger for `FR-015` (accessible telephone and alternative clarification outreach). This created a potential compliance ambiguity: if a claimant declines optional email or SMS contact, can staff still initiate electronic clarification outreach under FR-015?
* Analysis and justification: We resolved this gap in our Sprint 2 feedback corrections ([doc/sprint3/sprint2-feedback.md](../../doc/sprint3/sprint2-feedback.md), item FB-06). We explicitly linked QR-014 as a governing constraint on FR-015. If a claimant withdraws or declines digital contact permissions, staff clarification outreach must occur via telephone or in person when the claimant visits the counter, while the claimant tracks report status through authenticated self-service lookup (`SR-003`). This ensures data privacy choices are respected consistently across both routine notifications and case-specific outreach.

### Finding 3: Algorithmic Semantics Gap in QR-013 (Useful Candidate Discovery)
* Identified issue: Functional requirement `FR-002` mandates ranking recovered property candidates based on category, date, location, and description keywords. Quality requirement `QR-013` establishes an ambitious fit criterion: ranking the true matching item within the top five positions for at least 18 of 20 reports across both complete and incomplete reporting groups. However, FR-002 does not operationalize requirements for synonym expansion, typographical tolerance, or color normalization.
* Analysis and justification: This represents an unoperationalized dependency between a quality fit target and its functional specification. Real-world transit reports contain subjective vocabulary (such as "satchel" versus "backpack", or "burgundy" versus "red"). Testing QR-013 on a raw database query would likely fail the 18/20 threshold without a text preprocessing or synonym dictionary component. We have categorized this in our Sprint 3 validation plan as a high-priority empirical test target: Phase A validation tests will establish whether the baseline ranking algorithm satisfies the fit threshold using representative transit test corpora, or whether FR-002 requires refinement to specify synonym handling.

---

## 4. Activity C: Change-Request Intake (In-Lab Placeholder)

*Note: This section will be completed during the lab period (32 to 57 minutes) immediately following official release of CR-INSTR-01 by the course instructor / TA.*

### 4.1 Change Request Metadata
* Change Request Identifier: `CR-INSTR-01`
* Official Title: [To be entered upon release]
* Issuing Authority: Course Instructor / TA
* Time of Release: [To be entered upon release]
* Verbatim Text of Change Request:
> [Paste official text here verbatim without alteration]

### 4.2 Ambiguities, Unclear Terminology, and Questions for Change Authority
* Ambiguous terms identified:
  1. [Term 1 and why its interpretation is uncertain]
  2. [Term 2 and why its interpretation is uncertain]
* Operational and technical assumptions:
  1. [Assumption made by team to proceed with analysis]
  2. [Assumption made by team to proceed with analysis]
* Questions submitted to instructor / TA:
  1. [Question clarifying scope, policy, or system boundary]
  2. [Question clarifying compatibility with existing baseline]

### 4.3 Initial Impact Boundary (Without Editing Baseline)
* Directly affected goals:
  - [Goals in doc/sprint2/goals.md impacted by change]
* Directly affected functional and stakeholder requirements:
  - [Requirements in Baseline v2.0/v2.1 impacted]
* Directly affected quality requirements and constraints:
  - [ISO 25010 characteristics and fit criteria impacted]
* Second-order and ripple impact areas to investigate during Sprint 3 Phase B:
  - [State machine transitions, custody transfers, third-party interfaces, database schemas]
* Impact summary statement:
  - [Concise statement defining the boundary of proposed change before formal impact analysis]

---

## 5. TA Verification and Sign-Off

* Pre-change checkpoint tag verified by TA: [ Yes / No ]
* TA Name / Initials: ____________________
* Timestamp of Verification: ____________________
* Authorization to proceed with CR-INSTR-01: [ Authorized / Pending ]

