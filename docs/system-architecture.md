# FlowPilot — System Architecture

## 1. Document Information

| Attribute | Description |
|---|---|
| Project | FlowPilot Revenue Intelligence OS |
| Version | 1.2 |
| Author | Rajahnah Matra |
| Document | System Architecture Specification |
| Status | Active Development |
| Last Updated | December 2026 |

## 2. Architecture Overview

FlowPilot is a modular, AI-enabled lead intelligence system that transforms inbound customer inquiries into structured, explainable, and operationally actionable lead records.

The architecture separates probabilistic AI interpretation from deterministic business decision-making.

AI is responsible for classifying customer evidence. Explicit business rules are responsible for scoring, qualification, prioritization, and routing.

This separation improves transparency, maintainability, testability, and operational governance.

## 3. Architecture Design Principles

| Principle | Implementation |
|---|---|
| Separation of Concerns | Intake, validation, AI assessment, scoring, and routing operate as distinct components. |
| Deterministic Decision-Making | Numerical scores and operational decisions are calculated using explicit business rules. |
| Structured Data Contracts | AI assessments use predefined fields and permitted classifications. |
| Defensive Validation | Missing or invalid assessment classifications are rejected before scoring is completed. |
| Explainability | Scoring outputs include contributing dimensions and missing evidence. |
| Modularity | Scoring and routing components support isolated testing. |
| Controlled Failure | Invalid records and conflicting routing decisions are handled through defined rejection or exception paths. |
| Version Management | Workflow versions are preserved separately to support development and comparison. |

## 4. Technology Stack

| Technology | Architectural Responsibility |
|---|---|
| n8n | Workflow orchestration and automation |
| Docker | Self-hosted development environment |
| Google Gemini | AI-assisted customer evidence classification |
| Structured Output Parser | AI output structure and classification contract |
| JavaScript | Deterministic scoring, validation, and QA logic |
| REST Webhooks | Inbound lead intake |
| JSON | Data exchange and structured records |
| PowerShell | Controlled webhook testing |
| GitHub | Source documentation, workflow exports, and QA evidence |

## 5. Logical System Architecture

```mermaid
flowchart TD
    A[Inbound Lead Request] --> B[REST Webhook]
    B --> C[Edit Fields]
    C --> D{Validate Lead}
    D -->|Invalid| E[Handle Invalid Lead]
    D -->|Valid| F[Normalize Lead]
    F --> G[AI Lead Assessment]
    H[Google Gemini] -.-> G
    I[Structured Output Parser] -.-> G
    G --> J[Lead Scoring Engine]
    J --> K[Prepare Lead Record]
    K --> L{Route Lead}
    L --> M[High Priority - Sales]
    L --> N[Medium Priority - Qualification]
    L --> O[Low Priority - Nurture]
    L --> P[Exception - Manual Review]
```

The four routing destinations represent logical workflow outputs. External CRM actions, notifications, and persistent review queues are not yet implemented.

## 6. Architectural Layers

### 6.1 Intake Layer

Components:

- Webhook
- Edit Fields

Responsibilities:

- Receive inbound lead information through an HTTP POST request.
- Extract the expected customer information.
- Establish a consistent initial record structure.

The development webhook is used for controlled testing rather than production lead ingestion.

### 6.2 Validation Layer

Components:

- Validate Lead
- Handle Invalid Lead

Responsibilities:

- Validate required customer information.
- Check email formatting.
- Prevent invalid records from progressing to AI assessment.
- Identify records requiring correction or review.

Required customer information includes first name, last name, email, company, and inquiry.

### 6.3 Normalization Layer

Component:

- Normalize Lead

Responsibilities:

- Remove unnecessary whitespace.
- Standardize email and source formatting.
- Normalize company size into a numerical representation.
- Prepare consistent customer information for subsequent processing.

Normalization does not replace comprehensive data quality validation.

### 6.4 AI Assessment Layer

Components:

- AI Lead Assessment
- Google Gemini Chat Model
- Structured Output Parser

Responsibilities:

- Interpret customer inquiry evidence.
- Classify five assessment dimensions.
- Identify the stated business need.
- Provide assessment reasoning.
- Recommend a potential next action.
- Preserve unknown classifications when evidence is insufficient.

The AI assessment layer does not calculate numerical lead scores or assign final operational priority.

### 6.5 Business Decision Layer

Component:

- Lead Scoring Engine

Responsibilities:

- Validate the assessment object.
- Validate permitted classifications.
- Apply weighted business rules.
- Calculate the numerical lead score.
- Determine qualification status.
- Determine operational priority.
- Calculate assessment completeness.
- Identify missing evidence.
- Produce a scoring breakdown.

The scoring engine uses JavaScript and explicit business rules rather than AI-generated numerical decisions.

### 6.6 Record Preparation Layer

Component:

- Prepare Lead Record

Responsibilities:

- Combine normalized customer information with validated assessment results.
- Establish a flat, standardized lead record.
- Preserve scoring metadata.
- Prepare consistent fields for routing and future integrations.

Version 1.2 prepares a structured record containing 24 fields.

### 6.7 Routing Layer

Component:

- Route Lead

Responsibilities:

- Evaluate numerical score boundaries.
- Evaluate qualification eligibility.
- Evaluate operational priority.
- Assign records to appropriate logical destinations.
- Direct unmatched or conflicting records to the exception output.

Routing requires consistency between the numerical score, qualification status, and operational priority.

## 7. Workflow Component Inventory

| Component | Component Type | Primary Responsibility |
|---|---|---|
| Webhook | Trigger | Receive inbound lead requests |
| Edit Fields | Data Transformation | Extract expected customer fields |
| Validate Lead | Conditional Logic | Validate required information |
| Handle Invalid Lead | Data Transformation | Identify invalid records |
| Normalize Lead | Data Transformation | Standardize customer information |
| AI Lead Assessment | LLM Chain | Classify customer evidence |
| Google Gemini | AI Model | Interpret inquiry information |
| Structured Output Parser | Output Validation | Enforce structured AI output |
| Lead Scoring Engine | JavaScript Code | Apply deterministic business rules |
| Prepare Lead Record | Data Transformation | Consolidate customer and assessment data |
| Route Lead | Switch | Assign operational destinations |

Version 1.2 contains eleven workflow components, including the supporting AI model and structured output parser.

## 8. Data Flow Architecture

| Processing Stage | Input | Output |
|---|---|---|
| Intake | HTTP POST request | Customer lead fields |
| Validation | Customer lead fields | Valid or invalid record |
| Normalization | Valid customer record | Standardized customer record |
| AI Assessment | Normalized customer evidence | Structured assessment |
| Scoring | Structured assessment | Validated and scored assessment |
| Record Preparation | Customer and scoring data | Standardized 24-field lead record |
| Routing | Standardized lead record | Logical operational destination |

The record preparation layer retrieves normalized customer information and combines it with the scoring engine output.

## 9. AI Assessment Contract

The AI assessment produces eight structured fields.

| Field | Purpose |
|---|---|
| service_alignment | Classify alignment with supported services |
| purchase_readiness | Classify purchasing readiness |
| budget_readiness | Classify budget availability or status |
| implementation_timeline | Classify implementation urgency |
| decision_authority | Classify purchasing authority |
| business_need | Summarize the identified business requirement |
| assessment_reason | Explain the evidence supporting the assessment |
| recommended_next_action | Provide an advisory next step |

The first five fields use predefined classification values.

The remaining three fields provide descriptive business context.

The scoring engine independently validates the five scoring classifications before applying business rules.

## 10. Deterministic Decision Architecture

| Assessment Dimension | Maximum Weight |
|---|---:|
| Service Alignment | 30 |
| Purchase Readiness | 25 |
| Budget Readiness | 20 |
| Implementation Timeline | 15 |
| Decision Authority | 10 |
| Total | 100 |

The numerical score is calculated as the sum of the points associated with each validated classification.

Qualification status is determined using service alignment and numerical score.

Operational priority is determined using qualification status and numerical score.

Assessment completeness is calculated as the percentage of assessment dimensions that contain known classifications.

Assessment completeness is not a measure of AI confidence.

## 11. Routing Architecture

| Destination | Eligibility Conditions |
|---|---|
| High Priority — Sales | Integer score of 80–100, qualified status, and high priority |
| Medium Priority — Qualification | Integer score of 50–79, qualified or potential status, and medium priority |
| Low Priority — Nurture | Integer score of 0–49, potential status, and low priority |
| Exception — Manual Review | Records that do not satisfy the preceding routing conditions |

The routing architecture independently evaluates score boundaries, data types, qualification status, and priority consistency.

The exception output provides a logical destination for unmatched records. It does not currently create a persistent human review task.

## 12. Error and Exception Architecture

| Failure Category | Implemented Behavior |
|---|---|
| Missing Required Customer Information | Direct record to invalid lead handling |
| Invalid Email Format | Prevent progression to AI assessment |
| Missing AI Assessment Object | Reject execution within the scoring engine |
| Invalid Assessment Classification | Reject execution within the scoring engine |
| Invalid Calculated Score | Reject execution within the scoring engine |
| Conflicting Routing Attributes | Direct record to exception output |
| Transient AI Service Failure | Apply configured bounded retry behavior |
| Unresolved AI Service Failure | Stop workflow execution |

Invalid assessment rejection and routing exception handling are separate mechanisms.

The current architecture does not automatically recover rejected assessments or persist failed records for later reprocessing.

## 13. AI Governance Architecture

The system incorporates several layers of AI governance.

### Input Governance

Customer inquiries are treated as untrusted business data rather than authoritative instructions.

### Assessment Governance

The AI prompt defines permitted classifications and evidence-based interpretation requirements.

### Output Governance

The structured output parser constrains the expected assessment structure.

### Decision Governance

The scoring engine independently validates classifications and applies explicit business rules.

### Operational Governance

Routing conditions prevent inconsistent score, qualification, and priority combinations from automatically entering standard operational destinations.

These controls reduce specific risks but do not establish comprehensive protection against prompt injection or other adversarial inputs.

## 14. Quality Assurance Architecture

FlowPilot maintains three isolated testing environments.

### 14.1 Business Rules Test Lab

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Generate Test Cases]
    B --> C[Lead Scoring Engine]
    C --> D[Validate Test Results]
    D --> E[Test Summary]
```

Purpose:

- Validate scoring boundaries.
- Validate qualification decisions.
- Validate operational priority.
- Validate assessment completeness.
- Generate consolidated assertion results.

Recorded validation:

- 8/8 test cases passed.
- 32/32 assertions passed.

### 14.2 Routing Test Lab

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Generate Routing Test Cases]
    B --> C{Route Lead}
    C --> D[Record High Route]
    C --> E[Record Medium Route]
    C --> F[Record Low Route]
    C --> G[Record Manual Route]
    D --> H[Consolidate Routing Results]
    E --> H
    F --> H
    G --> H
    H --> I[Validate Routing Results]
```

Purpose:

- Validate routing boundaries.
- Validate exception handling.
- Reconcile expected and actual test records.
- Detect missing, duplicate, and unexpected records.
- Validate routing distribution.
- Generate consolidated quality gate results.

Recorded validation:

- 16/16 routing scenarios passed.
- 6/6 quality controls passed.

### 14.3 Invalid Classification Test Lab

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Generate Test Cases]
    B --> C[Lead Scoring Engine]
    C -.-> D[Expected Validation Rejection]
```

The dashed connection represents the expected execution outcome rather than an additional workflow component.

Purpose:

- Validate defensive classification controls.
- Confirm invalid assessment structures are rejected.
- Confirm invalid classification values do not produce scored records.

Four historical negative test scenarios produced their expected rejection behavior.

The published workflow preserves the final configured fixture, FP-IC-004, rather than an automated suite containing all four historical scenarios.

## 15. Development Environment

| Attribute | Configuration |
|---|---|
| Hosting | Self-hosted |
| Container Platform | Docker |
| Workflow Platform | n8n |
| Development Access | Local environment |
| Workflow Execution | Controlled manual and webhook testing |
| Source Documentation | GitHub |
| Test Data | Synthetic lead records |
| Deployment Status | Development prototype |

Public workflow exports are intended to exclude sensitive credentials and environment-specific identifiers. Final verification of the published files remains part of the repository security review.
The published workflow files are implementation evidence rather than independently certified production deployment packages.

## 16. Version Evolution

| Version | Architectural Characteristics |
|---|---|
| V1.1 | AI-generated lead scoring, qualification, and prioritization with structured output and routing |
| V1.2 | AI evidence classification separated from deterministic scoring, validation, qualification, and routing |

The V1.2 architecture reduces reliance on AI-generated numerical decisions and introduces more explicit business controls.

Both versions are preserved to demonstrate architectural evolution.

## 17. Known Architectural Limitations

- External AI provider availability affects assessment execution.
- AI classifications may vary across identical inquiries.
- Prompt injection validation remains incomplete.
- Repeated-inquiry consistency validation remains incomplete.
- Isolated test labs contain copied workflow components that require synchronization when primary business rules change.
- Automated regression execution is not integrated into a deployment pipeline.
- Persistent lead storage is not implemented.
- Production authentication and access controls require further development.
- CRM integration and downstream operational actions are not implemented.
- Human review queues are not implemented.
- Production monitoring and recovery mechanisms require further development.
- Scoring weights have not been calibrated against actual conversion outcomes.

## 18. Proposed Architectural Roadmap

| Version | Proposed Enhancement |
|---|---|
| V1.3 | CRM integration, lead persistence, and operational notifications |
| V1.4 | External company enrichment and additional qualification evidence |
| V1.5 | SQL-based reporting and business intelligence integration |
| V2.0 | Operational monitoring, human-in-the-loop review, and expanded governance controls |

Roadmap items represent proposed enhancements rather than completed functionality.

## 19. Supporting Implementation Evidence

### Business and Technical Documentation

- [Business Requirements Document](business-requirements.md)
- [Data Dictionary](data-dictionary.md)
- [Business Rules Specification](business-rules.md)
- [AI Governance and Risk Controls](ai-governance.md)

### Workflow Source

- [FlowPilot V1.1](../workflows/flowpilot-v1.1.json)
- [FlowPilot V1.2](../workflows/flowpilot-v1.2.json)

### Quality Assurance Workflows

- [Business Rules Test Lab](../workflows/business-rules-test-lab.json)
- [Routing Test Lab](../workflows/routing-test-lab.json)
- [Invalid Classification Test Lab](../workflows/invalid-classification-test-lab.json)

### Quality Assurance Documentation

- [Test Case Matrix](../testing/test-case-matrix.md)
- [Defect Register](../testing/defect-register.md)

### Quality Assurance Results

- [Business Rules QA Report](../testing/test-results/business-rules-qa-report-v1.2.json)
- [Routing QA Report](../testing/test-results/routing-qa-report-v1.2.json)
- [Invalid Classification Rejection](../testing/test-results/invalid-classification-rejection.json)

### Visual Evidence

![FlowPilot V1.2 Workflow Architecture](../assets/screenshots/architecture/01-flowpilot-v1.2-architecture.png)

- [AI Assessment Configuration](../assets/screenshots/architecture/03-ai-assessment-configuration.png)
- [Lead Scoring Engine Validation](../assets/screenshots/architecture/08-scoring-engine-validation.png)
- [Routing Business Rules](../assets/screenshots/architecture/10a-routing-business-rules.png)
- [Routing Test Lab](../assets/screenshots/architecture/13-routing-test-lab.webp.png)
- [Complete Architecture and Testing Screenshot Library](../assets/screenshots/architecture/)

### Project Navigation

- [Documentation Index](README.md)
- [Main Project Overview](../README.md)

## 20. Architecture Summary

FlowPilot Version 1.2 establishes a modular foundation for AI-enabled revenue intelligence.

Its principal architectural contribution is the separation of AI-assisted evidence interpretation from deterministic operational decision-making.

The system demonstrates structured data processing, explicit business rules, defensive validation, explainable scoring, exception handling, and isolated quality assurance.

Future development will extend this foundation into integrated revenue operations, persistent analytics, and operational monitoring.
