# Section 6 — What to Watch For

## 6.1 How to Use This Section

This section is intended for two moments:

- **Before a project:** to recognize common process mistakes and avoid them.
- **During a project:** when something has gone wrong and the analyst needs to decide what to check and how to respond.

It covers four areas:

1. Common mistakes.
2. Situations where Controlled Delegation does not apply.
3. Failure modes that are easy to miss.
4. The limits of the method.

It concludes with practical responses to problems such as leakage, incorrect AI output, reviewer disagreement, and situations where the method does not fit.

## 6.2 The Common Mistakes

The mistakes described here are primarily process errors. The technical work may have been completed, but the discipline that makes it reviewable was skipped.

### 1. Skipping pre-registration

**The mistake:** Criteria are defined after the analyst has seen the results.

**The warning sign:** Thresholds appear to match the results unusually closely, and there is no dated record showing that the criteria existed before execution.

**The control:** Pre-register the criteria before execution and record the date. A register written after execution does not demonstrate pre-registration.

**Project example:** The Lending Club `KNOWN_LEAKAGE` list is declared before the correlation analysis.

### 2. Accepting AI output without reading it

**The mistake:** AI generates a change, the analyst skims it, and the change is accepted without meaningful review.

**The warning sign:** The human-edits field in the AI Interaction Record is empty, and the analyst cannot explain the generated code.

**The control:** Read every line before accepting the output. For regulated computations, perform an independent hand calculation where appropriate.

**Project example:** The Lending Club leakage issue was identified by examining the feature list, even though the model's performance metrics initially looked excellent.

### 3. Treating a diagnostic as the verdict

**The mistake:** A statistical scan or diagnostic is treated as the decision itself.

**The warning sign:** A finding cites a statistic without explaining the population, scope, or suitability of the test.

**The control:** Separate the pre-registered decision criterion from diagnostic evidence. If they disagree, record the disagreement rather than silently substituting one for the other.

**Project example:** The Lending Club fairness diagnostic reports a per-state disparate impact ratio. The notebook explicitly leaves the fairness verdict to the independent validator.

### 4. Letting a status travel without its limits

**The mistake:** A status such as PASS, GOOD, or RESOLVED is read without the conditions and diagnostics that qualify it.

**The warning sign:** A committee or reviewer sees a status column but not the limitations recorded elsewhere.

**The control:** Make the status carry its own limitations. A status should state the conditions under which it holds and what the analysis did not test.

**Project example:** The Fannie Mae calibration table contains models marked GOOD alongside diagnostics marked SUSPICIOUS. Reading only the status would give an incomplete picture.

### 5. Closing a finding without independent re-testing

**The mistake:** The model-owning team marks a finding RESOLVED without independent evidence that remediation worked.

**The warning sign:** The closure note is written by the owner and no re-test is documented.

**The control:** Closure requires evidence that the remediation worked, confirmed through independent review.

**Project example:** Lending Club Finding F-02.01 is supported by a reconciliation assertion checking the number of leakage features removed.

### 6. Writing the record after the fact

**The mistake:** The AI Interaction Record is completed from memory after the work is finished.

**The warning sign:** The record is complete, but its dates and human-edit descriptions reflect the final state rather than the sequence of decisions.

**The control:** Complete the record as the interaction takes place:

- Fields 1–2 before the prompt.
- Fields 3–5 after the AI responds.
- Fields 6–7 after verification.

The record is evidence of what happened, not a retrospective summary.

## 6.3 When the Method Does Not Apply

Controlled Delegation is designed for analytical work that will be reviewed by someone senior and where an unreviewable answer carries a meaningful cost.

It is not the right tool in every situation.

### Exploratory analysis

In genuine exploratory analysis, the question may not yet be formed. Pre-registering criteria before the question exists would be premature.

**What to do instead:** Record the exploration, what was tried, what was found, and how the question developed. Once the question is formed, begin the method at Step 1.

### Prototyping

A prototype is a hypothesis rather than a result intended for reliance. Applying the full method to every prototype can slow the work without improving its immediate purpose.

**What to do instead:** Keep the prototype and its record proportionate. When the prototype becomes a project that will be reviewed or relied upon, apply the method in full.

### Work where AI is the subject rather than the tool

Controlled Delegation concerns the use of AI as a tool in analytical work. It is not, by itself, a method for evaluating AI models, auditing AI systems, or validating AI outputs.

**What to do instead:** Use the appropriate evaluation, audit, or validation discipline. The method's evidence layers and AI Interaction Record may still be useful, but they are not a substitute for those disciplines.

### Work where the reviewer is the analyst

The method depends on independent challenge. In a solo project, the analyst may not have a reviewer with the authority to challenge the work.

**What to do instead:** Seek a peer, mentor, or second reviewer. If no independent reviewer is available, record that absence as a limitation. The other controls can still be applied, but the independent-challenge control is missing.

## 6.4 Failure Modes That Are Easy to Miss

These failures can pass checks inside the model and still cause problems when the model is used in the real world.

### 1. Leakage

Information in the training data was not available at the moment the decision was made.

It is easy to miss because it can improve the very metrics used to judge the model.

**Control:** Step 4 requires the analyst to document when each feature becomes available.

**Project example:** The Lending Club model's reported AUC of 0.865 was materially affected by nine features that were not available at decision time.

### 2. Target encoding in the analyst's own code

A feature created in the analytical pipeline encodes the target itself. It may look like a risk driver, but it contains the answer.

**Control:** Step 4 must include features created by the analyst, not only fields inherited from the source data.

**Project example:** Fannie Mae's `delinquency_state` field was created from the default target in NB01 and excluded from the subsequent analysis in NB02.

### 3. Drift

The world changes after a model is built, weakening the relationship it learned.

The code may remain unchanged and the original validation may still be accurate for the earlier population, while the model becomes less appropriate for the population it now scores.

**Control:** The package should identify the validation date and include relevant outcomes analysis. Reviewers need to consider whether conditions have changed since the model was assessed.

**Project example:** Fannie Mae's vintage analysis shows a rising default rate across three vintage years. The notebook also acknowledges that the short observation window cannot establish whether the pattern reflects cohort deterioration or a limitation of the available period.

### 4. The organization cannot hear what the model is saying

The model produces a signal, but the organization compresses it into a status that removes important information.

**Control:** Verification must record how the output was checked, not merely state that it was checked. A status should carry its limitations.

**Project example:** The Fannie Mae calibration table shows GOOD statuses alongside SUSPICIOUS diagnostics for two models.

### 5. The model is used for something it was not built to do

A model may rank cases or provide a signal, but the organization may treat that output as a decision.

The failure is not necessarily in the model. It can arise from how its output is used.

**Control:** The Model Analysis Package should record what the model is and is not approved for.

**Project example:** The Fannie Mae `ifrs9_stage` field is a proxy construction. The notebook documents the limitation, but documentation alone does not prevent downstream users from treating it as a validated staging decision.

## 6.5 The Limits of the Method

Controlled Delegation has important limits.

- It does not guarantee correctness. A team can follow the method and still make a wrong decision.
- It does not make AI safe. It makes AI's contribution visible and attributable.
- It does not replace domain expertise. A well-documented wrong analysis is still wrong.
- It does not eliminate risk. It makes risk visible, attributable, and bounded.
- It does not work as a governance control without a reviewer who has the authority to challenge the work.
- It does not solve the structural problems described in Section 6.4. It surfaces them.

The distinction matters: making a problem visible is not the same as solving it.

## 6.6 What to Do When Something Goes Wrong

When something goes wrong, begin with two questions:

> What do we know?

> How do we know it?

The controls are intended to make those questions answerable, even when the evidence reveals an uncomfortable result.

### If you find leakage

1. Stop the affected analysis. Do not treat the existing results as reliable.
2. Record the issue as a finding, including severity and evidence.
3. Identify the scope: model, version, and decisions potentially affected.
4. Correct the Feature Log, not just the model.
5. Reconcile the declared exclusions against the features actually removed.

### If the AI's output is wrong

1. Review the AI Interaction Record, especially the human-edits and verification fields.
2. Perform an independent calculation where appropriate.
3. Record the incorrect output as a finding.
4. Check whether the prompt represented the intended problem correctly.
5. Correct the output and the record. A corrected result with an unchanged record is an incomplete account of what happened.

### If the reviewer disagrees

1. Record the disagreement.
2. Escalate through the appropriate challenge process.
3. Preserve the disagreement and its resolution in the record.

The purpose is not to make the record look unanimous. It is to show what was challenged and how the disagreement was addressed.

### If the method does not fit

Return to Section 6.3.

Record why the method does not apply, identify the appropriate alternative discipline, and disclose any missing controls. Applying the method where it does not fit and calling the result governance is itself a failure.

## 6.7 Summary

The common mistakes are process errors: skipping pre-registration, accepting AI output without reading it, treating diagnostics as verdicts, allowing statuses to travel without limitations, closing findings without re-testing, and writing records after the fact.

The method is not appropriate for every kind of work. Exploratory analysis, prototyping, AI evaluation, and work without an independent reviewer require different treatment or explicit limitations.

The failure modes that are easy to miss include leakage, target encoding, drift, the loss of information when model outputs become organizational statuses, and use beyond the model's intended purpose.

The method does not guarantee correctness or eliminate risk. It provides a disciplined way to make analytical decisions and their supporting evidence visible and reviewable.

When something goes wrong, start with what is known and how it is known.

---

**Related sections:**

- [The Method](../02-the-method/index.md)
- [How to Apply the Method](../03-applying-the-method/index.md)
- [The Evidence](../07-the-evidence/index.md)
