# Section 1 — The Problem the Method Solves

## Why AI-assisted analytical work needs a method

AI can help an analyst write code, prepare data, conduct analysis, and produce documentation. But producing an output is not the same as producing work that can be reviewed.

In a model development or validation project, a reviewer needs more than the final notebook, a set of results, or an explanation written after the work is complete.

The reviewer needs to understand:

- What problem was the analysis intended to solve?
- Why were particular analytical decisions made?
- Who made and approved those decisions?
- How were the results verified?
- Can another person reconstruct what happened?

These questions expose two problems that Controlled Delegation is designed to address.

## 1.1 The accountability gap

The accountability gap exists when work has been completed but the record does not establish who made the important decisions.

An analyst may use AI to generate code, suggest features, recommend a methodology, or interpret results. The output may be technically useful. But if the analyst cannot distinguish between an AI-generated suggestion and a decision they personally reviewed and accepted, responsibility becomes unclear.

The issue is not simply whether AI was used. It is whether the analyst can demonstrate ownership of the decisions made during the work.

A defensible process makes human judgment visible. It records what was proposed, what was accepted, what was changed, what was rejected, and who took responsibility.

## 1.2 The reproduction gap

The reproduction gap exists when work has been completed but another person cannot reliably reconstruct what happened.

A notebook may contain code and results, but that does not necessarily establish:

- Which data and version were used.
- Which assumptions and parameters were applied.
- Why particular features or methods were selected.
- What changes were made during the analysis.
- Whether the final output can be regenerated from the documented inputs.

Reproducibility requires more than retaining the final code. It requires a traceable account of the inputs, decisions, changes, and verification that produced the result.

## 1.3 Why the two problems matter together

The accountability and reproduction gaps are related, but they are not interchangeable.

A project might be reproducible while leaving it unclear who approved a particular decision. Conversely, an analyst might be able to explain who made a decision but lack the records needed to reproduce the analysis.

A reviewable project needs both.

| Problem | The question a reviewer asks |
|---|---|
| Accountability gap | Who made the decision, and who owns it? |
| Reproduction gap | Can the work be reconstructed and verified? |

The objective is not to create documentation for its own sake. It is to make the analytical work understandable, attributable, and capable of being challenged.

## 1.4 What is Controlled Delegation?

Controlled Delegation is a method for doing AI-assisted analytical work that is accountable and reproducible.

It establishes a disciplined relationship between the analyst, the AI tool, the work being performed, and the evidence retained.

The method has four connected parts:

1. **Five commitments** — the disciplines the analyst practices.
2. **Three failure modes** — the risks the analyst works to prevent.
3. **Six evidence layers** — the evidence the analyst produces.
4. **One standard artifact** — the AI Interaction Record, which preserves the record of an AI-assisted change.

These parts work together. The commitments guide the analyst's behaviour. The failure modes identify what can go wrong. The evidence layers help establish whether the work was controlled. The AI Interaction Record preserves the information needed to review what happened.

Section 2 explains these components in detail.

## 1.5 What the method is not

Controlled Delegation is not a claim that AI-generated work is inherently reliable.

It does not:

- Guarantee that AI-generated code or analysis is correct.
- Replace the analyst's domain knowledge or professional judgment.
- Eliminate the need for independent review.
- Replace institutional model risk management processes.
- Establish that a project complies with every applicable regulatory requirement.

The method is concerned with how AI-assisted analytical work is controlled, documented, verified, and reviewed.

It makes risk visible and provides a way to attribute decisions and preserve evidence. It does not remove the need to assess the substance of the work.

## 1.6 The worked examples

The manual uses two projects to demonstrate how the same method applies in different analytical contexts.

### Lending Club — validation-side example

The Lending Club project concerns a consumer credit default model using peer-to-peer lending data.

It separates model development from independent validation. This provides an opportunity to examine the distinction between producing a model and independently assessing it.

The example demonstrates how decisions, validation work, findings, and supporting evidence can be documented.

[Continue to the Lending Club worked example](../04-lending-club/index.md).

### Fannie Mae — development-side example

The Fannie Mae project concerns an IFRS 9 expected credit loss framework using mortgage data.

It follows the development process, including data preparation, exploratory analysis, and PD/LGD/EAD calibration.

The example demonstrates how a development team can document assumptions, analytical decisions, and limitations.

[Continue to the Fannie Mae worked example](../05-fannie-mae/index.md).

The examples are not intended to teach credit modelling. They show the method applied to two different projects. The reader is expected to apply the same discipline to a project of their own.

## 1.7 What the reader should take away

By the end of this section, the central problem should be clear.

AI can accelerate analytical work, but speed does not establish accountability or reproducibility.

A defensible process must make it possible to determine:

- What was done.
- Why it was done.
- Who made the decisions.
- How the work was checked.
- What evidence supports the result.

Controlled Delegation provides a method for doing this.

**Next:** [Section 2 — The Method, in One Page](../02-the-method/index.md) introduces the five commitments, three failure modes, six evidence layers, and AI Interaction Record that form the method.
