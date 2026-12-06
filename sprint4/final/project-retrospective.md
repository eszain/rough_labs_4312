# Requirements engineering retrospective

**Basis.** We draw on our recorded decisions in [Sprint 1](../../sprint1/retrospective.md), [Sprint 2](../../sprint2/retrospective.md) and [Sprint 3](../../sprint3/retrospective.md).

### Elicitation and assumptions

Scenario walkthroughs were the most useful elicitation technique for discovering missing decisions. A public complaint could establish that a passenger struggled to obtain updates. It could not say whether a Claims Officer should reveal a matching detail, wait for a reply or approve an item. Giving the officer a private distinguishing fact and asking what the rider sees forced those choices into the workflow. Public complaints remained valuable as the reason to investigate the problem. The scenario provided evidence about the internal consequences of a proposed response.

The most consequential operating assumption was that responsibility stays with the last confirmed custodian while an item moves. Accepting a destination or transporter as confirmed custody at departure would affect the displayed bin, the person responsible for a missing item and whether pickup could proceed. One assumption intersects FR-007, SR-003, BR-002 and FR-013. Recording it as P-1 makes the consequences of a different agency answer visible.

### Models and validation

The staff-handling state machine yielded the most new information. Replaying a receipt twice leaves the final custodian unchanged, so a final-state-only assertion would miss two effective transfers. V-03 led to counting custody events and checking that the original departure survives reconciliation. Replaying a second, contradictory receipt then exposed a different outcome: release must remain blocked until attributed resolution. The exercise changed the question from “where is the bag?” to “which event gives us the right to say it is there?”

V-01 also exposed a low-cost improvement a data model could miss. An interrupted operator needs to resume by tag. The same storyboard that accepted minimum data required a location the rider might never know. Walking the actual screen sequence against SR-001/FR-001 separated the claimant’s uncertainty from the employee’s physical accountability. [Validation evidence](../../sprint3/validation/validation-evidence.md).

### Quality, negotiation and release scope

QR-013 was hardest to make measurable. A ranking can look plausible without finding a known item. A pooled score can favor complete reports and hide poor outcomes for riders who cannot name a route. Requiring 18 of 20 in **each** group inside the first five results fixes that particular measurement error. It still leaves open how representative the corpus is. A frozen fixture, independent match adjudication and per-report results would matter more than another refinement of the numerical threshold.

The hardest recorded negotiation was misuse resistance versus accessibility (QR-015/009). A shared transit network makes an address-wide lock a poor proxy for a single abusive requester. A rider who mistypes a reference may also need an accessible recovery route. We combined rolling limits on the relevant report/contact or verified claimant with staff-assisted recovery and preservation of existing sessions. A boundary test must exercise both the blocked operation and another legitimate claimant on the same network. Broadly labeling the service “secure and accessible” would have hidden the conflict. [Negotiation record](../../sprint2/negotiation.md).

### Change, traceability and what we would do differently

SR-004 changed most in its consequences. The basic handover rule survived, but the instructor’s offline-depot case revealed how many obligations relied on a single receipt. D-51–53 connect departure, reconciliation and conflicting reports. D-54 leads from receipt to eligibility for pickup; D-55 and D-56 lead to audit times and minimal offline evidence. This trace exposed indirect work in SR-003 and the queued notice under QR-012. It also justified keeping routine SR-004 intact while creating FR-023–025. [Impact analysis](../../sprint3/change/impact-analysis.md).

If starting again, we would give each major assumption a decision owner at elicitation and replay a failed or interrupted event beside its success case. For public discovery, we would test whether an exposed attribute supplies the ownership answer before drawing the first catalogue screen. For matching, we would define who can adjudicate ground truth before agreeing to the pilot target.

Our checkpoint preserved an authentic version but little of the intended pre-change inspection. Two meaningful PRs near the deadline could not restore that missing sequence. The process control we derive from this is a dated Issue review, inspection evidence at the checkpoint and an independent trace from each material change to its criterion. The [Sprint 3 assessment](../../../feedback/G11_S3_Grade.md) provides the evidence for this process lesson.

**Most important remaining uncertainty.** Will Claims Policy endorse applying the ordinary pickup checks when credible contrary evidence arrives after approval? Our v4 replay holds the claimant and item constant, then changes one recorded fact at a time. That exposes a consequential distinction: information can call a decision into question before anyone has authority to change it. At elicitation we would ask the policy owner to walk through that interval with the claimant and supervisor. U12 records who must decide whether a separate hold and review right are warranted. [Decision register](../unresolved-issues-register.md).
