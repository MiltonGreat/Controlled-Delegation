# Step 3 — Specify the Data

## Purpose

Document the data used by the analysis: where it comes from, what it contains, what its limitations are, and how it will be handled.

The specification must record the data's provenance, including its source, version, and date, as well as its known gaps.

## Why This Step Matters

Data is where many analytical failures originate.

It is also the part of the analysis that a reviewer may find most difficult to check independently. The reviewer may not have direct access to the original source, may not know how the data was transformed, or may not be able to determine whether the version used was appropriate.

A data specification gives the reviewer something concrete to check.

It also prevents the analyst from treating the dataset as an unquestioned input. The source, contents, limitations, and handling decisions must be visible.

## What the Analyst Must Establish

The analyst should document:

1. Where did the data come from?
2. Which version or extract was used?
3. What does the dataset contain?
4. What is the schema?
5. What missingness or known gaps exist?
6. What limitations affect its use?
7. How will the data be handled?

The provenance record should make it possible to identify the data used in the analysis.

## What This Step Produces

**Data Specification**

The specification records:

- Source.
- Version.
- Schema.
- Missingness.
- Known limitations.
- Handling decisions.

The purpose is not simply to describe the dataset. It is to establish what the analyst knows about the data and what the reviewer should consider when assessing the results.

## Worked Examples

The two projects demonstrate this step:

- **Lending Club:** Section 4.4.
- **Fannie Mae:** Section 5.4.

See also: [Appendix B — Template Package](../appendices/B-template-package/index.md).

## Completion Check

Before proceeding, ask:

- Can the data source be identified?
- Is the version or extract date recorded?
- Is the schema documented?
- Are missing values and known gaps described?
- Are limitations disclosed?
- Are the handling decisions recorded?

A dataset that can be loaded is not necessarily a dataset that is adequately specified.

---

**Next step:** [Step 4 — Log the Features](step-04-log-the-features.md)
