# Controlled Delegation

## An Operations Manual for AI-Assisted Risk Analysis

**A practical method for making AI-assisted analytical work accountable, reproducible, and reviewable.**

AI can help an analyst write code, prepare data, conduct analysis, and document results. But using AI introduces questions that cannot be answered simply by showing that the code runs:

- Who made the important decisions?
- How do we know the work is correct?
- Can another person reproduce what happened?
- Was the work reviewed and approved?
- Can the analyst explain and defend the result?

**Controlled Delegation** is a method for addressing these questions. It provides a disciplined way to use AI in analytical work while retaining human judgment, recording decisions, verifying changes, and preserving evidence.

The method is designed for work that must withstand review.

## The problem the method addresses

Controlled Delegation addresses two related problems:

**The accountability gap**

The work was done, but it is unclear who made the important decisions or who owns them.

**The reproduction gap**

The work was done, but another person cannot reliably reconstruct what happened or verify how the results were obtained.

These gaps matter in analytical work where decisions, assumptions, code, data, and outputs may later be challenged by a reviewer.

## The method

Controlled Delegation brings together four parts:

- **Five commitments** — the disciplines the analyst practices.
- **Three failure modes** — the risks the analyst works to prevent.
- **Six evidence layers** — the evidence needed to support review.
- **One standard artifact** — the AI Interaction Record, which preserves the record of an AI-assisted change.

The method is applied through eight steps:

1. Define the problem.
2. Specify the analysis.
3. Specify the data.
4. Log the features.
5. Specify the method.
6. Pre-register the criteria.
7. Execute the analysis.
8. Assemble the package.

The result is a documented **Model Analysis Package** that allows another person to examine the work, challenge decisions, and assess the supporting evidence.

## The worked examples

The manual uses two analytical projects to demonstrate how the same method applies in different contexts.

### Lending Club — validation-side example

A consumer credit default model using peer-to-peer lending data. The project distinguishes model development from independent validation and demonstrates the documentation and review discipline involved in an independent validation process.

[Explore the Lending Club example](04-lending-club/index.md)

### Fannie Mae — development-side example

An IFRS 9 expected credit loss (ECL) framework using mortgage data. The project follows the development lifecycle, including data preparation, exploratory analysis, and PD/LGD/EAD calibration. It demonstrates how a development team can document its assumptions, analytical decisions, and limitations.

[Explore the Fannie Mae example](05-fannie-mae/index.md)

The examples are intended to demonstrate the method, not to teach credit modelling. You do not need prior knowledge of either dataset to understand the approach.

## Explore the manual

The guide is organized into seven sections and four appendices.

| Section | Subject |
|---|---|
| 1 | [The Problem the Method Solves](01-the-problem/index.md) |
| 2 | [The Method, in One Page](02-the-method/index.md) |
| 3 | [How to Apply the Method](03-applying-the-method/index.md) |
| 4 | [Worked Example: Lending Club](04-lending-club/index.md) |
| 5 | [Worked Example: Fannie Mae](05-fannie-mae/index.md) |
| 6 | [What to Watch For](06-what-to-watch-for/index.md) |
| 7 | [The Evidence](07-the-evidence/index.md) |

The appendices provide the practical materials that support the method:

- [Appendix A — Prompts Library](appendices/A-prompts-library/index.md)
- [Appendix B — Template Package](appendices/B-template-package/index.md)
- [Appendix C — Learning Path](appendices/C-learning-path/index.md)
- [Appendix D — Regulatory Frameworks](appendices/D-regulatory-frameworks/index.md)

## Who this manual is for

The intended reader is an analyst who can perform technical work but needs a disciplined way to make that work defensible.

The method is relevant to AI-assisted analytical projects involving model development, model validation, data analysis, and risk-related work. It is particularly useful when a senior reviewer, model risk manager, GRC lead, or other reviewer needs to understand what was done and why.

## Where to begin

If this is your first visit, start with [How to Use This Manual](how-to-use-this-manual.md).

For a first reading, work through Sections 1–3. They explain the problem, introduce the method, and show how to apply it. The worked examples in Sections 4 and 5 then demonstrate the method in practice.

If you are already working on a project, Section 2 and Appendix B are the most useful reference materials to keep available.

## Scope and limitations

Controlled Delegation is a method for making AI-assisted analytical work more accountable and reproducible. It does not guarantee that AI output or analytical results are correct. It does not replace domain expertise, independent review, institutional model risk management, or applicable regulatory obligations.

The worked examples are educational demonstrations. The regulatory discussion is intended to help readers understand relevant connections; it is not a formal compliance assessment or certification.

**The method is the discipline. The analyst is the judgment.**
