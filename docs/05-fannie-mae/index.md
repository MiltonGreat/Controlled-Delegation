# Section 5 — Worked Example: Fannie Mae IFRS 9 ECL Framework

## 5.1 How to Use This Section

This section walks the Fannie Mae project through the eight steps introduced in Section 3.

It is the development-side counterpart to the Lending Club validation example.

Read it after [Lending Club](../04-lending-club/index.md). The contrast between the two projects is important:

- Lending Club demonstrates the separation between model development and independent validation.
- Fannie Mae demonstrates how a development team documents its assumptions, analytical decisions, and limitations.

The Fannie Mae project uses public mortgage data to demonstrate the mechanics of an IFRS 9 expected credit loss (ECL) framework. It covers data cleaning, exploratory analysis, and PD/LGD/EAD calibration.

The project does not have an independent validator. Its strength is the quality of the developer's evidence and the explicit disclosure of what the model does not do.

> **Scope note:** The project demonstrates the mechanics of IFRS 9 ECL calibration using data that does not contain all the inputs required for a true calibration. It implements the arithmetic and documents where parameters are assumptions rather than estimates. It does not claim to satisfy IFRS 9 paragraph 5.5.9.

The value of this example is the decision trail, not the parameter values.

## 5.2 Step 1 — The Problem

The project applies IFRS 9's three-stage expected credit loss methodology to Fannie Mae mortgage data.

Two scope statements accompany the downstream artifacts.

### Jurisdictional scope

The pipeline uses U.S. data and is not validated for Canadian portfolios.

A Canadian adaptation would require recalibration of PD and LGD using Canadian recovery data. Simply running the pipeline on Canadian-origin loans would not establish Canadian applicability.

### CECL-to-IFRS 9 mapping

Fannie Mae data is collected and reported under U.S. GAAP/CECL. The project applies IFRS 9's three-stage methodology to that data.

The mapping is used to demonstrate methodology. It is not a claim that CECL-origin data produces IFRS 9-compliant staging results.

**Artifact:** Problem Definition Record, including the scope limitations.

**What to notice:** The problem is not simply to build an IFRS 9 model. It is to demonstrate the methodology on CECL-origin data while disclosing the mapping and jurisdictional limitations.

## 5.3 Step 2 — The Analysis

Notebook 01 specifies the analysis through an assumptions register.

The register records ten parameters, including:

- Sample size.
- Random seed.
- Imputation method.
- Winsorization bounds.
- Loan-to-value threshold.
- FICO cutoffs.
- Default definition.

Each parameter has a value, rationale, rejected alternative, and regulatory reference.

The analysis is distributed across six notebooks:

| Notebook | Responsibility |
|---|---|
| NB01 | Data loading and cleaning |
| NB02 | Exploratory analysis and risk-factor analysis |
| NB03 | PD/LGD/EAD calibration |
| NB04 | Stress testing and scenario analysis |
| NB05 | Reporting and dashboard |
| NB06 | Power BI export |

**Artifacts:** Methodology Document and `data/assumptions_register.csv`.

**What to notice:** The assumptions register explains why parameters take their selected values. It also records alternatives that were rejected.

## 5.4 Step 3 — The Data

Notebook 01 loads the data from a ZIP archive and draws a reproducible sample using a fixed random seed.

The sampling process sorts the selected indices to support deterministic output. The source file is hashed so that a later replacement can be detected.

Data-cleaning decisions are recorded in the assumptions register and a separate cleaning documentation file.

A significant part of the process concerns missing data:

- Missingness is identified across 31 columns.
- Missing indicators are created before imputation.
- Median or mode imputation is applied afterward.

Creating the missing indicators first preserves information about which values were originally absent.

The project also distinguishes a file hash from a content hash:

- The file hash identifies the stored file.
- The content hash identifies the values in the resulting dataframe.

These hashes answer different reproducibility questions.

**Artifacts:**

- Data Specification.
- `data/fannie_mae_raw_sample.csv`.
- `data/fannie_mae_final_clean.csv`.
- `outputs/data_cleaning_documentation.txt`.
- Manifest and audit log.

**What to notice:** Reproducibility involves more than saving a cleaned CSV. The analyst must be able to establish what source was used and whether the cleaning process produced the same data.

## 5.5 Step 4 — The Features

Unlike the Lending Club example, Fannie Mae does not build a separate feature inventory in the same form.

Instead, the project constructs the features needed by the model and documents those constructions in code comments and the assumptions register.

One important example is `delinquency_state`, created from the default target:

```python
df_sample['delinquency_state'] = df_sample['default'].astype(int) * 5
```

This is a target encoding, not an independent risk driver.

Notebook 02 excludes it from the correlation analysis through an explicit exclusion set and assertion.

The project records the issue as a cautionary example. The feature was created in NB01 and caught in NB02. The control prevents its inclusion in the downstream analysis, but the feature was present for a period before it was excluded.

**Artifact:** Feature Log, distributed across code comments and the Findings Register.

**What to notice:** Feature logging must include features created by the analyst, not just fields inherited from the source dataset. A leakage problem can originate in the analyst's own code.

## 5.6 Step 5 — The Method

Notebook 03 specifies the IFRS 9 configuration through an `IFRS9Config` dataclass.

The configuration documents parameters such as:

- PD observation window.
- Mortgage term.
- PD floor and cap.
- Base LGD and its bounds.
- Prepayment and curtailment rates.
- Effective interest rate.
- SICR thresholds.

The project also discloses limitations in the implementation.

For example, the staging logic uses a quantile-based top-decile rule rather than the `stage1_threshold` and `stage2_threshold` values in the configuration. Those thresholds are defined but not used.

The lifetime PD calculation is another important disclosure. The reported lifetime PD is clipped at the 20% cap. The unclipped estimate is approximately 24.8%.

The reported 20% therefore reflects the cap, not an unconstrained calibrated estimate of lifetime PD.

**Artifact:** Method Specification, including the configuration and limitation disclosures.

**What to notice:** A reviewer needs to know not only what a parameter says, but whether the code actually uses it and what effect its limits have on the result.

## 5.7 Step 6 — The Criteria

The project records the staging rules and significant increase in credit risk (SICR) triggers before execution.

The proxy-SICR construction is explicitly disclosed as a construction rather than presented as a measured or fully validated result.

The project distinguishes the criteria used in the demonstration from the limitations of the data and the implementation.

**Artifact:** Decision Criteria Register.

**What to notice:** A pre-registered rule does not become a validated rule simply because it has been documented. Its basis and limitations remain relevant to the review.

## 5.8 Step 7 — The Execution

Notebook 03 executes the calibration and computes the project outputs.

The reported results include:

| Measure | Reported result |
|---|---:|
| Unconditional PD | 0.95% |
| Lifetime PD | 20.00% (clipped) |
| Stage 1 distribution | 89.1% |
| Stage 2 distribution | 9.9% |
| Stage 3 distribution | 1.0% |

LGD adjustments are also calculated by property type.

The execution is recorded in a timestamped calibration audit trail. Outputs are written to the clean data and the Findings Register.

The execution does not produce an independent validation verdict. The notebook produces calibration results and documents their limitations. The project does not include an independent validator.

**Artifacts:** Calibrated PD/LGD/EAD parameters, stage assignments, audit trail, and Findings Register.

**What to notice:** A numerical result must be read alongside its disclosures. The 20% lifetime PD is meaningful only when the reviewer also knows that the underlying estimate was clipped at the cap.

## 5.9 Step 8 — The Package

The Model Analysis Package includes:

- Six notebooks.
- Assumptions register.
- Raw sample.
- Clean data.
- Data-cleaning documentation.
- Data quality report.
- Findings Register.
- Audit logs.
- Manifest.

The artifacts carry run and notebook-version information, and the manifest records file hashes.

The package does not include a validation report. It is complete as the developer's record, but it is not independent validation evidence.

The package is the input a validator would review, not the output of an independent validation process.

**Artifact:** Model Analysis Package.

**What to notice:** A development package should make the developer's work and its limitations visible. It should not imply that independent validation has taken place when it has not.

## 5.10 What the Worked Example Shows

The Fannie Mae project demonstrates four important aspects of the method.

### 1. The assumptions register is part of the specification

Parameters are documented with values, rationales, rejected alternatives, and regulatory references.

### 2. Leakage can originate in the analyst's own code

The `delinquency_state` field is created in one notebook and excluded in the next. The project demonstrates both the control and the gap before the control is applied.

### 3. The limitation statement is a significant artifact

The project explicitly discloses the proxy-SICR construction, the PD cap, and other limitations. It does not present assumptions as estimates or claim compliance that has not been demonstrated.

### 4. The package is development-side evidence

There is no independent validator. The package documents what the developer did and what the developer could not establish.

Read together, Fannie Mae and Lending Club demonstrate the method from both sides of the development and validation boundary.

## 5.11 Summary

The Fannie Mae project applies the eight steps as follows:

1. **Problem:** IFRS 9 ECL methodology applied to Fannie Mae data, with jurisdictional and CECL-to-IFRS 9 limitations disclosed.
2. **Analysis:** Specified through an assumptions register.
3. **Data:** Documented with provenance, hashes, and an auditable missing-data process.
4. **Features:** Documented through code comments and findings, including the `delinquency_state` cautionary example.
5. **Method:** Specified through the IFRS9Config dataclass, with unused thresholds and the PD cap disclosed.
6. **Criteria:** Staging rules and SICR triggers recorded in advance, with the proxy construction disclosed.
7. **Execution:** PD/LGD/EAD calibration and stage distribution calculated, with limitations recorded alongside the results.
8. **Package:** Artifacts assembled as developer-side evidence, ready to be reviewed by an independent validator.

The project's strongest artifact is not the calibrated model. It is the written statement of what the model does not do.

---

**Next:** [What to Watch For](../06-what-to-watch-for/index.md)
