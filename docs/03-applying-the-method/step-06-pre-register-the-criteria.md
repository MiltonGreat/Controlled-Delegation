# Step 6 — Pre-register the Criteria

## Purpose

Establish, before the analysis is executed, the criteria by which the results will be judged.

The criteria must be specific enough that a reviewer can check whether they were applied.

This step must be completed before Step 7.

## Why This Step Matters

Pre-registration prevents the analyst from changing the criteria after seeing the results.

Without pre-registration, the criteria can become a rationalization of whatever the analysis produced. A reviewer then has no reliable basis for determining whether the results were judged consistently.

A threshold selected after the results are known is not an independent test of those results. It is a description of what the analyst has already observed.

The value of the Decision Criteria Register is that the criteria exist before the results do.

## What the Analyst Must Establish

The analyst should document:

- The criteria that will be used.
- The thresholds associated with those criteria.
- The decisions governed by each criterion.
- How the criteria will be enforced.

The criteria should be specific and checkable. Merely declaring a criterion is not enough; there must also be a way to establish that it was applied.

## What This Step Produces

**Decision Criteria Register**

The register records:

- Criteria.
- Thresholds.
- Decisions they govern.

It provides the reference against which the results will be judged.

## Why Pre-registration Must Be Enforceable

The Lending Club example illustrates the structure of an enforceable criterion through its `KNOWN_LEAKAGE` list.

The project declares the leakage list before examining correlations. It then uses a downstream reconciliation assertion to check that the declared features were removed as expected.

It also separates the criterion from diagnostic evidence:

- The pre-registered list determines what is excluded.
- The correlation scan provides diagnostic information.
- The diagnostic does not replace the pre-registered decision.

This illustrates four requirements for a pre-registered criterion:

1. **Declare it before you look.** The criterion is written before the results exist.
2. **Freeze it.** The criterion does not change after the results are seen.
3. **Make it enforceable.** A downstream control checks that the criterion was applied.
4. **Separate the criterion from the evidence.** The criterion decides; the evidence advises.

A criterion that is declared but not enforced is only a comment. A criterion that is enforced but was not pre-registered may be a post-hoc rationalization.

The method requires both pre-registration and enforcement.

## Worked Examples

- **Lending Club:** Section 4.7.
- **Fannie Mae:** Section 5.7.

The Lending Club example demonstrates the `KNOWN_LEAKAGE` list and its associated controls.

## Completion Check

Before proceeding to execution, ask:

- Were the criteria established before the results were produced?
- Are the criteria specific enough to be checked?
- Are the thresholds recorded?
- Are the decisions governed by each criterion clear?
- Is there a control to verify that the criteria were applied?
- Are diagnostic indicators kept separate from the criteria that determine the decision?

**Do not proceed to Step 7 until the criteria have been pre-registered.**

---

**Next step:** [Step 7 — Execute the Analysis](step-07-execute-the-analysis.md)
