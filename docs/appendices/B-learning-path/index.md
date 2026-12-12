# Appendix B — Learning Path

This appendix is a guided tour of the two worked projects. It is intended for readers who want to follow the Controlled Delegation method through a project, notebook by notebook, rather than rely only on the summaries in Sections 4 and 5.

The two learning paths are separate:

- **Fannie Mae:** Follow this path to see the development-side discipline.
- **Lending Club:** Follow this path to see the validation-side discipline.
- **Both projects:** Read both paths to understand how the responsibilities, evidence, and outputs differ.

Each notebook entry identifies what the notebook does, which method steps it demonstrates, the artifacts it produces, and what the reader should pay attention to.

---

## C.1 How to Use This Appendix

You do not need to read both paths at once.

If your interest is in model development, begin with the Fannie Mae project. If your interest is in independent validation, begin with Lending Club. If you want to understand how development and validation responsibilities differ, read both.

As you work through a path, keep three questions in mind:

1. **What is the analyst doing?** Identify the method steps being applied.
2. **What evidence is produced?** Identify the artifacts that another person could review.
3. **What should the reader notice?** Pay attention to decisions, limitations, and controls—not just the analytical results.

The notebooks are not simply a sequence of calculations. They are part of a documented process in which decisions and outputs should be traceable.

## C.2 Fannie Mae Learning Path

The Fannie Mae project demonstrates the development-side application of the method. Its six notebooks follow the work from data preparation through calibration, stress testing, and reporting.

### Notebook 01 — Data Loading & Cleaning

**What it does**

Loads and samples the data reproducibly, builds the assumptions register, cleans the data using missing indicators before imputation, and produces the audit log and manifest.

**Method steps**

Steps 2, 3, and 4.

**Artifacts**

- Assumptions register
- Clean data
- Manifest
- Audit log

**What to notice**

The assumptions register is the specification, and every cleaning decision traces to an entry in it.

The `delinquency_state` leakage issue is created here. It is not identified until NB02.

### Notebook 02 — EDA & Risk Factor Analysis

**What it does**

Runs the univariate analysis, segment analysis, correlation analysis, and vintage analysis. It excludes `delinquency_state` using an assertion.

**Method steps**

Steps 4 and 7.

**Artifacts**

- Correlation comparison
- Segment analysis
- Vintage analysis

**What to notice**

The discussion of `NUM_BOR` raises the proxy-variable question but does not attempt to answer it. This is the appropriate handling of a diagnostic that does not, by itself, establish a conclusion.

The vintage analysis also states its own limitation: the three-year window cannot distinguish a deteriorating cohort from an analytical artifact.

### Notebook 03 — PD/LGD/EAD Calibration

**What it does**

Calibrates probability of default (PD), loss given default (LGD), and exposure at default (EAD); constructs the proxy significant increase in credit risk (SICR); and discloses the PD cap and unused stage thresholds.

**Method steps**

Steps 5, 6, and 7.

**Artifacts**

- Calibrated parameters
- Stage assignments
- Findings register

**What to notice**

The proxy-SICR paragraph and the PD-cap disclosure are the project's strongest artifacts. Both are limitation statements: they make clear what the analysis does and does not establish.

### Notebook 04 — Stress Testing & Scenario Analysis

**What it does**

Runs the scenario and stress tests.

**Method steps**

Step 7.

**Artifact**

- Stress-test results

**What to notice**

[Complete this observation after reviewing Notebook 04. Identify the principal analytical or governance decision that a reviewer should notice.]

### Notebook 05 — Reporting & Dashboard

**What it does**

Assembles the reporting layer.

**Method steps**

Step 8.

**Artifact**

- Reporting package

**What to notice**

[Complete this observation after reviewing Notebook 05. Identify what the reporting layer communicates and how its contents relate to the underlying analysis.]

### Notebook 06 — Power BI Export

**What it does**

Exports the data for the dashboard.

**Method steps**

Step 8.

**Artifact**

- Export files

**What to notice**

[Complete this observation after reviewing Notebook 06. Identify the relevant hand-off, data, or reproducibility consideration.]

### The Cross-Cutting Lessons — Fannie Mae

[Complete this section after reviewing all six notebooks. Draw together the lessons from the individual “What to notice” entries. The purpose is to identify the practices that recur across the development lifecycle, not simply to repeat the notebook descriptions.]

## C.3 Lending Club Learning Path

The Lending Club project demonstrates the validation-side application of the method. Its five notebooks separate model development from independent validation and make the distinction between the builder's work and the challenger's verdict explicit.

### Notebook 01 — Data Quality & Leakage Detection

**What it does**

Defines the target, reports missingness, pre-registers the `KNOWN_LEAKAGE` list, builds the temporal audit and feature inventory, and produces the findings register and data quality summary.

**Method steps**

Steps 1, 3, 4, and 6.

**Artifacts**

- Feature inventory
- Temporal audit
- Findings register
- Data quality summary

**What to notice**

The `KNOWN_LEAKAGE` list is declared before any correlation is computed, and the notebook says so explicitly.

This is the project's clearest demonstration of pre-registration discipline: the analyst identifies the known leakage features before examining the results.

### Notebook 02 — Model Development (The Builder)

**What it does**

Trains four models, removes the declared leakage features using a reconciliation assertion, computes metrics on a held-out set, and produces `performance_summary_v2.json` without verdict fields.

**Method steps**

Steps 5, 6, and 7.

**Artifacts**

- Trained models
- Model metrics
- Split disclosure
- Findings register

**What to notice**

The `does_not_contain` contract is the project's defining feature. The developer notebook cannot author a validation verdict because the contract explicitly prevents it.

The AUC change from 0.865 to 0.631 records the cost of correcting the leakage problem. It is recorded as a finding rather than silently absorbed into the final performance summary.

### Notebook 03 — Independent Validation (The Challenger)

**What it does**

Owns the verdict. It reads NB02's contract, re-checks the calibration and fairness results, and writes the validation opinion.

**Method steps**

Step 7.

**Artifact**

- Validation opinion

**What to notice**

The separation of duties is enforced in code, not merely asserted in prose.

NB03 owns the verdict. NB02, the developer notebook, cannot.

This is the central governance distinction in the Lending Club project: development produces results; independent validation evaluates those results and reaches its own conclusion.

### Notebook 04 — Governance & Compliance (The Documenter)

**What it does**

Assembles the governance package and the regulatory crosswalk.

**Method steps**

Step 8.

**Artifact**

- Governance package

**What to notice**

[Complete this observation after reviewing Notebook 04. Identify how the governance package connects the analytical evidence to the documented review.]

### Notebook 05 — Cross-Validation (The Generalizer)

**What it does**

Tests whether the approach generalizes to a different dataset.

**Method steps**

Step 8.

**Artifact**

- Generalization results

**What to notice**

[Complete this observation after reviewing Notebook 05. Identify what the generalization exercise establishes and, equally importantly, what it does not establish.]

### The Cross-Cutting Lessons — Lending Club

[Complete this section after reviewing all five notebooks. Draw together the lessons from the individual “What to notice” entries. Pay particular attention to the separation of development and validation, pre-registration, the treatment of findings, and the ownership of the validation opinion.]

## C.4 The Cross-Cutting Lessons (Both Projects)

[Complete this section after the Fannie Mae and Lending Club cross-cutting sections have been finalized. Draw out the lessons that readers should carry into their own projects.]

The comparison should preserve the distinction between the two project types:

- Fannie Mae demonstrates the development-side discipline across a broader development lifecycle.
- Lending Club demonstrates the validation-side discipline, including a distinct independent validator.

The projects have different purposes and therefore different notebook structures. The Fannie Mae project has six notebooks, including stress testing and reporting. The Lending Club project has five, including a separate independent validation notebook.

The difference is meaningful. The shape of each project's notebook set reflects what the project is designed to demonstrate.

The objective of this appendix is not to suggest that every project needs the same number of notebooks. It is to help the reader recognize how the method can be applied to different analytical responsibilities while preserving documentation, traceability, and reviewability.

---

**The method is learned by following the work.** Read the notebooks, inspect the artifacts, and ask whether the evidence supports the decisions being made. The learning path is complete only when the reader can explain not just what the analysis produced, but how the work can be reviewed.
