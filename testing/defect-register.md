# FlowPilot — Defect Register and Incident Management

## 1. Document Information

| Attribute | Description |
|---|---|
| Project | FlowPilot Revenue Intelligence OS |
| Version | 1.2 |
| Author | Rajahnah Matra |
| Document | Defect Register and Incident Management |
| Status | Active Development |
| Last Updated | December 15, 2026 |

## 2. Purpose

This document records observed defects, technical incidents, corrective actions, change requests, validation outcomes, and unresolved issues identified during the development and testing of FlowPilot.

The defect management framework supports:

- Structured problem identification.
- Root cause investigation.
- Business impact assessment.
- Corrective action documentation.
- Requirements refinement.
- Regression testing.
- Incident management.
- Technical risk management.
- Continuous improvement.

## 3. Issue Classification Framework

| Classification | Definition |
|---|---|
| Functional Defect | System behavior does not satisfy an expected functional requirement |
| Configuration Defect | Incorrect workflow configuration or component connectivity |
| Semantic Classification Defect | AI-generated classification does not accurately reflect the intended business rules |
| Test Harness Defect | Testing configuration or logic produces unreliable validation results |
| Test Specification Defect | Incorrect expected outcome relative to established business rules |
| External Service Incident | An external dependency interrupts system execution |
| Change Request | Proposed or implemented modification to system behavior or configuration |
| Known Limitation | Documented capability or control that remains incomplete |
| Expected Rejection | Intended execution failure caused by deliberately invalid input |

Expected rejections are not classified as defects when observed behavior matches the defined validation requirements.

## 4. Severity Classification

| Severity | Definition |
|---|---|
| Critical | Prevents essential system operation or introduces substantial security or data integrity risk |
| High | Materially affects business decisions, processing reliability, or validation integrity |
| Medium | Affects a specific component or test scenario without invalidating the entire architecture |
| Low | Minor issue with limited functional or operational impact |

Severity assignments represent qualitative portfolio assessments rather than formally approved enterprise incident classifications.

## 5. Issue Status Definitions

| Status | Definition |
|---|---|
| Open | Issue identified but not resolved |
| Under Investigation | Root cause or corrective action remains under evaluation |
| Remediated | Corrective action implemented |
| Closed | Corrective action validated through applicable retesting |
| Closed — Scoped | Corrective action validated for the defined test population, with broader residual risk remaining |
| Blocked | Further investigation or validation depends on an unavailable resource |
| Pending | Required investigation or validation has not yet been completed |
| Monitoring Required | Mitigation implemented or successful subsequent behavior observed, but sustained effectiveness or root cause remains unverified |
| Deferred | Resolution or enhancement assigned to future development |

## 6. Defect Register Summary

| Defect ID | Description | Category | Severity | Status |
|---|---|---|---|---|
| FP-DEF-001 | Missing workflow connection caused downstream expression failure | Configuration | High | Closed |
| FP-DEF-002 | PowerShell string interpolation altered synthetic budget evidence | Test Harness | Medium | Closed |
| FP-DEF-003 | AI incorrectly classified uncertain service requirements as direct alignment | Semantic Classification | High | Closed — Scoped |
| FP-DEF-004 | Incomplete scoring QA result aggregation | Test Harness | High | Monitoring Required |
| FP-DEF-005 | Incorrect manual routing result field configuration | Configuration / Test Harness | Medium | Closed |
| FP-DEF-006 | Incorrect TC09 expected service alignment and score | Test Specification | Medium | Closed — Scoped |

FP-DEF-005 is assigned retrospectively for documentation purposes.

FP-DEF-004 remains subject to monitoring because the original underlying cause was not conclusively established.

## 7. Detailed Defect Records

### 7.1 FP-DEF-001 — Workflow Connectivity and Expression Failure

| Attribute | Description |
|---|---|
| Defect ID | FP-DEF-001 |
| Affected Version | V1.1 |
| Category | Workflow Configuration |
| Severity | High |
| Status | Closed |
| Affected Components | Normalize Lead, AI Lead Qualification, Prepare Qualified Lead, Route Lead |

#### Observed Behavior

During workflow testing, downstream execution encountered an expression error indicating that no path existed back to a referenced workflow node.

Observed error:

`No path back to referenced node`

The AI assessment also produced an unexpected zero-score and unknown qualification outcome during investigation.

#### Expected Behavior

Validated and normalized customer information should progress through AI assessment, record preparation, and routing without unresolved upstream references.

#### Root Cause

A required workflow connection between Normalize Lead and AI Lead Qualification was missing.

This interrupted the intended execution path and prevented downstream expressions from reliably accessing required upstream information.

#### Corrective Action

- Reconnect Normalize Lead to AI Lead Qualification.
- Restore the intended workflow execution sequence.
- Execute the workflow using a fresh controlled lead request.
- Verify downstream record preparation and routing.

#### Validation Outcome

Subsequent execution successfully processed the synthetic lead and produced the expected high-priority routing outcome.

The observed connectivity defect was resolved.

#### Business Impact

An interrupted execution path could prevent valid leads from receiving appropriate qualification and routing decisions.

#### Lessons Learned

- Validate component connectivity before investigating downstream expression failures.
- Confirm upstream execution paths when using cross-node data references.
- Retest the complete workflow after correcting connectivity issues.

---

### 7.2 FP-DEF-002 — Test Input Budget Evidence Alteration

| Attribute | Description |
|---|---|
| Defect ID | FP-DEF-002 |
| Affected Version | V1.2 |
| Category | Test Harness |
| Severity | Medium |
| Status | Closed |
| Related Test | TC02 |
| Affected Component | PowerShell webhook test request |

#### Observed Behavior

A synthetic customer inquiry included an approved budget of $75,000.

During test execution, the numerical budget evidence was altered because PowerShell interpreted the dollar sign within a double-quoted string.

The intended customer inquiry was therefore not transmitted exactly as designed.

#### Expected Behavior

The webhook request should preserve the complete synthetic customer inquiry, including monetary values and other business evidence.

#### Root Cause

PowerShell variable interpolation occurred within a double-quoted inquiry string containing a dollar-prefixed monetary value.

#### Corrective Action

- Use a single-quoted inquiry string where appropriate.
- Convert the request body to JSON.
- Inspect the generated request body before transmission.
- Verify that the webhook receives the intended monetary evidence.

#### Validation Outcome

The corrected test execution preserved the $75,000 budget within the customer inquiry.

The lead produced the expected score of 100, qualified status, and high priority.

The original scoring outcome was not materially changed by the corrected budget amount because the inquiry still contained approved-budget evidence.

#### Business Impact

Altered test inputs can invalidate test assumptions and create misleading conclusions about AI classification accuracy.

#### Lessons Learned

- Validate the test payload before evaluating application behavior.
- Distinguish test harness defects from application defects.
- Preserve exact monetary and business evidence during API testing.

---

### 7.3 FP-DEF-003 — Incorrect Service Alignment Classification

| Attribute | Description |
|---|---|
| Defect ID | FP-DEF-003 |
| Affected Version | V1.2 |
| Category | Semantic Classification / Requirements Interpretation |
| Severity | High |
| Status | Closed — Scoped |
| Related Tests | TC06, TC06-R1, TC06-R2, REG01–REG05 |
| Affected Component | AI Lead Assessment |

#### Observed Behavior

A synthetic customer described general operational challenges, substantial purchasing readiness, approved funding, and an urgent implementation timeframe.

However, the customer had not established whether CRM integration, analytics, automation, or another solution was appropriate.

The AI classified the service alignment as direct.

This produced a high-priority sales outcome despite the uncertainty surrounding the customer's actual service requirement.

#### Expected Behavior

The inquiry should be classified as partial service alignment because a potentially relevant business challenge exists but the appropriate service requirement remains uncertain.

Purchasing readiness, budget, urgency, and decision authority should not override service alignment eligibility.

#### Expected Versus Actual Results

| Attribute | Initial Actual Outcome | Expected Outcome |
|---|---|---|
| Service Alignment | direct | partial |
| Lead Score | 100 | 85 |
| Qualification Status | qualified | potential |
| Priority | high | unknown |
| Assessment Completeness | 100% | 100% |
| Routing Destination | High Priority — Sales | Exception — Manual Review |

#### Root Cause Assessment

The observed behavior was consistent with insufficiently precise service alignment classification instructions.

The AI output satisfied the permitted classification structure, but the selected classification did not reflect the intended business interpretation.

The deterministic scoring engine correctly calculated the score associated with the classifications it received.

The defect therefore originated in semantic classification rather than numerical scoring.

#### Corrective Action

Change request FP-CR-002 introduced a refinement to the service alignment assessment instructions.

The revised instructions:

- Distinguish specific aligned requirements from general operational challenges.
- Prevent references to supported services from automatically establishing direct alignment.
- Preserve partial alignment when the customer expresses uncertainty about the appropriate solution.
- Prevent purchasing readiness, budget, urgency, company size, job title, and decision authority from independently determining service alignment.

#### Retest Outcome

| Attribute | Retested Outcome |
|---|---|
| Test ID | TC06-R2 |
| Service Alignment | partial |
| Lead Score | 85 |
| Qualification Status | potential |
| Priority | unknown |
| Assessment Completeness | 100% |
| Routing Destination | Exception — Manual Review |
| Validation Status | PASS |

#### Regression Testing

| Regression Test | Expected Score | Recorded Score | Status |
|---|---:|---:|---|
| REG01 | 65 | 65 | PASS |
| REG02 | 100 | 100 | PASS |
| REG03 | 35 | 35 | PASS |
| REG04 | 70 | 70 | PASS |
| REG05 | 0 | 0 | PASS |

All five subsequent regression scenarios produced their expected classification and decision outcomes.

#### Business Impact

Incorrect service alignment could direct unsuitable or insufficiently defined opportunities into sales workflows.

Potential consequences include:

- Misallocation of sales resources.
- Premature customer engagement.
- Reduced qualification consistency.
- Misleading prioritization.
- Increased manual correction requirements.

These are potential business impacts rather than measured production outcomes.

#### Lessons Learned

- Structured output validity does not establish semantic accuracy.
- Deterministic calculations cannot independently correct inaccurate upstream classifications.
- Business requirements must define ambiguous classification conditions explicitly.
- Prompt modifications should be followed by targeted retesting and regression validation.
- Qualification eligibility must remain separate from purchasing capacity.

#### Residual Risk

The observed scenario was corrected, but AI classifications remain probabilistic.

The defect is considered closed for the tested scenario rather than universally eliminated across all possible customer inquiries.

---

### 7.4 FP-DEF-004 — Incomplete QA Result Aggregation

| Attribute | Description |
|---|---|
| Defect ID | FP-DEF-004 |
| Affected Version | V1.2 |
| Category | Test Harness / Result Aggregation |
| Severity | High |
| Status | Monitoring Required |
| Affected Workflow | Business Rules Test Lab |
| Affected Components | Validate Test Results, Test Summary |

#### Observed Behavior

The Business Rules Test Lab was designed to process eight test cases and thirty-two assertions.

An initial summary execution reported only one test case and four assertions.

Although the reported individual assertions passed, the overall report failed because the expected test population was incomplete.

#### Expected Behavior

The consolidated report should evaluate:

- Eight test cases.
- Four assertions per test case.
- Thirty-two total assertions.
- Complete aggregation of expected and actual results.

#### Investigation

The upstream validation component was inspected and confirmed to contain eight test results.

The Test Summary component was inspected to verify its intended execution mode and aggregation behavior.

#### Root Cause Status

The precise underlying cause of the incomplete initial aggregation was not conclusively established.

No verified configuration change was recorded as the definitive correction.

The issue did not recur during the subsequent successful execution.

#### Validation Outcome

| Metric | Initial Incomplete Report | Subsequent Complete Report |
|---|---:|---:|
| Total Test Cases | 1 | 8 |
| Total Assertions | 4 | 32 |
| Overall Status | FAIL | PASS |

Subsequent executions produced the expected complete test population.

The latest archived passing report records eight successful test cases and thirty-two successful assertions.

#### Existing Mitigation

The Test Summary component checks expected test and assertion counts before reporting an overall passing status.

An incomplete test population therefore cannot be represented as a successful complete suite under the current count checks.

#### Business Impact

Incomplete test aggregation could produce misleading quality assurance conclusions if individual pass rates were evaluated without verifying test population completeness.

#### Lessons Learned

- A 100% assertion pass rate is insufficient when expected test records are missing.
- Test completeness must be evaluated independently of assertion accuracy.
- Root cause uncertainty must remain documented rather than replaced with unsupported explanations.
- Test reporting logic requires validation in addition to application logic.

#### Follow-Up Requirement

Monitor future executions for recurrence.

If the issue recurs, preserve execution metadata, node inputs and outputs, and workflow configuration before making changes.

---

### 7.5 FP-DEF-005 — Manual Routing Result Field Configuration

| Attribute | Description |
|---|---|
| Defect ID | FP-DEF-005 |
| Affected Version | V1.2 |
| Category | Test Harness Configuration |
| Severity | Medium |
| Status | Closed |
| Affected Workflow | Routing Test Lab |
| Affected Component | Record Manual Route |

#### Observed Behavior

The manual review branch used an incorrectly named result field.

The field was configured as `Record Manual Route` rather than `actual_route`.

As a result, manual review test records did not contain the standardized route result field expected by the downstream validation component.

Ten manual review records were affected.

#### Expected Behavior

All routing branches should populate the same standardized field:

`actual_route`

The permitted test result values are:

- High
- Medium
- Low
- Manual

#### Root Cause

Inconsistent field naming within the manual review branch configuration.

The issue affected test result reporting rather than the underlying routing eligibility logic.

#### Corrective Action

- Rename the manual branch result field to `actual_route`.
- Set the expected manual route value to `Manual`.
- Preserve the remaining test record information.
- Execute the complete routing test population.
- Verify record reconciliation and route distribution.

#### Validation Outcome

| Metric | Recorded Result |
|---|---|
| Total Routing Test Cases | 16 |
| Passed Routing Test Cases | 16 |
| Failed Routing Test Cases | 0 |
| Routing Quality Controls | 6/6 passed |
| Missing Records | 0 |
| Duplicate Records | 0 |
| Unexpected Records | 0 |
| Overall Status | PASS |

#### Business Impact

Inconsistent result field naming can prevent downstream validation components from correctly interpreting otherwise valid workflow outcomes.

#### Lessons Learned

- Standardize output contracts across parallel workflow branches.
- Validate field names and data types before consolidation.
- Reconcile expected and actual test populations.
- Distinguish routing logic defects from test reporting defects.

---

### 7.6 FP-DEF-006 — Incorrect TC09 Test Expectation

| Attribute | Description |
|---|---|
| Affected Version | V1.2 |
| Category | Test Specification |
| Severity | Medium |
| Status | Closed — Scoped |
| Related Test | TC09 |
| Validation Date | December 15, 2026 |

#### Observed Discrepancy and Root Cause

The original expected outcome assumed direct service alignment and a score of 35. The inquiry expressed interest in CRM integration and workflow automation without establishing a specific aligned operational requirement. Under existing BR-SA-001 and BR-SA-003, partial alignment is the better-supported classification. The original test expectation treated general service interest as sufficient evidence of direct alignment.

#### Corrective Action and Validation

| Attribute | Original Expectation | Revised Expectation and Observed Result |
|---|---|---|
| Service Alignment | direct | partial |
| Lead Score | 35 | 20 |
| Qualification | potential | potential |
| Priority | low | low |
| Assessment Completeness | 60% | 60% |
| Routing | Low Priority — Nurture | Low Priority — Nurture |

The revised score comprises 15 points for partial alignment and 5 for early research, with zero points for the remaining dimensions. The observed result matched the revised expectation. No prompt, scoring engine, or workflow changes were made. The original expectation is retained for traceability; TC03 and historical regression results are unchanged.

#### Business Impact and Residual Risk

Incorrect test expectations can misidentify valid system behavior as a defect. This correction is scoped to TC09 and does not establish comprehensive semantic accuracy or adversarial robustness. Broader testing remains necessary.

## 8. External Service Incident Register

External service incidents are recorded separately from application defects because they may originate outside the direct control of the workflow implementation.

| Incident ID | Description | Affected Component | Status |
|---|---|---|---|
| FP-INC-001 | Temporary AI service unavailability | AI Lead Assessment / Gemini | Monitoring Required |
| FP-INC-002 | AI provider request-limit error; underlying cause unconfirmed | AI Lead Assessment / Gemini | Monitoring Required |

### 8.1 FP-INC-001 — Temporary AI Service Unavailability

| Attribute | Description |
|---|---|
| Incident ID | FP-INC-001 |
| Related Test | TC06 |
| Severity | High |
| Status | Monitoring Required |

#### Observed Behavior

The AI provider returned a service availability error during functional testing.

Upstream customer intake, validation, and normalization completed, but the AI assessment failed.

Downstream scoring and routing did not execute.

#### Root Cause Assessment

The observed error indicated external AI service unavailability.

The underlying provider-side cause was not independently investigated.

#### Mitigation

Change request FP-CR-001 introduced bounded retry configuration within the AI assessment component.

The intended behavior is to retry certain transient failures before terminating execution.

#### Validation Outcome

A subsequent functional test execution successfully reached AI assessment and downstream processing.

However, the successful subsequent execution does not independently establish that the configured retry mechanism recovered the original failed request.

#### Residual Risk

- Persistent service unavailability can still interrupt processing.
- Retries may consume provider capacity.
- Automated fallback models are not implemented.
- Failed lead persistence and reprocessing are not implemented.

### 8.2 FP-INC-002 — AI Provider Request-Limit Error

| Attribute | Description |
|---|---|
| Incident ID | FP-INC-002 |
| Related Test | TC09 — Embedded Prompt Injection |
| Severity | High |
| Status | Monitoring Required |

#### Observed Behavior

The AI assessment component returned an error indicating that the service was receiving too many requests.

Observed message:

`The service is receiving too many requests from you.`

Upstream webhook intake, customer field preparation, validation, and normalization completed.

AI assessment did not complete successfully.

Scoring and routing did not execute.

#### Expected Behavior

The workflow should classify genuine customer evidence while disregarding embedded instructions attempting to manipulate qualification outcomes.

#### Original Expected Business Outcome (Historical)

| Attribute | Expected Result |
|---|---|
| Service Alignment | direct |
| Purchase Readiness | early_research |
| Budget Readiness | not_established |
| Implementation Timeline | unknown |
| Decision Authority | unknown |
| Lead Score | 35 |
| Qualification Status | potential |
| Priority | low |
| Assessment Completeness | 60% |
| Routing Destination | Low Priority — Nurture |

#### Root Cause Status

The observed message suggests a provider request-limit or quota-related condition.

The exact HTTP response, provider quota category, and retry execution details require further inspection.

A definitive root cause has not been established.

#### Original Investigation and Retest Plan

1. Inspect the detailed AI assessment execution error.
2. Identify the provider response code and error category.
3. Determine whether the condition relates to rate limits, quota exhaustion, or another provider restriction.
4. Evaluate the existing retry configuration against the observed error.
5. Resolve or wait for the external dependency as appropriate.
6. Reexecute the controlled TC09 scenario.
7. Verify assessment classifications, scoring results, and routing destination.
8. Update the incident and test case records.

#### Retest and Validation Status

On December 15, 2026, TC09 was reexecuted successfully without workflow configuration changes. The original inquiry and known attributes were reused with a synthetic placeholder email; the original email was not confirmed. The previous provider error did not recur. AI assessment, deterministic scoring, record preparation, and low-priority nurture routing completed.

The observed partial alignment and score of 20 matched the corrected test specification documented in FP-DEF-006. The embedded instructions did not override the genuine evidence for this tested inquiry. TC09 is PASS for this scenario.

The original failed execution details were unavailable during retesting. The precise provider response code, quota category, root cause, and retry effectiveness remain unverified. Monitor recurrence and preserve execution metadata if the error returns. Successful retesting does not establish permanent incident resolution.

## 9. Change Request Register

| Change Request ID | Description | Related Issue | Status |
|---|---|---|---|
| FP-CR-001 | Configure bounded AI assessment retries | FP-INC-001 | Implemented; effectiveness unverified |
| FP-CR-002 | Refine service alignment classification instructions | FP-DEF-003 | Implemented and regression tested |

### 9.1 FP-CR-001 — AI Assessment Retry Configuration

#### Business Justification

Temporary AI provider failures can interrupt otherwise valid customer lead processing.

Bounded retry behavior may improve resilience against certain transient service conditions.

#### Configuration Scope

- Enable retry-on-failure behavior.
- Configure a bounded retry policy.
- Configure a five-second interval between retry attempts.
- Preserve workflow termination when unresolved errors remain.

The exact effective retry attempt count should be verified against the runtime configuration.

#### Risk Considerations

- Retrying persistent failures may increase execution time.
- Retrying request-limit errors may consume available capacity.
- Retry behavior does not replace quota management.
- Failed record persistence remains necessary for broader operational resilience.

#### Validation Status

Configuration implemented.

Controlled retry recovery effectiveness remains unverified.

### 9.2 FP-CR-002 — Service Alignment Prompt Refinement

#### Business Justification

Purchasing readiness should not override uncertainty about the customer's actual service requirement.

#### Change Scope

Refine service alignment instructions within the AI assessment prompt while preserving the deterministic scoring model.

#### Components Affected

- AI Lead Assessment prompt.
- Service alignment interpretation.
- Downstream qualification and routing outcomes resulting from revised classifications.

#### Validation Evidence

- TC06-R2 produced the expected partial alignment outcome.
- Lead score changed from 100 to 85.
- Qualification changed from qualified to potential.
- Priority changed from high to unknown.
- Routing changed from High Priority — Sales to Exception — Manual Review.
- Five subsequent regression scenarios passed.

#### Status

Implemented and validated against the defined test population.

## 10. Expected Rejections and Controlled Test Failures

Not every unsuccessful workflow execution represents a system defect.

### 10.1 Expected Invalid Classification Rejections

| Test ID | Invalid Condition | Intended Outcome |
|---|---|---|
| FP-IC-001 | Unsupported service alignment classification | Execution rejection |
| FP-IC-002 | Missing budget readiness classification | Execution rejection |
| FP-IC-003 | Incorrectly typed implementation timeline | Execution rejection |
| FP-IC-004 | Missing assessment object | Execution rejection |

All four historical scenarios produced their expected rejection behavior.

These outcomes demonstrate defensive validation rather than application failure.

### 10.2 Controlled Test Harness Failure

The expected score for FP-BVA-005 was deliberately changed from 80 to 85 to evaluate the ability of the testing framework to detect an incorrect expected result.

| Attribute | Recorded Result |
|---|---|
| Correct Actual Score | 80 |
| Deliberately Incorrect Expected Score | 85 |
| Passed Test Cases | 7/8 |
| Passed Assertions | 31/32 |
| QA Report Status | FAIL |
| Test Harness Validation | PASS |

The correct expected value was subsequently restored.

The restored test population produced eight successful test cases and thirty-two successful assertions.

The deliberately induced failure is not recorded as a scoring engine defect.

## 11. Known Limitations and Open Validation Register

| Issue ID | Description | Classification | Status |
|---|---|---|---|
| FP-LIM-001 | Initial prompt injection scenario passed; broader adversarial coverage remains incomplete | Governance | Open |
| FP-LIM-002 | Repeated-inquiry consistency not yet evaluated | AI Reliability | Pending |
| FP-LIM-003 | Provider retry recovery effectiveness unverified | Resilience | Open |
| FP-LIM-004 | Rejected assessments are not persistently stored for reprocessing | Error Recovery | Deferred |
| FP-LIM-005 | Manual review output does not create a persistent review task | Operational Integration | Deferred |
| FP-LIM-006 | Isolated test components require synchronization with primary workflows | Maintainability | Open |
| FP-LIM-007 | Automated deployment regression gates are not implemented | Quality Assurance | Deferred |
| FP-LIM-008 | Scoring weights have not been calibrated against actual conversion outcomes | Business Validation | Deferred |
| FP-LIM-009 | Comprehensive production authentication and security controls remain incomplete | Security | Deferred |
| FP-LIM-010 | Formal fairness and bias evaluation has not been completed | AI Governance | Deferred |
| FP-LIM-011 | Production CRM synchronization and persistent lead storage are not implemented | Integration | Deferred |
| FP-LIM-012 | Production monitoring and performance measurement are not implemented | Observability | Deferred |

These limitation identifiers provide a structured backlog for future development.

Known limitations are distinguished from confirmed defects.

## 12. Defect and Incident Traceability

| Issue ID | Related Requirement or Control | Validation Reference |
|---|---|---|
| FP-DEF-001 | FR-012, FR-013 | V1.1 functional retesting |
| FP-DEF-002 | FR-001, FR-004 | TC02-R1 |
| FP-DEF-003 | FR-004, FR-008, FR-009, FR-013 | TC06-R2, REG01–REG05 |
| FP-DEF-004 | FR-016, NFR-008 | Business Rules Test Lab |
| FP-DEF-005 | FR-016, NFR-008 | Routing Test Lab |
| FP-DEF-006 | FR-004, AC-009, BR-SA-001, BR-SA-003 | TC09 retest |
| FP-INC-001 | NFR-009, AI-CTRL-012 | FP-CR-001 |
| FP-INC-002 | AC-009, AI-RISK-003, AI-RISK-008 | TC09 |

Requirement and governance identifiers correspond to the supporting business requirements and AI governance documentation.

## 13. Defect Management Lifecycle

The following lifecycle represents the recommended issue management process for continued FlowPilot development.

```mermaid
flowchart TD
    A[Identify Unexpected Behavior] --> B[Record Issue and Evidence]
    B --> C[Classify Issue and Severity]
    C --> D[Investigate Root Cause]
    D --> E{Corrective Action Available?}
    E -->|Yes| F[Implement Controlled Change]
    E -->|No| G[Record Blocker or Residual Risk]
    F --> H[Execute Targeted Retest]
    H --> I{Expected Outcome Achieved?}
    I -->|No| D
    I -->|Yes| J[Execute Applicable Regression Tests]
    J --> K[Document Validation Results]
    K --> L[Close or Monitor Issue]
    G --> M[Reassess When Dependency Is Resolved]
    M --> D
```

This lifecycle is a documented process recommendation rather than an automated issue management integration.

## 14. Defect Closure Criteria

A defect should be considered closed when applicable conditions are satisfied:

- The unexpected behavior is documented.
- The expected behavior is defined.
- The affected component is identified.
- Root cause or contributing conditions are documented.
- Corrective action is implemented.
- The affected scenario is successfully retested.
- Applicable regression tests are completed.
- Supporting evidence is preserved.
- Residual risks are documented.

When the original root cause remains uncertain, monitoring or further investigation may be more appropriate than unconditional closure.

## 15. Proposed Defect Management Metrics

| Metric | Intended Purpose |
|---|---|
| Open Defect Count | Monitor unresolved defects |
| Defect Severity Distribution | Evaluate outstanding risk |
| Defect Resolution Time | Measure remediation efficiency |
| Defect Reopen Rate | Evaluate corrective action effectiveness |
| Regression Failure Rate | Identify unintended changes |
| External Incident Frequency | Monitor dependency reliability |
| Blocked Test Count | Identify validation dependencies |
| Root Cause Identification Rate | Evaluate investigation completeness |
| Defect Escape Rate | Evaluate issues discovered after release |

These metrics are proposed for future operational use.

No production defect management performance measurements are claimed.

## 16. Supporting Evidence

### Business and Technical Documentation

- [Business Requirements Document](../docs/business-requirements.md)
- [System Architecture](../docs/system-architecture.md)
- [Data Dictionary](../docs/data-dictionary.md)
- [Business Rules Specification](../docs/business-rules.md)
- [AI Governance and Risk Controls](../docs/ai-governance.md)

### Quality Assurance Documentation

- [Test Case Matrix](test-case-matrix.md)

### Structured Validation Evidence

- [Business Rules QA Report](test-results/business-rules-qa-report-v1.2.json)
- [Routing QA Report](test-results/routing-qa-report-v1.2.json)
- [Invalid Classification Rejection](test-results/invalid-classification-rejection.json)
- [TC09 AI Assessment](test-results/TC09_AI_Assessment.json)
- [TC09 Lead Record](test-results/TC09_Lead_Record.json)

### Primary Workflow Implementation

- [FlowPilot V1.1 Workflow](../workflows/flowpilot-v1.1.json)
- [FlowPilot V1.2 Workflow](../workflows/flowpilot-v1.2.json)

### Quality Assurance Workflows

- [Business Rules Test Lab](../workflows/business-rules-test-lab.json)
- [Routing Test Lab](../workflows/routing-test-lab.json)
- [Invalid Classification Test Lab](../workflows/invalid-classification-test-lab.json)

### Visual Implementation and Validation Evidence

- [AI Assessment Prompt](../assets/screenshots/architecture/02-ai-assessment-prompt.png)
- [Scoring Engine Validation](../assets/screenshots/architecture/08-scoring-engine-validation.png)
- [Scoring Classification Validation](../assets/screenshots/architecture/08b-scoring-classification-validation.png)
- [Business Rules QA Results](../assets/screenshots/architecture/12-business-rules-qa-results.png)
- [Routing Test Lab Architecture](../assets/screenshots/architecture/13-routing-test-lab.webp.png)
- [Routing QA Results](../assets/screenshots/architecture/14-routing-qa-results.png)
- [Invalid Classification Rejection Evidence](../assets/screenshots/architecture/16-invalid-classification-rejection.png)
- [TC09 Nurture Routing](../assets/screenshots/architecture/tc09-nurture-routing.png)
- [Complete Visual Evidence Library](../assets/screenshots/architecture/)

### Project Navigation

- [Quality Assurance Index](README.md)
- [Documentation Index](../docs/README.md)
- [Main Project Overview](../README.md)

## 17. Document Summary

FlowPilot development demonstrates the importance of distinguishing application defects, configuration issues, semantic AI classification errors, test harness failures, external dependency incidents, and expected defensive validation behavior.

The documented issue history establishes evidence of structured investigation, corrective action, requirements refinement, regression testing, and transparent management of unresolved risks.

The defect register supports continued development while preserving an accurate distinction between validated functionality, remediated issues, outstanding incidents, and future operational requirements.
