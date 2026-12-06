# What the evidence establishes

We inspected 39 pre-change requirements, eight models and 23 goals. Our [internal inspection](../../sprint3/inspection-report.md), [five incoming peer findings](../../sprint3/peer-inspection-received.md), [12-defect log](../../sprint3/defect-log.md) and [four simulated activities](../../sprint3/validation/validation-evidence.md) support the requirements decisions below. No agency representative or deployed system participated in these recorded activities.

| Method and discriminating case | Evidence and resulting baseline decision | Limit |
|---|---|---|
| V-01 prototype walkthrough. Stop after minimum intake and again after approval. | Missing route/location cannot bar a qualified report. Resume by tag after interruption. Staff start matching from the report. An approval alone leaves the item on the shelf. SR-001, FR-001/002/013 and DEF-005/006. | A storyboard demonstrates feasible logical steps. A timed shift and physical pickup still require field observation. |
| V-02 role simulation. Compare a bare Pending Clarification status, a usable reply instruction and an instruction disclosing the expected answer. | Only the middle response serves the rider and preserves verification. SR-003/FR-015 acceptance now tests both the reply route and nondisclosure. DEF-002 and RT-003. | An internal rider/officer role-play cannot establish agency communication policy or task accessibility. |
| V-03 custody and ownership state replay. Compare repeating a receipt with making a fresh transfer. | Same final custodian can conceal duplicate events. Count effective transfers under QR-011. Only attributed resolution clears a dispute. DEF-009 and RT-004/005. | A model replay cannot establish transactional behavior in deployed software. |
| V-04 boundary challenge. Timeout then opt-out, aggregate ranking vs each subgroup, weekend deadlines, expiry during hold. | Preserve unknown handoff and later retry suppression separately (FR-012/QR-014). 20/20 and 16/20 fails QR-013. FR-014/015 share a calendar; QR-004 gives expired held material a post-release processing window. | Arithmetic checks an oracle. A rank distribution, approved calendar and retention schedule still need evidence. |

## Test design, regression and readiness

The [test catalogue](../../sprint3/validation/requirements-tests.md) contains eight Ready designs, an example retention policy for RT-009 and no authorized single-claim suspension rule for RT-010. RT-007 defines a reproducible scoring protocol. Its Ready classification and statement about inputs do not provide recorded rankings. An empirical verdict requires the frozen corpus, resulting per-report ranks and both group totals. For 20 cases per group, rank five succeeds and rank six misses. Both groups must reach 18/20.

The [regression record](../../sprint3/validation/regression-validation.md) rechecked RT-002 through RT-006 and RT-008 through RT-010 along with CR cases and other affected artifacts. Its summary reports **45 analytical checks: 41 Pass, zero Fail, one policy-dependent case, one unexecuted case and two open trace checks**. We retain the assessed totals. Counting displayed detail rows as fresh independent tests would change the unit of analysis. RT-009’s example expiry logic can pass while the actual retention policy remains unresolved.

| CR regression | Analytical result carried into v4 | Remaining condition |
|---|---|---|
| RT-011 · already approved item moved | Release blocked at origin and destination until confirmed at releasing location. Protected lookup shows relocation. | P-1 responsibility and P-3 interpretation require agency confirmation. |
| RT-012 · mixed manifest outcome | Separate received/missing results, unchanged departure, dual timestamps, named owner. | The course profile fixes the manifest and custody rule. Physical records policy and agency endorsement are external. |
| RT-013 · inconsistent receipts | Identical repetition is idempotent; a conflict blocks release. The historical overall case records an undefined resolution deadline. | V4 assigns the Claims Supervisor under P-6 and keeps the block until reasoned resolution. FR-025 has no numeric deadline. U12 tracks agency adoption. |
| RT-014 · stale pickup notice | Not run. FR-012 is deferred. QR-012 fit logic was inspected. | Test queued notice supersession and channel permission together on activation. |

The two historical Open trace checks have different closure evidence. The assessed baseline already used **requires** for D-51. The [final audit](../final-consistency-audit.md) now supplies reverse paths for all seven accepted defect corrections. Neither changes the historical 41/45.

## RT-013 per-tag receipt cases

The key identifies one receipt event within a transfer for a single tagged item. A later authorized correction or onward transfer has its own attributed history. These analytical cases refine the [historical RT-013](../../sprint3/validation/regression-validation.md#rt-013---resolve-conflicting-receipt-reports) for [QR-011](requirements-baseline-v4.md#qr-011) and [FR-025](requirements-baseline-v4.md#fr-025).

| Input in transfer B4 | Expected result | Consequence for pickup |
|---|---|---|
| T7 received at B; T8 missing | Two independent per-tag outcomes. Zero discrepancies. T8 has a named follow-up owner. | T7 depends on its own approval and restrictions. T8 has no confirmed receipt at B. |
| The same T7 receipt is submitted again | One effective T7 receipt and zero new transfers or discrepancies. | Pickup eligibility is unchanged. |
| Two depots each claim receipt of T7 for the same event | One T7 discrepancy. Both reports remain attributable. Custody is unconfirmed; T8 is unaffected. | T7 release is blocked until reasoned resolution. An independent ownership dispute still blocks release afterward. |

## End-to-end emergency transfer replay

**Method and scope.** Worked analytical replay against the v4 criteria and the [custody model](../models/custody.svg). The tags, times and depot names below are illustrative inputs. Each result is derived by applying the named guard. It is suitable for independent staff replay. It is separate from the 45 Sprint 3 checks.

| Step and input | Derived observable result | Check against current obligations |
|---|---|---|
| 1. Depot A holds tags T7 and T8. Claim C7 has a current approval for T7. At 09:00 an authorized departure records batch B4 to offline depot B. | Two items In Transit. A remains last confirmed custodian. The transporter and intended B are distinct. No current B bin. The captured manifest excludes claimant contact and ownership proof. | FR-023, FR-007, SR-004, QR-016. |
| 2. Claimant uses protected lookup. Staff at B attempt handover of T7 and then staff at A try. | Lookup shows delayed/being relocated. Both attempts fail despite current approval. Zero returns. | SR-003, BR-002, FR-013, RT-011. |
| 3. B restores service at 10:00. A receiver enters a 09:35 receipt for T7 and reports T8 missing. | B is confirmed for T7 only. T8 retains its last confirmed custodian and a named follow-up owner. Recorded receipt has captured and entered times. B4 is unchanged. | FR-024, QR-001, FR-007, RT-012. |
| 4. Replay the identical T7 receipt, then enter a contradictory report for T7. | One effective receipt after replay. The new contradictory report opens one custody discrepancy on T7. Custody is unconfirmed. Pickup is blocked. T8’s missing record remains independent. | QR-011, FR-025, BR-002, RT-013. |
| 5. Introduce a second competing claim meeting FR-014’s trigger. Proposed authorized resolver confirms T7 reached B and records reasons. | Custody resolution closes only the discrepancy. The competing-claim block still prevents pickup. A resolution deadline cannot be evaluated under CQ-4. | FR-014, FR-025, P-6 and U04. |
| 6. The authorized supervisor resolves the ownership dispute in favor of C7. Staff at B recheck current approval, identity and custody, record actual handover and retry. | Exactly one acknowledged return for T7. T8 remains missing. Clearing both holds alone created zero returns before handover. | BR-002, FR-013, QR-011. |

**Accepted with limited evidence.** The course profile assigns custody and resolution roles. The record contains no agency endorsement of that assignment. Restricting disclosure and retaining a single effective handover remain necessary even without security-deployment results. QR-006/007/015 require practical evaluation. QR-008/010 require operational measurement. QR-013 protects incomplete reports while its pilot threshold remains unmeasured. Keep the condition and its evidence gap visible together. [Owners and closure criteria](../unresolved-issues-register.md).


## Follow-up checks for the three uncovered high-priority requirements

These proposed checks specify what a reviewer must collect for the security portion of U08 (formerly U09). No outcomes have been recorded.

| ID | Setup and comparison | Passing evidence |
|---|---|---|
| QR-006 | On an authorized deployment, inventory each enabled path and approved endpoint identity. Compare a valid protected transfer with expired, untrusted, wrong-endpoint and missing-protection cases. | Valid path succeeds under the approved profile; every negative case stops before transfer of the seeded protected value. No plaintext fallback. Retain the inventory, configuration version and per-path results. |
| QR-007 | Inventory database, attachments, backups and authorized exports. Examine seeded fixtures from ordinary and separately authorized restoration roles. | Every inventoried copy preserves confidentiality without authorized keys, ordinary roles cannot access keys and a permitted restore recovers the fixture. Record results for each storage category. |
| QR-015 | Under a controlled clock, reach five failures for one report/contact pair, then retry. Compare ten versus eleven submissions in ten minutes for one verified claimant, including concurrent submissions and another rider on the same network. | Block at the defined boundary without creating excess review work or disclosing whether a reference exists. Existing authorized session and independent rider continue. Staff-assisted identity-checked unlock restores access. Record counts, times and both permitted and denied outcomes. |


## Sprint 4 fixture checks

| Check | Inputs and expected outcome | Result and evidence boundary |
|---|---|---|
| U04 · three- and five-day clocks | Friday 9 October 2026 is day zero. The fixture excludes the weekend and Monday 12 October. The third business day is Thursday 15 October; the fifth is Monday 19 October. | Calendar arithmetic reproduced both dates. An overdue unresolved dispute remains blocked. This checks the V-04 interpretation; no agency holiday calendar or cutoff is inferred. |
| U07 · hold beyond ordinary expiry | Example closure 1 January 2026 at 09:00. Ninety calendar days ends 1 April at 09:00. A hold ending 5 April at 09:00 gives a processing limit of 6 April at 09:00. | Date arithmetic reproduced both limits. The example uses a fixed clock basis and the course retention profile. It provides no evidence of deletion from a real store. |
| U08 · corpus integrity | 40 report IDs, 20 per completeness group, ten phone and ten bag reports per group. Each report has one answer-key tag among 100 candidates of its own category. | Counts, uniqueness, missing route/vehicle in the incomplete group and known-tag membership checked against the [frozen files](../evidence/README.md). Structural checks do not measure top-five accuracy. |

## RT-010 single approval at pickup

The assessed Sprint 3 test left suspension authority undefined. For v4, the course release uses the recorded approval and the existing dispute and custody triggers. A challenge by itself causes zero automatic suspensions. A new discretionary hold would require an agency decision under U12.

Start each case immediately before acknowledgment with the same claimant, physical tag and current approval. Staff have completed the applicable identity check and the item is confirmed at the releasing depot unless the row says otherwise. Introduce the challenge, then apply the indicated change. These are analytical expectations for BR-002, FR-003, FR-013, FR-014, FR-025 and QR-011.

| Event before attempted pickup | Expected release decision | Observable acceptance condition |
|---|---|---|
| Only the challenge arrives | Eligible to proceed to physical handover | Zero automatic holds, zero completed returns until acknowledgment, one effective return after acknowledgment. |
| The recorded approval has since been withdrawn | Deny pickup | Zero returns. An earlier approval does not satisfy BR-002. |
| Staff record a second unresolved claim as competing | Deny pickup | FR-014 blocks immediately. Expiry of the review deadline leaves the block active. |
| Staff record conflicting receipts for the same transfer, tag and event | Deny pickup | FR-025 blocks release. Resolving a separate ownership dispute cannot clear this custody restriction. |

**Design status.** Ready for the course profile. The expected outcomes follow from the recorded-state rules. An implementation result requires exercising the four cases and checking both restriction and return records.
