# Controlled Delegation
## An Operations Manual for AI-Assisted Risk Analysis

**A practical method for making AI-assisted analytical work accountable, reviewable, and reproducible.**

---
> ## Transparency: Use of AI
>
> This guide was developed with the assistance of AI tools. I used AI to help with research, organization, drafting, editing, technical
> documentation, and critical review.
>
> The work grew out of my Lending Club and Fannie Mae projects. I developed the method through those practical exercises, then used AI as an
> aid in organizing, examining, and communicating the resulting approach.
>
> AI assistance does not mean that AI independently produced or verified the work. I made the substantive decisions, reviewed and revised
> the material, and remain responsible for the guide's content, claims, and limitations.
>
>  I believe this disclosure is important because the guide itself concerns accountable AI-assisted work.
>
> For a fuller explanation of how AI was used, the author's contribution, and the limitations of the development process, see
> [TRANSPARENCY.md](TRANSPARENCY.md).

## About this guide

Controlled Delegation is a method for conducting AI-assisted analytical work in a way that preserves human accountability and produces evidence that can withstand review.

When an analyst uses AI to help develop code, perform analysis, or interpret results, two problems can arise:

1. **The accountability gap:** The work was done, but it is unclear who made the important decisions.
2. **The reproduction gap:** The work was done, but another person cannot reliably reconstruct what happened or verify how the results were obtained.

This manual presents a practical method for addressing both problems. It focuses not only on the analytical output, but also on the decisions, instructions, checks, records, and evidence behind that output.

The objective is straightforward: an analyst should be able to explain why the work was done a certain way, how its correctness was assessed, who was responsible for the decisions, and how the work can be independently reviewed.

## What is Controlled Delegation?

Controlled Delegation is a method for managing the relationship between an analyst and an AI tool during analytical work.

It is organized around:

- **Five commitments** that establish the discipline of the method.
- **Three failure modes** that help identify where AI-assisted work can go wrong.
- **Six layers of evidence** that make the work reviewable.
- **One standard artifact:** the AI Interaction Record, which documents the interaction between the analyst and the AI tool.

The method is applied through an eight-step workflow:

1. Define the problem.
2. Specify the analysis.
3. Specify the data.
4. Log the features.
5. Specify the method.
6. Pre-register the criteria.
7. Execute the analysis.
8. Assemble the package.

The steps provide a structure for deciding what work can be delegated, what must remain under the analyst's control, what needs to be checked, and what evidence should be retained.

The result is a documented **Model Analysis Package** that can be examined by another analyst, a reviewer, or a governance function.

## Who is this manual for?

The primary audience is the junior analyst working on a technical project that will be reviewed by someone more senior, such as a:

- Governance, Risk and Compliance (GRC) lead;
- Model risk management professional;
- Model developer or independent validator;
- Internal auditor or control reviewer;
- Risk or compliance professional working with AI-assisted analysis.

The manual assumes that the reader has some familiarity with analytical work. Its purpose is not to teach programming or credit modelling from the beginning. It addresses the discipline needed to make technical work defensible.

## Worked examples

The method is demonstrated through two credit-risk projects. They illustrate different parts of the analytical lifecycle.

### 1. Lending Club — validation-side example

A consumer credit default model built using peer-to-peer lending data.

The project separates model development from independent validation. It demonstrates how the analyst can document the development work while preserving a distinct validation process and an independent validation opinion.

The example is used to examine the eight steps from a validation perspective.

### 2. Fannie Mae — development-side example

An IFRS 9 expected credit loss (ECL) framework built using mortgage data.

The project follows the development lifecycle, including data preparation, exploratory analysis, and PD/LGD/EAD calibration. It demonstrates how a development team can document its assumptions, analytical decisions, limitations, and supporting evidence.

The two examples are not intended to teach credit modelling in isolation. They show how the Controlled Delegation method can be applied to different types of analytical work.

## What the repository contains

The repository is organized to make the manual useful both as a guide to read and as a practical resource during a project.

| Area | Purpose |
|---|---|
| `docs/` | The online manual, organized into sections and appendices. |
| `templates/` | Reusable forms and supporting templates for applying the method. |
| `examples/` | Worked project materials and supporting evidence. |
| `prompts/` | Prompts used in the Lending Club and Fannie Mae examples. |
| `references/` | Regulatory and technical reference material. |
| `diagrams/` | Visual explanations of the method and its workflow. |
| `pdf/` | Information about the PDF edition of the manual. |

The manual describes **17 artifacts** and **four supporting templates**. These provide a structured way to record the problem, methodology, data, features, decision criteria, execution, findings, AI interactions, and reproducibility evidence.

The artifacts are intended to work together. They are not a checklist that automatically guarantees the quality of an analysis.

## Guide contents

The manual is divided into seven sections and four appendices.

### Main sections

1. **The Problem the Method Solves** — Introduces the accountability and reproduction gaps.
2. **The Method, in One Page** — Presents the five commitments, three failure modes, six evidence layers, and AI Interaction Record.
3. **How to Apply the Method** — Explains the eight-step workflow.
4. **The Worked Example: Lending Club** — Applies the method to a consumer credit model from the validation side.
5. **The Worked Example: Fannie Mae** — Applies the method to an IFRS 9 ECL framework from the development side.
6. **What to Watch For** — Discusses common mistakes, failure modes, limitations, and what to do when something goes wrong.
7. **The Evidence** — Explains how to examine the project materials and verify the manual's claims.

### Appendices

- **Appendix A — Prompts Library:** Prompts used in the two worked examples.
- **Appendix B — Template Package:** The 17 artifacts and four supporting templates.
- **Appendix C — Learning Path:** Guided tours of the projects, notebook by notebook.
- **Appendix D — Regulatory Frameworks:** Discusses connections to the EU AI Act, ISO/IEC 42001, the FINOS AI Governance Framework, and traditional credit model risk management.

## How to use the manual

There are three suggested reading paths.

**First read — understand the method**

Read Sections 1, 2, and 3. This introduces the problems, the method, and the eight-step workflow.

**Second read — see the method applied**

Read Sections 4 and 5 alongside Section 3. Follow the Lending Club and Fannie Mae examples to see how the steps are applied in practice.

**Reference — use it during a project**

Keep Section 2 and Appendix B available when working. Return to Section 6 when problems arise, and Section 7 when reviewing the evidence behind the work.

## Regulatory and governance context

The manual discusses how the method relates to several established frameworks:

- **EU AI Act**
- **ISO/IEC 42001**
- **FINOS AI Governance Framework**
- **SR 11-7**
- **OSFI Guideline E-23**

These discussions are intended to help readers understand where the method's practices and artifacts may support governance, documentation, oversight, and model-risk activities.

They are not formal compliance mappings or attestations. Controlled Delegation is a project-level working method; it is not an organizational AI management system, a regulatory standard, or a replacement for an institution's model risk management framework.

## Scope and limitations

This manual is intended as a practical guide to accountable and reproducible AI-assisted analytical work.

A few distinctions are important:

- The worked examples are educational demonstrations, not production-bank model validation engagements.
- The method does not guarantee that an analysis, model, or AI-generated output is correct.
- Documenting an AI interaction does not replace checking the resulting work.
- The method does not replace professional judgment, domain expertise, independent review, or institutional governance requirements.
- The regulatory discussions identify relationships and potential areas of support; they do not establish compliance with any framework.

The analyst remains responsible for understanding, checking, and defending the work.

## Project status

This repository is being developed as a public learning and professional portfolio project.

The intention is to publish the manual as a set of readable Markdown pages, supported by practical templates and worked examples. A PDF edition may also be provided.

As the repository develops, links to the completed sections, templates, notebooks, and evidence will be added here.

## Author's note

The purpose of this project is to demonstrate a practical understanding of model risk management, analytical documentation, AI governance, and the controls needed when AI tools contribute to technical work.

The central idea is that using AI to accelerate analysis does not remove the need for accountability. The analyst must still understand the work, evaluate the results, retain control over important decisions, and produce evidence that another person can examine.

**The method is not difficult to learn. It is difficult to practice. The manual provides the structure and tools; the analyst provides the discipline.**
