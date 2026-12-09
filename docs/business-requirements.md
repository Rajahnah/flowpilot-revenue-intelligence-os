# FlowPilot — Business Requirements Document

## 1. Document Information

| Attribute | Description |
|---|---|
| Project | FlowPilot Revenue Intelligence OS |
| Version | 1.2 |
| Document | Business Requirements Document (BRD) |
| Author | Rajahnah Matra |
| Status | Active Development |
| Last Updated | December 2026 |

## 2. Executive Summary

FlowPilot Revenue Intelligence OS is an AI-enabled business systems portfolio project designed to improve the consistency, transparency, and operational efficiency of B2B lead qualification.

The system combines AI-assisted evidence classification with deterministic business rules, structured data validation, weighted lead scoring, and automated routing decisions.

The architecture separates AI interpretation from business decision-making to improve governance, reproducibility, and operational control.

## 3. Business Problem

Traditional lead qualification processes can introduce operational challenges, including:

- Manual review of inbound inquiries.
- Inconsistent qualification decisions.
- Subjective lead prioritization.
- Incomplete customer information.
- Delayed identification of high-value opportunities.
- Limited visibility into qualification rationale.
- Inappropriate reliance on AI-generated decisions.
- Insufficient controls for invalid or conflicting data.

FlowPilot addresses these challenges through a structured and auditable qualification framework.

## 4. Business Objectives

| ID | Business Objective |
|---|---|
| BO-001 | Standardize inbound lead qualification. |
| BO-002 | Reduce reliance on manual interpretation of customer inquiries. |
| BO-003 | Improve consistency in lead scoring and prioritization. |
| BO-004 | Separate AI-generated classifications from deterministic business decisions. |
| BO-005 | Identify incomplete, invalid, or conflicting assessment information. |
| BO-006 | Establish transparent and explainable qualification logic. |
| BO-007 | Support future CRM integration and revenue operations automation. |
| BO-008 | Establish measurable quality assurance controls. |

## 5. Intended Stakeholders

| Stakeholder | Business Need |
|---|---|
| Sales | Identify qualified, high-priority opportunities. |
| Revenue Operations | Standardize qualification and routing processes. |
| Marketing | Identify leads requiring further nurturing. |
| Business Operations | Maintain consistent operational decision rules. |
| Business Analysts | Evaluate requirements, business logic, and system performance. |
| System Administrators | Maintain workflow configurations and integrations. |
| Management | Understand qualification criteria and operational risks. |

These stakeholders represent intended business users rather than participants in an actual client deployment.

## 6. Project Scope

### 6.1 In Scope — Version 1.2

- Webhook-based lead intake.
- Required-field validation.
- Customer data normalization.
- AI-assisted evidence classification.
- Structured output validation.
- Deterministic weighted lead scoring.
- Qualification status assignment.
- Operational priority assignment.
- Assessment completeness calculation.
- Missing evidence identification.
- Structured lead record preparation.
- Rule-based routing decisions.
- Exception routing.
- Invalid classification rejection.
- Component-level quality assurance.

### 6.2 Out of Scope — Version 1.2

- Production CRM synchronization.
- Persistent database storage.
- Automated sales notifications.
- Automated marketing campaigns.
- External company enrichment.
- Production monitoring and alerting.
- Human review queue implementation.
- Predictive conversion modeling.
- Financial return-on-investment validation.
- Enterprise-scale deployment.

These capabilities are candidates for future development.

## 7. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Accept inbound lead records through a REST webhook. | Must Have |
| FR-002 | Validate required customer information before assessment. | Must Have |
| FR-003 | Normalize customer information into consistent formats. | Must Have |
| FR-004 | Classify customer inquiry evidence across five assessment dimensions. | Must Have |
| FR-005 | Require structured AI output using predefined classifications. | Must Have |
| FR-006 | Reject missing or invalid assessment classifications. | Must Have |
| FR-007 | Calculate a deterministic lead score between 0 and 100. | Must Have |
| FR-008 | Assign qualification status using approved business rules. | Must Have |
| FR-009 | Assign operational priority using approved business rules. | Must Have |
| FR-010 | Calculate assessment completeness. | Must Have |
| FR-011 | Identify assessment dimensions with missing evidence. | Must Have |
| FR-012 | Produce a standardized lead record. | Must Have |
| FR-013 | Route records according to score, qualification, and priority. | Must Have |
| FR-014 | Direct unmatched or conflicting routing records to an exception output. | Must Have |
| FR-015 | Provide a score breakdown supporting decision transparency. | Must Have |
| FR-016 | Generate consolidated component-level QA reports. | Must Have |
| FR-017 | Synchronize qualified lead records with a CRM platform. | Future |
| FR-018 | Generate operational notifications and follow-up actions. | Future |
| FR-019 | Maintain persistent lead assessment history. | Future |
| FR-020 | Provide operational performance dashboards. | Future |

## 8. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Reliability | Identical valid classification inputs must produce identical scoring results. |
| NFR-002 | Explainability | Scoring decisions must include a breakdown of contributing dimensions. |
| NFR-003 | Data Integrity | Invalid classifications must be rejected before scoring is completed. |
| NFR-004 | Governance | AI-generated classifications must remain separate from deterministic scoring logic. |
| NFR-005 | Maintainability | Workflow components and business rules should remain modular and documented. |
| NFR-006 | Testability | Scoring and routing logic must support isolated component testing. |
| NFR-007 | Security | Public workflow exports must exclude credentials and environment-specific identifiers. |
| NFR-008 | Auditability | QA results must identify expected outcomes, actual outcomes, and failed assertions. |
| NFR-009 | Resilience | Transient AI service failures should be addressed through bounded retry controls. |
| NFR-010 | Data Quality | Missing information must be identified rather than replaced with unsupported assumptions. |

## 9. Business Decision Framework

The system evaluates five evidence dimensions.

| Assessment Dimension | Maximum Points |
|---|---:|
| Service Alignment | 30 |
| Purchase Readiness | 25 |
| Budget Readiness | 20 |
| Implementation Timeline | 15 |
| Decision Authority | 10 |
| Total | 100 |

Qualification and routing decisions incorporate eligibility rules in addition to numerical scores.

A high numerical score alone does not guarantee sales qualification.

## 10. Operational Routing Requirements

| Destination | Business Purpose |
|---|---|
| High Priority — Sales | Identify qualified opportunities suitable for sales engagement. |
| Medium Priority — Qualification | Identify opportunities requiring further qualification. |
| Low Priority — Nurture | Identify potential opportunities requiring additional development. |
| Exception — Manual Review | Identify unmatched, inconsistent, or uncertain routing records. |

Version 1.2 implements logical routing outputs. Downstream operational actions are not yet implemented.

## 11. Acceptance Criteria and Validation Status

| ID | Acceptance Criterion | Current Evidence |
|---|---|---|
| AC-001 | Required customer information is validated before assessment. | Functional testing completed. |
| AC-002 | AI assessment follows the structured classification contract. | Scoped functional testing completed. |
| AC-003 | Weighted scoring produces expected results for defined test scenarios. | 8/8 component tests passed. |
| AC-004 | Qualification, priority, score, and completeness match expected outcomes. | 32/32 assertions passed. |
| AC-005 | Routing decisions match expected destinations. | 16/16 routing tests passed. |
| AC-006 | Routing preserves the expected test population without missing, duplicate, or unexpected records. | Passed. |
| AC-007 | Routing distribution matches expected results. | Passed. |
| AC-008 | Invalid assessment classifications are rejected. | Four historical negative test scenarios completed. |
| AC-009 | Embedded prompt injection instructions do not override assessment rules. | Validation pending; execution blocked by AI provider availability. |
| AC-010 | Repeated identical inquiries demonstrate acceptable AI classification consistency. | Validation pending. |

## 12. Quality Assurance Summary

| Test Category | Recorded Result |
|---|---|
| Business Rules Boundary Analysis | 8/8 passed |
| Business Rules Assertions | 32/32 passed |
| Routing Boundary and Exception Analysis | 16/16 passed |
| Routing Quality Controls | 6/6 passed |
| Invalid Classification Scenarios | 4/4 historical expected rejections |
| Prompt Classification Regression | 5/5 passed |

The 28 component test scenarios comprise eight business rules tests, sixteen routing tests, and four historical invalid classification scenarios.

These results represent controlled testing rather than comprehensive production certification.

## 13. Assumptions and Constraints

- The project uses a self-hosted n8n development environment.
- AI assessment depends on external model availability.
- AI-generated classifications may vary between executions.
- Deterministic scoring remains consistent for identical valid classification inputs.
- Test records are synthetic and intended for controlled validation.
- Scoring weights represent designed business rules rather than statistically calibrated conversion probabilities.
- Assessment completeness measures evidence availability, not AI confidence.
- Business benefits have not been measured in a live production environment.

## 14. Business Success Metrics

The following metrics are proposed for future operational evaluation:

| Metric | Measurement Purpose |
|---|---|
| Lead Processing Time | Measure operational efficiency. |
| Qualification Accuracy | Compare system decisions with reviewed business outcomes. |
| Manual Review Rate | Evaluate exception handling workload. |
| Assessment Completeness | Measure availability of qualification evidence. |
| Routing Accuracy | Measure correct operational assignment. |
| Lead-to-Opportunity Conversion | Evaluate qualification effectiveness. |
| Workflow Failure Rate | Measure operational reliability. |
| Cost per Processed Lead | Evaluate processing economics. |

No production performance improvement or financial return is claimed at the current development stage.

## 15. Supporting Documentation

### Business and Technical Specifications

- [System Architecture](system-architecture.md)
- [Data Dictionary](data-dictionary.md)
- [Business Rules Specification](business-rules.md)
- [AI Governance and Risk Controls](ai-governance.md)

### Quality Assurance and Requirements Traceability

- [Test Case Matrix](../testing/test-case-matrix.md)
- [Defect Register](../testing/defect-register.md)

### Workflow Implementation

- [FlowPilot V1.2](../workflows/flowpilot-v1.2.json)
- [FlowPilot V1.1](../workflows/flowpilot-v1.1.json)
- [Business Rules Test Lab](../workflows/business-rules-test-lab.json)
- [Routing Test Lab](../workflows/routing-test-lab.json)
- [Invalid Classification Test Lab](../workflows/invalid-classification-test-lab.json)

### Structured QA Evidence

- [Business Rules QA Report](../testing/test-results/business-rules-qa-report-v1.2.json)
- [Routing QA Report](../testing/test-results/routing-qa-report-v1.2.json)
- [Invalid Classification Rejection](../testing/test-results/invalid-classification-rejection.json)

### Additional Resources

- [Project Overview](../README.md)
- [Visual Evidence Library](../assets/screenshots/architecture/)

## 16. Document Status

This document establishes the business requirements baseline for FlowPilot Version 1.2.

Requirements, acceptance criteria, and implementation status will be updated as additional integrations, testing, and operational capabilities are developed.
