# FlowPilot — Data Dictionary

## 1. Document Information

| Attribute | Description |
|---|---|
| Project | FlowPilot Revenue Intelligence OS |
| Version | 1.2 |
| Author | Rajahnah Matra |
| Document | Data Dictionary and Data Contract Specification |
| Status | Active Development |
| Last Updated | December 2026 |

## 2. Purpose

This document defines the data elements, permitted classifications, field types, transformation requirements, and calculated outputs supporting FlowPilot Version 1.2.

The data dictionary establishes a consistent reference for:

- Data intake and validation.
- Customer information normalization.
- AI assessment contracts.
- Deterministic scoring.
- Operational routing.
- Quality assurance.
- Future CRM and database integrations.
- Business intelligence and reporting.

## 3. Data Architecture Overview

FlowPilot processes information across three primary data categories.

| Data Category | Field Count | Source |
|---|---:|---|
| Customer Information | 8 | Inbound lead request |
| AI Assessment | 8 | Structured AI output |
| Business Decision Outputs | 8 | Deterministic scoring engine |
| Total | 24 | Consolidated lead record |

The final lead record combines these categories into a standardized, flat record structure.

## 4. Customer Information

### 4.1 Customer Data Dictionary

| Field Name | Data Type | Required for Intake | Description |
|---|---|---|---|
| first_name | String | Yes | Lead's first name |
| last_name | String | Yes | Lead's last name |
| email | String | Yes | Lead's email address |
| company | String | Yes | Organization associated with the lead |
| job_title | String | No | Lead's stated professional title |
| company_size | Number | No | Numerical representation of organization size |
| inquiry | String | Yes | Customer-provided business inquiry |
| source | String | No | Lead acquisition source |

Data types represent the intended normalized record structure. Optional intake fields do not necessarily have comprehensive validation controls.

### 4.2 Validation and Normalization Rules

| Field | Validation or Transformation |
|---|---|
| first_name | Must not be blank; trim surrounding whitespace |
| last_name | Must not be blank; trim surrounding whitespace |
| email | Must satisfy configured email format validation; normalize to lowercase |
| company | Must not be blank; trim surrounding whitespace |
| job_title | Trim surrounding whitespace |
| company_size | Normalize to a numerical representation |
| inquiry | Must not be blank; trim surrounding whitespace |
| source | Normalize formatting, including lowercase conversion |

Email format validation does not verify mailbox ownership, deliverability, or identity.

Company size normalization does not establish comprehensive numerical range validation.

### 4.3 Customer Data Ownership

Customer information originates from the inbound request.

The AI assessment layer interprets customer evidence but is not responsible for generating or replacing customer identity fields.

The final record retrieves customer information from the normalization stage.

## 5. AI Assessment Data Dictionary

The AI assessment contract contains eight required structured fields.

| Field Name | Data Type | Description |
|---|---|---|
| service_alignment | String — Enum | Alignment between customer requirements and supported services |
| purchase_readiness | String — Enum | Evidence of purchasing readiness |
| budget_readiness | String — Enum | Evidence of budget status |
| implementation_timeline | String — Enum | Expected implementation timeframe |
| decision_authority | String — Enum | Evidence of purchasing decision authority |
| business_need | String | Summary of the identified business requirement |
| assessment_reason | String | Explanation of the evidence supporting the assessment |
| recommended_next_action | String | Advisory recommendation for subsequent engagement |

The first five fields are constrained classifications.

The remaining three fields provide descriptive business context and do not directly contribute numerical scoring points.

## 6. Classification Reference Tables

### 6.1 Service Alignment

| Permitted Value | Definition | Points |
|---|---|---:|
| direct | Clear, specific requirement aligned with supported services | 30 |
| partial | Potentially relevant business challenge with an unclear or uncertain service requirement | 15 |
| none | Explicit requirement unrelated to supported services | 0 |
| unknown | Insufficient evidence to establish service alignment | 0 |

Supported service areas include CRM integration, workflow automation, analytics, and revenue operations.

Purchasing readiness, budget, urgency, organization size, and job title must not independently establish service alignment.

### 6.2 Purchase Readiness

| Permitted Value | Definition | Points |
|---|---|---:|
| ready_to_purchase | Explicit evidence of readiness to proceed with purchasing | 25 |
| evaluating | Actively evaluating solutions, vendors, or proposals | 15 |
| early_research | Exploring possible solutions or conducting preliminary research | 5 |
| unknown | Insufficient purchasing readiness evidence | 0 |

### 6.3 Budget Readiness

| Permitted Value | Definition | Points |
|---|---|---:|
| approved | Explicitly approved or established purchasing budget | 20 |
| under_review | Budget is being evaluated or reviewed | 10 |
| not_established | Explicit evidence that a budget has not been established | 0 |
| unknown | Insufficient budget information | 0 |

An unknown budget is distinct from an explicitly unestablished budget.

### 6.4 Implementation Timeline

| Permitted Value | Definition | Points |
|---|---|---:|
| within_90_days | Explicit implementation timeframe within 90 days | 15 |
| three_to_six_months | Implementation beyond 90 days and within six months, or an explicitly stated three-to-six-month timeframe | 10 |
| beyond_six_months | Explicit implementation timeframe beyond six months | 5 |
| unknown | Insufficient implementation timeline evidence | 0 |

### 6.5 Decision Authority

| Permitted Value | Definition | Points |
|---|---|---:|
| decision_maker | Explicit authority to approve or finalize the purchasing decision | 10 |
| influencer | Explicit involvement in the purchasing process without established final authority | 5 |
| unknown | Insufficient evidence of purchasing authority | 0 |

Job title alone must not establish decision-making authority.

## 7. Business Decision Output Dictionary

The scoring engine generates eight additional fields.

| Field Name | Data Type | Description |
|---|---|---|
| lead_score | Integer | Total weighted lead score between 0 and 100 |
| qualification_status | String — Enum | Business qualification classification |
| priority | String — Enum | Operational lead priority |
| score_breakdown | Object | Points contributed by each assessment dimension |
| missing_evidence | Array of Strings | Assessment dimensions classified as unknown |
| assessment_completeness | Integer | Percentage of assessment dimensions with known classifications |
| scoring_model_version | String | Identifier of the scoring model version |
| scoring_method | String | Identifier of the scoring methodology |

These fields are calculated by deterministic business logic rather than generated by the AI model.

## 8. Calculated Field Specifications

### 8.1 Lead Score

Field: `lead_score`

Data type: Integer

Permitted range: 0–100

Calculation:

Lead Score = Service Alignment Points + Purchase Readiness Points + Budget Readiness Points + Implementation Timeline Points + Decision Authority Points

Maximum contribution by dimension:

| Dimension | Maximum Points |
|---|---:|
| Service Alignment | 30 |
| Purchase Readiness | 25 |
| Budget Readiness | 20 |
| Implementation Timeline | 15 |
| Decision Authority | 10 |
| Total | 100 |

The lead score represents a designed business prioritization model rather than a statistically calibrated probability of conversion.

### 8.2 Qualification Status

Field: `qualification_status`

| Permitted Value | Definition |
|---|---|
| qualified | Direct service alignment and lead score of at least 50 |
| potential | Remaining eligible assessments that are neither qualified, unqualified, nor unknown |
| unqualified | Explicitly unrelated service requirement |
| unknown | Insufficient evidence to establish service alignment |

Service alignment determines qualification eligibility independently of purchasing readiness and numerical score.

### 8.3 Operational Priority

Field: `priority`

| Permitted Value | Definition |
|---|---|
| high | Qualified lead with score of at least 80 |
| medium | Qualified or potential lead with score between 50 and 79 |
| low | Potential lead with score below 50 |
| unknown | Unknown or unqualified lead, or a potential lead with score of at least 80 |

A high numerical score does not automatically establish high operational priority.

### 8.4 Score Breakdown

Field: `score_breakdown`

Data type: Object

The object contains the numerical contribution of each scoring dimension.

Illustrative example:

```json
{
  "service_alignment": 30,
  "purchase_readiness": 15,
  "budget_readiness": 10,
  "implementation_timeline": 10,
  "decision_authority": 0
}
```

The sum of these values equals the calculated lead score.

### 8.5 Missing Evidence

Field: `missing_evidence`

Data type: Array of Strings

Permitted array elements:

- service_alignment
- purchase_readiness
- budget_readiness
- implementation_timeline
- decision_authority

Only dimensions classified as `unknown` are included.

Illustrative example:

```json
[
  "decision_authority"
]
```

An empty array indicates that none of the five scoring dimensions is classified as unknown.

### 8.6 Assessment Completeness

Field: `assessment_completeness`

Data type: Integer

Permitted range: 0–100

Calculation:

Assessment Completeness = ROUND((Known Dimensions / Total Dimensions) × 100)

Total dimensions: 5

| Known Dimensions | Assessment Completeness |
|---:|---:|
| 0 | 0% |
| 1 | 20% |
| 2 | 40% |
| 3 | 60% |
| 4 | 80% |
| 5 | 100% |

Assessment completeness measures classification evidence availability.

It does not measure AI confidence, lead quality, or conversion probability.

An explicitly negative classification, such as `none` or `not_established`, is considered known evidence.

### 8.7 Scoring Model Metadata

| Field | Current Value | Purpose |
|---|---|---|
| scoring_model_version | 1.2 | Identify the applicable scoring model |
| scoring_method | deterministic_weighted | Identify the calculation methodology |

These fields support future version tracking and analytical comparisons.

## 9. Consolidated Lead Record Schema

The Prepare Lead Record component combines normalized customer information with validated AI assessment and deterministic scoring outputs.

| Field Group | String Fields | Number Fields | Object Fields | Array Fields | Total |
|---|---:|---:|---:|---:|---:|
| Customer Information | 7 | 1 | 0 | 0 | 8 |
| AI Assessment | 8 | 0 | 0 | 0 | 8 |
| Business Decision Outputs | 4 | 2 | 1 | 1 | 8 |
| Total | 19 | 3 | 1 | 1 | 24 |

The three numerical fields are:

- company_size
- lead_score
- assessment_completeness

The object field is `score_breakdown`.

The array field is `missing_evidence`.

## 10. Illustrative Consolidated Lead Record

The following synthetic example demonstrates the expected Version 1.2 record structure. It is not presented as an archived execution result.

```json
{
  "first_name": "Olivia",
  "last_name": "Bennett",
  "email": "olivia.bennett@example.com",
  "company": "Meridian Business Solutions",
  "job_title": "Director of Operations",
  "company_size": 120,
  "inquiry": "We are evaluating CRM integration and workflow automation. Our budget is under review and implementation is expected in three to six months.",
  "source": "website",
  "service_alignment": "direct",
  "purchase_readiness": "evaluating",
  "budget_readiness": "under_review",
  "implementation_timeline": "three_to_six_months",
  "decision_authority": "unknown",
  "business_need": "CRM integration and workflow automation",
  "assessment_reason": "The inquiry identifies aligned services, active evaluation, budget review, and an implementation timeframe. Final purchasing authority is not established.",
  "recommended_next_action": "Schedule a qualification discussion to clarify requirements and purchasing authority.",
  "lead_score": 65,
  "qualification_status": "qualified",
  "priority": "medium",
  "score_breakdown": {
    "service_alignment": 30,
    "purchase_readiness": 15,
    "budget_readiness": 10,
    "implementation_timeline": 10,
    "decision_authority": 0
  },
  "missing_evidence": [
    "decision_authority"
  ],
  "assessment_completeness": 80,
  "scoring_model_version": "1.2",
  "scoring_method": "deterministic_weighted"
}
```

Expected logical routing destination: Medium Priority — Qualification.

## 11. Data Lineage

| Data Element | Origin | Transformation or Processing | Final Destination |
|---|---|---|---|
| Customer identity fields | Webhook request | Extraction, validation, normalization | Consolidated lead record |
| Company information | Webhook request | Extraction and normalization | Consolidated lead record |
| Customer inquiry | Webhook request | Validation and normalization | AI assessment and consolidated record |
| Assessment classifications | AI assessment | Structured output and classification validation | Scoring engine and consolidated record |
| Business context fields | AI assessment | Structured output parsing | Consolidated lead record |
| Lead score | Scoring engine | Weighted calculation | Consolidated record and routing |
| Qualification status | Scoring engine | Business eligibility rules | Consolidated record and routing |
| Priority | Scoring engine | Business prioritization rules | Consolidated record and routing |
| Score breakdown | Scoring engine | Dimension-level point assignment | Consolidated lead record |
| Missing evidence | Scoring engine | Unknown classification detection | Consolidated lead record |
| Assessment completeness | Scoring engine | Known dimension calculation | Consolidated lead record |
| Model metadata | Scoring engine | Fixed version and method identifiers | Consolidated lead record |

Routing destinations are logical workflow outputs rather than persistent database records.

## 12. Data Quality and Validation Controls

| Control | Processing Layer | Expected Behavior |
|---|---|---|
| Required-field validation | Intake validation | Prevent incomplete required customer records from progressing |
| Email format validation | Intake validation | Reject incorrectly formatted email addresses |
| Data normalization | Normalization | Standardize supported customer fields |
| Structured assessment contract | AI assessment | Require expected assessment fields and permitted classifications |
| Assessment object validation | Scoring engine | Reject missing or invalid assessment objects |
| Classification validation | Scoring engine | Reject missing, unsupported, or incorrectly typed classifications |
| Numerical score validation | Scoring engine | Require integer score within the permitted range |
| Evidence completeness | Scoring engine | Identify unknown assessment dimensions |
| Routing consistency | Routing | Evaluate score, qualification, and priority together |
| Record reconciliation | Routing Test Lab | Detect missing, duplicate, and unexpected test records |

The record reconciliation controls apply to the controlled routing test population. Production lead deduplication is not currently implemented.

## 13. Missing Data and Unknown Classification Policy

FlowPilot distinguishes between missing evidence and explicitly negative evidence.

| Scenario | Expected Treatment |
|---|---|
| No budget information provided | budget_readiness = unknown |
| Customer explicitly has no established budget | budget_readiness = not_established |
| No identifiable service requirement | service_alignment = unknown |
| Explicitly unrelated service requirement | service_alignment = none |
| No evidence of final purchasing authority | decision_authority = unknown |
| Missing classification field | Reject assessment |
| Unsupported classification value | Reject assessment |
| Missing assessment object | Reject assessment |

Unknown classifications are permitted values.

Missing or invalid classifications are validation failures.

These conditions must not be treated as equivalent.

## 14. Quality Assurance Data Structures

### 14.1 Business Rules Test Lab

| Field | Data Type | Purpose |
|---|---|---|
| test_id | String | Unique test scenario identifier |
| description | String | Test scenario description |
| output | Object | Synthetic assessment supplied to the scoring engine |
| expected | Object | Expected scoring and classification results |
| actual | Object | Observed scoring and classification results |
| assertions | Array | Individual expected-versus-actual comparisons |
| test_status | String | PASS or FAIL |

### 14.2 Routing Test Lab

| Field | Data Type | Purpose |
|---|---|---|
| test_id | String | Unique routing scenario identifier |
| description | String | Test scenario description |
| lead_score | Variable | Score input, including deliberately invalid types |
| qualification_status | String | Qualification input |
| priority | String | Priority input |
| expected_route | String | Expected routing destination |
| actual_route | String | Observed routing destination |
| test_status | String | PASS or FAIL |

Routing test fixtures deliberately include invalid numerical values and types to validate exception handling.

Permitted route labels within the QA report are:

- High
- Medium
- Low
- Manual

These abbreviated labels are used for test reconciliation rather than as the full operational output names.

### 14.3 Invalid Classification Test Lab

| Field | Data Type | Purpose |
|---|---|---|
| test_id | String | Negative test identifier |
| description | String | Invalid assessment scenario |
| expected | Object | Expected rejection behavior |

The current published workflow preserves FP-IC-004, which deliberately omits the AI assessment object.

The expected rejection is an execution error rather than a successfully scored lead record.

## 15. Data Privacy and Security Considerations

Customer lead information may contain personally identifiable information, including names and email addresses.

Current portfolio practices and publication requirements include:

- Synthetic customer records for controlled testing.
- Preparation of sanitized workflow exports.
- Exclusion of sensitive API credentials from public implementation files.
- Removal of environment-specific workflow metadata where applicable.
- Separation of public documentation from private runtime configuration.

Final verification of published workflow files and supporting evidence remains part of the repository security review.

Production implementation would require additional controls for:

- Data retention.
- Access management.
- Encryption.
- Consent and lawful processing.
- Sensitive information handling.
- AI provider data processing.
- Audit logging.
- Secure credential management.

These production controls are not represented as fully implemented.

## 16. Proposed Future Data Extensions

The following fields are candidates for future CRM, database, and reporting integration.

| Proposed Field | Intended Type | Purpose |
|---|---|---|
| lead_id | String | Persistent unique lead identifier |
| created_at | Timestamp | Initial lead creation time |
| assessed_at | Timestamp | Assessment execution time |
| routing_destination | String | Persisted operational destination |
| exception_reason | String | Explanation of exception assignment |
| processing_status | String | Operational processing state |
| crm_record_id | String | External CRM record identifier |
| review_status | String | Human review state |
| reviewed_at | Timestamp | Human review completion time |
| assessment_version | String | AI assessment contract or prompt version |
| conversion_status | String | Downstream business outcome |
| processing_duration_ms | Number | Workflow processing duration |

These are proposed extensions and are not part of the implemented 24-field Version 1.2 lead record.

## 17. Supporting Documentation

### Business and Technical Specifications

- [Business Requirements Document](business-requirements.md)
- [System Architecture](system-architecture.md)
- [Business Rules Specification](business-rules.md)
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

### Project Navigation

- [Visual Evidence Library](../assets/screenshots/architecture/)
- [Documentation Index](README.md)
- [Main Project Overview](../README.md)

## 18. Document Summary

The FlowPilot data dictionary establishes a consistent reference for customer information, structured AI classifications, deterministic business outputs, and quality assurance records.

The Version 1.2 data architecture supports explainable decision-making and establishes a foundation for future CRM integration, persistent data storage, SQL-based analytics, and business intelligence reporting.
