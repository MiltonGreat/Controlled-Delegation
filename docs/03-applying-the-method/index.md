# Section 3 — How to Apply the Method

This section explains how to apply Controlled Delegation to a new analytical project.

It takes the analyst through eight steps, from defining the problem to assembling a reviewable Model Analysis Package. Each step establishes a requirement, explains why it matters, and identifies the evidence the analyst is expected to produce.

The method is designed to make analytical work reviewable. It does not prescribe the technical solution to every problem. The analyst remains responsible for the technical choices, the judgments behind them, and the evidence supporting the work.

## The Eight Steps

| Step | Activity | Primary artifact |
|---|---|---|
| 1 | Define the problem | Problem Definition Record |
| 2 | Specify the analysis | Methodology Document |
| 3 | Specify the data | Data Specification |
| 4 | Log the features | Feature Log |
| 5 | Specify the method | Method Specification |
| 6 | Pre-register the criteria | Decision Criteria Register |
| 7 | Execute the analysis | Execution artifacts and Findings Register |
| 8 | Assemble the package | Model Analysis Package |

## How to Work Through the Steps

For a new project, begin with Step 1 and work through the steps in order.

The steps are not strictly linear, however. Steps 1 through 5 are iterative. The problem definition may become more precise as the data is examined, and the method may change as the features are documented.

There is one essential ordering constraint:

**Step 6 must be completed before Step 7.**

The criteria used to judge the results must be established before the analysis is executed. Otherwise, the analyst risks changing the standard after seeing the results.

Step 8 is a checkpoint rather than a final destination. Assembling the package may reveal missing evidence, unresolved assumptions, or problems that require a return to an earlier step.

## The Steps

### Step 1 — Define the Problem

Establish what is being decided, who is responsible for the decision, and what the analysis is expected to contribute.

**Produces:** Problem Definition Record.

[Read Step 1](step-01-define-the-problem.md)

### Step 2 — Specify the Analysis

Describe what will be computed, the inputs required, the method to be used, and the expected output.

**Produces:** Methodology Document.

[Read Step 2](step-02-specify-the-analysis.md)

### Step 3 — Specify the Data

Document the data source, version, contents, limitations, known gaps, and handling decisions.

**Produces:** Data Specification.

[Read Step 3](step-03-specify-the-data.md)

### Step 4 — Log the Features

Record each feature, its source, when it becomes available, and whether it is legitimate to use for the decision being supported.

**Produces:** Feature Log.

[Read Step 4](step-04-log-the-features.md)

### Step 5 — Specify the Method

Document the analytical technique, why it was selected, what alternatives were considered, and its limitations.

**Produces:** Method Specification.

[Read Step 5](step-05-specify-the-method.md)

### Step 6 — Pre-register the Criteria

Establish the criteria and thresholds that will be used to judge the results before execution begins.

**Produces:** Decision Criteria Register.

[Read Step 6](step-06-pre-register-the-criteria.md)

### Step 7 — Execute the Analysis

Execute the analysis against the specification and apply the pre-registered criteria. Record deviations as findings rather than silently absorbing them.

**Produces:** Code, outputs, results, execution evidence, and findings.

[Read Step 7](step-07-execute-the-analysis.md)

### Step 8 — Assemble the Package

Bring the project artifacts together into an indexed and referenced package that a reviewer can follow.

**Produces:** Model Analysis Package.

[Read Step 8](step-08-assemble-the-package.md)

## The Analyst's Responsibility

The analyst's responsibility is not simply to complete the documents. The artifacts provide a record of the judgments made during the work.

| Step | The analyst owns |
|---|---|
| 1 | The problem statement and its boundary |
| 2 | The specification of what will be computed |
| 3 | The data's provenance and limitations |
| 4 | The availability of each feature at decision time |
| 5 | The method choice and its alternatives |
| 6 | The criteria and their enforceability |
| 7 | Execution against the specification |
| 8 | The package as a reviewable whole |

The templates help capture the evidence. They do not make the decisions on the analyst's behalf.

## Where to See the Method Applied

The two worked examples demonstrate the eight steps in different analytical contexts:

- [Lending Club — Consumer Credit Model](../04-lending-club/index.md): a validation-side example.
- [Fannie Mae — IFRS 9 ECL Framework](../05-fannie-mae/index.md): a development-side example.

Read those examples alongside this section. The steps explain what is required; the examples show how the requirements are addressed in a project.

---

**The method is a process of documented decisions. The artifacts make those decisions available for review.**
