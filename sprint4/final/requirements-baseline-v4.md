# Requirements baseline v4.0
Public Transit Lost-and-Found System · Group 11 · Final written baseline

Each typed ID below is stable. The statement and acceptance criterion apply together. The repository tag convention is **requirements-baseline-v4.0-final**. [Release evidence](../final-repository-checklist.md). The assessed v3.0 tag identifies the preceding baseline.

**Inventory.** 42 tracked = 40 selected (2 BR, 6 SR, 17 FR, 15 QR) + 2 deferred FR. Of the 40, 34 enter the first release (23 Must, 8 Should, 3 emergency conditional Must). Six selected requirements sit outside the first release: four capabilities and two conditional notification safeguards (QR-012 and QR-014). First-release FR-015 uses staff-led contact. Optional automated FR-015 clarification activates QR-014 on that channel even with FR-012 deferred. QR-012 governs enabled notification processing.

**Version delta.** From v3 to v4 there are zero added, retired, replaced, reactivated or newly deferred obligations. All 42 IDs and priorities carry forward. BR-002 now gives the acceptance outcome when contrary information arrives before pickup and the recorded approval remains current. FR-014 separates the immediate block, three-business-day resolution deadline and escalation. QR-011 and FR-025 distinguish conflicting evidence about the same receipt from valid outcomes on different tags. QR-014’s activation condition is explicit for optional FR-015 contact. Metadata changes record the three emergency Issues, trace closure, assessment limitations and a release disposition for each ID. [Specification](final-requirements-specification.md) · [Validation interpretation](final-validation-summary.md) · [Trace matrix](final-traceability.md).

**Source key.** V1 is the [initial baseline](../../sprint1/requirements-baseline-v1.md). ELIC-01 uses public feedback, ELIC-02 existing-system analysis and ELIC-03 simulated scenarios from the [elicitation record](../../sprint1/elicitation-evidence.md). G/GA/GAP identify [goals and gaps](../../sprint2/goals.md). O/C/CH refer to [obstacles and conflicts](../../sprint2/obstacles-conflicts.md). L7/L8 are [goal analysis](../../../labs/lab07/goals-quality.md) and [negotiation](../../../labs/lab08/prioritization-negotiation.md). F1 is [marking feedback](../../../feedback/11_Sprint1_grading.md). DEF and V identify [inspection](../../sprint3/defect-log.md) and [validation activities](../../sprint3/validation/validation-evidence.md). CR C1–C4 are instructor conditions and P-1–P-8 are [provisional interpretations](../../sprint3/change/instructor-change-request.md).

**Confidence.** High means the need has consistent evidence or follows a recovery invariant. Medium signals a policy, operating or target assumption. Low signals major feasibility dependence. See the [decision register](../unresolved-issues-register.md).


## Business outcomes

[BR-001](#br-001) · [BR-002](#br-002)

### BR-001

**Authoritative recovery records** · Selected · first release · [#2](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/2)

The system shall maintain a separately identifiable, searchable authoritative record for each loss report and recovered item, preserving its applicable lifecycle history and explicit links to associated claims.

**Acceptance / fit criterion.** Create an unmatched report and an unclaimed found item; verify separate identities, applicable states, and history; linking them does not merge or overwrite either record. After report L17 and item I41 are linked to claim C8, an authorized staff search for each record returns it with its own history, its distinct identifier and the C8 link (DEF-001).

**Basis.** Prevents conflicting station and claim records; a loss report is unassigned a physical storage bin. V1; G-10/G-40; F1 §4.2

**Stakeholder and goal.** Management and Claims Officers; G-14 (Reconstructable history), G-41 (Current updates)

**Priority and confidence.** Must · High

**Dependencies.** Constrained by QR-001 (Audit), QR-003 (Access), QR-004 (Retention), QR-011 (Consistency).

**Scenario and validation.** UC-01 (Report/tracking); UC-02 (Intake/handover) V-01 · RT-002 [Evidence index](final-traceability.md#br-001).

**Lineage.** Legacy ID R-001. Selected; acceptance extended in v3.0 (DEF-001).

### BR-002

**Authorized property release** · Selected · first release · [#3](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/3)

The system shall permit release only against a current ownership approval recorded by authorized staff for the claimant and item, with no unresolved release restriction.

**Acceptance / fit criterion.** Attempt pickup with no approval, withdrawn approval, wrong claimant, and active dispute: all fail; a current approved unrestricted case can proceed to acknowledgment. An item In Transit under FR-023 and an item with an open custody discrepancy under FR-025 are unresolved release restrictions, so pickup fails in both cases (C2, C4). A challenge alone leaves the recorded approval and dispute status unchanged. Recheck the current approval, claimant, item, local custody, applicable identity check and all release restrictions before handover.

**Basis.** Prevents similarity, an old approval, or a completed review without resolution from authorizing handover. V1; G-22; GA-02; CH-02

**Stakeholder and goal.** Claimants and Claims Officers; G-22 (Authorized release)

**Priority and confidence.** Must · High

**Dependencies.** Requires FR-003 (Ownership decision), FR-014 (Dispute block); constrained by QR-003 (Access), QR-011 (Consistency). Release restrictions include FR-023 (In Transit) and FR-025 (Custody discrepancy).

**Scenario and validation.** UC-03 (Ownership/return) V-01, V-03 · RT-005, RT-010 · [v4 single-approval cases](final-validation-summary.md#rt-010-single-approval-at-pickup) [Evidence index](final-traceability.md#br-002).

**Lineage.** Legacy ID R-002. Selected; acceptance extended in v3.0 (CR-INSTR-01).


## Stakeholder needs

[SR-001](#sr-001) · [SR-002](#sr-002) · [SR-003](#sr-003) · [SR-004](#sr-004) · [SR-005](#sr-005) · [SR-006](#sr-006)

### SR-001

**Flexible loss reporting** · Selected · first release · [#4](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/4)

The system shall accept a loss report containing category, description, approximate loss-date window and contact information, with route, vehicle, station and photographs optional.

**Acceptance / fit criterion.** Submit without vehicle/route/photo; accept valid approximate dates. Missing required fields produce specific corrections while retaining valid entries.

**Basis.** Allows legitimate reporting when exact travel details are unavailable. V1; ELIC-01 PF-05; ELIC-03 S-01; G-11

**Stakeholder and goal.** Claimants; G-11 (Incomplete travel reporting)

**Priority and confidence.** Must · High

**Dependencies.** Produces BR-001 (Records); constrained by QR-005 (Card minimization), QR-009 (Accessible tasks), QR-016 (Evidence minimization).

**Scenario and validation.** UC-01 (Report/tracking) V-01 · RT-001 [Evidence index](final-traceability.md#sr-001).

**Lineage.** Legacy ID R-003. Selected.

### SR-002

**Report reference and receipt** · Selected · first release · [#5](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/5)

After a loss report is durably accepted, the system shall provide its claimant with a unique persistent reference and receipt identifying that report.

**Acceptance / fit criterion.** Verify distinct reports receive distinct references; the receipt retrieves the same report through authorized lookup; a failed save yields no success receipt.

**Basis.** Supports follow-up without re-entering a report; token length is not a stakeholder outcome. V1; ELIC-01 PF-01; ELIC-03 S-01; F1 §4.3

**Stakeholder and goal.** Claimants; G-11 (Report participation), G-44 (Protected lookup)

**Priority and confidence.** Must · High

**Dependencies.** Requires SR-001 (Reporting), BR-001 (Records); constrained by QR-010 (Response time), QR-011 (Consistency).

**Scenario and validation.** UC-01 (Report/tracking) V-01 · RT-001 [Evidence index](final-traceability.md#sr-002).

**Lineage.** Legacy ID R-004. Selected.

### SR-003

**Protected current-status lookup** · Selected · first release · [#6](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/6)

The system shall show the claimant the current permitted processing status and next action for their referenced report after authentication or proof of control of its registered contact channel. While the item linked to the claim is In Transit (FR-023), the system shall show the claim as delayed and being relocated, with its next action, and never as ready for pickup.

**Acceptance / fit criterion.** Two claimants cannot access each other’s reports. Lookup distinguishes candidate found, approved, ready for pickup, disputed, and returned; candidate discovery alone never displays ready for pickup. After proof of control of the registered channel, a claim pending clarification shows what to provide and an approved reply route without revealing the private detail used to assess the reply; staff-only notes stay hidden and another claimant’s reference is denied (DEF-002, V-02). An approved claim whose item is In Transit shows delayed and being relocated, never ready for pickup (C2).

**Basis.** A reference and a known email address alone do not establish access rights. V1; G-41/G-44; GAP-04; QR-003

**Stakeholder and goal.** Claimants; G-41 (Current updates), G-42 (Private information)

**Priority and confidence.** Must · High

**Dependencies.** Requires SR-002 (Reference); shows decision and dispute state from FR-003 and FR-014, and the In Transit state from FR-023, when they exist; constrained by QR-003 (Access), QR-009 (Accessible tasks), QR-015 (Abuse prevention).

**Scenario and validation.** UC-01 (Report/tracking); O-03 (Stale notification) V-01, V-02, V-04 · RT-001, RT-003, RT-006 [Evidence index](final-traceability.md#sr-003).

**Lineage.** Legacy ID R-005. Selected; statement and acceptance modified in v3.0 (CR-INSTR-01, DEF-002).

### SR-004

**Confirmed custody transfers** · Selected · first release · [#8](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/8)

The system shall track each handover from initiation through receipt or discrepancy reconciliation, recording sender, intended receiver, location and time, retaining the last confirmed custodian until receipt is acknowledged, and requiring attributed reconciliation before closing a discrepancy.

**Acceptance / fit criterion.** Initiate without receipt: sender remains last confirmed custodian. Report identifier mismatch: transfer stays unresolved. Authorized acknowledgment/reconciliation changes state and records actor/time.

**Basis.** An intended destination must not be mistaken for confirmed possession. V1; ELIC-03 S-02; O-02; CH-03; GAP-01

**Stakeholder and goal.** Operators, CSAs and Claims Officers; G-13 (Clear handover responsibility)

**Priority and confidence.** Must · High

**Dependencies.** Requires FR-001 (Intake); constrained by QR-001 (Audit), QR-003 (Access), QR-011 (Consistency).

**Scenario and validation.** UC-02 (Intake/handover); O-02 (Unconfirmed handover) V-03 · RT-004 [Evidence index](final-traceability.md#sr-004).

**Lineage.** Legacy ID R-007. Selected; unchanged in v3.0, extended by FR-023 to FR-025 (D-51).

### SR-005

**Restricted public catalogue** · Selected · first release · [#12](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/12)

The system shall expose recovered items through a public catalogue limited to the approved category-specific public attributes, excluding claimant information and details reserved for ownership verification. A category is published only after the Privacy Officer approves its public field list, and an image is published only after it passes the approved redaction checklist.

**Acceptance / fit criterion.** Inspect search, detail and direct-image responses with seeded serial numbers, unique marks and claimant data; none of the restricted values is public.

**Basis.** Supports discovery without supplying answers to ownership challenges. V1; L8 phased-catalogue decision; C-01; CH-07

**Stakeholder and goal.** Claimants and Privacy Officer; G-26 (Passenger discovery), G-42 (Privacy)

**Priority and confidence.** Should · Medium — public-field policy

**Dependencies.** Requires FR-001 (Intake); constrained by QR-003 (Access/disclosure), QR-005 (Card-image redaction).

**Scenario and validation.** UC-01 (Report/tracking), extended by FR-016 (Candidate referral) V-02, RT-003 [Evidence index](final-traceability.md#sr-005).

**Lineage.** Legacy ID R-013. Selected.

### SR-006

**Catalogue search and filtering** · Selected · first release · [#27](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/27)

The system shall allow passengers to search the permitted public catalogue by category, published transit line/station, date range and descriptive keywords, searching approved public fields only.

**Acceptance / fit criterion.** Category/date filters return only matching public records; private keywords do not produce hidden-field snippets or reveal excluded records.

**Basis.** Makes restricted browsing useful; filters must not expose private attributes. V1; ELIC-01 PF-02; L8 priority adjustment; G-26

**Stakeholder and goal.** Claimants; G-26 (Passenger discovery)

**Priority and confidence.** Should · Medium

**Dependencies.** Requires SR-005 (Catalogue); constrained by QR-003 (Disclosure), QR-009 (Accessible tasks), QR-010 (Response time).

**Scenario and validation.** UC-01 (Report/tracking); L8 catalogue decision V-02, RT-003 [Evidence index](final-traceability.md#sr-006).

**Lineage.** Legacy ID R-028. Selected.


## System functions

[FR-001](#fr-001) · [FR-002](#fr-002) · [FR-003](#fr-003) · [FR-004](#fr-004) · [FR-005](#fr-005) · [FR-006](#fr-006) · [FR-007](#fr-007) · [FR-008](#fr-008) · [FR-009](#fr-009) · [FR-010](#fr-010) · [FR-011](#fr-011) · [FR-012](#fr-012) · [FR-013](#fr-013) · [FR-014](#fr-014) · [FR-015](#fr-015) · [FR-016](#fr-016) · [FR-023](#fr-023) · [FR-024](#fr-024) · [FR-025](#fr-025)

### FR-001

**Accountable found-item intake** · Selected · first release · [#7](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/7)

The system shall allow authorized frontline staff to create a recovered-item record bound to a unique physical tag, initial custodian, intake location and intake time.

**Acceptance / fit criterion.** Create an intake; check tag/record/custodian/location/time. Reject a tag already bound to another active item; enrichment preserves the original intake history. Frontline walkthrough: staff save tag, custodian, location and time, return to their duties, then add optional details to the same record; there is one intake event and its history is intact (DEF-005, V-01, G-12).

**Basis.** Preserves item identity and initial responsibility without an unsupported 45-second registration promise. V1; ELIC-02 SYS-01; G-12; GAP-07

**Stakeholder and goal.** Operators and CSAs; G-12 (Accountable intake)

**Priority and confidence.** Must · High

**Dependencies.** Implements BR-001 (Records); constrained by QR-001 (Audit), QR-003 (Access), QR-011 (Consistency).

**Scenario and validation.** UC-02 (Intake/handover) V-01 · RT-002 [Evidence index](final-traceability.md#fr-001).

**Lineage.** Legacy ID R-006. Selected; acceptance extended in v3.0 (DEF-005).

### FR-002

**Candidate match ranking** · Selected · first release · [#9](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/9)

The system shall rank plausible recovered-item candidates for an active loss report using available category, date, location and descriptive attributes, presenting the results as candidates for staff review rather than ownership decisions. Staff selection of one ranked candidate shall create the item–claim association that FR-003 reviews; producing the ranked list alone shall create none.

**Acceptance / fit criterion.** Use known-match and incomplete-description cases; results are ranked and remain unapproved. Apply QR-013’s top-five pilot criterion separately. Rank three items and select one: zero associations before selection, one afterward, and zero approvals (DEF-006).

**Basis.** Reduces staff search effort while preserving the separate approval gate. V1; L7; G-21/G-25; O-01

**Stakeholder and goal.** Claims Officers; G-25 (Staff candidate discovery)

**Priority and confidence.** Must · Medium — ranking usefulness

**Dependencies.** Requires SR-001 (Reporting), FR-001 (Intake); constrained by QR-013 (Discovery usefulness); staff selection creates the FR-003 association (D-12, revised in v3.0); supports FR-003 (Decision), not a release authorization.

**Scenario and validation.** UC-03 (Ownership/return); O-01 (Incomplete evidence) V-01, V-04 · RT-002, RT-007 · no measured RT-007 rankings [Evidence index](final-traceability.md#fr-002).

**Lineage.** Legacy ID R-008. Selected; statement and acceptance modified in v3.0 (DEF-006).

### FR-003

**Recorded ownership decision** · Selected · first release · [#10](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/10)

The system shall require an authorized Claims Officer to record Approved, Rejected or Pending Clarification for an item–claim association with actor, timestamp and a reason before using that decision in release authorization.

**Acceptance / fit criterion.** Reject a decision lacking a reason; record Pending Clarification without approval; verify that only a current approval supports release.

**Basis.** Allows reasoned pending review and accountable decisions without making telephone contact the only clarification channel. V1; GA-02/GA-03; C-02; CH-01

**Stakeholder and goal.** Claims Officers and claimants; G-22 (Authorized release), G-23 (Fair review)

**Priority and confidence.** Must · High

**Dependencies.** Requires an association from FR-002 (Staff candidates) or FR-016 (Passenger referral); constrained by QR-001 (Audit), QR-003 (Access), QR-016 (Minimal evidence).

**Scenario and validation.** UC-03 (Ownership/return) V-02, V-03 · RT-003, RT-005, RT-010 [Evidence index](final-traceability.md#fr-003).

**Lineage.** Legacy ID R-009. Selected.

### FR-004

**Urgent-item classification** · Selected · first release · [#11](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/11)

The system shall classify reports and recovered items using management-defined urgent categories, including medications, mobility aids, passports and keys in the initial team policy.

**Acceptance / fit criterion.** Apply configured category rules to both reports and found items; included cases are urgent and excluded cases remain standard; record the rule version used.

**Basis.** Makes high-consequence losses visible without claiming that classification guarantees an emergency recovery. V1; ELIC-03 S-04; L8 ranking; G-24; team category policy

**Stakeholder and goal.** Claims Officers and management; G-24 (Urgent priority with progress)

**Priority and confidence.** Should · Medium — category policy

**Dependencies.** Requires SR-001 (Reporting) or FR-001 (Intake); provides classification to FR-005 (Review queue).

**Scenario and validation.** UC-03 (Ownership/return); ELIC-03 S-04 Inspection §2 [Evidence index](final-traceability.md#fr-004).

**Lineage.** Legacy ID R-010. Selected.

### FR-005

**Urgent review with waiting-time escalation** · Selected · first release · [#17](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/17)

The system shall prioritize urgent review tasks while flagging standard claims at the management-defined waiting threshold; retain the flag until assignment or a reasoned schedule naming a reviewer and next review time, and reflag when that review time passes without review.

**Acceptance / fit criterion.** With a controlled clock and continuing urgent arrivals, verify standard-case flags persist; scheduling requires reviewer/time/reason, and a missed review reflags the case.

**Basis.** Urgent-first ordering must not hide indefinite waits for ordinary claims. V1; O-04; CH-05; G-24

**Stakeholder and goal.** Claims Officers and supervisors; G-24 (Review progress)

**Priority and confidence.** Should · Medium — staffing/threshold

**Dependencies.** Requires FR-004 (Classification), FR-003 (Review state); constrained by QR-001 (Audit). Threshold supplied by management; no fixed duration inferred.

**Scenario and validation.** UC-03 (Ownership/return); O-04 (Queue starvation) Inspection §2 [Evidence index](final-traceability.md#fr-005).

**Lineage.** Legacy ID R-011. Selected.

### FR-006

**Urgent staff alerts** · Selected · later release · [#18](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/18)

After an urgent item is durably added to central inventory, the system shall create a persistent alert for the on-duty review role, retaining it for acknowledgment if no staff session is active.

**Acceptance / fit criterion.** Intake with no officer online; verify pending alert appears on next authorized access. A retried intake does not create another alert for the same event.

**Basis.** Adds visibility beyond the review queue without coupling successful physical intake to live notification delivery. V1; G-24; goals §5.3; team alert refinement

**Stakeholder and goal.** Claims Officers; G-24 (Urgent attention)

**Priority and confidence.** Could · Medium

**Dependencies.** Requires FR-004 (Classification), FR-001 (Intake), on-duty role assignment; lower precedence than FR-005 (Queue).

**Scenario and validation.** UC-02 (Intake/handover); UC-03 (Ownership/return) Inspection §2 [Evidence index](final-traceability.md#fr-006).

**Lineage.** Legacy ID R-012. Selected.

### FR-007

**Current storage location** · Selected · first release · [#13](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/13)

The system shall maintain one current physical storage-location identifier for each recovered item confirmed held at a transit storage facility.

**Acceptance / fit criterion.** Move a held item between bins; only the new location is current and the old location remains in history. A pending handover does not overwrite confirmed custody. During an emergency transfer the item has no current location at the destination; after a redirect, the original destination never becomes current (C1, P-2).

**Basis.** Staff need one usable retrieval location; pending transfer does not establish receiver custody. V1; ELIC-02 SYS-01; G-14; O-02

**Stakeholder and goal.** Claims Officers; G-14 (Locatable property)

**Priority and confidence.** Must · High

**Dependencies.** Requires FR-001 (Intake), SR-004 (Custody); constrained by QR-001 (Audit), QR-011 (Consistency).

**Scenario and validation.** UC-02 (Intake/handover) V-01, V-03 · RT-002, RT-004 [Evidence index](final-traceability.md#fr-007).

**Lineage.** Legacy ID R-014. Selected; acceptance extended in v3.0 (CR-INSTR-01).

### FR-008

**Applicable processing guidance** · Selected · later release · [#19](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/19)

The system shall display management-approved guidance for the applicable transit service on reporting and status views, identifying estimated intervals as estimates and displaying a contact/next step when no applicable estimate exists.

**Acceptance / fit criterion.** Use services with different approved estimates and one with none; show applicable guidance without inventing a duration or guaranteeing recovery.

**Basis.** Prevents the universal 24–48-hour notice from misrepresenting different service arrangements. V1; F1 §3.3/4.2; GA-01; GAP-05

**Stakeholder and goal.** Claimants and management; G-43 (Clear next steps)

**Priority and confidence.** Should · Medium — guidance content

**Dependencies.** Requires service-guidance policy; supports SR-001 (Reporting), SR-003 (Status); constrained by QR-009 (Accessible tasks).

**Scenario and validation.** UC-01 (Report/tracking) Inspection §2 [Evidence index](final-traceability.md#fr-008).

**Lineage.** Legacy ID R-015. Selected.

### FR-009

**Authorized final disposition** · Selected · first release · [#14](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/14)

The system shall record a recovered item’s final disposition with authorized actor, timestamp and applicable policy/decision reference; police transfers shall additionally require the receiving authority’s identity and acknowledgment reference.

**Acceptance / fit criterion.** Reject unauthorized disposal and police transfer without receipt reference. No automatic transfer occurs solely because an entered value reaches $1,000. Returned requires FR-013’s pickup acknowledgment or later confirmed remote return.

**Basis.** Establishes authority and receipt rather than assuming monetary value grants transfer authority. V1; F1 §4.2; GA-04; G-15

**Stakeholder and goal.** Management, Claims Officers and police liaison; G-15 (Authorized disposition)

**Priority and confidence.** Must · Medium — disposition policy

**Dependencies.** Requires FR-001 (Intake), applicable disposition policy; constrained by QR-001 (Audit), QR-003 (Access); return outcome depends on FR-013 (Pickup).

**Scenario and validation.** UC-03 (Ownership/return); revised police-transfer exception V-03 · RT-005 (release boundary) [Evidence index](final-traceability.md#fr-009).

**Lineage.** Legacy ID R-016. Selected.

### FR-010

**Courier dispatch and delivery outcome** · Deferred product option · [#20](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/20)

For an approved remote return, the system shall track approved address, carrier and reference, distinguish acknowledged carrier handoff from confirmed delivery, and keep failed/lost delivery incomplete with a named exception owner and recorded follow-up action.

**Acceptance / fit criterion.** A carrier receipt records handoff but not Returned; failed delivery preserves incomplete return and owner/action; only supported delivery confirmation completes remote return.

**Basis.** Dispatch is not proof that the claimant received the property. V1; L8 phased-release decision; C-05; O-05; CH-06; GAP-03

**Stakeholder and goal.** Claimants, Claims Officers and courier; G-32 (Confirmed remote return)

**Priority and confidence.** Won’t in first release · Low — provider/exception arrangements

**Dependencies.** Requires BR-002 (Approval), SR-004 (Custody), carrier outcome evidence; a chargeable dispatch is released only through FR-011 (Payment gate); opens only when the CH-06 delivery outcome states, a named exception owner and the minimum courier data fields are defined; constrained by QR-001/003/006/007/011.

**Scenario and validation.** UC-03 remote alternative; O-05 (Courier failure) Inspection §2 [Evidence index](final-traceability.md#fr-010).

**Lineage.** Legacy ID R-017. Deferred — later release.

### FR-011

**Paid-delivery release gate** · Deferred product option · [#21](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/21)

When courier delivery is chargeable, the system shall prevent carrier release until an authoritative payment confirmation linked to that dispatch is recorded; unknown or failed payment shall not satisfy the gate.

**Acceptance / fit criterion.** Reject unpaid/unknown or wrong-dispatch confirmation; accept matching confirmation subject to current ownership/dispute gates. Repeated provider confirmation does not create another release.

**Basis.** Payment integration is deferred with courier return, but cannot be optional within an enabled paid-delivery route. V1; L8 deferral; goals §5.3; C-05; CH-06

**Stakeholder and goal.** Management and payment provider; G-32 (Remote return)

**Priority and confidence.** Won’t in first release; Must if paid courier enabled · Medium — payment evidence

**Dependencies.** Requires FR-010 (Dispatch context), payment provider; constrained by BR-002 (Approval), FR-014 (Dispute block), QR-011 (Consistency).

**Scenario and validation.** UC-03 remote alternative; AC-08 lineage Inspection §2 [Evidence index](final-traceability.md#fr-011).

**Lineage.** Legacy ID R-018. Deferred — later release.

### FR-012

**Claim notification outcomes** · Selected · later release · [#25](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/25)

For an eligible Match Found, Claim Approved or Ready for Pickup event, the system shall queue an update through a permitted claimant channel and record its attempts and supported delivery outcomes, exposing failed/unknown outcomes to staff and suppressing or replacing superseded messages before retry.

**Acceptance / fit criterion.** Inject provider outage then a dispute: the old approval is not retried; failed/unknown delivery stays visible and protected lookup remains current. Test withdrawn channel permission. After a provider handoff, a timeout and a permission withdrawal, history shows the original delivery outcome as unknown and the later retry as suppressed (V-04 cases 1 and 2).

**Basis.** Provides useful updates without treating provider submission as confirmed delivery or sending obsolete collection instructions. V1; O-03; CH-04; G-41/G-45

**Stakeholder and goal.** Claimants and Claims Officers; G-45 (Delivered eligible updates)

**Priority and confidence.** Should · Medium — provider outcomes

**Dependencies.** Requires FR-003 (Decision), SR-003 (Current state), provider; constrained by QR-012 (Notification reliability), QR-014 (Contact permission), QR-003/006 (Privacy).

**Scenario and validation.** UC-01 (Tracking); O-03 (Stale notification) V-04, RT-006 [Evidence index](final-traceability.md#fr-012).

**Lineage.** Legacy ID R-026. Selected; acceptance extended in v3.0 (V-04, FB-06).

### FR-013

**Acknowledged in-person return** · Selected · first release · [#26](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/26)

The system shall mark an in-person return completed only after authorized staff record the actual handover time, staff identity, claimant acknowledgment and the identity-check method required by the applicable pickup policy, and only when the item’s custody is confirmed at the location where it is released.

**Acceptance / fit criterion.** Approval alone does not set Returned. Missing handover or required acknowledgment blocks completion; an approved accessible acknowledgment alternative is accepted and attributed. An approved, undisputed claim for an item In Transit cannot be completed at either depot; after FR-024 records receipt at the releasing depot, it can (C2).

**Basis.** Distinguishes approval from actual collection and supports an accessible approved acknowledgment alternative without unnecessary ID copies. V1; ELIC-03 S-05; G-31; GAP-05; team pickup refinement

**Stakeholder and goal.** Claimants and Claims Officers; G-31 (Completed pickup)

**Priority and confidence.** Must · Medium — acknowledgment policy

**Dependencies.** Requires BR-002 (Release approval), FR-014 (Dispute gate), FR-007 (Retrievable item), and FR-024 (Receipt confirmed) for items moved by emergency transfer (D-54); constrained by QR-001 (Audit), QR-011 (Consistency), QR-016 (Evidence minimization).

**Scenario and validation.** UC-03 (Ownership/return) V-01, V-03 · RT-005 [Evidence index](final-traceability.md#fr-013).

**Lineage.** Legacy ID R-027. Selected; statement and acceptance modified in v3.0 (CR-INSTR-01).

### FR-014

**Disputed-claim release block** · Selected · first release · [#28](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/28)

When authorized staff record two or more unresolved claims to the same item as competing, the system shall immediately block release. The authorized supervisor’s resolution deadline is three business days from the recorded dispute. At the deadline, the system shall flag an unresolved dispute for escalation and keep the block in force. Only a reasoned resolution recorded by an authorized supervisor clears this dispute block.

**Acceptance / fit criterion.** Release block: rank two candidates, no automatic dispute; record competing claims, both return routes blocked; log an unresolved review, still blocked; resolve, current ownership approval is still required; resolving the dispute does not clear an FR-025 custody discrepancy. Timeliness, checked separately: the 3-business-day due time follows the [shared business-day rule](#shared-time-policy), and an overdue unresolved dispute stays blocked and is flagged for escalation (agency policy names no escalation owner, DEF-003).

**Basis.** A similarity score does not establish competition, and review without resolution does not remove the restriction. V1; F1 disputed-trigger finding; GA-02; CH-02; O-01; C-02

**Stakeholder and goal.** Claims Officers and supervisors; G-22 (Authorized release), G-23 (Fair review)

**Priority and confidence.** Must · High

**Dependencies.** Requires FR-003 (Claim association/decision); constrained by QR-001 (Audit), QR-003 (Supervisor authority), QR-011 (Concurrent release).

**Scenario and validation.** UC-03 (Ownership/return); revised AC-10 lineage V-03, V-04 · RT-005, RT-008, RT-010 · [v4 single-approval cases](final-validation-summary.md#rt-010-single-approval-at-pickup) [Evidence index](final-traceability.md#fr-014).

**Lineage.** R-029. V3 separated the two acceptance checks (DEF-003). V4 states the deadline and continuing block in the requirement itself.

### FR-015

**Accessible clarification follow-up** · Selected · first release · [#29](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/29)

For claims needing clarification, the system shall record telephone or an approved accessible alternative contact attempt, set a due time of 5 business days for the claimant's response, flag overdue follow-up, escalate an unreachable claimant to a named owner, retaining Pending Clarification until an authorized staff member records a reasoned decision.

**Acceptance / fit criterion.** Advance beyond configured due time: flag staff work without automatic rejection. Record an accessible alternative and an attributed decision; confirm both remain in history. The 5-business-day due time follows the [shared business-day rule](#shared-time-policy) (DEF-003). The clarification request lets the claimant identify what to provide and an approved reply route without revealing the private detail used to assess the reply (DEF-002, V-02).

**Basis.** A missed call or expired timer is not evidence that the claimant does not own the item. V1; F1 fixed48h finding; GA-03; CH-01; GAP-05; O-01

**Stakeholder and goal.** Claimants and Claims Officers; G-23 (Fair review)

**Priority and confidence.** Should · Medium — contact/deadline policy

**Dependencies.** Requires FR-003 (Decision), review/contact policy; constrained by QR-001 (Audit), QR-009 (Accessible tasks), QR-014 (Contact permission).

**Scenario and validation.** UC-03 (Ownership/return); O-01 (Incomplete evidence) V-02, V-04, RT-003, RT-008 [Evidence index](final-traceability.md#fr-015).

**Lineage.** Legacy ID R-030. Selected; acceptance extended in v3.0 (DEF-002, DEF-003).

### FR-016

**Passenger candidate referral** · Selected · first release · [#31](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/31)

The system shall allow an authenticated or contact-verified claimant to associate a selected public catalogue item with their loss report for staff ownership review without exposing private item evidence or granting approval.

**Acceptance / fit criterion.** Select a catalogue candidate: create one review association to the claimant’s report; repeated referral preserves the same association; no other claimant’s report or private evidence becomes accessible.

**Basis.** Closes the gap between browsing a plausible item and reaching an ownership decision. GAP-02; G-26; C-01; L8 catalogue decision

**Stakeholder and goal.** Claimants and Claims Officers; G-26 (Passenger discovery), G-21 (Candidate review)

**Priority and confidence.** Should; required with catalogue claim referral · Medium — goal-derived

**Dependencies.** Requires SR-001 (Report), SR-005 (Catalogue), SR-003 (Verified access); feeds FR-003 (Review); constrained by QR-003 (Access), QR-015 (Abuse).

**Scenario and validation.** UC-01 → UC-03; G-26 alternative V-02, RT-003 [Evidence index](final-traceability.md#fr-016).

**Lineage.** Legacy ID —. Selected.

### FR-023

**Emergency departure record** · Selected · first release · [#47](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/47)

When a user in the departure-authorizer role initiates an emergency transfer, the system shall record a transfer reference, the departing items, their last confirmed custodian, the transporter, the intended destination, the authorizer and the departure time, and shall mark each item In Transit without changing its last confirmed custodian.

**Acceptance / fit criterion.** Record a three-item emergency departure: each item shows In Transit, keeps its last confirmed custodian and has no current location at the destination; the transporter is not recorded as custodian. A user without the departure-authorizer role cannot start one. An approved, undisputed item cannot be picked up at either depot while In Transit (RT-011).

**Basis.** Departure is not evidence of receipt, so responsibility must stay with the last confirmed custodian while the receiving depot is offline. CR-INSTR-01 (Issue #44) C1; CR P-1, P-4, P-8; IA §6.2

**Stakeholder and goal.** Operators, Station CSAs and Claims Officers; G-16 (Emergency-transfer custody), G-13 (Clear handover responsibility)

**Priority and confidence.** Conditional Must (when an emergency transfer occurs); first release (P-7) · Medium — provisional policy P-1, P-4

**Dependencies.** Requires SR-004 (D-51); constrained by QR-001 (Audit), QR-003 (Departure-authorizer role), QR-011 (Consistency), QR-016 (Manifest allowlist, D-56).

**Scenario and validation.** UC-02 emergency-transfer flow and the Exception 7a exemption: emergency transfers skip the 24-hour unconfirmed-custody flag and escalate to the named owner after service returns ([models README §5](../../sprint3/models/README.md#5-scenario-update-uc-02-frontline-intake-and-custody-handover)); [emergency-transfer state model](../../sprint3/models/emergency-transfer-state.svg); [domain model v3](../../sprint3/models/domain-model-v3.svg) (transfer batch) RT-011 analytical release-block check passed. [Evidence index](final-traceability.md#fr-023).

**Lineage.** Legacy ID —. Selected; added in v3.0 (CR-INSTR-01).

### FR-024

**Post-restoration receipt reconciliation** · Selected · first release · [#48](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/48)

After service restoration, the system shall allow an authorized receiver to record each item of an emergency transfer as received, missing or redirected, with the captured receipt time and the entry time, as new attributed records that leave the departure record unchanged. A missing item shall stay with its last confirmed custodian and be assigned to a named owner for follow-up.

**Acceptance / fit criterion.** Reconcile a three-item manifest with one item missing: two receipts are recorded with captured and entry times, and the missing item is assigned to a named owner while keeping its last confirmed custodian; the departure record is unchanged (RT-012). A redirected item gets a new intended destination, and the original destination never becomes its current location.

**Basis.** Late receipt must be recorded without rewriting custody history, and an item that arrives nowhere needs an accountable owner. CR-INSTR-01 C3; CR P-5; IA §6.2; FR-010 failed-delivery pattern

**Stakeholder and goal.** Operators, Station CSAs and Claims Officers; G-16 (Emergency-transfer custody), G-14 (Locatable property)

**Priority and confidence.** Conditional Must; first release (P-7) · Medium — provisional policy P-5

**Dependencies.** Requires FR-023 (D-52); constrained by QR-001 (Late entries, D-55), QR-003 (Authorized receiver), QR-011 (Consistency).

**Scenario and validation.** UC-02 emergency-transfer flow (missing and redirected exceptions); staff-handling state machine (Received, Missing, Redirected) RT-012 analytical reconstruction check passed. [Evidence index](final-traceability.md#fr-024).

**Lineage.** Legacy ID —. Selected; added in v3.0 (CR-INSTR-01).

### FR-025

**Custody-discrepancy resolution** · Selected · first release · [#49](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/49)

When receipt reports for the same item conflict (identical repeats are covered by QR-011), the system shall record a custody discrepancy, keep custody unconfirmed and block release until the Claims Supervisor records a reasoned resolution.

**Acceptance / fit criterion.** Receipt identity is the transfer reference and item tag. In batch B4, T7 received and T8 missing are independent outcomes and create no discrepancy. An identical repeat of the B4/T7 receipt produces one effective receipt. Incompatible reports for B4/T7 about the same receipt event open a discrepancy for T7, leave its custody unconfirmed and block its release (FR-025, RT-013). The Claims Supervisor records the reasoned resolution under P-6. Resolving an FR-014 dispute does not clear the discrepancy, and resolving the discrepancy does not clear a dispute.

**Basis.** A contradictory receipt report must produce an accountable outcome instead of a silent overwrite. CR-INSTR-01 C4; CR P-6; IA §6.2; FR-014 pattern

**Stakeholder and goal.** Claims Officers and Claims Supervisors; G-16 (Emergency-transfer custody), G-22 (Authorized release)

**Priority and confidence.** Conditional Must; first release (P-7) · Medium — resolver and deadline provisional (P-6, CQ-4)

**Dependencies.** Requires FR-024 (D-53); counts as a release restriction under BR-002; constrained by QR-001 (Audit), QR-003 (Discrepancy resolver), QR-011 (Consistency).

**Scenario and validation.** [RT-013 per-tag cases](final-validation-summary.md#rt-013-per-tag-receipt-cases). UC-02 conflicting-receipt exception; UC-03 release check RT-013 release block supported. Resolver and deadline provisional (U04). [Evidence index](final-traceability.md#fr-025).

**Lineage.** Legacy ID —. Selected; added in v3.0 (CR-INSTR-01).


## Quality constraints

[QR-001](#qr-001) · [QR-003](#qr-003) · [QR-004](#qr-004) · [QR-005](#qr-005) · [QR-006](#qr-006) · [QR-007](#qr-007) · [QR-008](#qr-008) · [QR-009](#qr-009) · [QR-010](#qr-010) · [QR-011](#qr-011) · [QR-012](#qr-012) · [QR-013](#qr-013) · [QR-014](#qr-014) · [QR-015](#qr-015) · [QR-016](#qr-016)

### QR-001

**Accountable audit history** · Selected · first release · [#15](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/15)

The system shall retain an attributed audit record for each committed staff action before acknowledging that action as successful, limited to actor, action, affected record, time, outcome and decision reference, with no claimant contact detail. Corrections shall create a new attributed record rather than overwrite the original. An action whose required audit record cannot be retained shall not be acknowledged or committed as successful.

**Acceptance / fit criterion.** Every committed staff action has a durable ordered actor/action/record/time/outcome audit record before success acknowledgment; ordinary alteration is denied. Test failures and retries. Late emergency-transfer manifest entries record both the captured time and the entered time; reconciliation appends records and never edits the departure record (C3, FR-024). denial of ordinary edits/deletions does not prohibit a separately authorized QR-004 retention operation. That operation records a minimal disposal event without reproducing the removed data. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-001--accountable-audit-history).

**Operating conditions.** Normal operation, concurrent requests, and interruption before or after a change is committed. Audit-service failure is included.

**Basis.** Protect attributed event history so staff can reconstruct decisions and custody. V1 QR-001; O-02; C-04; CH-08; supplied quality analysis.

**Stakeholder and goal.** Claims Officers and management; G-14 (Locatable property and reconstructable history), G-22 (Authorized release), and G-23 (Fair claim review).

**Priority and confidence.** Must · High

**Dependencies.** FR-001/003/007/009/013/014 (Staff actions); constrained by QR-004 (Retention), QR-016 (Minimum audit content).

**Scenario and validation.** SR-004 (Custody transfer tracking), FR-003 (Ownership decision recording), FR-007 (Storage location tracking), FR-009 (Final disposition), FR-013 (Pickup acknowledgment), and FR-014 (Disputed-claim release block); UC-02 (Intake and handover) and UC-03 (Ownership and return). V-03, V-04 · RT-004, RT-009 [Evidence index](final-traceability.md#qr-001).

**Lineage.** Legacy ID R-019. Selected; fit criterion extended in v3.0 (CR-INSTR-01).

### QR-003

**Authorized access and private disclosure** · Selected · first release · [#16](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/16)

The system shall authorize each request against the user's current role and permitted records. Claimants shall access private claims only after authentication or verification of control over the registered contact channel. Staff shall access only records permitted for their assigned duties; administrator status alone shall not authorize claim decisions. Public responses shall contain only approved catalogue fields and redacted images. Knowledge of a reference or contact address alone shall not grant private access.

**Acceptance / fit criterion.** All allowed matrix cases succeed; denied cases disclose/change nothing protected. Revocation applies on the next request; public responses omit seeded private values. The approved role matrix adds the departure authorizer, the authorized receiver and the discrepancy resolver (the Claims Supervisor, provisional P-6) for FR-023 to FR-025. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-003--authorized-access-and-private-disclosure).

**Operating conditions.** Test unauthenticated visitors, two separate claimants, Frontline Operators, Station CSAs, Claims Officers, supervisors, and System Administrators. Include own and other claimants' records, altered record identifiers, expired/revoked sessions, and direct service requests.

**Basis.** Restrict private records and ownership decisions to permitted users and records. V1 QR-003; C-01; CH-02/07; supplied quality analysis.

**Stakeholder and goal.** Passengers, Claims Officers, supervisors, and the Privacy Officer; G-22 (Authorized release) and G-42 (Permitted use of private information).

**Priority and confidence.** Must · Medium — permission matrix

**Dependencies.** SR-003 (Private lookup), SR-005 (Catalogue), FR-003 (Decisions), FR-014 (Supervisor resolution); authentication provider and approved role matrix.

**Scenario and validation.** SR-003 (Protected status lookup), SR-005 (Restricted public catalogue), SR-006 (Catalogue search), FR-003 (Ownership decision recording), and FR-014 (Disputed-claim release block); UC-01 (Report and tracking), UC-03 (Ownership and return). V-02 · RT-003 [Evidence index](final-traceability.md#qr-003).

**Lineage.** Legacy ID R-021. Selected; role matrix extended in v3.0 (CR-INSTR-01).

### QR-004

**Policy-based personal-data retention** · Selected · first release · [#32](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/32) (origin [#22](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/22))

The system shall apply the effective retention rule to each eligible record, preserve only information explicitly permitted by that rule, and record the action without copying the removed personal data into the audit history. Claimant contact detail shall be removed at claim closure, and case material and the minimal audit record shall be retained for 90 calendar days after closure unless an active authorized hold applies. Active authorized holds shall suspend the applicable action. The retention schedule shall align with MFIPPA before live use. Restored data shall undergo retention reconciliation before being made accessible. Material whose authorized hold ends after its ordinary deadline shall be processed within 24 hours of the hold's release.

**Acceptance / fit criterion.** Controlled-clock expiry/hold/restore tests: eligible data is processed within 24 hours; managed stores and restored data respect deletion/anonymization and approved backup rules. The 90-day duration is a provisional team assumption. Approval remains open (U07). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-004--policy-based-personal-data-retention).

**Operating conditions.** Approved rules identify each data category, starting event, retention period, deletion/anonymization action, authorized hold grounds, and backup treatment. Include resolved claims, attachments, audit attribution, and unresolved claims that have their own approved rules.

**Basis.** Retain information only for the permitted purpose and duration. Split QR-002; C-04; CH-08; 24-hour enforcement window is a team assumption. The 90-day period is a provisional team assumption without agency approval; MFIPPA does not set it (FB-04, DEF-004). Hold-release timing from V-04 case 8.

**Stakeholder and goal.** Passengers, management, and the Privacy Officer; G-42 (Permitted use of private information), balanced with G-14 (Reconstructable history).

**Priority and confidence.** Must · Medium — retention policy

**Dependencies.** QR-001 (Audit), BR-001 (Records), FR-009 (Disposition); approved data-category schedules/holds and managed backup inventory. The emergency-transfer manifest (FR-023, P-4) is a record class without an approved retention period.

**Scenario and validation.** BR-001 (Central item records), FR-003 (Ownership decision recording), FR-013 (Pickup acknowledgment), and QR-001 (Accountable audit history); closed-claim and backup-restore scenarios. V-04 (cases 7–8) · RT-009 · RT-009 uses an example retention policy [Evidence index](final-traceability.md#qr-004).

**Lineage.** Legacy ID R-020, split. Selected; statement and source note modified in v3.0 (V-04, FB-04); 90-day duration lacks agency approval (DEF-004).

### QR-005

**Payment-card data minimization** · Selected · first release · [#33](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/33) (origin [#22](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/22))

The system shall prevent supported full card-number patterns from being persisted in free text or operational logs, retaining at most issuer information and the last four digits. Card images shall not become public unless every field restricted by the approved card-image redaction checklist has been removed or obscured. Payment confirmation shall use a provider reference rather than a card number.

**Acceptance / fit criterion.** All synthetic Luhn-valid 13–19-digit test patterns, with supported separators, are blocked/sanitized before persistence; reviewed public images meet the redaction checklist. the test corpus includes a named non-card control set of report references, dates, tag IDs and ordinary descriptions that do not satisfy the prohibited pattern. Every such control must be accepted without alteration. A non-card value that collides with the prohibited pattern uses a permitted alternative description; the original is not silently retained or exempted. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-005--payment-card-data-minimization).

**Operating conditions.** All report/intake/verification text inputs, previews, diagnostics, and attachment-publication paths; no payment-card processing is performed in these fields. For image fixtures, seed visible card numbers, cardholder names, expiry dates, card verification codes, and signatures when present; the publication redaction checklist requires Privacy Officer approval.

**Basis.** Avoid retaining payment credentials in descriptions, notes or public images. Split QR-002; L7 pattern approach; CH-08; supplied quality analysis.

**Stakeholder and goal.** Passengers and the Privacy Officer; G-42 (Permitted use of private information).

**Priority and confidence.** Must · Medium — detection scope

**Dependencies.** SR-001 (Reports), FR-001 (Intake), FR-003 (Notes), SR-005 (Public images); redaction review and QR-016 (Broader minimization).

**Scenario and validation.** SR-001 (Flexible loss reporting), FR-001 (Found-item intake), FR-003 (Ownership decision recording), SR-005 (Restricted public catalogue), and FR-011 (Delivery payment gate, when enabled). Inspection §2 · Covered via AC2-SR-005 [Evidence index](final-traceability.md#qr-005).

**Lineage.** Legacy ID R-020, split. Selected.

### QR-006

**Protected transmission** · Selected · first release · [#34](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/34)

The system shall transmit protected data only over encrypted, authenticated connections using the IT-approved security configuration. Failure to establish that protection shall stop the transfer without a plaintext fallback. Public notification content shall exclude ownership evidence and unnecessary personal details.

**Acceptance / fit criterion.** No seeded protected value is plaintext on an inventoried path; invalid credentials or insecure connections fail before transfer with no insecure fallback. the acceptance profile must enumerate each path, trusted endpoint identities, allowed protocol/configuration settings and prohibited fallback. Test expired, untrusted and wrong-endpoint credentials, missing protection and attempted fallback; each fails before protected payload transfer. A generic “IT approved” label alone is insufficient. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-006--protected-transmission).

**Operating conditions.** Browser-to-service, service-to-storage, and enabled notification/payment/courier integrations, including certificate failure and attempted insecure connections.

**Basis.** Protect private information across every enabled network boundary. Restored R-023; G-42/GAP-06; supplied quality analysis.

**Stakeholder and goal.** Passengers, staff, and IT; G-42 (Permitted use of private information).

**Priority and confidence.** Must · Medium — security profile

**Dependencies.** All protected network paths; SR-003 (Lookup), FR-012 (Notifications); IT trust configuration and provider interfaces.

**Scenario and validation.** SR-001 (Flexible loss reporting), SR-003 (Protected status lookup), FR-012 (Claim status notifications), and enabled FR-010 (Courier dispatch)/FR-011 (Delivery payment gate). Inspected. [Direct check design](final-validation-summary.md#follow-up-checks-for-the-three-uncovered-high-priority-requirements) available. Execution evidence pending under U08 (formerly U09). [Evidence index](final-traceability.md#qr-006).

**Lineage.** Legacy ID R-023, restored. Selected.

### QR-007

**Protected stored information** · Selected · first release · [#35](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/35)

The system shall encrypt protected information at rest using the IT-approved configuration and restrict decryption capability to authorized services or roles. Keys shall not be stored with an unprotected copy of the data they protect.

**Acceptance / fit criterion.** Copies of every inventoried store cannot recover protected values without separately authorized keys; authorized restoration succeeds. Ordinary roles cannot retrieve keys or unprotected backups. the acceptance profile must enumerate stores, encryption/key references and service roles. Test copied database, attachment, export and backup data without keys; test denied key access for ordinary roles and successful authorized restore. Retention governs how long data exists; encryption governs confidentiality while it exists. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-007--protected-stored-information).

**Operating conditions.** Normal operation, backup creation, restoration, and authorized export. Use an IT-reviewed inventory of persistent stores, attachments, backups, and temporary exports; encryption keys are outside the copied storage boundary.

**Basis.** A copied store or backup must not expose readable private evidence. Restored R-022; G-42/GAP-06; storage-copy threat model is a team assumption.

**Stakeholder and goal.** Passengers, the Privacy Officer, and IT; G-42 (Permitted use of private information).

**Priority and confidence.** Must · Medium — security profile

**Dependencies.** BR-001 (Records), QR-004 (Retention); persistent-store inventory, key custody and restoration arrangements.

**Scenario and validation.** BR-001 (Central item records), SR-001 (Flexible loss reporting), FR-003 (Ownership decision recording), and QR-004 (Personal-data retention); backup and export scenarios. Inspected. [Direct check design](final-validation-summary.md#follow-up-checks-for-the-three-uncovered-high-priority-requirements) available. Execution evidence pending under U08 (formerly U09). [Evidence index](final-traceability.md#qr-007).

**Lineage.** Legacy ID R-022, restored. Selected.

### QR-008

**Passenger-service availability** · Selected · later release · [#23](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/23) (originating Issue)

Each function shall provide at least **99.5% monthly availability**. A working landing page alone does not count as an available reporting or lookup service.

**Acceptance / fit criterion.** Each function separately achieves 99.5% passing calendar-month minutes, including maintenance. A minute passes only if its functional probe succeeds within ten seconds; absent evidence is non-passing. Probe report submission and protected lookup separately once per minute. A missing probe needs independent telemetry of successful service for that minute to count as passing. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-008--passenger-service-availability).

**Operating conditions.** The deployed passenger service, measured over each UTC calendar month, **24 hours a day, including planned maintenance**. Synthetic accounts and fixtures exercise the real application path.

**Basis.** Support passenger reporting and lookup outside staff working hours. Replaces CON-001; 99.5%, one-minute probes and ten-second timeout are team assumptions.

**Stakeholder and goal.** Passengers and IT; G-43 (Dependable access and clear next steps).

**Priority and confidence.** Should · Medium — provisional target

**Dependencies.** SR-001 (Reports), SR-002 (Receipt), SR-003 (Lookup); hosting and functional monitoring.

**Scenario and validation.** SR-001 (Flexible loss reporting), SR-002 (Report reference), and SR-003 (Protected status lookup); UC-01 (Report and tracking). Inspection §2 [Evidence index](final-traceability.md#qr-008).

**Lineage.** Legacy ID R-024, replaces CON-001. Selected.

### QR-009

**Accessible passenger task completion** · Selected · first release · [#24](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/24) (originating Issue)

The system shall allow each listed task to be completed without losing required information or controls. Inputs shall have programmatic labels; errors shall identify the affected field and corrective action; status changes and next steps shall be available to assistive technology. Recovery from a rate-limit block shall be completable in the same modes, including a staff-assisted unlock.

**Acceptance / fit criterion.** Complete each stated task at 320/375/414 CSS px, 200% desktop zoom, keyboard-only and the declared screen-reader combination; no essential clipping, traps or inaccessible errors. Retain valid inputs after an error. Tasks cover report submission and correction, catalogue search, protected status, clarification or dispute next steps, and accessible unlock. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-009--accessible-passenger-task-completion).

**Operating conditions.** Test at 320, 375, and 414 CSS-pixel viewport widths and 200% browser zoom on a 1280 CSS-pixel desktop viewport. Include keyboard-only use and one documented screen-reader/browser combination. Use synthetic cases with valid connectivity and, for protected tasks, authorized test access.

**Basis.** Passengers must be able to complete essential tasks across the defined interaction modes. Replaces CON-002; G-11/G-43; viewport/zoom/assistive-technology matrix is a team assumption.

**Stakeholder and goal.** Passengers using small screens, keyboards, or assistive technology; G-11 (Reporting with incomplete travel details), G-41 (Accessible current claim updates), and G-43 (Clear next steps).

**Priority and confidence.** Must · Medium — test matrix

**Dependencies.** SR-001 (Reports), SR-003 (Lookup), SR-006 (Search), FR-008 (Guidance), FR-015 (Clarification); supported browser/assistive-technology matrix.

**Scenario and validation.** SR-001 (Flexible loss reporting), SR-003 (Protected status lookup), SR-006 (Catalogue search), and FR-008 (Processing guidance); UC-01 (Report and tracking). V-01, V-02 · RT-001, RT-003 [Evidence index](final-traceability.md#qr-009).

**Lineage.** Legacy ID R-025, replaces CON-002. Selected.

### QR-010

**Responsive passenger operations** · Selected · first release · [#36](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/36)

The system shall return the first catalogue page or current status, or acknowledge a durably accepted report with its reference, without requiring a second submission.

**Acceptance / fit criterion.** Under the catalogue’s defined dataset/load, each operation has at least 95% correct completions within two seconds and 99% within five seconds at the service boundary; errors/timeouts remain in the denominator. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-010--responsive-passenger-operations).

**Operating conditions.** Production-like deployment with security and audit controls enabled and internal services available. Test using 10,000 found-item records, 10,000 loss reports, 100,000 custody/audit events, and 20 concurrent passenger sessions with 5 seconds of think time. Operation mix: 40% catalogue search, 40% protected status lookup, and 20% text-only report submission. Run a 5-minute warm-up and 30 measured minutes with at least 1,000 attempts per operation (extend if needed). Notification delivery and image-upload transfer are excluded from response timing.

**Basis.** Bound interactive waiting without hiding slow report submissions behind faster searches. G-43; UC-01; workload and latency targets are team assumptions.

**Stakeholder and goal.** Passengers and Claims Officers; G-21 (Candidate discovery) and G-43 (Dependable access).

**Priority and confidence.** Should · Medium — provisional workload/targets

**Dependencies.** SR-001/002 (Submission/receipt), SR-003 (Lookup), SR-006 (Search); enabled QR-003/006/007 security and declared deployment resources.

**Scenario and validation.** SR-001 (Flexible loss reporting), SR-002 (Report reference), SR-003 (Protected status lookup), and SR-006 (Catalogue search); UC-01 (Report and tracking). Inspection §2 [Evidence index](final-traceability.md#qr-010).

**Lineage.** Legacy ID —. Selected.

### QR-011

**Consistent recovery records** · Selected · first release · [#37](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/37)

The system shall preserve a single consistent outcome for each operation. Retrying the same operation shall not create a second handover or release. Pending receipt shall preserve the last confirmed custodian. Release shall be authorized against the current committed claim/dispute state.

**Acceptance / fit criterion.** Interrupt/retry each state-changing path: no lost acknowledged change, duplicate release, contradictory active location or falsely confirmed custodian. A dispute committed before release blocks it. Receipt identity is the transfer reference and item tag. In batch B4, T7 received and T8 missing are independent outcomes and create no discrepancy. An identical repeat of the B4/T7 receipt produces one effective receipt. Incompatible reports for B4/T7 about the same receipt event open a discrepancy for T7, leave its custody unconfirmed and block its release (FR-025, RT-013). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-011--consistent-recovery-records).

**Operating conditions.** Test pending custody, acknowledged receipt, unresolved competing claims, withdrawn approval, returned property, and closed claims. Inject interruptions before persistence and after persistence but before acknowledgment; restart and repeat requests, including concurrent state changes.

**Basis.** Prevent retries and concurrency from corrupting custody or release outcomes. O-02; CH-02/03; G-13/G-22; supplied quality analysis.

**Stakeholder and goal.** Operators, Station CSAs, Claims Officers, and passengers; G-13 (Clear handover responsibility), G-14 (Locatable property), and G-22 (Authorized release).

**Priority and confidence.** Must · High

**Dependencies.** SR-004 (Custody), FR-007 (Location), FR-013 (Return), FR-014 (Dispute); QR-001 (Audit), QR-003 (Access).

**Scenario and validation.** SR-004 (Custody transfer tracking), FR-007 (Storage location tracking), FR-013 (Pickup acknowledgment), FR-014 (Disputed-claim release block), BR-002 (Authorized property release), QR-001 (Audit history), QR-003 (Authorized release access), and enabled FR-010 (Courier dispatch); UC-02 (Intake and handover) and UC-03 (Ownership and return). V-03 · RT-004 [Evidence index](final-traceability.md#qr-011).

**Lineage.** Legacy ID —. Selected; fit criterion extended in v3.0 (CR-INSTR-01).

### QR-012

**Reliable notification processing** · Selected · inactive until optional contact · [#38](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/38)

The system shall preserve pending notification work, distinguish confirmed delivery, failure, and unknown outcome, and recheck current permitted status before every send/retry. It shall suppress or replace a superseded update and retain unresolved outcomes for staff follow-up.

**Acceptance / fit criterion.** Outage/restart tests preserve every event/outcome; superseded messages are not handed off after the final status check; duplicate receipts do not regress state; timeout never means confirmed delivery. An emergency departure (FR-023) supersedes a queued Ready for Pickup notice, which is suppressed or replaced at the final status check (C2, P-3; applies when FR-012 is enabled). permission withdrawal under QR-014 is a recorded suppression outcome, not delivery failure. It must not trigger attempts through a disallowed channel. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-012--reliable-notification-processing).

**Operating conditions.** Enabled email/SMS provider integration, including a simulated outage and recovery; claim status remains accessible through protected lookup.

**Basis.** Preserve failed notification work and prevent outdated collection instructions. O-03; CH-04; G-41/G-45; supplied quality analysis.

**Stakeholder and goal.** Passengers and Claims Officers; G-41 (Current claim updates), G-44 (Protected lookup), and G-45 (Delivered notifications).

**Priority and confidence.** Must when notifications enabled · Medium — provider outcomes

**Dependencies.** FR-012 (Notifications), SR-003 (Current lookup), FR-014 (Dispute state), QR-014 (Contact permission); notification provider.

**Scenario and validation.** FR-012 (Claim status notifications), SR-003 (Protected status lookup), FR-014 (Disputed-claim release block); approval → provider outage → dispute → provider recovery scenario. V-04 (cases 1–2) · RT-006 · RT-014 outside the first-release test scope [Evidence index](final-traceability.md#qr-012).

**Lineage.** Legacy ID —. Selected; fit criterion extended in v3.0 (CR-INSTR-01).

### QR-013

**Useful candidate discovery** · Selected · first release · [#39](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/39)

Under the defined test conditions, the system shall place the known matching item within the first **five** candidates for at least **18 of 20 reports in each completeness group**, including reports without exact route/vehicle details. Similarity shall not be presented as proof of ownership.

**Acceptance / fit criterion.** At least 18/20 known matches in each complete/incomplete-report group appear in the top five against 100 same-category candidates. Scores never authorize release. Use the frozen independently reviewed corpus. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-013--useful-candidate-discovery).

**Operating conditions.** A fixed, independently reviewed synthetic set of **40 reports with known matching items**, divided equally between complete descriptions and missing exact route/vehicle details. Each report is evaluated against **100 same-category found items**, including similar distractors. Include common phones/bags and distinctive items; freeze expected matches before tuning the ranking.

**Basis.** Test whether ranking brings useful candidates into a manageable staff shortlist. FR-002; O-01; G-21/G-25; corpus size, top-five and 90% thresholds are team assumptions.

**Stakeholder and goal.** Passengers and Claims Officers; G-21 (Candidate discovery) and G-25 (Staff-assisted discovery).

**Priority and confidence.** Should · Medium — pilot target

**Dependencies.** FR-002 (Ranking), SR-001 (Incomplete reports), FR-003 (Staff approval); frozen independently reviewed pilot corpus.

**Scenario and validation.** SR-001 (Flexible loss reporting), FR-002 (Candidate match ranking), FR-003 (Ownership decision recording), and BR-002 (Authorized property release); UC-03 (Ownership and return). V-04, RT-007 · scoring rule only; no measured rankings [Evidence index](final-traceability.md#qr-013).

**Lineage.** Legacy ID —. Selected.

### QR-014

**Permission for optional contact** · Selected · inactive until optional contact · [#40](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/40)

The system shall record explicit channel-specific permission for optional automated contact and check the current permission before provider handoff; withdrawal shall prevent subsequent handoffs through that channel without blocking report submission or protected status lookup.

**Acceptance / fit criterion.** Every optional send has a preceding active permission record identifying claimant, channel, purpose, time and notice version. In no-choice, withdrawn, changed-address and withdrawal-before-retry cases, no optional message is handed to the provider through the disallowed channel. The other permitted channel and protected lookup continue to work. A newly entered address is not treated as verified or opted in automatically. QR-014 is inactive while no optional automated contact channel is enabled, as in the first release. It applies to a channel as soon as FR-012, or automated electronic clarification under FR-015, is enabled on that channel. Whether necessary case communication counts as optional contact remains a decision for management and the Privacy Officer (FB-06). [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-014--permission-for-optional-contact).

**Operating conditions.** The claimant is authenticated or contact-verified. Email and SMS preferences start off. Include queued messages, retries and concurrent preference changes. Claimant-requested verification is handled separately.

**Basis.** A supplied contact address is not blanket permission for optional messages. Channel control supports claimant choice without removing access to claim progress. G-42; QR-012 uncertainty; handout §5.7; team product-policy proposal. Optional channel opt-in is a design choice, not an asserted statutory rule.

**Stakeholder and goal.** Claimants and Privacy Officer; G-42 (Permitted information use), G-41 (Accessible updates).

**Priority and confidence.** Must when optional contact is enabled. · Medium — team policy proposal

**Dependencies.** FR-012 (Notifications), FR-015 (Clarification), SR-003 (Protected lookup), QR-012 (Retry integrity); O-03 outage/retry scenario extended with withdrawal.

**Scenario and validation.** FR-012 (Notifications), FR-015 (Clarification), SR-003 (Protected lookup), QR-012 (Retry integrity); O-03 outage/retry scenario extended with withdrawal. V-04 (cases 1–2) · RT-006 [Evidence index](final-traceability.md#qr-014).

**Lineage.** Legacy ID —. Selected; activation rule added in v3.0 (FB-06).

### QR-015

**Resistance to automated misuse** · Selected · first release · [#41](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/41)

The system shall enforce the configured attempt and submission limits before disclosing private data or creating review work, return a non-disclosing response and recovery instruction, and avoid blocking unrelated claimants merely because they share a network address. A staff-assisted unlock using the QR-003 identity check shall lift a block immediately, and a block shall never end an existing authorized session.

**Acceptance / fit criterion.** After five failed verification attempts, further unauthenticated attempts for the same report/contact pair are refused until the rolling count falls below five; existing authorized sessions remain usable. The eleventh new report/referral inside ten minutes creates no new work. Concurrent requests cannot exceed either limit. Known and unknown private references receive equivalent failure wording and response class. Another claimant on the same network can submit normally. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-015--resistance-to-automated-misuse).

**Operating conditions.** Apply the limits across concurrent requests. Allow five failed verification attempts per report/contact pair in a rolling 15-minute window and ten new reports or referrals combined per verified claimant in a rolling 10-minute window. Include claimants sharing a network and an existing authorized session in the test.

**Basis.** Reference guessing threatens confidentiality; submission bursts consume review capacity. Per-claimant controls reduce collateral blocking on shared transit or campus networks. G-42/G-43; C-01 ownership misuse concern; handout §5.7; team threat analysis. Five failures permits correction of several mistakes while bounding guesses; ten submissions accommodates multiple items but limits burst work. The 15/10-minute windows are provisional team assumptions providing bounded recovery rather than permanent lockout.

**Stakeholder and goal.** Claimants, Claims Officers and IT; G-42 (Privacy), G-43 (Dependable access), G-23 (Fair review).

**Priority and confidence.** Must for public verification and submission endpoints. · Medium — team policy proposal

**Dependencies.** SR-001 (Reporting), SR-003 (Protected lookup), FR-016 (Referral), QR-003 (Authorization), QR-009 (Accessible recovery); repeated guessing and shared-network legitimate-use scenarios.

**Scenario and validation.** SR-001 (Reporting), SR-003 (Protected lookup), FR-016 (Referral), QR-003 (Authorization), QR-009 (Accessible recovery); repeated guessing and shared-network legitimate-use scenarios. Inspected. [Direct check design](final-validation-summary.md#follow-up-checks-for-the-three-uncovered-high-priority-requirements) available. Execution evidence pending under U08 (formerly U09). [Evidence index](final-traceability.md#qr-015).

**Lineage.** Legacy ID —. Selected.

### QR-016

**Minimum necessary ownership evidence** · Selected · first release · [#42](https://github.com/EECS4312F26/eecs4312-project-group-11/issues/42)

The system shall request and retain only evidence fields permitted for the current recovery purpose, storing identity-check outcomes without full identity documents unless a recorded policy-authorized exception permits the specified evidence.

**Acceptance / fit criterion.** The emergency-transfer manifest (FR-023, P-4) holds only the transfer reference, tag IDs, item count, sending custodian, authorizer, departure time, intended destination and receipt time, with no claimant contact details, ownership evidence or card images. With the default policy, standard forms and direct structured submissions neither require nor retain prohibited ID fields or scans. Every accepted exception identifies its authority, purpose, permitted fields and retention category. Restricted evidence is absent from public responses and audit-event copies. Rejection of unnecessary evidence preserves other valid report data and identifies an allowed way to continue. The online departure record separately identifies the transporter. The offline copy follows the narrower P-4 field list. [Detailed quality scenario](../../sprint2/quality-requirements.md#qr-016--minimum-necessary-ownership-evidence).

**Operating conditions.** Apply versioned, purpose-specific evidence rules to reporting, claim review, and pickup. The default pickup workflow records the identity-check method or document type and outcome. Any exception requires documented authorization under the applicable policy.

**Basis.** Recording that staff checked identity can justify return without collecting a reusable identity-document copy. Collection limits complement later deletion and encryption. G-42; C-04; CH-08 minimum audit fields; F1 privacy-evidence finding; team minimum-evidence policy. No claim is made that all unnecessary information can be detected in unrestricted text or photographs.

**Stakeholder and goal.** Claimants, Claims Officers and Privacy Officer; G-42 (Permitted information use), G-22 (Accountable release).

**Priority and confidence.** Must. · Medium — team policy proposal

**Dependencies.** FR-003 (Ownership decision), FR-013 (Pickup), SR-001 (Reporting), QR-001 (Audit), QR-004 (Retention), QR-005 (Card sanitization); UC-03 pickup/evidence scenarios.

**Scenario and validation.** FR-003 (Ownership decision), FR-013 (Pickup), SR-001 (Reporting), QR-001 (Audit), QR-004 (Retention), QR-005 (Card sanitization); UC-03 pickup/evidence scenarios. V-02 · RT-003 [Evidence index](final-traceability.md#qr-016).

**Lineage.** Legacy ID —. Selected; fit criterion extended in v3.0 (CR-INSTR-01).

## Historical dispositions

QR-002 / R-020 split into QR-004 (retention, #32) and QR-005 (card minimization, #33). Issue #22 remains the origin. CON-001 / R-024 became QR-008 (#23), and CON-002 / R-025 became QR-009 (#24). R-022 and R-023 returned as QR-007 and QR-006 respectively. FR-017–022 were previously used in evidence records, so the emergency requirements use FR-023–025. [v2 lineage](../../sprint2/requirements-baseline-v2.md) · [v3 change ledger](../../sprint3/baseline-change-summary.md).

## Course scope decisions

U01, U03, U05 and U11 have first-release dispositions. The sending custodian remains last confirmed until tag-specific receipt. Pickup means eligibility, and emergency transfers activate FR-023–025 in the first release. Courier and payment remain deferred together. U02 defines the supported outage as a connected sender and offline receiver. P-6 designates the Claims Supervisor for course discrepancy cases; no FR-025 timeliness target is specified. These decisions preserve the 42/40/34 inventory. [Decision record](../unresolved-issues-register.md).

## Shared time policy

 FR-014/015 count agency business days using a common time zone, holiday calendar, cutoff and start-day convention. The example walkthrough uses day zero at the trigger. U04 tracks agency approval. No deadline is adopted for FR-025.

**Dependency changes retained.** D-12 links selection to an ownership association. D-51 FR-023 requires SR-004. D-52 FR-024 requires departure. D-53 FR-025 requires reconciliation. D-54 pickup of a transferred item requires confirmed receipt at the releasing site. D-55 QR-001 constrains late entry. D-56 QR-016 limits the departure manifest. [Definitions and ledger](../../sprint3/requirements-baseline-v3.md).
