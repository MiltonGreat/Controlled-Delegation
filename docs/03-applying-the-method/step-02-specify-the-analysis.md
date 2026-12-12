# Step 2 — Specify the Analysis

## Purpose

Specify what the analysis will compute, the inputs it will use, the method it will apply, and the output it is expected to produce.

The specification must be precise enough that a second analyst could produce the same output from the same inputs.

## Why This Step Matters

The specification gives the reviewer something concrete against which to assess the execution.

Without it, a reviewer can assess whether an output looks plausible. But plausibility is not the same as correctness.

A result may look reasonable while being produced through an incorrect calculation, an undocumented assumption, or a process that differs from what was intended.

The specification establishes the basis for checking the work.

## What the Analyst Must Establish

The analyst should document:

1. What will be computed?
2. What inputs are required?
3. What method will be used?
4. What output is expected?
5. What assumptions does the analysis depend on?

The description should be sufficiently precise to support reproduction and review.

## What This Step Produces

**Methodology Document**

The document specifies:

- The analysis.
- The inputs.
- The method.
- The expected output.
- The assumptions.

It becomes the reference against which the execution can later be checked.

## Worked Examples

The two projects demonstrate this step:

- **Lending Club:** Section 4.3.
- **Fannie Mae:** Section 5.3.

The examples show how the analysis is documented in each project.

See also: [Appendix B — Template Package](../appendices/B-template-package/index.md).

## Completion Check

Before proceeding, ask:

- Is it clear what will be computed?
- Are the required inputs identified?
- Is the method described?
- Is the expected output specified?
- Are the assumptions documented?
- Could another analyst reproduce the intended output from the specification and the same inputs?

If the specification leaves important choices undefined, it is not yet sufficiently precise.

---

**Next step:** [Step 3 — Specify the Data](step-03-specify-the-data.md)
