# Section 7 — The Evidence

## 7.1 How to Use This Section

This section is a map of the evidence supporting the manual. It is not simply a bibliography. It identifies what exists, where it is located, and how a reviewer can check the claims made in the worked examples.

It is written for two readers:

- **The reviewer** who wants to confirm that a specific claim is supported by an artifact.
- **The analyst** who wants to understand what a complete evidence package looks like before assembling one.

The section covers:

1. Notebooks.
2. Project artifacts.
3. Templates.
4. References.
5. Repository links.
6. Verification instructions.
7. The limits of the evidence.

## 7.2 The Notebooks

The notebooks are the primary evidence for the claims made in the Lending Club and Fannie Mae worked examples.

### 7.2.1 Lending Club notebooks (NB01–NB05)

| Notebook | What it does | Supports |
|---|---|---|
| NB01 — Data Quality & Leakage Detection | Defines the target, reports missingness, pre-registers the `KNOWN_LEAKAGE` list, builds the temporal audit and feature inventory, and produces findings and data quality summaries. | Sections 4.2–4.5, 4.7 |
| NB02 — Model Development (The Builder) | Trains four models, removes declared leakage features with a reconciliation assertion, computes held-out metrics, and produces a performance summary without verdict fields. | Sections 4.6–4.9 |
| NB03 — Independent Validation (The Challenger) | Owns the verdict, reads NB02's contract, re-checks calibration and fairness results, and writes the validation opinion. | Section 4.8 |
| NB04 — Governance & Compliance (The Documenter) | Assembles the governance package and regulatory crosswalk. | Section 4.9 |
| NB05 — Cross-Validation (The Generalizer) | Tests whether the approach generalizes to a different dataset. | Section 4.9 |

The separate validator notebook is important. It reflects the project's central distinction between developing a model and independently assessing it.

### 7.2.2 Fannie Mae notebooks (NB01–NB06)

| Notebook | What it does | Supports |
|---|---|---|
| NB01 — Data Loading & Cleaning | Loads and samples data reproducibly, builds the assumptions register, cleans with missing indicators before imputation, and produces the audit log and manifest. | Sections 5.2–5.5 |
| NB02 — EDA & Risk Factor Analysis | Runs univariate, segment, correlation, and vintage analyses; excludes `delinquency_state` with an assertion. | Section 5.5 |
| NB03 — PD/LGD/EAD Calibration | Calibrates PD, LGD, and EAD; constructs proxy SICR; discloses the PD cap and unused stage thresholds. | Sections 5.6–5.8 |
| NB04 — Stress Testing & Scenario Analysis | Runs scenario and stress tests. | Section 5.9 |
| NB05 — Reporting & Dashboard | Assembles the reporting layer. | Section 5.9 |
| NB06 — Power BI Export | Exports the data for the dashboard. | Section 5.9 |

The two projects have different notebook structures because they serve different purposes.

Lending Club has a separate independent validator notebook. Fannie Mae includes stress testing and reporting as part of its development lifecycle.

The structure of each project is itself evidence of the work it was designed to demonstrate.

## 7.3 The Artifacts

The notebooks produce artifacts that a reviewer can inspect to verify specific claims.

### 7.3.1 Lending Club artifacts

| Artifact | What it records | Supports |
|---|---|---|
| `data/feature_inventory.csv` | Feature type, missingness, simplified IV, inclusion decision, and reason. | Section 4.5 |
| `outputs/reports/temporal_audit.csv` | Feature classification as Origination, Post-Origination, Identifier, or Other. | Section 4.5 |
| `outputs/reports/leakage_findings.csv` | Statistical leakage scan, used as diagnostic evidence. | Section 4.5 |
| `outputs/reports/findings_register.csv` | NB01 findings, severity, evidence hash, remediation, owner, and status. | Sections 4.5, 4.8 |
| `outputs/reports/findings_register_v2.csv` | NB02 findings. | Section 4.8 |
| `outputs/reports/data_quality_summary.json` | Machine-readable contract used by NB04 and NB05. | Section 4.9 |
| `outputs/reports/data_quality_report.txt` | Human-readable data quality report. | Section 4.9 |
| `outputs/manifest_notebook_01.csv` | File hashes, run ID, and notebook version for raw and clean data. | Section 4.4 |
| `logs/eda_audit_trail_{run_id}.log` | Timestamped run log. | Section 4.4 |
| `performance_summary_v2.json` | NB02 metrics and the `does_not_contain` listing of verdict fields. | Section 4.9 |

### 7.3.2 Fannie Mae artifacts

| Artifact | What it records | Supports |
|---|---|---|
| `data/assumptions_register.csv` | Ten parameters, values, rationales, rejected alternatives, and regulatory references. | Section 5.3 |
| `data/fannie_mae_raw_sample.csv` | Reproducible raw sample. | Section 5.4 |
| `data/fannie_mae_final_clean.csv` | Clean data and content hash. | Section 5.4 |
| `outputs/data_cleaning_documentation.txt` | Cleaning record and L1–L5 limitations. | Section 5.4 |
| `outputs/manifest_notebook_01.csv` | File hashes, run ID, and notebook version. | Section 5.4 |
| `logs/ecl_audit_trail_{run_id}.log` | Timestamped audit trail for NB01. | Section 5.4 |
| `logs/calibration_audit_trail_{run_id}.log` | Timestamped audit trail for NB03. | Section 5.8 |

The artifacts are the evidence in its most concrete form.

A reviewer checking a claim should be able to open the relevant artifact, locate the row or value, and confirm whether it supports the claim.

If the artifact does not support the claim, the claim should be revised.

## 7.4 The Templates

The manual refers to two template packages:

- **Seventeen method artifacts:** listed in Appendix B.4.
- **Four supporting templates:** listed in Appendix B.5.

The templates are reusable forms for applying the method to a new project.

They are not evidence by themselves.

A blank template shows what the method requires. A completed template records what the analyst did.

The manual reproduces six artifacts in full in Appendix B:

1. Problem Definition Record.
2. Methodology Document.
3. Decision Criteria Register.
4. AI Interaction Record.
5. Interpretation Record.
6. Reproducibility Record.

The other eleven artifacts are referenced rather than reproduced in full because they are project-specific and demonstrated through the worked examples.

See [Appendix B — Template Package](../appendices/B-template-package/index.md).

## 7.5 The References

The manual draws on three kinds of source.

### 7.5.1 Method sources

The method is based on books and papers that explain why Controlled Delegation exists.

The manuscript identifies two references that still require complete bibliographic details:

- The primary book that the manual is a practical guide to.
- The 2026 study cited in Section 1.3.

**Publication note:** Complete these citations before publishing the final reference list. Do not leave the placeholder citations in the public version.

### 7.5.2 Regulatory sources

The regulatory references are concentrated in Appendix D.

The principal sources identified in the manuscript are:

- SR 11-7 — Federal Reserve guidance on model risk management.
- OSFI E-23 — Canadian model risk management guideline.
- EU AI Act — European regulation on artificial intelligence.
- ISO/IEC 42001 — International standard for AI management systems.
- FINOS AI Governance Framework — Financial services AI governance framework.

See [Appendix D — Regulatory Frameworks](../appendices/D-regulatory-frameworks/index.md).

The manual discusses how the method's controls relate to these sources. It should not be read as a formal compliance certification or a substitute for the underlying regulatory and standards documents.

### 7.5.3 Project sources

The two projects use public datasets:

- Lending Club public loan dataset.
- Fannie Mae public mortgage dataset.

The notebooks and artifacts are the author's project work and provide the primary evidence for the claims in Sections 4 and 5.

## 7.6 Repository Links

The following links should connect readers to the underlying project materials.

Replace the placeholders with the actual repository URLs when those repositories are ready.

| Resource | Link |
|---|---|
| Lending Club repository | `[Insert repository URL]` |
| Fannie Mae repository | `[Insert repository URL]` |
| Template package | `[Insert repository URL, if separate]` |
| Prompt library | `[Insert repository URL, if separate]` |

These links provide the path from the manual's claims to the notebooks and artifacts.

A claim that cannot be traced to a notebook or artifact should be treated as unsupported until the evidence is available.

## 7.7 How to Verify the Manual's Claims

The following checks give reviewers a practical starting point.

They are not exhaustive. They illustrate how a claim should be traced to its underlying evidence.

### 7.7.1 Verify the Lending Club leakage claim

Relevant sections: 4.5, 4.7, and 6.4.1.

1. Open Lending Club NB01, Phase 5. Confirm that the `KNOWN_LEAKAGE` list is declared before correlation is computed.
2. Open `outputs/reports/feature_inventory.csv`. Confirm that the nine features are marked as leakage and excluded.
3. Open Lending Club NB02, Phase 4. Confirm that the removal process removes the declared features and that the reconciliation assertion passes.
4. Open Lending Club NB02, Phase 11. Confirm the developer-claimed AUC of 0.865, the realistic held-out AUC of 0.631, and the 0.234 difference.
5. Open `performance_summary_v2.json`. Confirm that the `does_not_contain` field lists `risk_score`, `risk_rating`, and `recommendation`.

### 7.7.2 Verify the Fannie Mae leakage claim

Relevant section: 6.4.2.

1. Open Fannie Mae NB01. Locate the creation of `delinquency_state` using the default target.
2. Open Fannie Mae NB02, Section 4. Confirm that `delinquency_state` is included in the `EXCLUDE_FROM_CORR` set.
3. Confirm that the assertion prevents the field from entering the correlation analysis.
4. Review the audit trail to understand the gap between creation in NB01 and exclusion in NB02.

### 7.7.3 Verify the Fannie Mae proxy-SICR claim

Relevant sections: 5.7 and 6.4.5.

1. Open Fannie Mae NB03, Section 3. Confirm that the proxy-SICR rule is stated before the stage distribution is computed.
2. Confirm the reported distribution: Stage 1 at 89.1%, Stage 2 at 9.9%, and Stage 3 at 1.0%.
3. Read the limitation statement beginning, "The Stage 2 population is a construction, not a measurement."
4. Confirm that the limitation names the standard the project does not meet and does not describe the construction as compliant.

### 7.7.4 Verify the Fannie Mae PD-cap claim

Relevant section: 5.6.

1. Open Fannie Mae NB03. Confirm `pd_cap = 0.20` in the `IFRS9Config` dataclass.
2. Confirm the lifetime PD calculation and the clipping at 0.20.
3. Review the disclosure that the unclipped estimate is approximately 24.8%, and that the reported 20.00% reflects the cap.

### 7.7.5 Verify the audit trail

Relevant sections: 4.4 and 5.4.

1. Open the Lending Club EDA audit log or the Fannie Mae ECL audit log. Confirm that significant actions are timestamped.
2. Open `outputs/manifest_notebook_01.csv`. Confirm that artifacts have file hashes and run IDs.
3. Open the clean data CSV. Confirm that rows carry the relevant run ID and notebook version.

The general principle is that every important claim should be traceable to a notebook cell or an artifact row.

## 7.8 The Evidence as a Package

The evidence is more than a collection of files. A reviewable package has three properties.

### Complete

The claims in the manual are supported by notebooks or artifacts, and the artifacts are identified in the evidence inventory.

### Traceable

Artifacts carry run and notebook-version information. Notebooks have timestamped audit logs. A reviewer can trace a result back to the run that produced it.

### Self-limiting

The package states what it does not demonstrate.

A package that claims completeness without stating its limits risks becoming a sales document rather than an evidence package.

The evidence is the manual's argument in concrete form. The manual describes how reviewable analytical work can be produced; the package provides examples.

## 7.9 What the Evidence Does Not Show

The evidence is substantial, but its limits must be understood.

It does not show:

### A production-compliant model

Both projects use public data as a proxy for proprietary bank data. Neither claims production compliance.

### A Canadian-validated model

Both projects use U.S. data. The Canadian applicability gap is recorded as a limitation in both projects. A Canadian adaptation would require recalibration using appropriate Canadian data.

### A high-performing model

The Lending Club held-out AUC is 0.631. The Fannie Mae parameters are largely assumption-based. The projects demonstrate documentation and reviewability, not strong predictive performance.

### Independent validation for Fannie Mae

Fannie Mae is a development-side project. It has no independent validator. Its package is the input to validation, not the output of an independent validation process.

### A live monitoring program

Both projects are point-in-time analyses. Neither includes the ongoing monitoring, drift tracking, or outcomes analysis that a production model would require.

### The AI Interaction Records for most decisions

The manual reproduces one AI Interaction Record in full and references others. The complete set of records is in the project repositories, not reproduced in the manual.

These limitations are part of the evidence. A reviewer who reads the manual without considering them may overestimate what the projects establish.

## 7.10 Summary

This section maps the evidence supporting the manual.

- The notebooks show how the two projects were conducted.
- The artifacts provide concrete records against which claims can be checked.
- The templates provide reusable forms for future work.
- The references identify the method, regulatory, and project sources.
- The repository links connect the manual to the underlying materials.
- The verification instructions show how to test important claims.
- The limitations explain what the evidence does not establish.

The evidence package is intended to be complete, traceable, and self-limiting.

**The manual says a reviewable analysis is possible. The evidence shows what that can look like.**
