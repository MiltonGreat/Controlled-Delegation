# Appendix A — Prompts Library

## A.1 How to Use This Appendix

This appendix collects the prompts used to generate code and analysis in the two worked examples: Lending Club and Fannie Mae. It is organized by project and, within each project, by the step of the Controlled Delegation method the prompt served.

The prompts are reproduced as they were used, including prompts that did not produce an acceptable result without further analyst intervention. A prompt library that contains only successful prompts teaches the reader what a good prompt can look like. A library that also includes the failures teaches the reader how prompts can fail. Both are useful.

Two cautions before using these prompts.

**First, the prompts are not the method.** The method is the eight steps and the artifacts. Prompts are one way to get an AI tool to contribute to a step. Copying the prompts without following the method may produce output that resembles the worked examples but is not defensible in the same way.

**Second, the prompts are project-specific.** They assume the Lending Club and Fannie Mae datasets, the target definitions, and the regulatory framing described in Sections 4 and 5. A reader applying the method to a different project will need to adapt the prompts rather than copy them unchanged.

---

## A.2 Lending Club Prompts

The Lending Club prompts were used in four steps: problem definition, feature logging, pre-registration, and execution.

### A.2.1 Step 1 — Problem Definition

**Prompt A-LC-01 — Target definition**

*Purpose:* Draft the target definition distinguishing bad statuses from good statuses.

**Prompt**

> Here is the list of values in the loan_status column of the Lending Club dataset: [list]. I want to define a binary target for a default-prediction model. Which values should be class 1 (bad), which should be class 0 (good), and which should be excluded? Give a one-line rationale for each, and flag any value whose classification is a judgment call rather than an obvious one.

**What it produced**

The target definition in NB01, Phase 3, including the 16+ day threshold and the Finding 6 disclosure that this does not align with IFRS 9's 30-day threshold.

**What the analyst changed**

The analyst retained the classification but added the Finding 6 disclosure. The AI did not flag the IFRS 9 misalignment. Although the prompt explicitly asked for judgment calls to be identified, the AI flagged none. The analyst identified and added the limitation.

### A.2.2 Step 4 — Feature Logging

**Prompt A-LC-02 — Leakage identification**

*Purpose:* Identify features that would not have been available at the time a loan decision was made. This prompt produced the `KNOWN_LEAKAGE` list.

**Prompt**

> Here is the column list for the Lending Club dataset: [list]. For each column, tell me whether it would be populated at the moment a loan decision is made. A column is post-origination if its value depends on the loan having been issued. Give a one-line rationale for each column, and list the ones you believe are post-origination.

**What it produced**

The nine-feature list that became `KNOWN_LEAKAGE`.

**What the analyst changed**

Nothing was changed in the list itself. The analyst added the pre-registration statement and the reconciliation assertion, neither of which the prompt requested. The AI identified the potential leakage features; the analyst made that identification enforceable through documented criteria and a downstream check.

### A.2.3 Step 6 — Pre-registration

**Prompt A-LC-03 — Criteria drafting**

*Purpose:* Draft the pre-registered criteria for excluding leakage features.

**Prompt**

> I am pre-registering a list of features to exclude from a credit model before I run any analysis. The list is: [list]. Help me write the criteria for excluding a feature, in a form a reviewer could check. The criteria should say what counts as leakage, what evidence would confirm it, and what would happen if a feature were added to the list later.

**What it produced**

The criteria statement in NB01, Phase 5, and the reconciliation rule in NB02, Phase 4.

**What the analyst changed**

The analyst rejected the AI's proposal that the criteria could be revised after the first correlation scan. It was replaced with a rule requiring the list to be frozen before analysis. The rejection is recorded in the AI Interaction Record for the decision.

### A.2.4 Step 7 — Execution

**Prompt A-LC-04 — Split-method disclosure**

*Purpose:* Draft the disclosure explaining an exception to the specified data-splitting method.

**Prompt**

> The frozen methodology calls for walk-forward validation. The dataset has no date column that survives leakage removal. I am going to use a random stratified split instead. Help me write a disclosure that names the method used, the method the frozen methodology required, the reason for the exception, and where the exception is anchored.

**What it produced**

The `split_disclosure` dictionary in NB02, Phase 8.

**What the analyst changed**

No structural changes were made. The analyst added the `disclosure_anchor` field, which the prompt had not requested. The exception needed a specific location in the deliverables so that a reviewer could find and verify it.

---

## A.3 Fannie Mae Prompts

The Fannie Mae prompts were used in three steps: analysis specification, method specification, and pre-registration.

### A.3.1 Step 2 — Analysis Specification

**Prompt A-FM-01 — Assumptions register**

*Purpose:* Draft the structure of the assumptions register and its initial entries.

**Prompt**

> I am building an assumptions register for a credit risk model. Each entry needs: the parameter name, its value, a one-line rationale, the alternative that was rejected, and the regulatory reference. Give me the register structure, and draft the first five entries for the parameters: sample size, random seed, missing-data threshold, imputation method, and outlier treatment.

**What it produced**

The register structure and the first five entries in `data/assumptions_register.csv`.

**What the analyst changed**

The analyst added the `Notebook` and `Section` columns. The prompt had not requested them. They were needed so a reviewer could trace each parameter to the notebook and section where it was used.

### A.3.2 Step 5 — Method Specification

**Prompt A-FM-02 — PD-cap disclosure**

*Purpose:* Draft the disclosure explaining the lifetime probability of default (PD) cap.

**Prompt**

> My IFRS 9 model computes lifetime PD as 1 - (1 - annual_PD)^30 and then clips it at 0.20. The unclipped value is roughly 24.8% for an annual PD of 0.95%. Help me write a disclosure that states the unclipped value, states the cap, and explains why a clipped value should not be read as a calibrated parameter.

**What it produced**

The PD-cap disclosure in NB03, Section 3.

**What the analyst changed**

The analyst added the sentence, "the word 'clipped' is doing a lot of work." The prompt had not requested this wording. It was added to draw the reader's attention to the significance of clipping the calculated value.

### A.3.3 Step 6 — Pre-registration

**Prompt A-FM-03 — Proxy-SICR disclosure**

*Purpose:* Draft the limitation statement for the proxy used to identify a significant increase in credit risk (SICR).

**Prompt**

> My dataset has origination characteristics and a default outcome. It does not have current credit scores or current delinquency status. I am using a top-decile risk proxy to construct the Stage 2 population. Help me write a disclosure that says what the proxy is, what it is not, and why the notebook does not satisfy IFRS 9 s.5.5.9. The disclosure should not use the word 'compliant.'

**What it produced**

The proxy-SICR paragraph in NB03, Section 3.

**What the analyst changed**

The analyst retained the paragraph almost verbatim because the AI's draft was already framed as a limitation rather than a claim of success.

One change was made: the instruction that the notebook should not use the word "compliant" was made explicit for future readers, rather than remaining only a description of the current notebook.

---

## A.4 What the Prompts Show

Three patterns are visible across the seven prompts.

### 1. The AI can draft a disclosure without recognizing when one is needed

In A-LC-01 and A-FM-01, the AI produced the structure requested. It did not, however, identify all the judgment calls that needed to be disclosed.

In the Lending Club example, the analyst added the disclosure about the difference between the project's 16+ day threshold and IFRS 9's 30-day threshold. In the Fannie Mae example, the analyst added the `Notebook` and `Section` columns so that assumptions could be traced to their implementation.

The prompts that worked best were those where the analyst already understood what the disclosure needed to say and used the AI to help express it.

### 2. Accepting an AI proposal is a decision worth recording

In A-LC-02, the analyst accepted the AI's list in full. That acceptance is recorded in the AI Interaction Record:

> Override: None. The AI's list was accepted in full.

The record does not conceal the acceptance. It names it. Accepting an AI proposal is not automatically a failure, but acceptance without review is precisely the kind of failure the record is intended to prevent.

### 3. The analyst's judgment is visible in the edits, not necessarily in the output

Across the prompts, the analyst's contribution appears in the human-edits field. Examples include:

- The pre-registration statement and reconciliation assertion.
- The `disclosure_anchor` field.
- The rejection of the proposal to revise criteria after the first correlation scan.
- The sentence drawing attention to what the word "clipped" means.

The AI produced draft material. The analyst made the work reviewable by deciding what to retain, what to reject, what to add, and what evidence was needed.

That is the division of labor on which Controlled Delegation is built.
