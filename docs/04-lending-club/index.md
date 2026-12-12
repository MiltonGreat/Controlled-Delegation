# Section 4 — Worked Example: Lending Club Consumer Credit Model

## 4.1 How to Use This Section

This section walks through the Lending Club project using the eight steps introduced in Section 3.

Read it alongside [How to Apply the Method](../03-applying-the-method/index.md). Section 3 explains what each step requires; this section shows how those requirements were addressed in a project.

Lending Club is the **validation-side example**. Its distinguishing feature is the separation between the developer notebook (NB02) and the independent validator notebook (NB03).

As you read, pay attention to where the developer's responsibility ends and the validator's responsibility begins.

The project uses the public Lending Club loan dataset. The analytical problem concerns consumer credit default, with the target distinguishing loans that are Charged Off from those that are Fully Paid.

The project is deliberately modest. Its value is not its predictive performance. It demonstrates how a model can appear to perform well while relying on information that would not have been available when the decision was made.

> **Scope note:** This project uses public Lending Club data as a proxy for proprietary bank data. Results illustrate methodology, not actual portfolio performance. The project is not validated for Canadian portfolios, and its conclusions are illustrative.

## 4.2 Step 1 — The Problem

The problem definition is established in Notebook 01, Phase 1.

The project defines a loan as:

- **Bad:** Charged Off, Late (31–120 days), In Grace Period, or Late (16–30 days).
- **Good:** Fully Paid or Current.
- **Excluded:** Rows with an unknown status.

The definition is accompanied by an explicit scope boundary. The model supports collections prioritization; it is not a provisioning model.

The target definition itself is a judgment. In particular, the inclusion of loans that are 16–30 days late does not align with an IFRS 9 definition based on 30 or more days past due. That choice is recorded as a finding rather than silently accepted.

**Artifact:** Problem Definition Record.

**What to notice:** The caveat and target definition are established before the downstream analysis. A reviewer can see what the project is intended to demonstrate and what it does not claim.

## 4.3 Step 2 — The Analysis

Notebook 01 specifies the analysis through an assumptions register.

The register records parameters, their values, rationales, and regulatory references. Examples include:

- Sample size.
- Random seed.
- Missing-value imputation.
- Winsorization bounds.
- Exclusion rules.

The analysis is distributed across the notebooks:

| Notebook | Responsibility |
|---|---|
| NB01 | Data quality, sampling, feature inventory and leakage detection |
| NB02 | Model development |
| NB03 | Independent validation |
| NB04 | Governance and compliance documentation |
| NB05 | Cross-validation on a different dataset |

**Artifacts:** Methodology Document and assumptions register.

**What to notice:** The register records not only the choices made but also the rationale and alternatives considered. This gives a reviewer something to challenge.

## 4.4 Step 3 — The Data

Notebook 01 loads the source data and records its provenance.

The loading process uses a defined file-resolution approach and fails if the expected source file cannot be found.

The notebook explicitly prohibits a synthetic-data fallback. An earlier version had allowed a pipeline to produce a complete-looking validation using fake data. The revised approach treats a missing source file as a reason to stop and investigate.

The source file is hashed when loaded so that a later replacement can be detected.

The Data Specification records:

- Source and version.
- Dataset schema.
- Missingness.
- Known limitations.
- Data-handling decisions.

The project dataset contains 10,000 rows and 56 columns. The run described in the manuscript records 42,191 missing values across 10 columns.

**Artifacts:** Data Specification, data quality summary, manifest and audit log.

**What to notice:** A pipeline that fails when its required data is missing is preferable to one that silently substitutes data and produces misleading results.

## 4.5 Step 4 — The Features

Notebook 01 builds a feature inventory and a separate temporal audit.

The inventory records feature type, missingness, a simplified information value measure, and the inclusion decision.

The temporal audit classifies features as:

- Origination.
- Post-Origination.
- Identifier.
- Other.

The central issue is data leakage. Nine features are declared as known leakage before the correlation analysis is performed.

The notebook distinguishes the pre-registered leakage list from the statistical scan:

- The declared list determines the exclusion decision.
- The statistical scan is diagnostic evidence.
- The scan does not replace the declared decision.

The inventory records 55 features: 10 included and 45 excluded, of which nine are identified as leakage.

The temporal audit also has a disclosed limitation: a feature that is actually post-origination but is not on the declared list may default to SAFE. The notebook cannot establish the completeness of its own classification from the data alone. This is recorded as Limitation L1.

**Artifacts:** Feature Log (`feature_inventory.csv`) and Temporal Audit (`temporal_audit.csv`).

**What to notice:** The feature log must record not only inherited dataset fields but also the assumptions used to determine whether each feature is legitimate at decision time.

## 4.6 Step 5 — The Method

Notebook 02 compares four models using consistent preprocessing:

- Logistic Regression.
- Random Forest.
- XGBoost.
- LightGBM.

The comparison provides a benchmark across different techniques.

The project also documents a significant departure from its original split methodology.

The frozen methodology specified a walk-forward split. However, after leakage removal, no origination-date column remained. The project therefore used a random stratified split as a disclosed fallback.

This departure is recorded as Finding F-02.02 (HIGH).

**Artifact:** Method Specification and split-method disclosure.

**What to notice:** A method specification should make deviations visible. Saying that a random split was used is not enough; the reviewer needs to know why it replaced the originally specified approach.

## 4.7 Step 6 — The Criteria

The `KNOWN_LEAKAGE` list is pre-registered before execution.

It is paired with two downstream controls:

1. A reconciliation assertion checks that the number of removed leakage features matches the declared count.
2. The statistical scan is treated as a diagnostic rather than the authority for exclusion.

The performance criteria are also specified in advance. These include AUC-ROC, PR-AUC, Brier score, Log Loss, and calibration metrics.

**Artifact:** Decision Criteria Register.

**What to notice:** Pre-registration is not merely writing down a decision. It requires a criterion that is declared in advance and enforced during execution.

## 4.8 Step 7 — The Execution

Notebook 02 trains the four models and calculates their performance on a held-out set.

The reported AUC-ROC results are:

| Model | Held-out AUC-ROC |
|---|---:|
| Random Forest | 0.6307 |
| LightGBM | 0.6214 |
| XGBoost | 0.6036 |
| Logistic Regression | 0.5359 |

The comparison with the developer's original claim is central to the example:

| Measure | AUC-ROC |
|---|---:|
| Developer-claimed AUC with leakage | 0.865 |
| Held-out AUC after leakage removal | 0.631 |
| Absolute difference | 0.234 |
| Relative difference | 27.1% |

The developer notebook reports the computed values but does not issue the validation verdict. That responsibility belongs to NB03, the independent validator notebook.

The findings register records issues including leakage removal, the split-method departure, and poor calibration.

**Artifacts:** Trained models, predictions, metrics, execution evidence and Findings Register.

**What to notice:** Execution produces evidence, not a verdict. The separation between calculation and independent validation is a central feature of this project.

## 4.9 Step 8 — The Package

The Model Analysis Package brings together the notebooks and supporting artifacts.

It includes:

- Notebooks.
- Feature inventory.
- Temporal audit.
- Leakage findings.
- Findings registers.
- Data quality summary and report.
- Manifest.
- Audit log.
- Performance summary.

The package is indexed by `run_id`. Artifacts also carry the relevant notebook version.

The package includes a machine-checkable contract that enforces the developer/validator separation. The developer's performance summary must not contain the fields `risk_score`, `risk_rating`, or `recommendation`. NB03 checks this contract.

**Artifact:** Model Analysis Package.

**What to notice:** The package is not simply an archive. It includes a contract that makes the separation of duties testable.

## 4.10 What the Worked Example Shows

The Lending Club project demonstrates four important aspects of Controlled Delegation.

### 1. Pre-registration is a control

The leakage list is declared before analysis, frozen, and enforced through a reconciliation assertion.

### 2. Separation of duties can be enforced

The NB02/NB03 division is supported by a machine-checkable contract. The developer notebook does not author the validation verdict.

### 3. Execution produces evidence, not a verdict

The developer calculates the results. The independent validator is responsible for deciding whether the developer's claims are supported.

### 4. The cost of a correction must be visible

Removing leakage reduced the measured AUC. The loss of the date field also required a change in the split methodology. Both consequences are recorded as findings.

The project does not demonstrate a high-performing model. It demonstrates a reviewable analysis.

## 4.11 Summary

The Lending Club project applies the eight steps as follows:

1. **Problem:** Consumer credit default, with an explicit scope caveat and target definition.
2. **Analysis:** Specified through an assumptions register.
3. **Data:** Documented with provenance, hashing, and a fail-loud loading policy.
4. **Features:** Recorded in an inventory and temporal audit, with a pre-registered leakage list.
5. **Method:** Four models compared, with the split-method departure disclosed.
6. **Criteria:** Leakage exclusions and performance metrics pre-registered and enforced.
7. **Execution:** Results calculated, with the impact of leakage removal recorded.
8. **Package:** Evidence assembled with a contract enforcing the developer/validator separation.

The project's strongest contribution is not the model itself. It is the evidence that the model analysis can be reviewed.

---

**Next:** [Fannie Mae — IFRS 9 ECL Framework](../05-fannie-mae/index.md)
