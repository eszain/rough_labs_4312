[Slide 1 | Zain | 0:00-0:15 | 15 seconds]
Hi everyone, we are Group 11, presenting Requirements Baseline v4.0 for our Public Transit Lost-and-Found System. Over the next 11 minutes, we will walk through the Requirements Engineering decisions, validation evidence, and change-impact analysis that shaped our final package.

[Slide 2 | Zain | 0:35-1:15 | 40 seconds]
Say a rider loses a bag on transit without remembering the route or vehicle. From our Sprint 1 evidence (ELIC-01 to ELIC-03), three problems stand out: incomplete rider reports, unclear station-to-depot custody, and unauthorized handover risks.
Our first release covers flexible reporting (SR-001), restricted discovery (SR-005), staff review (FR-003), custody and emergency transfers (SR-004, FR-023 to FR-025), and in-person return (FR-013). Physical transport, courier and payment features (FR-010, FR-011), and agency policy sign-off (U12) remain out of scope.

[Slide 3 | Zain | 1:15-1:45 | 30 seconds]
Six stakeholder groups shape our goal model. Claimants need flexible reporting and private status tracking. Operators and CSAs handle tag intake and custody handovers. Claims Officers review ranked matches, while Supervisors resolve disputes and custody discrepancies. Privacy and IT govern confidentiality, and Management owns policy approval.

[Slide 4 | Zain | 1:45-2:30 | 45 seconds]
In V-01, we used our low-fidelity prototype as validation evidence. Stopping after minimum intake showed that missing route details cannot block a report (SR-001), and staff need resume-by-tag (FR-001). Stopping after approval showed that approval alone leaves the bag on the shelf until handover under FR-013.
For conflict C-01, discovery versus privacy, showing unredacted photos or serial numbers leaks ownership proof. So SR-005 exposes only Privacy-approved fields and redacted images, while FR-016 lets verified riders refer candidates privately without granting approval. Over to Anirudh.
