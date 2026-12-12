# Appendix B — Template Package

## B.1 How to Use This Appendix

This appendix describes the template package used to apply the Controlled Delegation method to a new analytical project.

It contains three things:

1. The seventeen artifacts produced across the eight steps.
2. Four supporting templates used to record and organize the work.
3. Six artifacts identified for full reproduction as examples.

This appendix is intended for the analyst applying the method. It is not meant to be read cover to cover. Use it when you need to identify which artifact a particular step requires and how that artifact connects to the rest of the package.

The table in Section B.4 maps each artifact to the step that produces it and to the worked examples in the manual.

## B.2 What the Template Package Is

The template package is the method's output in reusable form. Each template is a form the analyst completes at the corresponding step.

The completed artifacts are assembled into a **Model Analysis Package**: the collection of records, specifications, execution evidence, and findings that allows another person to review the analysis.

The package is not simply a checklist.

A checklist is a list of things to do. The template package is a set of things to produce. A checklist can be completed without creating evidence; a completed template becomes part of the record of the work.

The distinction matters. The purpose is not to demonstrate that the analyst followed a sequence of activities. It is to produce evidence that another person can inspect.

## B.3 What the Template Package Is Not

The template package has three important limitations.

### It is not a substitute for the method

Filling in the templates without following the eight steps produces a set of forms, not necessarily a reviewable analysis.

The method is the discipline. The templates are where that discipline is recorded.

### It is not a compliance artifact

The templates are not designed to satisfy a particular regulation. They are designed to make an analysis reviewable.

Reviewability may be a precondition for demonstrating compliance, but it is not the same as compliance. The regulatory discussion in Appendix D considers where the method may support requirements and where it does not address them.

### It is not exhaustive

The seventeen artifacts are the records produced by this method. A particular project may require additional documentation, such as:

- A data dictionary.
- A model card.
- A monitoring plan.
- Additional technical documentation.
- Institution-specific approval or governance records.

The analyst should add these where the project requires them. The template package is a foundation, not a complete inventory of every document an organization may need.

---

## B.4 The Seventeen Artifacts

The following table identifies the seventeen artifacts, the step that produces each, and where the worked examples use them.

| # | Artifact | Step | Worked example |
|---:|---|---|---|
| 1 | Problem Definition Record | Step 1 | Sections 4.2, 5.2 |
| 2 | Methodology Document | Step 2 | Sections 4.3, 5.3 |
| 3 | Data Specification | Step 3 | Sections 4.4, 5.4 |
| 4 | Feature Log | Step 4 | Sections 4.5, 5.5 |
| 5 | Method Specification | Step 5 | Sections 4.6, 5.6 |
| 6 | Decision Criteria Register | Step 6 | Sections 4.7, 5.7 |
| 7 | Execution Log | Step 7 | Sections 4.8, 5.8 |
| 8 | Model Analysis Package | Step 8 | Sections 4.9, 5.9 |
| 9 | AI Interaction Record | All steps | Section 2.5.1 |
| 10 | Interpretation Record | Step 7 | — |
| 11 | Reproducibility Record | Step 8 | — |
| 12 | Findings Register | All steps | Sections 4.5, 4.8, 6.2.5 |
| 13 | Assumptions Register | Step 2 | Section 5.3 |
| 14 | Temporal Audit | Step 4 | Section 4.5 |
| 15 | Data Quality Summary | Step 3 | Section 4.9 |
| 16 | Audit Log | All steps | Sections 4.4, 5.4 |
| 17 | Manifest | Step 8 | Section 4.9 |

The first eight artifacts follow the eight steps directly. The remaining artifacts support the work across those steps: recording AI interactions, documenting interpretation and reproducibility, tracking findings and assumptions, and preserving the audit trail.

Not every artifact is produced only once. For example, the AI Interaction Record and Findings Register may be updated throughout the project.

## B.5 The Four Supporting Templates

The four supporting templates are used frequently. They are not counted among the seventeen artifacts because they provide the forms used to create or organize those artifacts.

| # | Supporting template | What it contains | Used with |
|---:|---|---|---|
| 1 | AI Interaction Record | One-page form containing seven fields | Artifact 9 |
| 2 | Reference card | Five commitments, three failure modes, six evidence layers, and seven record fields | Section 2.8 |
| 3 | Findings Register template | ID, severity, finding, description, evidence, remediation, owner, timeline, and status | Artifact 12 |
| 4 | Reproducibility checklist | Inputs, parameters, and environment details needed to reproduce the analysis | Artifact 11 |

The reference card is a compact reminder of the method. The other three templates help preserve the evidence generated during the project.

### B.5.1 AI Interaction Record

The AI Interaction Record documents an individual interaction with an AI tool. It has seven fields:

1. Objective
2. Prompt
3. Output
4. Human edits
5. Override
6. Verification
7. Approval

The record is completed at the time of the interaction:

- Fields 1–2 are completed before the prompt is submitted.
- Fields 3–5 are completed after the AI responds.
- Fields 6–7 are completed after verification.

The record is preserved alongside the change. It is committed with the change, referenced in the commit message, versioned with the change, and retained with the change.

The full template is intended to be used for each relevant AI interaction. A worked fragment appears in Section 2.5.1.

### B.5.2 Reference Card

The reference card condenses the method into a single page. It contains:

- The five commitments and their tests.
- The three failure modes and their primary controls.
- The six evidence layers and the questions they answer.
- The seven fields of the AI Interaction Record.

The explanations belong in Section 2. The reference card is for checking and quick consultation during a project.

### B.5.3 Findings Register Template

The Findings Register records issues identified during the project. Its fields are:

- ID
- Severity
- Finding
- Description
- Evidence
- Remediation
- Owner
- Timeline
- Status

The register is used across the steps. It provides a common place to record findings, their supporting evidence, and the action required to address them.

### B.5.4 Reproducibility Checklist

The Reproducibility Checklist records the information a reviewer needs to reproduce the analysis. It covers:

- Inputs.
- Parameters.
- Environment details.

The checklist supports the Reproducibility Record and helps establish whether another analyst can regenerate the output from the documented inputs.

---

## B.6 The Template Format

The templates are provided in two formats:

| Format | Intended use |
|---|---|
| Markdown | Reading and completing by hand |
| CSV | Version control and downstream processing |

Each template begins with a header recording:

- `run_id`
- `notebook_version`
- Date

The header connects the completed template to a particular run of the analysis.

A blank template is only a form. Once completed with its run information and project-specific content, it becomes a record of a particular analytical exercise.

When using the templates, retain the header information and update it for each relevant run. Do not treat a completed template from an earlier run as evidence for a later one without checking that it still applies.

---

## B.7 How the Templates Fit Together

The artifacts are not independent documents. Each one refers to earlier decisions and provides inputs to later work.

The principal relationships are:

1. The Problem Definition Record (1) is referenced by the Methodology Document (2), Data Specification (3), and Decision Criteria Register (6).

2. The Feature Log (4) and Method Specification (5) are referenced by the Execution Log (7).

3. The Decision Criteria Register (6) is an input to the Execution Log (7).

4. The Execution Log (7) is an input to the Model Analysis Package (8).

5. The AI Interaction Record (9) is referenced by the other artifacts because the method requires AI interactions to be recorded.

These relationships create a traceable sequence:

**Problem definition → analysis and data specifications → features and method → pre-registered criteria → execution → Model Analysis Package**

The AI Interaction Record and the other supporting records preserve evidence across this sequence.

A reader who wants to see how the artifacts work together should read Section 4 or Section 5 from beginning to end. The worked examples show the artifacts in the order they are completed and how they refer to one another.

---

## B.8 The Six Artifacts Reproduced in Full

The manual identifies six artifacts for full reproduction. They are intended to give the reader concrete examples of the records used in the method.

| # | Artifact | Source |
|---:|---|---|
| 1 | Problem Definition Record | Lending Club NB01 and Fannie Mae NB01 |
| 2 | Methodology Document | Lending Club NB01 and Fannie Mae NB01 |
| 3 | Decision Criteria Register | Lending Club NB01, Phase 5, and Fannie Mae NB03, Section 3 |
| 4 | AI Interaction Record | Lending Club `KNOWN_LEAKAGE` decision |
| 5 | Interpretation Record | Lending Club NB02 and Fannie Mae NB03 |
| 6 | Reproducibility Record | Lending Club manifest and Fannie Mae content hash |

These artifacts are useful because they show how the method's principles are translated into actual project records.

**Publication status:** The current manuscript identifies these six artifacts and their sources, but the corresponding full artifact contents still need to be inserted in this appendix. They should be added from the original project records rather than reconstructed from the descriptions alone.

### B.8.1 Problem Definition Record

*Source: Lending Club NB01 and Fannie Mae NB01.*

[Insert the full Problem Definition Record.]

### B.8.2 Methodology Document

*Source: Lending Club NB01 and Fannie Mae NB01.*

[Insert the full Methodology Document.]

### B.8.3 Decision Criteria Register

*Source: Lending Club NB01, Phase 5, and Fannie Mae NB03, Section 3.*

[Insert the full Decision Criteria Register.]

### B.8.4 AI Interaction Record

*Source: Lending Club `KNOWN_LEAKAGE` decision. The same decision is illustrated in Section 2.5.1.*

[Insert the full AI Interaction Record.]

### B.8.5 Interpretation Record

*Source: Lending Club NB02 and Fannie Mae NB03.*

[Insert the full Interpretation Record.]

### B.8.6 Reproducibility Record

*Source: Lending Club manifest and Fannie Mae content hash.*

[Insert the full Reproducibility Record.]

---

## B.9 Using the Package in a New Project

The practical way to use this appendix is to begin with the artifact corresponding to the step being performed.

Do not wait until the end of the project to assemble the records. The method depends on decisions being documented when they are made, particularly where AI contributes to the work.

A useful working sequence is:

1. Start with the Problem Definition Record.
2. Complete the analysis, data, feature, and method specifications.
3. Record assumptions and identify the criteria that will govern the analysis.
4. Complete the Decision Criteria Register before execution.
5. Record AI interactions as they occur.
6. During execution, maintain the Execution Log and Findings Register.
7. Record interpretation and reproducibility evidence.
8. Assemble the Model Analysis Package and its Manifest.

The exact set of documents may need to be expanded for a particular project. The analyst remains responsible for determining whether additional evidence is required.

The package is complete when another person can follow the analysis, identify the decisions that shaped it, inspect the supporting evidence, and understand its limitations.

**The purpose of the templates is not to create paperwork. It is to make the work reviewable.**
