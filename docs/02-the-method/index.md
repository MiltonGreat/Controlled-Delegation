# Section 2 — The Method, in One Page

## The four parts of Controlled Delegation

Controlled Delegation is built around four connected parts:

1. Five commitments.
2. Three failure modes.
3. Six evidence layers.
4. One AI Interaction Record.

Together, they establish how the analyst controls AI-assisted work, identifies risks, produces evidence, and preserves a record of what happened.

This section is intended to serve as a reference. It is not necessary to memorize every detail. Return to it during a project to check whether the required disciplines and evidence are in place.

If you are encountering the method for the first time, read [Section 1 — The Problem the Method Solves](../01-the-problem/index.md) first.

## 2.1 The five commitments

The five commitments describe the disciplines the analyst practices throughout the project.

| Commitment | What it means | The test |
|---|---|---|
| **1. Judgment retention** | Every decision is traceable to a human who owns it. | Can I explain why this decision was made, in my own words? |
| **2. Reproducibility** | Every change can be reached from the documented inputs. | Can I regenerate this output from the documented inputs? |
| **3. Verification** | Every change is verified, not merely observed. | Do I have evidence that this code satisfies its specification? |
| **4. Traceability** | Every change is traceable from its specification to its merge. | Can I trace this change to a decision, a specification, and a person? |
| **5. Controlled delegation** | Every task is classified before AI is used. | Have I decided what the AI is allowed to do on this task? |

These commitments are related.

Judgment retention enables traceability. Reproducibility enables verification. Controlled delegation enables the other commitments to be maintained throughout the work.

The analyst makes these commitments at the beginning of the project, checks them during each step, and verifies them again before the work is complete.

They are not simply a checklist. They are a discipline.

## 2.2 The three failure modes

The method identifies three principal risks that can arise when AI is used in analytical work.

| Failure mode | What it is | Examples of controls |
|---|---|---|
| **1. Correctness risk** | The code does not do what it is supposed to do. | Reading the code, hand calculations, unit tests, edge cases, independent implementation, and code review. |
| **2. Provenance risk** | The code came from a source the analyst cannot use. | Dependency verification, license scanning, package verification, and source inspection. |
| **3. Governance risk** | The code is correct but was not reviewed or approved. | AI Interaction Record, regulatory crosswalk, specification comparison, version record, and drift detection. |

These failure modes are important because simply running the code does not detect all of them.

A program may execute successfully and still produce an incorrect result. Its components may have questionable origins. Or the work may be technically correct but lack the review and approval required for its use.

Governance risk has four specific forms:

- **Documentation risk:** A decision was made but not recorded.
- **Framework mismatch:** The wrong regulation or framework was applied.
- **Scope drift:** The code does more than was approved.
- **Model/version drift:** The AI tool changed after the code was generated.

The analyst assesses these risks before AI is used, checks them after the AI has produced work, and records the evidence supporting the checks.

## 2.3 The six evidence layers

The six layers describe the evidence needed to understand and review AI-assisted work.

Each layer addresses a question that a reviewer may ask.

| Evidence layer | The review question | Examples of evidence |
|---|---|---|
| **1. Representation integrity** | Did AI understand what we asked? | Specification, prompt, and output snapshot. |
| **2. Judgment ownership** | Who made the decision? | Human edits, override record, and approval. |
| **3. Capability integrity** | Was AI used within demonstrated capability? | Task classification and delegation decision. |
| **4. Velocity** | Did generation outrun review? | Review queue, small changes, and test results. |
| **5. Drift** | Has the AI, tool, or process changed? | Model version record and drift detection. |
| **6. Assurability** | Can we prove what happened? | AI Interaction Record and reproducibility architecture. |

The layers are connected. Assurability depends on the other five. If one of the other layers is missing, the evidence supporting the overall work is incomplete.

The analyst produces evidence during the work, checks that all six layers are represented before review, and preserves the evidence after the change is merged.

The layers also help organize the controls for the three failure modes:

| Failure mode | Relevant evidence layers |
|---|---|
| Correctness risk | Representation integrity, capability integrity, and velocity. |
| Provenance risk | Representation integrity and capability integrity. |
| Governance risk | Judgment ownership, drift, and assurability. |

## 2.4 The AI Interaction Record

The AI Interaction Record is the standard artifact used to preserve the record of an AI-assisted change.

It provides a structured account of the interaction, including the work proposed by AI, the analyst's decisions, and the evidence used to verify the result.

The record is important because the final code or analysis alone does not show how the work was produced or reviewed.

The AI Interaction Record connects the activity to the evidence:

- What task was assigned to AI?
- What did AI produce?
- What did the analyst change, accept, or reject?
- How was the result verified?
- Who approved the work?

The record is not a substitute for the underlying evidence. It provides a traceable account that helps a reviewer locate and assess that evidence.

The full template is provided in [Appendix B — Template Package](../appendices/B-template-package/index.md).

## 2.5 How the four parts fit together

The four parts are not separate controls or independent checklists. They are the same method viewed from four angles.

| Part | Its purpose | What it represents |
|---|---|---|
| Five commitments | What the analyst does. | The disciplines. |
| Three failure modes | What the analyst prevents. | The risks. |
| Six evidence layers | What the analyst produces. | The evidence. |
| AI Interaction Record | What the analyst preserves. | The artifact. |

The commitments guide the analyst's decisions. The failure modes identify the risks that need to be controlled. The evidence layers establish what must be demonstrated. The AI Interaction Record preserves the history of the work.

This relationship is the foundation of Controlled Delegation.

## 2.6 The rule

> No change is merged without a complete AI Interaction Record.

This is the central rule of the method.

A change without a record is not a change that was reviewed. It is a change that was accepted.

The distinction matters. Acceptance alone does not demonstrate that the analyst understood, checked, and took responsibility for the change.

The record makes the review process visible and provides a basis for challenging the work before it becomes part of the project.

## 2.7 The reference card

The reference card is a single-page summary intended to be printed or kept open during a project.

It contains:

- The five commitments and their tests.
- The three failure modes and their primary controls.
- The six evidence layers and the questions they answer.
- The seven fields of the AI Interaction Record.

The reference card is for checking, not for learning. The explanations in this section provide the context needed to understand the method.

The reference card is reproduced in [Appendix B — Template Package](../appendices/B-template-package/index.md).

## 2.8 Summary

Controlled Delegation has four parts:

1. The five commitments — the disciplines the analyst practices.
2. The three failure modes — what the analyst prevents.
3. The six evidence layers — the evidence the analyst produces.
4. The AI Interaction Record — the artifact the analyst preserves.

The method is designed to make AI-assisted analytical work accountable and reproducible.

The next section moves from the reference framework to its application.

**Next:** [Section 3 — How to Apply the Method](../03-applying-the-method/index.md) takes the reader through the eight steps, from defining the problem to assembling the Model Analysis Package.
