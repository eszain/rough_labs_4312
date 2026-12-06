# Selected final requirements models

Each figure is a projection of the final baseline. An arrow label states what the relationship means. The custody graph models physical handling. The ownership decision remains a separate record throughout.

## Context

Who supplies each authoritative input? [View diagram](context.svg) · [Editable source](context.dot).


## Domain

What can be linked without changing ownership or possession? [View diagram](domain.svg) · [Editable source](domain.dot).


## Custody

When may an approved item leave the releasing facility? [View diagram](custody.svg) · [Editable source](custody.dot).


## Goals

Which obligations jointly protect accountable emergency custody? [View diagram](goals.svg) · [Editable source](goals.dot).

## Interpretation

Context includes manual source evidence outside the product boundary. The system records a police acknowledgment supplied by staff. No automated police integration is assumed. The domain figure separates the persistent report, tagged property and decision. A batch may have different outcomes for different tags. The custody figure tracks one tagged item in one transfer. Different tags can have different outcomes. An identical receipt for the same event has no second effect. Incompatible reports for that event open a discrepancy on the affected tag. A dispute on ownership survives custody reconciliation and vice versa. The goal figure selects G-13/G-16 from the larger G-10 refinement. Its environment assumptions are the physical move and availability of a signed receiving record.

D-51 means FR-023 **requires** SR-004. D-52/53 carry departure to reconciliation to discrepancy resolution. D-54 restricts pickup at the receiving facility. D-55 preserves both times. D-56 limits manifest evidence. The expanded [v3 domain, state and goal models](../../sprint3/models/README.md) retain their historical notation and exception flows. [Baseline](../final/requirements-baseline-v4.md) · [Current trace](../final/final-traceability.md).

In UC-03 a challenge to one approval changes neither custody nor the recorded decision by itself. The existing return transition still requires current approval, no restrictions and acknowledged handover. [Release cases](../final/final-validation-summary.md#rt-010-single-approval-at-pickup).
