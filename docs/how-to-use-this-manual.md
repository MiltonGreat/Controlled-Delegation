# How to Use This Manual

## Who this manual is for

You are an analyst working on a project — a model to build, an analysis to produce, or a validation to conduct. Your work will be reviewed by someone senior: a GRC lead, a model risk manager, or another person responsible for challenging and assessing the work.

You know how to do the technical work. You can write code, run an analysis, and interpret its output.

What this manual teaches is how to do that work so it can withstand review.

A reviewer may ask:

- Why did you do it this way?
- How do you know this is correct?
- Who made or approved this decision?
- Can you show what happened and reproduce the result?

The method is intended to help you answer these questions through documented decisions, verification, and evidence.

It assumes technical ability. It teaches the discipline that makes technical work defensible.

## What this manual is

This manual describes **Controlled Delegation**, a method for doing AI-assisted analytical work that is accountable and reproducible.

The method has four parts:

1. Five commitments — the disciplines the analyst practices.
2. Three failure modes — the risks the analyst works to prevent.
3. Six evidence layers — the evidence the analyst produces.
4. One standard artifact — the AI Interaction Record.

The method is applied through eight steps, from defining the problem to assembling the Model Analysis Package.

This is an operations manual, not a textbook. It is intended to be consulted during a project, not simply read once and put aside.

## The two worked examples

The manual uses two projects to demonstrate the method. They serve different purposes.

### Lending Club — the validation-side example

The Lending Club project concerns a consumer credit default model built on peer-to-peer lending data.

It separates the developer's work from the independent validator's work. It demonstrates how the method can support an independent validation process, including the documentation of decisions, the review of evidence, and the formulation of a validation opinion.

The example is covered in [Section 4 — Lending Club](04-lending-club/index.md) and the [Learning Path](appendices/C-learning-path/index.md).

### Fannie Mae — the development-side example

The Fannie Mae project concerns an IFRS 9 expected credit loss framework built on mortgage data.

It follows the development lifecycle, including data cleaning, exploratory analysis, and PD/LGD/EAD calibration. It demonstrates how a development team can document its assumptions, analytical decisions, and limitations.

The example is covered in [Section 5 — Fannie Mae](05-fannie-mae/index.md) and the [Learning Path](appendices/C-learning-path/index.md).

You do not need to know either dataset to follow the method. The examples demonstrate how the method is applied; they are not intended to teach credit modelling. **The method is the point.**

## How to read this manual

There are three reading paths. Choose the one that best matches what you need.

### First read — understand the method

Read:

1. [Section 1 — The Problem the Method Solves](01-the-problem/index.md)
2. [Section 2 — The Method, in One Page](02-the-method/index.md)
3. [Section 3 — How to Apply the Method](03-applying-the-method/index.md)

Skip the worked examples on this first pass.

Allow about an hour. The purpose is to understand the problems the method addresses, the four parts of the method, and the eight steps used to apply it.

### Second read — see the method applied

Read:

1. [Section 4 — Lending Club](04-lending-club/index.md)
2. [Section 5 — Fannie Mae](05-fannie-mae/index.md)

Read these sections alongside Section 3. As you examine each project, return to the corresponding step in the method.

This is where you see how the same discipline applies to two different analytical contexts: independent validation and model development.

### Reference — use the manual during a project

Keep these materials available while you work:

- [Section 2 — The Method, in One Page](02-the-method/index.md) is the reference card for the five commitments, three failure modes, six evidence layers, and AI Interaction Record.
- [Appendix B — Template Package](appendices/B-template-package/index.md) contains the artifacts and supporting templates used by the method.
- [Section 6 — What to Watch For](06-what-to-watch-for/index.md) is where to return when something goes wrong.
- [Section 7 — The Evidence](07-the-evidence/index.md) is where to look when a reviewer asks you to support a claim.

The appendices are important working materials, not supplementary reading to be ignored:

- **Appendix A — Prompts Library:** the prompts used in the two projects, organized by project.
- **Appendix B — Template Package:** the seventeen artifacts produced by the method and four supporting templates.
- **Appendix C — Learning Path:** a guided tour of the two projects.
- **Appendix D — Regulatory Frameworks:** discussion of the method's relationship to relevant regulatory and governance frameworks.

## What you need before you start

You do not need to install anything to read this manual.

To apply the method to your own project, you will need:

- A project with a defined problem and a dataset.
- Access to the project's code repository, or a place to maintain one.
- The AI Interaction Record template from Appendix B.
- The Decision Criteria Register template from Appendix B.
- A reviewer — someone senior enough to challenge your work, and willing to do so.

You do not need to have read the books or other material underlying the method. The manual is self-contained. If you want to explore the underlying theory, consult the references identified in Section 7.

## A note on what this manual does not claim

Following Controlled Delegation does not make AI safe, guarantee correctness, replace domain expertise, or eliminate risk.

The method is intended to make risk visible, attributable, and bounded so that the work can be reviewed, challenged, and, where necessary, stopped.

The method does not replace institutional model risk management, independent review, or applicable regulatory requirements. The worked examples are demonstrations of the method, not production-bank validation engagements or formal compliance assessments.

The method is the discipline. The analyst is the judgment. The manual teaches the first. The second remains yours.
