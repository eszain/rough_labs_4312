# Draft comment for Issue #44 (not posted)

Post on https://github.com/EECS4312F26/eecs4312-project-group-11/issues/44 once the team agrees.

---

Group 11 clarification questions for CR-INSTR-01. Our ambiguous terms, provisional interpretations and assumptions are in `doc/sprint3/change/instructor-change-request.md` (branch `sprint3-change-v3`). Until we hear back, we proceed with the provisional interpretations P-1 to P-8 and keep them labelled as provisional in Baseline v3.0.

1. CQ-1: While a transfer is unconfirmed, does responsibility stay with the last confirmed custodian at the sending depot, or pass to whoever moves the items? We propose the sending custodian keeps it (P-1).
2. CQ-2: Can the sending depot also be offline? If so, may the departure be recorded after the move, from a paper manifest?
3. CQ-3: Does "pickup appointment" mean a scheduled time the system must manage, or the existing Ready for Pickup status and notice? Our baseline has no appointment concept (P-3).
4. CQ-4: Who may resolve contradictory receipt reports, and is there a deadline? We propose the Claims Supervisor, who already resolves disputes under FR-014 (P-6).
5. CQ-5: What is the minimum evidence an offline depot may capture: a paper manifest with tag IDs and signatures, photographs, or both? We propose a manifest without claimant or ownership data (P-4).
6. CQ-6: Should the in-transit and reconciliation rules apply in the first release? We propose yes, because they protect the custody and release chain (P-7).

---

Optional, after the impact analysis: a second comment listing the affected requirement Issues, so Issue #44 links to them (handout §11.2).
