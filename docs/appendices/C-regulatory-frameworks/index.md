# Appendix D — Regulatory Frameworks

## D.1 How to Use This Appendix

This appendix explains how the Controlled Delegation method connects to five frameworks a GRC analyst working in AI governance or credit model risk may encounter:

- **EU AI Act** — European legislation governing artificial intelligence according to risk.
- **ISO/IEC 42001** — an international standard for AI management systems.
- **FINOS AI Governance Framework** — a use-case-led framework for AI governance in financial services.
- **Federal Reserve SR 11-7** — guidance on model risk management.
- **OSFI Guideline E-23** — Canada's model risk management guideline.

The first three address AI governance from different perspectives. SR 11-7 and OSFI E-23 provide the connection to traditional model risk management.

This appendix is not a compliance mapping. It does not claim that following Controlled Delegation satisfies any framework or regulatory requirement. It identifies where the method's controls and artifacts may support particular requirements, and where additional organizational or regulatory controls are necessary.

A formal compliance assessment requires the applicable framework's full requirements, the institution's policies and procedures, and evidence that the relevant controls are operating effectively. This appendix is a starting point for that work, not a substitute for it.

## D.2 EU AI Act

### What it is

The EU AI Act is a regulation that classifies AI systems according to risk and establishes requirements proportionate to that risk.

Certain AI systems used in creditworthiness assessment are classified as high-risk, subject to the Act's scope and applicable exceptions. Requirements for high-risk systems include areas such as:

- Risk management
- Data governance
- Technical documentation
- Record-keeping
- Transparency and provision of information
- Human oversight
- Accuracy, robustness, and cybersecurity

The precise obligations depend on the system's classification, role in the value chain, and applicable provisions.

### Where the method may support it

| EU AI Act area | Related method artifacts | Contribution |
|---|---|---|
| Technical documentation | Problem Definition Record; Methodology Document | Records the intended purpose, scope, assumptions, and analytical approach. |
| Data governance | Data Specification; Feature Log | Documents data sources, data characteristics, feature decisions, and exclusions. |
| Record-keeping | AI Interaction Record; Audit Log | Preserves evidence of AI-assisted work, human decisions, and review activity. |
| Human oversight | Decision Criteria Register; Interpretation Record | Makes evaluation criteria and human interpretation visible rather than leaving decisions implicit. |

### Where the method does not provide sufficient coverage

Controlled Delegation is not a complete EU AI Act compliance programme. It does not, by itself, establish:

- The required organizational risk management system.
- Cybersecurity controls.
- Post-market monitoring arrangements.
- Conformity assessment procedures.
- Required technical or organizational measures outside the project's documented analytical work.

The method can help produce project-level evidence, but the organization remains responsible for determining and meeting its legal obligations.

## D.3 ISO/IEC 42001

### What it is

ISO/IEC 42001 is an international standard for AI management systems (AIMS). It specifies requirements for establishing, implementing, maintaining, and continually improving an AI management system.

Its requirements address areas including:

- Organizational context and leadership
- Planning and risk management
- Resources and support
- Operational controls
- Performance evaluation
- Continual improvement

The standard operates at the organizational management-system level.

### Where the method may support it

| ISO/IEC 42001 area | Related method components | Contribution |
|---|---|---|
| Leadership and planning | Five commitments | Establishes expectations for human judgment, accountability, and controlled AI use within a project. |
| Support and operation | Six evidence layers | Provides a structure for documenting how AI-assisted work is specified, performed, reviewed, and recorded. |
| Performance evaluation | AI Interaction Record; Findings Register | Preserves evidence of decisions, verification, findings, and review activity. |

The method's five commitments and six evidence layers can help translate organizational governance expectations into project-level working practices.

### Where the method does not provide sufficient coverage

Controlled Delegation is a project-level method, not an organizational AI management system.

It does not independently establish:

- Organizational context and interested-party requirements.
- AI management system objectives and responsibilities.
- Organization-wide AI risk assessment and treatment.
- Management review.
- Organization-level performance evaluation.
- Continual improvement of the management system.

An institution may use project evidence produced through the method as an input to its AIMS. It cannot use the method as a replacement for ISO/IEC 42001 implementation or certification activities.

## D.4 FINOS AI Governance Framework

### What it is

The FINOS AI Governance Framework is a use-case-led framework for AI governance in financial services.

It provides a practical approach to identifying AI-related threats and applying control mitigations. Its scope includes both internally developed models and third-party AI services.

This makes it particularly relevant to financial institutions using AI tools in analytical, operational, and customer-facing processes.

### Where the method may support it

| FINOS area | Related method components | Contribution |
|---|---|---|
| Threat identification | Three failure modes | Provides a way to organize concerns around correctness, provenance, and governance. |
| Control application | Six evidence layers | Helps identify the evidence needed to assess whether controls are operating as intended. |
| AI-use documentation | AI Interaction Record | Records the objective, prompt, output, human edits, overrides, verification, and approval associated with AI-assisted work. |

The AI Interaction Record is particularly useful because it makes the analyst's interaction with an AI tool reviewable rather than treating generated output as an unexplained input.

### Where the method does not provide sufficient coverage

The method does not replace the FINOS framework's broader control requirements.

In particular, it does not provide a complete third-party risk management process for vendor AI products. A financial institution may also need to assess:

- Vendor due diligence.
- Data access and handling.
- Contractual protections.
- Security and privacy controls.
- Service resilience and continuity.
- Subcontractors and external dependencies.
- Ongoing vendor monitoring.

These activities require additional governance artifacts and organizational controls.

## D.5 How Would You Use the Three AI Governance Frameworks Together?

The EU AI Act, ISO/IEC 42001, and FINOS AI Governance Framework are not alternatives. They operate at different levels.

| Framework | Primary role | Main question |
|---|---|---|
| ISO/IEC 42001 | Organizational management system | How does the institution govern AI across its activities? |
| EU AI Act | Legal and regulatory requirements | What obligations apply to this AI system and its use? |
| FINOS AI Governance Framework | Financial-services control framework | What threats and controls should be considered for this particular use case? |
| Controlled Delegation | Project-level working method | How does the analyst produce documented, reviewable work? |

The method fits at the project level, underneath the organization's broader governance arrangements.

For example:

1. The organization establishes its AI management system and governance responsibilities.
2. The organization determines which legal and regulatory requirements apply to the AI system.
3. The relevant control framework helps identify use-case-specific threats and mitigations.
4. The analyst applies Controlled Delegation to document the project's scope, data, methodology, decisions, AI interactions, and verification.
5. The resulting Model Analysis Package provides evidence for review by the appropriate governance, risk, compliance, or validation function.

The important distinction is that the method produces project-level evidence. The organization's governance function remains responsible for the broader inventory, risk classification, framework mapping, and compliance assessment.

## D.6 What Documents Would a GRC Analyst Actually Produce?

A GRC analyst working with Controlled Delegation would contribute to three related sets of documentation.

### 1. Organizational governance documentation

Examples include:

- AI inventory entry.
- AI system risk classification or tiering.
- Applicable regulatory and framework mapping.
- Organizational control assessment.
- Third-party risk assessment, where applicable.

These documents are normally produced or maintained by the organization's governance, risk, compliance, or control functions.

### 2. Project documentation

The analyst applies Controlled Delegation to produce a Model Analysis Package, including:

- Problem Definition Record.
- Methodology Document.
- Data Specification.
- Feature Log.
- Method Specification.
- Decision Criteria Register.
- AI Interaction Record.
- Execution Log.
- Interpretation Record.
- Reproducibility Record.

These artifacts document how the particular analytical project was conducted.

### 3. Reviewer documentation

The reviewer needs evidence that the work can be examined and challenged. Examples include:

- Findings Register.
- Supporting evidence package.
- Verification instructions.
- Reproducibility instructions.
- Review and approval records.

The method directly supports the second and third sets. The first belongs to the organization's broader governance arrangements, although the project artifacts can provide useful inputs.

## D.7 How Does This Connect to Traditional Credit Model Risk Management?

Controlled Delegation also connects to established model risk management practices under Federal Reserve SR 11-7 and OSFI Guideline E-23.

These frameworks are particularly relevant when AI-assisted work is used in the development, implementation, or validation of credit risk models.

### SR 11-7

SR 11-7 organizes model risk management around three central elements:

- Model development.
- Model implementation.
- Model validation.

The eight steps of Controlled Delegation can be viewed as a project-level documentation structure that supports parts of this lifecycle:

| SR 11-7 element | Related method steps | Contribution |
|---|---|---|
| Development | Steps 1–5 | Documents the problem, analysis, data, features, and methodology. |
| Implementation and execution | Steps 6–7 | Records evaluation criteria, execution, and interpretation. |
| Validation and review | Step 8 | Assembles the package and evidence that a reviewer can examine. |

This is a practical relationship, not a formal equivalence between the method's steps and SR 11-7's requirements.

### OSFI Guideline E-23

OSFI E-23 provides Canadian guidance on model risk management.

Several of its expectations connect naturally to the method's documentation practices.

| OSFI E-23 area | Related method artifacts | Contribution |
|---|---|---|
| Data quality and data governance (§3.2 and §3.3) | Data Specification; Feature Log; Assumptions Register | Documents data characteristics, quality considerations, feature decisions, and assumptions. |
| Model documentation | Methodology Document; Model Analysis Package | Records the analytical approach, intended purpose, assumptions, and limitations. |
| Documentation and auditability | AI Interaction Record; Audit Log | Preserves evidence of AI-assisted work and the decisions made during the project. |

The method does not replace SR 11-7 or OSFI E-23. It provides a practical way to organize project evidence that can support the institution's model risk management and review processes.

**Important:** The applicability and effective dates of regulatory requirements should be checked against the current official publications. A project-level mapping should identify the applicable version and provisions rather than relying on an older summary.

## D.8 A Practical Learning Approach

A reader who wants to learn Controlled Delegation and the related frameworks should follow this sequence.

1. **Read Sections 1–3.** Understand the problem and the method before studying the regulatory frameworks.

2. **Read Sections 4 and 5.** See how the method is applied in the Lending Club and Fannie Mae examples.

3. **Read this appendix.** Identify how the method connects to AI governance and traditional model risk management.

4. **Apply the method to a small project.** Use the template package and produce the relevant artifacts.

5. **Choose one framework.** Select the framework most relevant to the institution or project and map the project's evidence to its requirements.

6. **Repeat with a second framework.** Compare where the frameworks overlap and where they impose different expectations.

7. **Document the mapping.** Record the applicable requirement, the control or artifact that supports it, the evidence available, and any remaining gap.

A useful mapping should distinguish between:

- A requirement that is addressed by an existing control.
- A requirement for which the project provides supporting evidence.
- A requirement that needs an additional organizational control.
- A requirement that has not yet been assessed.

The method is learned by doing, not by reading alone. The manual and this appendix provide the vocabulary; applying the method and examining the evidence provide the practice.

---

**The method organizes the project evidence. The framework defines the expectations. The analyst must be able to explain the relationship between them.**
