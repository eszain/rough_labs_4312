# Public Transit Lost-and-Found System
## Final Requirements Specification

EECS 4312 · York University · Group 11 · December 6, 2026  
Version 4.0 · Final written specification  
Document baseline **v4.0** · [Repository release record](../final-repository-checklist.md)

**Contents.** [1. Document control](#1-document-control-and-executive-summary) · [2. Problem and scope](#2-problem-business-context-and-scope) · [3. Stakeholders](#3-stakeholders-and-goals) · [4. Context](#4-context-assumptions-dependencies-and-constraints) · [5. Conventions](#5-requirements-conventions-and-organization) · [6. Business](#6-business-requirements) · [7. Stakeholder needs](#7-stakeholder-requirements) · [8. Functions](#8-functional-requirements-by-capability) · [9. Quality](#9-quality-requirements-and-fit-criteria) · [10. Data and interfaces](#10-data-and-external-interface-requirements) · [11. Scenarios](#11-scenarios-and-behavioral-expectations) · [12. Models](#12-requirements-models) · [13. Release](#13-prioritization-and-first-plausible-release) · [14. Validation](#14-verification-and-validation) · [15. Traceability](#15-traceability) · [16. Evolution](#16-requirements-evolution-and-change-history) · [17. Open issues](#17-policy-decisions-and-evidence-limits)

## 1. Document control and executive summary

A rider reports a backpack without knowing the bus number. Two similar bags are in storage. One has already been approved for pickup when a depot evacuation moves it. A usable recovery service must tell the rider what to do next, give the officer enough private evidence to decide ownership, and tell the releasing employee whether that specific bag is actually there. This specification defines those decisions and the evidence each requires.

**Audience and purpose.** Agency product owners can decide release scope and policy. Designers can identify entities and authority boundaries. Testers can follow each ID to a measurable criterion. Maintainers can reconstruct why an obligation changed. Group 11 members are Mohammad Zain Al Syed, Muhammad Sufyan, Anirudh Sundar and Zuhaib Khan.

| Version / milestone | Change and review record |
|---|---|
| v1.0 · Oct 25 | We established 28 typed requirements through elicitation and baseline review. |
| v2.0 · Nov 8 | We revised goals, quality criteria, dependencies and priorities. 31 items entered the first release. |
| v2.1-prechange · Nov 19 | Checkpoint at 5728de0 retained the v2 text and feedback register. Inspection and validation were documented after the instructor change arrived. |
| v3.0 · Nov 29 | Reviewed PRs #45 and #46. CR-INSTR-01 introduced emergency transfers. Marker confirmed the tag on assessed commit 791ef944ebc3. |
| v4.0 · Dec 6 | Clarifies the dispute deadline, per-tag receipt conflict and channel-specific consent. Records the acceptance evidence and GitHub Issue references for each requirement. |

## 2. Problem, business context and scope

Passengers know what they lost, while different employees know what was found, where it moved and who collected it. A report, a candidate match and a confirmed handover refer to different events. Treating any two as equivalent can disclose private evidence, send a rider to the wrong depot or release property to the wrong person.

**Objectives.** Keep a searchable history for both reports and items, permit legitimate reporting with incomplete trip details, give claimants a protected next action, and allow a reviewer to reconstruct every release. First-release scope includes restricted catalogue discovery, staff ranking and decisions, custody and emergency reconciliation, disputes and in-person return.

**Boundary.** The system records custody and authorization. Transit operations move the property. Authorized staff inspect evidence and acknowledge the handover. Agency policy sets permissible evidence, custody authority and retention. Fleet dispatch, investigations, legal title decisions, payment processing and physical delivery are external. Automated claimant notices and courier/payment integration lie outside the first release.

## 3. Stakeholders and goals

| Stakeholder | Need, influence and resulting requirement | Evidence basis |
|---|---|---|
| Rider / claimant | Report with approximate details (G-11), discover a candidate (G-26), and obtain a private next action (G-41/42). SR-001/003/005 and FR-016 preserve participation without revealing the ownership test. | Public feedback and simulated claimant walkthrough. |
| Operator, station customer service agent and depot receiver | Resume intake after interruption and distinguish intended destination from confirmed responsibility (G-12/13/16). FR-001/023/024 bind events to the same tag. | Existing-system comparison, scenario replay, instructor change. |
| Claims Officer | Review a selected association and retain a reason for Approved, Rejected or Pending Clarification (G-22/23). FR-002/003/015 separate discovery from judgment. | Ownership scenario and peer inspection. |
| Claims Supervisor | Resolve competing claims and retain a separate custody hold when receipts conflict. FR-014/025 qualify BR-002. | State-model replay and provisional resolver interpretation P-6. |
| Transit management, privacy and IT staff | Reconstruct release while minimizing retained evidence (G-14/42). QR-001/003/004/016 constrain staff and public interfaces. | Goal/conflict analysis and proposed policies requiring agency confirmation. |

The claimant benefits from a quick answer, while an officer needs a private distinguishing fact. SR-003 lets the rider know how to reply while withholding the expected answer. The same privacy boundary applies to catalogue fields. The supervisor can inspect attributed events without retaining a copy of every identity document.

## 4. Context, assumptions, dependencies and constraints

![System boundary and information flows](../models/context.svg)

The claimant supplies report data and proof of channel control. Staff supply physical tag, receipt and decision evidence. Agency policy determines what may be published, retained or released. A change in provider outcome may affect a notification, while a pickup still depends on the current committed claim and custody records.

| Working assumption | Consequence if false | Decision route |
|---|---|---|
| A depot can record departure while the receiver is offline. A signed, minimal per-batch manifest survives the move. | Dual outage would leave a gap before In Transit can be asserted. | U01/U02. The supported course case has an available sender. Operations and privacy own the physical handling rules. |
| The last confirmed custodian remains responsible. The transporter is recorded separately. | Recovery staff could assign a missing item to a depot that never received it. | U01. The course replay assigns an unreceived tag to its last confirmed custodian and a named follow-up owner. |
| Pickup means eligibility at a location. The current requirement set assumes no appointment-booking interface. | Existing bookings could survive an emergency relocation. | U03. Protected lookup reflects eligibility. Appointment scheduling is outside this release. |
| The operating assumption is access to approved role, retention, category and calendar policies. | An unapproved field could be published, or a deadline calculated on the wrong day. | U04/07/12. Require versioned policies. Deny unapproved disclosures. |

## 5. Requirements conventions and organization

BR identifies a business outcome, SR a stakeholder need, FR an observable system function, and QR a quality constraint. The number is stable across rewrites. Historical R numbers and retired CON identifiers remain available in the [baseline register](requirements-baseline-v4.md). Each ID below links to its statement, acceptance/fit criterion, confidence, dependencies and Issue. GitHub Issues carry management history. The reviewed and tagged baseline controls the wording for a released version.

**Status and priority.** Selected identifies product membership. First release identifies activation. A selected later-release item can still be a Should. A conditional Must binds when its parent capability or triggering event is active. Deferred product options remain tracked. Retired IDs retain their lineage. Validated evidence and Ready test designs are separate from these selection states.

**Evidence.** Documented public feedback describes observed pain points. Existing-service analogy informs plausible workflows. Team role-play and analytical replay test internal logic. Agency policy and numerical pilot targets remain assumptions unless separately approved or measured. Instructor CR conditions set course obligations. V identifies a validation activity and RT a requirements-based test. AC2/FIT2 labels in earlier records identify lineage; follow the linked v4 criterion for its current wording.

## 6. Business requirements

**[BR-001](requirements-baseline-v4.md#br-001) · Authoritative recovery records.** The system shall maintain a separately identifiable, searchable authoritative record for each loss report and recovered item, preserving its applicable lifecycle history and explicit links to associated claims.

Prevents conflicting station and claim records; a loss report is unassigned a physical storage bin. Management and Claims Officers; G-14 (Reconstructable history), G-41 (Current updates). Priority: Must. Evidence: V1; G-10/G-40; F1 §4.2.

**[BR-002](requirements-baseline-v4.md#br-002) · Authorized property release.** The system shall permit release only against a current ownership approval recorded by authorized staff for the claimant and item, with no unresolved release restriction.

Prevents similarity, an old approval, or a completed review without resolution from authorizing handover. Claimants and Claims Officers; G-22 (Authorized release). Priority: Must. Evidence: V1; G-22; GA-02; CH-02.

## 7. Stakeholder requirements

**[SR-001](requirements-baseline-v4.md#sr-001) · Flexible loss reporting.** The system shall accept a loss report containing category, description, approximate loss-date window and contact information, with route, vehicle, station and photographs optional.

Allows legitimate reporting when exact travel details are unavailable. Claimants; G-11 (Incomplete travel reporting). Priority: Must. Evidence: V1; ELIC-01 PF-05; ELIC-03 S-01; G-11.

**[SR-002](requirements-baseline-v4.md#sr-002) · Report reference and receipt.** After a loss report is durably accepted, the system shall provide its claimant with a unique persistent reference and receipt identifying that report.

Supports follow-up without re-entering a report; token length is not a stakeholder outcome. Claimants; G-11 (Report participation), G-44 (Protected lookup). Priority: Must. Evidence: V1; ELIC-01 PF-01; ELIC-03 S-01; F1 §4.3.

**[SR-003](requirements-baseline-v4.md#sr-003) · Protected current-status lookup.** The system shall show the claimant the current permitted processing status and next action for their referenced report after authentication or proof of control of its registered contact channel. While the item linked to the claim is In Transit (FR-023), the system shall show the claim as delayed and being relocated, with its next action, and never as ready for pickup.

A reference and a known email address alone do not establish access rights. Claimants; G-41 (Current updates), G-42 (Private information). Priority: Must. Evidence: V1; G-41/G-44; GAP-04; QR-003.

**[SR-004](requirements-baseline-v4.md#sr-004) · Confirmed custody transfers.** The system shall track each handover from initiation through receipt or discrepancy reconciliation, recording sender, intended receiver, location and time, retaining the last confirmed custodian until receipt is acknowledged, and requiring attributed reconciliation before closing a discrepancy.

An intended destination must not be mistaken for confirmed possession. Operators, CSAs and Claims Officers; G-13 (Clear handover responsibility). Priority: Must. Evidence: V1; ELIC-03 S-02; O-02; CH-03; GAP-01.

**[SR-005](requirements-baseline-v4.md#sr-005) · Restricted public catalogue.** The system shall expose recovered items through a public catalogue limited to the approved category-specific public attributes, excluding claimant information and details reserved for ownership verification. A category is published only after the Privacy Officer approves its public field list, and an image is published only after it passes the approved redaction checklist.

Supports discovery without supplying answers to ownership challenges. Claimants and Privacy Officer; G-26 (Passenger discovery), G-42 (Privacy). Priority: Should. Evidence: V1; L8 phased-catalogue decision; C-01; CH-07.

**[SR-006](requirements-baseline-v4.md#sr-006) · Catalogue search and filtering.** The system shall allow passengers to search the permitted public catalogue by category, published transit line/station, date range and descriptive keywords, searching approved public fields only.

Makes restricted browsing useful; filters must not expose private attributes. Claimants; G-26 (Passenger discovery). Priority: Should. Evidence: V1; ELIC-01 PF-02; L8 priority adjustment; G-26.

## 8. Functional requirements by capability

### Intake, location and final disposition

**[FR-001](requirements-baseline-v4.md#fr-001) · Accountable found-item intake.** The system shall allow authorized frontline staff to create a recovered-item record bound to a unique physical tag, initial custodian, intake location and intake time.

**[FR-007](requirements-baseline-v4.md#fr-007) · Current storage location.** The system shall maintain one current physical storage-location identifier for each recovered item confirmed held at a transit storage facility.

**[FR-009](requirements-baseline-v4.md#fr-009) · Authorized final disposition.** The system shall record a recovered item’s final disposition with authorized actor, timestamp and applicable policy/decision reference; police transfers shall additionally require the receiving authority’s identity and acknowledgment reference.

### Discovery, review and fair progress

**[FR-002](requirements-baseline-v4.md#fr-002) · Candidate match ranking.** The system shall rank plausible recovered-item candidates for an active loss report using available category, date, location and descriptive attributes, presenting the results as candidates for staff review rather than ownership decisions. Staff selection of one ranked candidate shall create the item–claim association that FR-003 reviews; producing the ranked list alone shall create none.

**[FR-016](requirements-baseline-v4.md#fr-016) · Passenger candidate referral.** The system shall allow an authenticated or contact-verified claimant to associate a selected public catalogue item with their loss report for staff ownership review without exposing private item evidence or granting approval.

**[FR-003](requirements-baseline-v4.md#fr-003) · Recorded ownership decision.** The system shall require an authorized Claims Officer to record Approved, Rejected or Pending Clarification for an item–claim association with actor, timestamp and a reason before using that decision in release authorization.

**[FR-004](requirements-baseline-v4.md#fr-004) · Urgent-item classification.** The system shall classify reports and recovered items using management-defined urgent categories, including medications, mobility aids, passports and keys in the initial team policy.

**[FR-005](requirements-baseline-v4.md#fr-005) · Urgent review with waiting-time escalation.** The system shall prioritize urgent review tasks while flagging standard claims at the management-defined waiting threshold; retain the flag until assignment or a reasoned schedule naming a reviewer and next review time, and reflag when that review time passes without review.

**[FR-014](requirements-baseline-v4.md#fr-014) · Disputed-claim release block.** When authorized staff record two or more unresolved claims to the same item as competing, the system shall immediately block release. The authorized supervisor’s resolution deadline is three business days from the recorded dispute. At the deadline, the system shall flag an unresolved dispute for escalation and keep the block in force. Only a reasoned resolution recorded by an authorized supervisor clears this dispute block.

**[FR-015](requirements-baseline-v4.md#fr-015) · Accessible clarification follow-up.** For claims needing clarification, the system shall record telephone or an approved accessible alternative contact attempt, set a due time of 5 business days for the claimant's response, flag overdue follow-up, escalate an unreachable claimant to a named owner, retaining Pending Clarification until an authorized staff member records a reasoned decision.

### Emergency departure, reconciliation and pickup

**[FR-023](requirements-baseline-v4.md#fr-023) · Emergency departure record.** When a user in the departure-authorizer role initiates an emergency transfer, the system shall record a transfer reference, the departing items, their last confirmed custodian, the transporter, the intended destination, the authorizer and the departure time, and shall mark each item In Transit without changing its last confirmed custodian.

**[FR-024](requirements-baseline-v4.md#fr-024) · Post-restoration receipt reconciliation.** After service restoration, the system shall allow an authorized receiver to record each item of an emergency transfer as received, missing or redirected, with the captured receipt time and the entry time, as new attributed records that leave the departure record unchanged. A missing item shall stay with its last confirmed custodian and be assigned to a named owner for follow-up.

**[FR-025](requirements-baseline-v4.md#fr-025) · Custody-discrepancy resolution.** When receipt reports for the same item conflict (identical repeats are covered by QR-011), the system shall record a custody discrepancy, keep custody unconfirmed and block release until the Claims Supervisor records a reasoned resolution.

**[FR-013](requirements-baseline-v4.md#fr-013) · Acknowledged in-person return.** The system shall mark an in-person return completed only after authorized staff record the actual handover time, staff identity, claimant acknowledgment and the identity-check method required by the applicable pickup policy, and only when the item’s custody is confirmed at the location where it is released.

### Selected for a later release

**[FR-006](requirements-baseline-v4.md#fr-006) · Urgent staff alerts.** After an urgent item is durably added to central inventory, the system shall create a persistent alert for the on-duty review role, retaining it for acknowledgment if no staff session is active.

**[FR-008](requirements-baseline-v4.md#fr-008) · Applicable processing guidance.** The system shall display management-approved guidance for the applicable transit service on reporting and status views, identifying estimated intervals as estimates and displaying a contact/next step when no applicable estimate exists.

**[FR-012](requirements-baseline-v4.md#fr-012) · Claim notification outcomes.** For an eligible Match Found, Claim Approved or Ready for Pickup event, the system shall queue an update through a permitted claimant channel and record its attempts and supported delivery outcomes, exposing failed/unknown outcomes to staff and suppressing or replacing superseded messages before retry.

### Deferred product options

**[FR-010](requirements-baseline-v4.md#fr-010) · Courier dispatch and delivery outcome.** For an approved remote return, the system shall track approved address, carrier and reference, distinguish acknowledged carrier handoff from confirmed delivery, and keep failed/lost delivery incomplete with a named exception owner and recorded follow-up action.

**[FR-011](requirements-baseline-v4.md#fr-011) · Paid-delivery release gate.** When courier delivery is chargeable, the system shall prevent carrier release until an authoritative payment confirmation linked to that dispatch is recorded; unknown or failed payment shall not satisfy the gate.

The [shared time policy](requirements-baseline-v4.md#shared-time-policy) defines the clock for FR-014 and FR-015. Expiry escalates a dispute or flags a clarification follow-up. Neither timer authorizes release or rejects a claim.

## 9. Quality requirements and fit criteria

Each fit criterion below defines the observable result for a check. In a 30-day month, QR-008 allows at most 216 non-passing minutes per function. QR-010 counts each operation separately so fast catalogue searches cannot mask slow report receipts. QR-013 scores each completeness group separately for the same reason. We proposed these service and ranking targets; the agency has not adopted them. Its inclusion does not establish operational performance. The linked baseline identifies the constrained functions, confidence and source. QR-008 is outside the first release. QR-012 and QR-014 activate with optional automated contact.

### QR-001 · Accountable audit history

**Security — accountability and integrity.** The system shall retain an attributed audit record for each committed staff action before acknowledging that action as successful, limited to actor, action, affected record, time, outcome and decision reference, with no claimant contact detail. Corrections shall create a new attributed record rather than overwrite the original. An action whose required audit record cannot be retained shall not be acknowledged or committed as successful.

**Conditions.** Normal operation, concurrent requests, and interruption before or after a change is committed. Audit-service failure is included.

**Fit criterion.** Every committed staff action has a durable ordered actor/action/record/time/outcome audit record before success acknowledgment; ordinary alteration is denied. Test failures and retries. Late emergency-transfer manifest entries record both the captured time and the entered time; reconciliation appends records and never edits the departure record (C3, FR-024). denial of ordinary edits/deletions does not prohibit a separately authorized QR-004 retention operation. That operation records a minimal disposal event without reproducing the removed data. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-001--accountable-audit-history).

**Application.** FR-001/003/007/009/013/014 (Staff actions); constrained by QR-004 (Retention), QR-016 (Minimum audit content). [QR-001](requirements-baseline-v4.md#qr-001).

### QR-003 · Authorized access and private disclosure

**Security — confidentiality and authorization.** The system shall authorize each request against the user's current role and permitted records. Claimants shall access private claims only after authentication or verification of control over the registered contact channel. Staff shall access only records permitted for their assigned duties; administrator status alone shall not authorize claim decisions. Public responses shall contain only approved catalogue fields and redacted images. Knowledge of a reference or contact address alone shall not grant private access.

**Conditions.** Test unauthenticated visitors, two separate claimants, Frontline Operators, Station CSAs, Claims Officers, supervisors, and System Administrators. Include own and other claimants' records, altered record identifiers, expired/revoked sessions, and direct service requests.

**Fit criterion.** All allowed matrix cases succeed; denied cases disclose/change nothing protected. Revocation applies on the next request; public responses omit seeded private values. The approved role matrix adds the departure authorizer, the authorized receiver and the discrepancy resolver (the Claims Supervisor, provisional P-6) for FR-023 to FR-025. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-003--authorized-access-and-private-disclosure).

**Application.** SR-003 (Private lookup), SR-005 (Catalogue), FR-003 (Decisions), FR-014 (Supervisor resolution); authentication provider and approved role matrix. [QR-003](requirements-baseline-v4.md#qr-003).

### QR-004 · Policy-based personal-data retention

**Security — confidentiality.** The system shall apply the effective retention rule to each eligible record, preserve only information explicitly permitted by that rule, and record the action without copying the removed personal data into the audit history. Claimant contact detail shall be removed at claim closure, and case material and the minimal audit record shall be retained for 90 calendar days after closure unless an active authorized hold applies. Active authorized holds shall suspend the applicable action. The retention schedule shall align with MFIPPA before live use. Restored data shall undergo retention reconciliation before being made accessible. Material whose authorized hold ends after its ordinary deadline shall be processed within 24 hours of the hold's release.

**Conditions.** Approved rules identify each data category, starting event, retention period, deletion/anonymization action, authorized hold grounds, and backup treatment. Include resolved claims, attachments, audit attribution, and unresolved claims that have their own approved rules.

**Fit criterion.** Controlled-clock expiry/hold/restore tests: eligible data is processed within 24 hours; managed stores and restored data respect deletion/anonymization and approved backup rules. The 90-day duration is a provisional team assumption. Approval remains open (U07). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-004--policy-based-personal-data-retention).

**Application.** QR-001 (Audit), BR-001 (Records), FR-009 (Disposition); approved data-category schedules/holds and managed backup inventory. The emergency-transfer manifest (FR-023, P-4) is a record class without an approved retention period. [QR-004](requirements-baseline-v4.md#qr-004).

### QR-005 · Payment-card data minimization

**Security — confidentiality.** The system shall prevent supported full card-number patterns from being persisted in free text or operational logs, retaining at most issuer information and the last four digits. Card images shall not become public unless every field restricted by the approved card-image redaction checklist has been removed or obscured. Payment confirmation shall use a provider reference rather than a card number.

**Conditions.** All report/intake/verification text inputs, previews, diagnostics, and attachment-publication paths; no payment-card processing is performed in these fields. For image fixtures, seed visible card numbers, cardholder names, expiry dates, card verification codes, and signatures when present; the publication redaction checklist requires Privacy Officer approval.

**Fit criterion.** All synthetic Luhn-valid 13–19-digit test patterns, with supported separators, are blocked/sanitized before persistence; reviewed public images meet the redaction checklist. the test corpus includes a named non-card control set of report references, dates, tag IDs and ordinary descriptions that do not satisfy the prohibited pattern. Every such control must be accepted without alteration. A non-card value that collides with the prohibited pattern uses a permitted alternative description; the original is not silently retained or exempted. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-005--payment-card-data-minimization).

**Application.** SR-001 (Reports), FR-001 (Intake), FR-003 (Notes), SR-005 (Public images); redaction review and QR-016 (Broader minimization). [QR-005](requirements-baseline-v4.md#qr-005).

### QR-006 · Protected transmission

**Security — confidentiality and integrity.** The system shall transmit protected data only over encrypted, authenticated connections using the IT-approved security configuration. Failure to establish that protection shall stop the transfer without a plaintext fallback. Public notification content shall exclude ownership evidence and unnecessary personal details.

**Conditions.** Browser-to-service, service-to-storage, and enabled notification/payment/courier integrations, including certificate failure and attempted insecure connections.

**Fit criterion.** No seeded protected value is plaintext on an inventoried path; invalid credentials or insecure connections fail before transfer with no insecure fallback. the acceptance profile must enumerate each path, trusted endpoint identities, allowed protocol/configuration settings and prohibited fallback. Test expired, untrusted and wrong-endpoint credentials, missing protection and attempted fallback; each fails before protected payload transfer. A generic “IT approved” label alone is insufficient. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-006--protected-transmission).

**Application.** All protected network paths; SR-003 (Lookup), FR-012 (Notifications); IT trust configuration and provider interfaces. [QR-006](requirements-baseline-v4.md#qr-006).

### QR-007 · Protected stored information

**Security — confidentiality.** The system shall encrypt protected information at rest using the IT-approved configuration and restrict decryption capability to authorized services or roles. Keys shall not be stored with an unprotected copy of the data they protect.

**Conditions.** Normal operation, backup creation, restoration, and authorized export. Use an IT-reviewed inventory of persistent stores, attachments, backups, and temporary exports; encryption keys are outside the copied storage boundary.

**Fit criterion.** Copies of every inventoried store cannot recover protected values without separately authorized keys; authorized restoration succeeds. Ordinary roles cannot retrieve keys or unprotected backups. the acceptance profile must enumerate stores, encryption/key references and service roles. Test copied database, attachment, export and backup data without keys; test denied key access for ordinary roles and successful authorized restore. Retention governs how long data exists; encryption governs confidentiality while it exists. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-007--protected-stored-information).

**Application.** BR-001 (Records), QR-004 (Retention); persistent-store inventory, key custody and restoration arrangements. [QR-007](requirements-baseline-v4.md#qr-007).

### QR-008 · Passenger-service availability

**Reliability — availability.** Each function shall provide at least **99.5% monthly availability**. A working landing page alone does not count as an available reporting or lookup service.

**Conditions.** The deployed passenger service, measured over each UTC calendar month, **24 hours a day, including planned maintenance**. Synthetic accounts and fixtures exercise the real application path.

**Fit criterion.** Each function separately achieves 99.5% passing calendar-month minutes, including maintenance. A minute passes only if its functional probe succeeds within ten seconds; absent evidence is non-passing. Probe report submission and protected lookup separately once per minute. A missing probe needs independent telemetry of successful service for that minute to count as passing. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-008--passenger-service-availability).

**Application.** SR-001 (Reports), SR-002 (Receipt), SR-003 (Lookup); hosting and functional monitoring. [QR-008](requirements-baseline-v4.md#qr-008).

### QR-009 · Accessible passenger task completion

**Interaction capability.** The system shall allow each listed task to be completed without losing required information or controls. Inputs shall have programmatic labels; errors shall identify the affected field and corrective action; status changes and next steps shall be available to assistive technology. Recovery from a rate-limit block shall be completable in the same modes, including a staff-assisted unlock.

**Conditions.** Test at 320, 375, and 414 CSS-pixel viewport widths and 200% browser zoom on a 1280 CSS-pixel desktop viewport. Include keyboard-only use and one documented screen-reader/browser combination. Use synthetic cases with valid connectivity and, for protected tasks, authorized test access.

**Fit criterion.** Complete each stated task at 320/375/414 CSS px, 200% desktop zoom, keyboard-only and the declared screen-reader combination; no essential clipping, traps or inaccessible errors. Retain valid inputs after an error. Tasks cover report submission and correction, catalogue search, protected status, clarification or dispute next steps, and accessible unlock. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-009--accessible-passenger-task-completion).

**Application.** SR-001 (Reports), SR-003 (Lookup), SR-006 (Search), FR-008 (Guidance), FR-015 (Clarification); supported browser/assistive-technology matrix. [QR-009](requirements-baseline-v4.md#qr-009).

### QR-010 · Responsive passenger operations

**Performance efficiency — time behaviour.** The system shall return the first catalogue page or current status, or acknowledge a durably accepted report with its reference, without requiring a second submission.

**Conditions.** Production-like deployment with security and audit controls enabled and internal services available. Test using 10,000 found-item records, 10,000 loss reports, 100,000 custody/audit events, and 20 concurrent passenger sessions with 5 seconds of think time. Operation mix: 40% catalogue search, 40% protected status lookup, and 20% text-only report submission. Run a 5-minute warm-up and 30 measured minutes with at least 1,000 attempts per operation (extend if needed). Notification delivery and image-upload transfer are excluded from response timing.

**Fit criterion.** Under the catalogue’s defined dataset/load, each operation has at least 95% correct completions within two seconds and 99% within five seconds at the service boundary; errors/timeouts remain in the denominator. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-010--responsive-passenger-operations).

**Application.** SR-001/002 (Submission/receipt), SR-003 (Lookup), SR-006 (Search); enabled QR-003/006/007 security and declared deployment resources. [QR-010](requirements-baseline-v4.md#qr-010).

### QR-011 · Consistent recovery records

**Reliability — fault tolerance and recoverability.** The system shall preserve a single consistent outcome for each operation. Retrying the same operation shall not create a second handover or release. Pending receipt shall preserve the last confirmed custodian. Release shall be authorized against the current committed claim/dispute state.

**Conditions.** Test pending custody, acknowledged receipt, unresolved competing claims, withdrawn approval, returned property, and closed claims. Inject interruptions before persistence and after persistence but before acknowledgment; restart and repeat requests, including concurrent state changes.

**Fit criterion.** Interrupt/retry each state-changing path: no lost acknowledged change, duplicate release, contradictory active location or falsely confirmed custodian. A dispute committed before release blocks it. Receipt identity is the transfer reference and item tag. In batch B4, T7 received and T8 missing are independent outcomes and create no discrepancy. An identical repeat of the B4/T7 receipt produces one effective receipt. Incompatible reports for B4/T7 about the same receipt event open a discrepancy for T7, leave its custody unconfirmed and block its release (FR-025, RT-013). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-011--consistent-recovery-records).

**Application.** SR-004 (Custody), FR-007 (Location), FR-013 (Return), FR-014 (Dispute); QR-001 (Audit), QR-003 (Access). [QR-011](requirements-baseline-v4.md#qr-011).

### QR-012 · Reliable notification processing

**Reliability — fault tolerance.** The system shall preserve pending notification work, distinguish confirmed delivery, failure, and unknown outcome, and recheck current permitted status before every send/retry. It shall suppress or replace a superseded update and retain unresolved outcomes for staff follow-up.

**Conditions.** Enabled email/SMS provider integration, including a simulated outage and recovery; claim status remains accessible through protected lookup.

**Fit criterion.** Outage/restart tests preserve every event/outcome; superseded messages are not handed off after the final status check; duplicate receipts do not regress state; timeout never means confirmed delivery. An emergency departure (FR-023) supersedes a queued Ready for Pickup notice, which is suppressed or replaced at the final status check (C2, P-3; applies when FR-012 is enabled). permission withdrawal under QR-014 is a recorded suppression outcome, not delivery failure. It must not trigger attempts through a disallowed channel. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-012--reliable-notification-processing).

**Application.** FR-012 (Notifications), SR-003 (Current lookup), FR-014 (Dispute state), QR-014 (Contact permission); notification provider. [QR-012](requirements-baseline-v4.md#qr-012).

### QR-013 · Useful candidate discovery

**Functional suitability — functional appropriateness.** Under the defined test conditions, the system shall place the known matching item within the first **five** candidates for at least **18 of 20 reports in each completeness group**, including reports without exact route/vehicle details. Similarity shall not be presented as proof of ownership.

**Conditions.** A fixed, independently reviewed synthetic set of **40 reports with known matching items**, divided equally between complete descriptions and missing exact route/vehicle details. Each report is evaluated against **100 same-category found items**, including similar distractors. Include common phones/bags and distinctive items; freeze expected matches before tuning the ranking.

**Fit criterion.** At least 18/20 known matches in each complete/incomplete-report group appear in the top five against 100 same-category candidates. Scores never authorize release. Use the frozen independently reviewed corpus. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-013--useful-candidate-discovery).

**Application.** FR-002 (Ranking), SR-001 (Incomplete reports), FR-003 (Staff approval); frozen independently reviewed pilot corpus. [QR-013](requirements-baseline-v4.md#qr-013).

### QR-014 · Permission for optional contact

**Security — controlled use of claimant contact information.** The system shall record explicit channel-specific permission for optional automated contact and check the current permission before provider handoff; withdrawal shall prevent subsequent handoffs through that channel without blocking report submission or protected status lookup.

**Conditions.** The claimant is authenticated or contact-verified. Email and SMS preferences start off. Include queued messages, retries and concurrent preference changes. Claimant-requested verification is handled separately.

**Fit criterion.** Every optional send has a preceding active permission record identifying claimant, channel, purpose, time and notice version. In no-choice, withdrawn, changed-address and withdrawal-before-retry cases, no optional message is handed to the provider through the disallowed channel. The other permitted channel and protected lookup continue to work. A newly entered address is not treated as verified or opted in automatically. QR-014 is inactive while no optional automated contact channel is enabled, as in the first release. It applies to a channel as soon as FR-012, or automated electronic clarification under FR-015, is enabled on that channel. Whether necessary case communication counts as optional contact remains a decision for management and the Privacy Officer (FB-06). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-014--permission-for-optional-contact).

**Application.** FR-012 (Notifications), FR-015 (Clarification), SR-003 (Protected lookup), QR-012 (Retry integrity); O-03 outage/retry scenario extended with withdrawal. [QR-014](requirements-baseline-v4.md#qr-014).

### QR-015 · Resistance to automated misuse

**Security — resistance to unauthorized access and service abuse.** The system shall enforce the configured attempt and submission limits before disclosing private data or creating review work, return a non-disclosing response and recovery instruction, and avoid blocking unrelated claimants merely because they share a network address. A staff-assisted unlock using the QR-003 identity check shall lift a block immediately, and a block shall never end an existing authorized session.

**Conditions.** Apply the limits across concurrent requests. Allow five failed verification attempts per report/contact pair in a rolling 15-minute window and ten new reports or referrals combined per verified claimant in a rolling 10-minute window. Include claimants sharing a network and an existing authorized session in the test.

**Fit criterion.** After five failed verification attempts, further unauthenticated attempts for the same report/contact pair are refused until the rolling count falls below five; existing authorized sessions remain usable. The eleventh new report/referral inside ten minutes creates no new work. Concurrent requests cannot exceed either limit. Known and unknown private references receive equivalent failure wording and response class. Another claimant on the same network can submit normally. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-015--resistance-to-automated-misuse).

**Application.** SR-001 (Reporting), SR-003 (Protected lookup), FR-016 (Referral), QR-003 (Authorization), QR-009 (Accessible recovery); repeated guessing and shared-network legitimate-use scenarios. [QR-015](requirements-baseline-v4.md#qr-015).

### QR-016 · Minimum necessary ownership evidence

**Security — confidentiality through data minimization.** The system shall request and retain only evidence fields permitted for the current recovery purpose, storing identity-check outcomes without full identity documents unless a recorded policy-authorized exception permits the specified evidence.

**Conditions.** Apply versioned, purpose-specific evidence rules to reporting, claim review, and pickup. The default pickup workflow records the identity-check method or document type and outcome. Any exception requires documented authorization under the applicable policy.

**Fit criterion.** The emergency-transfer manifest (FR-023, P-4) holds only the transfer reference, tag IDs, item count, sending custodian, authorizer, departure time, intended destination and receipt time, with no claimant contact details, ownership evidence or card images. With the default policy, standard forms and direct structured submissions neither require nor retain prohibited ID fields or scans. Every accepted exception identifies its authority, purpose, permitted fields and retention category. Restricted evidence is absent from public responses and audit-event copies. Rejection of unnecessary evidence preserves other valid report data and identifies an allowed way to continue. The online departure record separately identifies the transporter. The signed offline copy follows the narrower P-4 field list. A need to record any additional field offline goes to the Privacy Officer under U02. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-016--minimum-necessary-ownership-evidence).

**Application.** FR-003 (Ownership decision), FR-013 (Pickup), SR-001 (Reporting), QR-001 (Audit), QR-004 (Retention), QR-005 (Card sanitization); UC-03 pickup/evidence scenarios. [QR-016](requirements-baseline-v4.md#qr-016).

## 10. Data and external-interface requirements

| Record or exchange | Input and governing rule | Output, consumer and exception |
|---|---|---|
| Loss report and receipt | Category, description, approximate window and registered contact. Route, vehicle, station and photo optional. SR-001/002. | Persistent report reference after durable save. Protected lookup proves channel control before returning permitted status. |
| Tagged item and custody event | Unique physical tag, custodian, location and timestamp. FR-001/007, SR-004. | Staff can search the item independently after association. A destination remains intended until confirmed. |
| Claim and decision | Select one candidate from a report or accept an authorized catalogue referral. FR-002/016. Keep actor, reason and time for the ownership decision. | A current approval applies to that claimant and item. Pending Clarification exposes an approved reply route. Staff-only details remain private. |
| Manifest and receipt report | Online departure includes batch reference, tags, sending custodian, transporter, authorizer, destination and departure time. The minimal offline copy uses the QR-016 allowlist. Post-restoration receipt records captured and entered times. | Attribute additions per item. Conflicting receipts open an item-specific discrepancy. Minimize fields under QR-016. U07 records the absence of an approved manifest retention period. |
| Role, evidence and policy records | Staff authority, evidence purpose, retention class, active hold and release event. QR-001/003/004/016. | Deny unapproved access. An expired deadline during hold triggers the post-release processing window when the hold lifts. |
| Optional message provider | Per-channel permission and current report state checked before handoff or retry. | Record handed off, confirmed, failed or unknown as supported. Withdrawal suppresses later handoffs. Protected lookup remains available. |
| Police and deferred carrier/payment | Police transfer requires authorized disposition and acknowledgment. Later paid dispatch requires authoritative confirmation linked to that dispatch. | Staff retain police receiving evidence. Duplicate payment callbacks cannot create a second release. Carrier dispatch alone cannot establish receipt. |

## 11. Scenarios and behavioral expectations

**UC-01 · Report and track a loss.** A rider with an approximate date, description, category and contact submits without knowing the vehicle or station. On durable save, the rider gets a unique reference. After proving channel control the rider sees permitted status and next action. An unverified second claimant gets no private data. If an officer requests clarification, the response explains what to provide and how to reply without supplying the distinguishing answer. Check SR-001/002/003, QR-003/009 and RT-001/003.

**UC-02 · Intake and custody.** Frontline staff bind a recovered bag to a tag and save minimum custody evidence. After an interruption staff enrich the same record. A routine handover keeps the sender as last confirmed custodian until acknowledgment. In an evacuation a departure authorizer records a batch and transporter. After restoration an authorized receiver reconciles each tag. A missing item gets a named follow-up owner. A redirected item retains no false location at its original destination. Identical repetition leaves one effective outcome. Conflicting reports trigger FR-025. The routine 24-hour flag and post-restoration emergency escalation have different triggers. Check FR-001/007/023–025, SR-004, QR-001/011 and RT-002/004/011–013.

**UC-03 · Decide ownership and return.** An officer compares two similar bags to private evidence, selects a candidate, and records an attributed decision. At pickup staff recheck claimant, item, current approval, custody here and all restrictions. If a second unresolved claim or receipt conflict exists, staff cannot complete handover. A reasoned decision on one block leaves the other intact. Successful physical handover produces one acknowledgment and one return. Contrary evidence about the only approved claim does not by itself change the recorded approval or trigger FR-014. Pickup uses the current recorded decision and restrictions at the time of handover. Check BR-002, FR-002/003/013/014/025 and RT-005/010/013.

## 12. Requirements models

The context figure in §4 locates responsibility outside the software. The three views below answer different questions about the same bag. [Editable sources and model notes](../models/README.md).

![Domain model · Which records retain independent identities?](../models/domain.svg)

A report and tagged item can be linked to an ownership decision without merging their histories. Receipt reports concern physical custody even if the ownership decision stays current.

![Custody behavior · What changes the release gate?](../models/custody.svg)

The last confirmed custodian remains visible in transit. After a reasoned resolution, receipt can establish current custody. Release still requires current approval, absence of restrictions and a recorded handover.

![Goal refinement · Which obligations realize G-16?](../models/goals.svg)

Departure, per-item reconciliation and discrepancy resolution jointly preserve G-16. Physical movement and preservation of offline evidence depend on agency operations.

## 13. Prioritization and first plausible release

We used MoSCoW across the baseline. For 20 disputed or consequential items it weighted stakeholder value and risk reduction at 30% each, dependencies at 20%, and feasibility and evidence readiness at 10% each. A high score supports a decision. A mandatory safeguard still follows its enabled parent. [Ranked decisions and sensitivity analysis](../../sprint2/prioritization.md).

**First release · 23 Must.** BR-001, BR-002, SR-001, SR-002, SR-003, SR-004, FR-001, FR-002, FR-003, FR-007, FR-009, FR-013, FR-014, QR-001, QR-003, QR-004, QR-005, QR-006, QR-007, QR-009, QR-011, QR-015, QR-016.

**First release · 8 Should.** SR-005, SR-006, FR-004, FR-005, FR-015, FR-016, QR-010, QR-013.

**First release · 3 conditional Must.** FR-023, FR-024, FR-025.

**Selected · later release.** FR-006, FR-008, FR-012, QR-008.

**Conditional contact safeguards.** First-release FR-015 uses staff-led telephone or an approved accessible manual channel. QR-012 and QR-014 are inactive for that manual workflow. Any optional automated clarification under FR-015 activates QR-014 for the channel, even with general FR-012 notifications deferred. QR-012 governs enabled notification processing.

**Deferred product options.** FR-010, FR-011.

The catalogue package includes publication, search and referral together. Publishing a redacted listing without a private review path would help a claimant find a bag without advancing its recovery. Staff ranking remains Must because recovery must also work when nothing can be published. Automated notifications can wait because protected lookup provides progress. Paid dispatch must wait with its payment gate because neither can establish an accountable remote return alone.

## 14. Verification and validation

The internal inspection examined 39 pre-change requirements, eight models and 23 goals. Five incoming peer observations and four simulated activities exposed gaps that surface only when following events. In V-01 the storyboard stopped a rider who lacked location and offered no way to resume intake. In V-02 a status-only clarification message left the claimant stranded, while revealing the expected answer defeated verification. V-03 showed that comparing only the final custodian missed a duplicate transfer. V-04 separated disposition after a hold, per-group ranking and withdrawal after a provider timeout into measurable outcomes.

Ten pre-change test designs and four CR regressions provide reviewable oracles. The assessed regression summary reports 41 of 45 analytical checks passed, zero failed, one needed clarification, one was not run and two were open. The later D-51 correction is reconciled separately. The quality evidence cannot establish achieved latency, uptime, ranking or agency-approved retention. [Results, replay and limits](final-validation-summary.md).

## 15. Traceability

Start from the requirement ID to see its evidence, goal, criterion, dependencies, test and Issue. For example, instructor condition C1 leads to G-16, FR-023, UC-02, the In Transit state and the departure acceptance criterion. RT-011 then challenges an already approved pickup. C4 leads to FR-025 and QR-011: a contradictory receipt produces a discrepancy, while an identical repeat has no second effect. RT-013 isolates the release block from the unapproved resolution deadline. [Complete matrix and representative chains](final-traceability.md).

## 16. Requirements evolution and change history

The original baseline distinguished reporting, custody, decisions and return. Goal analysis and negotiation in v2 established measurable quality scenarios and a first-release boundary. The v3 instructor change made physical relocation possible while a claimant still held an approval. Extending routine SR-004 alone would couple every handover test to emergency behavior. A manual-only answer would leave claimant status and release checks stale. The selected alternative added FR-023–025, goal G-16 and dependencies D-51–56. The indirect effects reach public status, pickup, private evidence, audit and conditional notifications. V4 preserves those obligations and reconciles their management and validation records. [Eight evolution cases](requirements-evolution-summary.md).

## 17. Policy decisions and evidence limits

The course baseline settles custody responsibility, pickup scope, emergency-transfer activation and the courier/payment boundary. For an unconfirmed transfer the sending custodian remains accountable; the recorded transporter does not acquire confirmed custody. P-6 assigns receipt-conflict resolution to the Claims Supervisor in the course model. The supported outage affects the receiving depot. Physical manifest handling and the agency’s operational authority and calendar remain external policy decisions.

Two handoff issues remain. U12 concerns agency adoption of the operating rules, including any future authority to suspend a single approval. U08 concerns evidence of quality in operation. The retention profile gives RT-009 a definite test outcome, while the agency schedule remains unconfirmed. RT-007 now has frozen synthetic input files and an answer key; independent adjudication and measured ranks are absent. Security, service performance and accessibility retain their stated evidence limits. The [decision register](../unresolved-issues-register.md) records each disposition and the evidence for it.

## Appendix A. Glossary

**Report reference** identifies a report. Proof of channel control authorizes protected lookup. **Physical tag** identifies one recovered item. **Candidate** is a discovery result. **Association** links a report or claim to an item for review. **Current approval** is an authorized ownership decision for a specific claimant and item. **Last confirmed custodian** is the last party with acknowledged custody. **Transporter** moves the batch. **Discrepancy** records contradictory custody evidence. **Dispute** records competing ownership claims. **Handover acknowledgment** records the physical return.

## Appendix B. Evidence index

[Baseline and acceptance criteria](requirements-baseline-v4.md) · [Traceability](final-traceability.md) · [Test designs](../../sprint3/validation/requirements-tests.md) · [Change regression](../../sprint3/validation/regression-validation.md) · [Prototype and errata](../../sprint3/models/README.md) · [Instructor change and alternatives](../../sprint3/change/impact-analysis.md).
