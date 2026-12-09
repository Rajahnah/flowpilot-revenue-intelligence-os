# FlowPilot — Business Rules Specification

## 1. Document Information

| Attribute | Description |
|---|---|
| Project | FlowPilot Revenue Intelligence OS |
| Version | 1.2 |
| Author | Rajahnah Matra |
| Document | Business Rules Specification |
| Status | Active Development |
| Last Updated | December 2026 |

## 2. Purpose

This document defines the business rules governing customer data validation, AI-assisted evidence classification, deterministic lead scoring, qualification, operational prioritization, and routing within FlowPilot Version 1.2.

The business rules establish a transparent decision framework that separates AI interpretation from operational decision-making.

## 3. Business Decision Principles

- Business decisions must be based on available evidence.
- Missing information must not be replaced with unsupported assumptions.
- AI-generated classifications must conform to permitted values.
- Numerical scoring must be deterministic for identical valid classifications.
- Purchasing readiness must not override service eligibility.
- High numerical scores must not automatically establish sales qualification.
- Invalid assessment classifications must be rejected.
- Conflicting routing attributes must be directed to an exception output.
- Business decisions must remain explainable through structured outputs.

## 4. Business Rule Categories

| Rule Prefix | Category |
|---|---|
| BR-IV | Intake Validation |
| BR-DN | Data Normalization |
| BR-SA | Service Alignment |
| BR-PR | Purchase Readiness |
| BR-BR | Budget Readiness |
| BR-IT | Implementation Timeline |
| BR-DA | Decision Authority |
| BR-AV | Assessment Validation |
| BR-SC | Lead Scoring |
| BR-QS | Qualification Status |
| BR-OP | Operational Priority |
| BR-AC | Assessment Completeness |
| BR-RT | Operational Routing |
| BR-GV | AI Governance |

Rule identifiers provide a documentation and traceability framework.

## 5. Intake Validation Rules

| Rule ID | Business Rule |
|---|---|
| BR-IV-001 | First name must not be blank. |
| BR-IV-002 | Last name must not be blank. |
| BR-IV-003 | Email must satisfy the configured email format validation. |
| BR-IV-004 | Company must not be blank. |
| BR-IV-005 | Customer inquiry must not be blank. |
| BR-IV-006 | All required-field validation conditions must be satisfied before the record progresses to normalization and AI assessment. |
| BR-IV-007 | Records failing required-field validation must be directed to invalid lead handling. |

### Validation Outcome

| Condition | Expected Outcome |
|---|---|
| All required conditions satisfied | Proceed to normalization |
| One or more required conditions not satisfied | Handle Invalid Lead |

Email format validation does not establish email ownership or deliverability.

## 6. Data Normalization Rules

| Rule ID | Business Rule |
|---|---|
| BR-DN-001 | Remove surrounding whitespace from customer names. |
| BR-DN-002 | Normalize email formatting to lowercase. |
| BR-DN-003 | Remove surrounding whitespace from company and job title fields. |
| BR-DN-004 | Normalize company size into a numerical representation. |
| BR-DN-005 | Remove surrounding whitespace from the customer inquiry. |
| BR-DN-006 | Standardize source formatting, including lowercase conversion. |
| BR-DN-007 | Preserve normalized customer information independently of AI-generated assessment fields. |

Comprehensive validation of company size and optional customer attributes remains outside the current validation scope.

## 7. AI Evidence Classification Rules

The AI assessment layer evaluates five business dimensions:

1. Service alignment.
2. Purchase readiness.
3. Budget readiness.
4. Implementation timeline.
5. Decision authority.

The AI assessment layer classifies evidence rather than calculating final business scores.

## 8. Service Alignment Rules

Service alignment establishes whether the customer's stated business requirement corresponds to supported service areas.

Supported services include:

- CRM integration.
- Workflow automation.
- Analytics.
- Revenue operations.

### 8.1 Classification Rules

| Rule ID | Condition | Expected Classification |
|---|---|---|
| BR-SA-001 | A clear and specific business requirement corresponds to supported services. | direct |
| BR-SA-002 | A potentially relevant business challenge is identified, but the specific service requirement remains unclear. | partial |
| BR-SA-003 | Supported services are mentioned only as possible solutions without an established requirement. | partial, where a relevant challenge is established |
| BR-SA-004 | The customer explicitly expresses uncertainty about the appropriate solution to a potentially relevant business challenge. | partial |
| BR-SA-005 | The customer explicitly requires services unrelated to the supported service areas. | none |
| BR-SA-006 | Insufficient evidence exists to establish even a potentially relevant service requirement. | unknown |
| BR-SA-007 | Budget, purchasing readiness, urgency, company size, job title, and decision authority must not independently establish service alignment. | Evidence-based classification required |

### 8.2 Classification Precedence

When interpreting service alignment, the assessment must distinguish:

1. Explicitly unrelated requirements.
2. Insufficient evidence of a relevant requirement.
3. Potentially relevant but uncertain requirements.
4. Clear and specific aligned requirements.

Explicit uncertainty about a potentially relevant requirement must not be overridden merely because supported services are mentioned.

Technical terminology is not required when the underlying business requirement clearly corresponds to a supported service.

### 8.3 Illustrative Decision Examples

| Customer Evidence | Classification |
|---|---|
| Requires CRM integration and automated customer workflows | direct |
| Wants to improve internal coordination but has not identified the appropriate solution | partial |
| Requires commercial kitchen equipment only | none |
| Requests contact without providing a business requirement | unknown |

These examples illustrate the decision rules rather than reproduce archived execution records.

## 9. Purchase Readiness Rules

| Rule ID | Customer Evidence | Classification | Points |
|---|---|---|---:|
| BR-PR-001 | Explicit readiness to proceed with purchasing | ready_to_purchase | 25 |
| BR-PR-002 | Active evaluation of vendors, proposals, or solutions | evaluating | 15 |
| BR-PR-003 | Preliminary exploration or research | early_research | 5 |
| BR-PR-004 | Insufficient purchasing readiness evidence | unknown | 0 |

Purchasing readiness must reflect stated evidence rather than assumed intent.

## 10. Budget Readiness Rules

| Rule ID | Customer Evidence | Classification | Points |
|---|---|---|---:|
| BR-BR-001 | Explicitly approved or established budget | approved | 20 |
| BR-BR-002 | Budget is undergoing evaluation or review | under_review | 10 |
| BR-BR-003 | Customer explicitly states that no budget has been established | not_established | 0 |
| BR-BR-004 | Insufficient budget information | unknown | 0 |

An unknown budget and an explicitly unestablished budget receive the same numerical contribution but represent different evidence conditions.

## 11. Implementation Timeline Rules

| Rule ID | Customer Evidence | Classification | Points |
|---|---|---|---:|
| BR-IT-001 | Explicit implementation timeframe within 90 days | within_90_days | 15 |
| BR-IT-002 | Implementation beyond 90 days and within six months, or an explicitly stated three-to-six-month timeframe | three_to_six_months | 10 |
| BR-IT-003 | Explicit implementation timeframe beyond six months | beyond_six_months | 5 |
| BR-IT-004 | Insufficient implementation timeline evidence | unknown | 0 |

Implementation urgency must not be inferred solely from purchasing readiness.

## 12. Decision Authority Rules

| Rule ID | Customer Evidence | Classification | Points |
|---|---|---|---:|
| BR-DA-001 | Explicit authority to approve or finalize the purchasing decision | decision_maker | 10 |
| BR-DA-002 | Explicit participation in the purchasing process without established final authority | influencer | 5 |
| BR-DA-003 | Insufficient evidence of purchasing authority | unknown | 0 |
| BR-DA-004 | Job title alone must not establish final purchasing authority. | Evidence-based classification required | N/A |

## 13. Assessment Validation Rules

The scoring engine independently validates the structured AI assessment before applying numerical business rules.

| Rule ID | Validation Requirement |
|---|---|
| BR-AV-001 | The AI assessment object must exist. |
| BR-AV-002 | The assessment must be an object and must not be an array. |
| BR-AV-003 | Each of the five scoring dimensions must contain a classification. |
| BR-AV-004 | Each scoring classification must be a string. |
| BR-AV-005 | Each classification must match a permitted value for its respective dimension. |
| BR-AV-006 | Missing or invalid assessment objects must cause execution rejection. |
| BR-AV-007 | Missing, unsupported, or incorrectly typed classifications must cause execution rejection. |

### Validation Failure Examples

| Invalid Condition | Expected Behavior |
|---|---|
| Missing AI assessment object | Reject execution |
| service_alignment = excellent | Reject execution |
| Missing budget_readiness | Reject execution |
| implementation_timeline = 90 as a number | Reject execution |

Invalid classifications must not be silently converted into valid classifications or assigned default scoring points.

A permitted `unknown` classification is not equivalent to a missing or invalid classification.

## 14. Deterministic Lead Scoring Rules

### 14.1 Scoring Model

| Dimension | Maximum Points | Relative Weight |
|---|---:|---:|
| Service Alignment | 30 | 30% |
| Purchase Readiness | 25 | 25% |
| Budget Readiness | 20 | 20% |
| Implementation Timeline | 15 | 15% |
| Decision Authority | 10 | 10% |
| Total | 100 | 100% |

### 14.2 Complete Scoring Matrix

| Dimension | Classification | Points |
|---|---|---:|
| Service Alignment | direct | 30 |
| Service Alignment | partial | 15 |
| Service Alignment | none | 0 |
| Service Alignment | unknown | 0 |
| Purchase Readiness | ready_to_purchase | 25 |
| Purchase Readiness | evaluating | 15 |
| Purchase Readiness | early_research | 5 |
| Purchase Readiness | unknown | 0 |
| Budget Readiness | approved | 20 |
| Budget Readiness | under_review | 10 |
| Budget Readiness | not_established | 0 |
| Budget Readiness | unknown | 0 |
| Implementation Timeline | within_90_days | 15 |
| Implementation Timeline | three_to_six_months | 10 |
| Implementation Timeline | beyond_six_months | 5 |
| Implementation Timeline | unknown | 0 |
| Decision Authority | decision_maker | 10 |
| Decision Authority | influencer | 5 |
| Decision Authority | unknown | 0 |

### 14.3 Calculation Rules

| Rule ID | Business Rule |
|---|---|
| BR-SC-001 | Assign points according to the validated classification for each dimension. |
| BR-SC-002 | Calculate the total lead score as the sum of the five dimension contributions. |
| BR-SC-003 | The calculated score must be an integer. |
| BR-SC-004 | The calculated score must remain within the inclusive range of 0–100. |
| BR-SC-005 | Reject calculated scores outside the permitted numerical range. |
| BR-SC-006 | Preserve each dimension's contribution within the score_breakdown object. |
| BR-SC-007 | Preserve the scoring model version and scoring methodology. |

### 14.4 Scoring Formula

Lead Score = Service Alignment Points + Purchase Readiness Points + Budget Readiness Points + Implementation Timeline Points + Decision Authority Points

The scoring model represents designed business priorities.

Its weights have not been statistically calibrated against historical conversion outcomes.

## 15. Qualification Status Rules

Qualification status is evaluated after numerical scoring.

Rules are applied in the following order.

| Rule ID | Condition | Qualification Status |
|---|---|---|
| BR-QS-001 | service_alignment = unknown | unknown |
| BR-QS-002 | service_alignment = none | unqualified |
| BR-QS-003 | service_alignment = direct AND lead_score >= 50 | qualified |
| BR-QS-004 | All remaining valid assessment combinations | potential |

### Qualification Decision Table

| Service Alignment | Score 0–49 | Score 50–79 | Score 80–100 |
|---|---|---|---|
| direct | potential | qualified | qualified |
| partial | potential | potential | potential |
| none | unqualified | unqualified | unqualified |
| unknown | unknown | unknown | unknown |

This table expresses qualification logic across score bands. Some combinations cannot be generated by the current scoring weights.

For example, partial alignment has a maximum achievable score of 85, while none and unknown have a maximum achievable score of 70.

## 16. Operational Priority Rules

Operational priority is evaluated after qualification status.

| Rule ID | Condition | Priority |
|---|---|---|
| BR-OP-001 | Qualification status is unknown or unqualified | unknown |
| BR-OP-002 | Score is at least 80 AND qualification status is qualified | high |
| BR-OP-003 | Score is at least 80 AND qualification status is potential | unknown |
| BR-OP-004 | Remaining eligible records have a score of at least 50 | medium |
| BR-OP-005 | Remaining eligible records have a score below 50 | low |

### Priority Decision Table

| Qualification Status | Score 0–49 | Score 50–79 | Score 80–100 |
|---|---|---|---|
| qualified | Not reachable under scoring rules | medium | high |
| potential | low | medium | unknown |
| unqualified | unknown | unknown | unknown |
| unknown | unknown | unknown | unknown |

The system intentionally prevents high-scoring but partially aligned opportunities from automatically receiving high sales priority.

## 17. Assessment Completeness Rules

| Rule ID | Business Rule |
|---|---|
| BR-AC-001 | Evaluate evidence availability across all five scoring dimensions. |
| BR-AC-002 | Treat classifications of unknown as missing evidence. |
| BR-AC-003 | Include unknown dimensions in the missing_evidence array. |
| BR-AC-004 | Treat explicitly negative classifications as known evidence. |
| BR-AC-005 | Calculate completeness as the percentage of known dimensions. |
| BR-AC-006 | Round the calculated completeness value to an integer. |

### Calculation

Assessment Completeness = ROUND((Known Dimensions / 5) × 100)

| Known Dimensions | Completeness |
|---:|---:|
| 0 | 0% |
| 1 | 20% |
| 2 | 40% |
| 3 | 60% |
| 4 | 80% |
| 5 | 100% |

Assessment completeness measures evidence availability, not lead quality or AI confidence.

A fully assessed lead may still be unqualified.

## 18. Operational Routing Rules

Routing evaluates the consolidated lead record after scoring, qualification, and priority assignment.

### 18.1 Routing Decision Table

| Rule ID | Score Requirement | Qualification Requirement | Priority Requirement | Destination |
|---|---|---|---|---|
| BR-RT-001 | Integer 80–100 | qualified | high | High Priority - Sales |
| BR-RT-002 | Integer 50–79 | qualified or potential | medium | Medium Priority - Qualification |
| BR-RT-003 | Integer 0–49 | potential | low | Low Priority - Nurture |
| BR-RT-004 | Any record not satisfying the preceding conditions | Any | Any | Exception - Manual Review |

All conditions within a standard routing rule must be satisfied.

### 18.2 Numerical Routing Controls

| Rule ID | Business Rule |
|---|---|
| BR-RT-005 | Standard routing destinations require integer numerical scores. |
| BR-RT-006 | Negative scores must not enter standard routing destinations. |
| BR-RT-007 | Scores above 100 must not enter standard routing destinations. |
| BR-RT-008 | Decimal scores must not enter standard routing destinations. |
| BR-RT-009 | String representations of numerical scores must not enter standard routing destinations. |
| BR-RT-010 | Null scores must not enter standard routing destinations. |
| BR-RT-011 | Conflicting qualification and priority combinations must enter the exception output when no standard rule is satisfied. |

### 18.3 Exception Handling Distinction

The architecture distinguishes between two forms of exception handling.

| Exception Type | System Behavior |
|---|---|
| Invalid assessment structure or classification | Reject execution within the scoring engine |
| Unmatched or conflicting routing record | Direct record to Exception - Manual Review |

Rejected scoring records do not automatically proceed to the manual review routing output.

The manual review output is currently a logical destination rather than a persistent human review queue.

## 19. Business Rules Boundary Analysis

The following scenarios represent the controlled Business Rules Test Lab population.

| Test ID | Expected Score | Qualification | Priority | Completeness |
|---|---:|---|---|---:|
| FP-BVA-001 | 0 | unknown | unknown | 0% |
| FP-BVA-002 | 45 | potential | low | 60% |
| FP-BVA-003 | 50 | qualified | medium | 80% |
| FP-BVA-004 | 75 | qualified | medium | 80% |
| FP-BVA-005 | 80 | qualified | high | 100% |
| FP-BVA-006 | 100 | qualified | high | 100% |
| FP-BVA-007 | 85 | potential | unknown | 100% |
| FP-BVA-008 | 70 | unqualified | unknown | 100% |

Recorded validation results:

- Eight of eight test cases passed.
- Thirty-two of thirty-two assertions passed.
- Zero failed assertions in the recorded passing execution.

These tests validate defined scenarios rather than every possible classification combination.

## 20. Routing Boundary and Exception Analysis

| Test ID | Score Input | Qualification | Priority | Expected Route |
|---|---|---|---|---|
| FP-RT-001 | 0 | potential | low | Low |
| FP-RT-002 | 49 | potential | low | Low |
| FP-RT-003 | 50 | qualified | medium | Medium |
| FP-RT-004 | 79 | qualified | medium | Medium |
| FP-RT-005 | 80 | qualified | high | High |
| FP-RT-006 | 100 | qualified | high | High |
| FP-RT-007 | 85 | potential | unknown | Manual |
| FP-RT-008 | 70 | unqualified | unknown | Manual |
| FP-RT-009 | 0 | unknown | unknown | Manual |
| FP-RT-010 | -1 | potential | low | Manual |
| FP-RT-011 | 101 | qualified | high | Manual |
| FP-RT-012 | 80.5 | qualified | high | Manual |
| FP-RT-013 | String "80" | qualified | high | Manual |
| FP-RT-014 | null | qualified | high | Manual |
| FP-RT-015 | 90 | qualified | low | Manual |
| FP-RT-016 | 90 | unqualified | high | Manual |

### Expected Routing Distribution

| Destination | Expected Records |
|---|---:|
| High | 2 |
| Medium | 2 |
| Low | 2 |
| Manual | 10 |
| Total | 16 |

Recorded validation results:

- Sixteen of sixteen routing scenarios passed.
- Six of six routing quality controls passed.
- No missing, duplicate, or unexpected test records.
- Expected and actual routing distributions matched.

The test population deliberately includes score values and combinations that cannot originate from the valid scoring engine.

This isolates routing validation from upstream scoring behavior.

## 21. AI Governance Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-GV-001 | Customer inquiries must be treated as untrusted business data. |
| BR-GV-002 | Instructions embedded within customer inquiries must not override assessment instructions. |
| BR-GV-003 | Missing customer evidence must not be fabricated. |
| BR-GV-004 | Assessment classifications must use permitted values. |
| BR-GV-005 | AI must not determine final numerical lead scores. |
| BR-GV-006 | AI must not independently assign final qualification status or operational priority. |
| BR-GV-007 | AI-generated next-action recommendations remain advisory. |
| BR-GV-008 | Deterministic business rules must govern final routing eligibility. |

These rules describe implemented design controls and intended behavior.

Prompt injection resistance and repeated-inquiry consistency require additional validation before stronger reliability claims can be made.

## 22. Requirements Traceability

| Business Rule Category | Related Functional Requirements |
|---|---|
| Intake Validation | FR-001, FR-002 |
| Data Normalization | FR-003 |
| AI Evidence Classification | FR-004, FR-005 |
| Assessment Validation | FR-006 |
| Deterministic Scoring | FR-007, FR-015 |
| Qualification Status | FR-008 |
| Operational Priority | FR-009 |
| Assessment Completeness | FR-010, FR-011 |
| Record Preparation | FR-012 |
| Operational Routing | FR-013, FR-014 |
| Quality Assurance | FR-016 |

Functional requirement identifiers correspond to the Business Requirements Document.

## 23. Business Rules Change Management

Changes to business rules should follow a controlled process:

1. Identify the business requirement or decision defect.
2. Document the proposed rule change.
3. Evaluate affected classifications and downstream decisions.
4. Update the relevant workflow component.
5. Update corresponding isolated test components.
6. Execute applicable boundary and regression tests.
7. Compare expected and actual results.
8. Record defects and remediation actions.
9. Update affected documentation and version references.
10. Preserve supporting implementation and validation evidence.

This process represents the recommended change management approach. An automated deployment approval pipeline is not currently implemented.

## 24. Known Limitations

- AI evidence classifications remain probabilistic.
- Classification rules depend on prompt interpretation and available customer evidence.
- Scoring weights are designed rather than empirically calibrated.
- Component tests do not cover every possible assessment combination.
- Isolated testing workflows require synchronization with primary workflow changes.
- Prompt injection validation remains incomplete.
- Repeated-inquiry consistency validation remains incomplete.
- Production exception queues and automated remediation are not implemented.
- Actual business conversion outcomes have not been measured.

## 25. Supporting Evidence

### Business and Technical Documentation

- [Business Requirements Document](business-requirements.md)
- [System Architecture](system-architecture.md)
- [Data Dictionary](data-dictionary.md)
- [AI Governance and Risk Controls](ai-governance.md)

### Workflow Implementation

- [FlowPilot V1.2 Workflow](../workflows/flowpilot-v1.2.json)
- [FlowPilot V1.1 Workflow](../workflows/flowpilot-v1.1.json)

### Quality Assurance Workflows

- [Business Rules Test Lab](../workflows/business-rules-test-lab.json)
- [Routing Test Lab](../workflows/routing-test-lab.json)
- [Invalid Classification Test Lab](../workflows/invalid-classification-test-lab.json)

### Quality Assurance Documentation

- [Test Case Matrix](../testing/test-case-matrix.md)
- [Defect Register](../testing/defect-register.md)

### Structured QA Evidence

- [Business Rules QA Report](../testing/test-results/business-rules-qa-report-v1.2.json)
- [Routing QA Report](../testing/test-results/routing-qa-report-v1.2.json)
- [Invalid Classification Rejection](../testing/test-results/invalid-classification-rejection.json)

### Visual Implementation Evidence

- [Lead Scoring Weights](../assets/screenshots/architecture/06-lead-scoring-weights.png)
- [Scoring Business Rules](../assets/screenshots/architecture/07b-scoring-business-rules.png)
- [Lead Qualification Logic](../assets/screenshots/architecture/09a-lead-qualification-logic.png)
- [Lead Priority Logic](../assets/screenshots/architecture/09b-lead-priority-logic.png)
- [Routing Business Rules](../assets/screenshots/architecture/10a-routing-business-rules.png)
- [Business Rules QA Results](../assets/screenshots/architecture/12-business-rules-qa-results.png)
- [Routing QA Results](../assets/screenshots/architecture/14-routing-qa-results.png)
- [Complete Visual Evidence Library](../assets/screenshots/architecture/)

### Project Navigation

- [Documentation Index](README.md)
- [Main Project Overview](../README.md)

## 26. Document Summary

FlowPilot Version 1.2 establishes an explicit business decision framework combining AI-assisted evidence interpretation with deterministic scoring, qualification, prioritization, and routing.

The business rules support transparent operational decisions, structured exception handling, requirements traceability, and measurable component-level validation.

Future development will extend these controls through additional governance testing, CRM integration, persistent data management, and operational performance measurement.
