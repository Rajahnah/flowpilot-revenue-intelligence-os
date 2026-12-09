
# FlowPilot Revenue Intelligence OS

### AI-Enabled Business Systems | Revenue Operations | Decision Analytics | Intelligent Automation

![Version](https://img.shields.io/badge/Version-1.2-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-orange)
![Component Tests](https://img.shields.io/badge/Component_Tests-28%2F28_Passed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-n8n-red)

## 1. Executive Summary

FlowPilot Revenue Intelligence OS is a business systems and intelligent automation portfolio capstone designed to demonstrate how artificial intelligence, deterministic business rules, workflow automation, CRM systems, and business analytics can support go-to-market operations.

The current implementation transforms unstructured customer inquiries into structured business assessments, measurable lead scores, qualification decisions, and prioritized routing destinations.

The project emphasizes decision integrity, operational efficiency, data governance, system reliability, and measurable quality assurance.
## Explore the Project

FlowPilot includes implementation files, business and technical documentation, visual evidence, and structured quality assurance results.

### Project at a Glance

| Deliverable | Recorded Result |
|---|---:|
| Component test scenarios passed | 28/28 |
| Automated scoring assertions passed | 32/32 |
| Routing quality controls passed | 6/6 |
| Prompt classification regression scenarios passed | 5/5 |
| Functional scenarios completed | 8/10 |
| Standardized lead record fields | 24 |
| Logical routing destinations | 4 |
| Isolated testing environments | 3 |
| Core technical documents | 7 |
| Workflow source exports | 5 |
| Visual evidence files | 26 |

These results reflect defined development and synthetic testing scenarios. Test populations overlap and should not be combined into a single aggregate pass count.

### Business and Technical Documentation

| Document | Demonstrated Capability |
|---|---|
| [Business Requirements Document](docs/business-requirements.md) | Requirements analysis, functional specifications, scope definition, and acceptance criteria |
| [System Architecture](docs/system-architecture.md) | Systems design, workflow orchestration, component relationships, and data flows |
| [Data Dictionary](docs/data-dictionary.md) | Data modeling, structured data contracts, field definitions, and standardization |
| [Business Rules Specification](docs/business-rules.md) | Decision modeling, scoring logic, qualification criteria, and routing eligibility |
| [AI Governance and Risk Controls](docs/ai-governance.md) | Responsible AI implementation, defensive controls, risk assessment, and governance |
| [Test Case Matrix](testing/test-case-matrix.md) | Test design, requirements traceability, boundary analysis, and validation |
| [Defect Register](testing/defect-register.md) | Defect investigation, incident management, corrective actions, and regression testing |

### Workflow Implementation

| Workflow | Purpose |
|---|---|
| [FlowPilot V1.2](workflows/flowpilot-v1.2.json) | Current hybrid AI and deterministic decision architecture |
| [FlowPilot V1.1](workflows/flowpilot-v1.1.json) | Archived automation and AI qualification baseline |
| [Business Rules Test Lab](workflows/business-rules-test-lab.json) | Automated scoring and business decision validation |
| [Routing Test Lab](workflows/routing-test-lab.json) | Routing boundaries, exception handling, and record reconciliation |
| [Invalid Classification Test Lab](workflows/invalid-classification-test-lab.json) | Defensive assessment validation and expected rejection testing |

### Quality Assurance Evidence

| Evidence | Recorded Outcome |
|---|---|
| [Business Rules QA Report](testing/test-results/business-rules-qa-report-v1.2.json) | 8/8 scenarios and 32/32 assertions passed |
| [Routing QA Report](testing/test-results/routing-qa-report-v1.2.json) | 16/16 scenarios and 6/6 quality controls passed |
| [Invalid Classification Rejection](testing/test-results/invalid-classification-rejection.json) | Archived expected rejection evidence for FP-IC-004 |

The invalid classification test history includes four individually executed negative scenarios. The published workflow and structured rejection report preserve the final configured scenario.

### Selected Visual Evidence

- [FlowPilot V1.2 Architecture](assets/screenshots/architecture/01-flowpilot-v1.2-architecture.png)
- [AI Assessment Prompt](assets/screenshots/architecture/02-ai-assessment-prompt.png)
- [AI Assessment Configuration](assets/screenshots/architecture/03-ai-assessment-configuration.png)
- [Weighted Lead Scoring Model](assets/screenshots/architecture/06-lead-scoring-weights.png)
- [Routing Business Rules](assets/screenshots/architecture/10a-routing-business-rules.png)
- [Business Rules QA Results](assets/screenshots/architecture/12-business-rules-qa-results.png)
- [Routing QA Results](assets/screenshots/architecture/14-routing-qa-results.png)
- [Invalid Classification Rejection](assets/screenshots/architecture/16-invalid-classification-rejection.png)

[Browse the complete visual evidence library](assets/screenshots/architecture/)

---
## 2. Business Problem

Marketing, Sales, and Customer Success teams frequently operate across disconnected systems, resulting in:

- Manual data entry and repetitive administrative work
- Inconsistent lead qualification
- Inefficient sales resource allocation
- Fragmented customer information
- Delayed lead follow-up
- Limited visibility into commercial readiness
- Unreliable or inconsistent business decisions
- Insufficient quality controls for AI-generated outputs

These challenges create operational friction and potentially reduce revenue opportunities.

## 3. Proposed Solution

FlowPilot is designed as a modular revenue intelligence system that combines AI-assisted information interpretation with controlled business decision-making.

The current V1.2 implementation supports:

- Automated lead intake through REST webhooks
- Customer data validation and normalization
- AI-powered business evidence classification
- Structured JSON output
- Deterministic weighted lead scoring
- Business eligibility and qualification rules
- Assessment completeness measurement
- Standardized lead record preparation
- Intelligent lead segmentation and routing
- Automated quality assurance reporting
- Defensive validation and exception handling

Future versions will extend these capabilities into CRM integration, persistent data storage, lead enrichment, and revenue analytics.

## 4. Technology Stack

| Technology | Application |
|---|---|
| n8n | Workflow orchestration and automation |
| Docker | Self-hosted development environment |
| Google Gemini | AI-powered evidence classification |
| JavaScript | Business rules, scoring, and automated validation |
| REST APIs | System communication |
| Webhooks | Event-driven lead intake |
| JSON | Structured data exchange |
| JSON Schema | AI output standardization |
| PowerShell | API testing and synthetic test execution |
| GitHub | Project documentation and portfolio management |

## 5. System Architecture

```mermaid
flowchart TD
    A[Customer Lead Intake] --> B[Webhook]
    B --> C[Extract Customer Data]
    C --> D{Validate Lead}
    D -->|Invalid| E[Handle Invalid Lead]
    D -->|Valid| F[Normalize Lead]
    F --> G[AI Lead Assessment]
    H[Google Gemini] -.-> G
    I[Structured Output Parser] -.-> G
    G --> J[Deterministic Scoring Engine]
    J --> K[Prepare Lead Record]
    K --> L{Route Lead}
    L --> M[High Priority - Sales]
    L --> N[Medium Priority - Qualification]
    L --> O[Low Priority - Nurture]
    L --> P[Exception - Manual Review]
```

The architecture separates probabilistic AI interpretation from deterministic business decision-making.

AI identifies and classifies business evidence. Explicit business rules determine scores, qualification status, priority, and routing destinations.

## 6. Business Decision Model

FlowPilot uses a weighted scoring model with five assessment dimensions.

| Assessment Dimension | Maximum Points | Weight |
|---|---:|---:|
| Service Alignment | 30 | 30% |
| Purchase Readiness | 25 | 25% |
| Budget Readiness | 20 | 20% |
| Implementation Timeline | 15 | 15% |
| Decision Authority | 10 | 10% |
| **Total** | **100** | **100%** |

The scoring model incorporates eligibility overrides to prevent commercially attractive but unsuitable leads from automatically entering high-priority sales channels.

Additional decision outputs include:

- Qualification status
- Priority classification
- Individual score contributions
- Missing evidence
- Assessment completeness
- Recommended next action
- Scoring model version

Assessment completeness measures the proportion of known assessment dimensions. It does not represent AI confidence, predictive accuracy, or purchase probability.

The scoring weights are defined business rules and have not yet been empirically calibrated against historical conversion data.

## 7. Lead Segmentation and Routing

| Routing Destination | Score Range | Additional Conditions |
|---|---|---|
| High Priority - Sales | 80-100 | Qualified with high priority |
| Medium Priority - Qualification | 50-79 | Qualified or potential with medium priority |
| Low Priority - Nurture | 0-49 | Potential with low priority |
| Exception - Manual Review | Any | Records that do not satisfy standard routing conditions |

Routing controls also address invalid score ranges, incorrect score types, conflicting classifications, and eligibility exceptions.

The four destinations are currently logical workflow outputs. External CRM actions and automated notifications are planned for future development.

## 8. Data Management and Governance

The system consolidates customer information, AI assessments, and deterministic scoring outputs into a standardized 24-field business record.

Implemented data controls include:

- Required field validation
- Email format validation
- Data normalization
- Controlled classification values
- Structured output schemas
- Data type enforcement
- Structural validation
- Score range validation
- Missing evidence identification
- Record-level reconciliation
- Exception routing

The architecture distinguishes between unknown business information, confirmed negative evidence, and invalid or missing required data.

## 9. Quality Assurance and Testing

Three isolated testing environments were developed to validate individual system components without disrupting the primary workflow.

### Business Rules Test Lab

Validates the deterministic scoring model using synthetic test cases and automated assertions.

Testing includes:

- Minimum and maximum score boundaries
- Qualification thresholds
- Priority thresholds
- Business eligibility overrides
- Assessment completeness calculations
- Controlled negative testing
- Baseline restoration

### Routing Test Lab

Validates routing decisions, exception handling, and record integrity.

Testing includes:

- Exact threshold values
- Values immediately below thresholds
- Invalid numerical ranges
- Incorrect score types
- Conflicting business classifications
- Missing and duplicate record detection
- Expected versus actual routing reconciliation
- Multi-criteria quality gates

### Invalid Classification Test Lab

Validates defensive rejection of malformed AI assessment data.

Testing includes:

- Unsupported classification values
- Missing required classifications
- Incorrect classification data types
- Missing assessment objects

## 10. Verified Test Results

### Component Testing

| Test Suite | Passed | Pass Rate |
|---|---:|---:|
| Scoring Boundary Value Analysis | 8/8 | 100% |
| Routing Boundary and Exception Analysis | 16/16 | 100% |
| Invalid Classification Testing | 4/4 | 100% |
| **Total** | **28/28** | **100%** |

### Additional Quality Metrics

| Metric | Result |
|---|---:|
| Scoring assertions passed | 32/32 |
| Routing quality controls passed | 6/6 |
| Prompt revision regression tests passed | 5/5 |
| Logical routing destinations verified | 4/4 |
| Missing routing test records | 0 |
| Duplicate routing test records | 0 |
| Unexpected routing test records | 0 |
| Functional testing scenarios completed | 8/10 |

These results represent defined synthetic test scenarios and do not establish production-level reliability or exhaustive test coverage.

## 11. AI Governance and Risk Management

FlowPilot incorporates a hybrid AI architecture to reduce dependence on unrestricted AI-generated business decisions.

Implemented safeguards include:

- Separation of AI classification and business scoring
- Evidence-based classification instructions
- Controlled output categories
- Structured output parsing
- Deterministic business rules
- Eligibility overrides
- Defensive input validation
- Logical human-review destinations
- Instructions for handling untrusted customer input
- Bounded retry policies for external service failures

Prompt injection resistance and repeated inquiry consistency evaluations remain in progress.

## 12. Business Value

The system is designed to support the following potential business outcomes:

| Business Area | Intended Benefit |
|---|---|
| Revenue Operations | Consistent lead qualification |
| Sales Operations | Improved resource prioritization |
| Marketing Operations | Structured lead segmentation |
| Business Intelligence | Standardized decision-ready data |
| Operational Efficiency | Reduced manual qualification effort |
| Data Governance | Improved data consistency and traceability |
| AI Governance | Greater control over AI-assisted decisions |
| Quality Assurance | Repeatable business rules validation |
| Risk Management | Earlier identification of invalid data |

These benefits represent intended business outcomes. Financial impact, time savings, and conversion improvements have not yet been measured in a production environment.

## 13. Development Roadmap

### V1.1 - Automation Foundations

- [x] Self-hosted development environment
- [x] Webhook-based lead intake
- [x] Customer data extraction
- [x] Required field validation
- [x] Data normalization
- [x] AI-powered lead qualification
- [x] Initial conditional routing

### V1.2 - Intelligent Decision Architecture

- [x] Hybrid AI and deterministic scoring
- [x] Weighted business decision model
- [x] Structured classification schema
- [x] Business eligibility rules
- [x] Standardized 24-field lead record
- [x] Four logical routing destinations
- [x] Automated scoring test lab
- [x] Automated routing test lab
- [x] Invalid classification test lab
- [x] Prompt refinement and regression testing
- [ ] Prompt injection resistance testing
- [ ] Repeated inquiry consistency evaluation
- [ ] Final technical documentation
- [ ] Sanitized workflow exports
- [ ] Portfolio case study

### V1.3 and Beyond - Proposed Expansion

- [ ] CRM integration
- [ ] Persistent lead database
- [ ] Automated sales notifications
- [ ] Lead enrichment and research agents
- [ ] SQL-based revenue analytics
- [ ] Business intelligence dashboards
- [ ] AI performance and cost monitoring
- [ ] Human approval and feedback mechanisms

## 14. Current Development Status

**Current Version:** V1.2

**Status:** Active development and validation

**Last Updated:** November 30, 2026

Core lead processing, AI assessment, deterministic scoring, and routing functionality have been implemented.

All 28 defined component test cases have passed.

Functional testing is 80% complete, with eight of ten defined scenarios completed.

Prompt injection testing is currently blocked by a suspected external AI API rate or quota limitation. Root cause investigation is pending.

## 15. Known Limitations

- External AI service availability and usage limits remain operational dependencies.
- AI classifications may vary across identical inputs.
- Prompt injection resistance has not yet been verified.
- Current scoring weights have not been calibrated using historical business outcomes.
- Automated CRM actions and persistent data storage are not yet implemented.
- Isolated testing components require synchronization with the primary workflow.
- The routing validator has not undergone independent controlled failure testing.
- Automated production error recovery and monitoring remain future enhancements.
- Current testing does not establish production deployment readiness.

## 16. Professional Competencies Demonstrated

### Business Analysis and Strategy

- Business requirements definition
- Process analysis and design
- Business rules development
- Acceptance criteria
- Requirements traceability
- Decision analysis
- Risk and impact assessment

### Business Intelligence and Analytics

- Weighted decision models
- Data standardization
- Segmentation analysis
- Data completeness metrics
- Record reconciliation
- Quality performance reporting

### AI and Business Systems

- AI-assisted workflow design
- Prompt engineering
- Structured AI outputs
- REST API integration
- Workflow orchestration
- Deterministic business logic
- AI governance and defensive validation

### Quality Assurance and Project Delivery

- Boundary value analysis
- Regression testing
- Negative testing
- Automated assertions
- Defect investigation
- Root cause analysis
- Change management
- Versioning and baseline preservation

## 17. About the Project

FlowPilot Revenue Intelligence OS is an independently developed portfolio capstone exploring the intersection of business strategy, analytics, intelligent automation, and operational systems.

The project demonstrates an end-to-end approach to translating business requirements into technical solutions and validating those solutions through measurable quality controls.

**From business problem to measurable solution.**
