# Step 4 — Log the Features

## Purpose

Record the features used in the analysis, including what each feature represents, where it comes from, when it becomes available, and whether it is legitimate to use.

The central question is whether each feature is available at the moment of the decision the analysis is intended to support.

## Why This Step Matters

A feature may be strongly associated with the outcome and still be inappropriate to use.

The problem is **data leakage**.

A feature that becomes available only after the decision has been made cannot legitimately be used to support that earlier decision. Its predictive relationship with the outcome does not make it appropriate.

The Feature Log forces the analyst to examine the timing and legitimacy of each feature rather than relying on statistical relationships alone.

## What the Analyst Must Establish

For each feature, the analyst should record:

1. What is the feature?
2. Where does it come from?
3. When does it become available?
4. Is it available at the decision time?
5. Should it be included or excluded?

The decision must be based on the feature's legitimate availability for the decision being supported.

## What This Step Produces

**Feature Log**

The log records, for each feature:

- Name.
- Source.
- Availability at decision time.
- Inclusion decision.

This creates an auditable record of the analyst's feature decisions.

## Worked Examples

The two projects demonstrate this step:

- **Lending Club:** Section 4.5.
- **Fannie Mae:** Section 5.5.

The Lending Club example also demonstrates why a leakage list should be established before examining feature correlations. See Section 3.7 for the method's discussion of pre-registration.

See also: [Appendix B — Template Package](../appendices/B-template-package/index.md).

## Completion Check

Before proceeding, ask:

- Is every feature documented?
- Is its source known?
- Is its availability at decision time established?
- Is the inclusion or exclusion decision recorded?
- Have potential leakage issues been considered?

A feature should not be included merely because it improves a statistical result.

---

**Next step:** [Step 5 — Specify the Method](step-05-specify-the-method.md)
