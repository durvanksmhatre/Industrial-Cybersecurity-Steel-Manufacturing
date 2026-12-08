# Industrial Cybersecurity Control Assessment and Validation

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Control Assessment and Validation |
| Document ID | GRC-09 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to establish a structured methodology for assessing and validating cybersecurity controls across the fictional SteelWorks Manufacturing Ltd. environment.

Control assessment determines whether security controls are appropriately designed, implemented and operating as intended.

Control validation provides supporting evidence that a control achieves its defined security objective.

This document establishes:

- Control assessment principles.
- Assessment scope and objectives.
- Control assessment criteria.
- Evidence evaluation methodology.
- Design and implementation assessment.
- Operating effectiveness assessment.
- IT/OT control validation requirements.
- Finding classification.
- Assessment reporting.
- Corrective action tracking.
- Continuous improvement.

This document provides a proposed assessment methodology. It does not claim that a formal audit or control assessment has been conducted.

## 3. Assessment Scope

The assessment framework covers the following security domains:

| Domain | Assessment Focus |
|---|---|
| Governance | Security policies, responsibilities and management oversight |
| Asset Management | Asset identification, ownership and classification |
| Identity and Access Management | Authentication, authorisation and privileged access |
| Remote Access | Employee, engineering and vendor access |
| Network Security | IT/OT segmentation, zones and conduits |
| Industrial Security | PLC, SCADA, HMI and engineering workstation protection |
| Vulnerability Management | Vulnerability identification and treatment |
| Security Monitoring | Logging, alerting and detection capabilities |
| Incident Response | Incident handling, escalation and recovery |
| Backup and Recovery | Backup protection and restoration validation |
| Third-Party Security | Supplier and service provider security |
| Change Management | Industrial configuration and change control |
| Business Continuity | Manufacturing resilience and recovery |
| Evidence Governance | Evidence collection, integrity and review |

## 4. Assessment Objectives

The assessment should determine whether:

1. Relevant cybersecurity controls have been identified.
2. Control objectives are clearly defined.
3. Control ownership is assigned.
4. Control requirements are documented.
5. Required controls have been implemented.
6. Implementation is supported by evidence.
7. Controls operate as intended.
8. Identified weaknesses are recorded.
9. Improvement actions are assigned.
10. Remaining risks are appropriately reviewed and accepted.

## 5. Control Assessment Methodology

The assessment follows a structured process.

### 5.1 Assessment Lifecycle

1. Define assessment scope.
2. Identify applicable security controls.
3. Establish assessment criteria.
4. Identify control owners.
5. Request supporting evidence.
6. Review control design.
7. Verify implementation.
8. Evaluate operating effectiveness.
9. Record findings.
10. Determine assessment results.
11. Recommend corrective actions.
12. Review remediation evidence.
13. Document final conclusions.

### 5.2 Three Assessment Dimensions

Each control should be evaluated across three dimensions.

**A. Design Effectiveness**

Determines whether the control has been appropriately designed to address its intended security risk.

Example:

A documented privileged access policy defines access approval, least privilege and account review requirements.

**B. Implementation Effectiveness**

Determines whether the control has actually been implemented in the relevant environment.

Example:

System configuration and access records demonstrate that privileged accounts are subject to the approved access restrictions.

**C. Operating Effectiveness**

Determines whether the implemented control continues to operate as intended.

Example:

Access review records demonstrate that privileged permissions are reviewed and inappropriate access is addressed.

A documented policy alone does not establish implementation or operating effectiveness.

## 6. Control Assessment Criteria

The following criteria are used to evaluate each control.

| Criterion | Assessment Question |
|---|---|
| Applicability | Is the control relevant to the assessed environment? |
| Ownership | Is a responsible control owner assigned? |
| Documentation | Are requirements and procedures documented? |
| Design | Is the control appropriately designed? |
| Implementation | Is the control actually implemented? |
| Evidence | Is sufficient supporting evidence available? |
| Effectiveness | Does the control achieve its intended objective? |
| Monitoring | Is control performance monitored? |
| Review | Is the control periodically reviewed? |
| Improvement | Are weaknesses tracked and addressed? |

## 7. Control Assessment Status

Use the following status classifications.

| Status | Meaning |
|---|---|
| Not Assessed | No assessment has been performed |
| Proposed | A control or improvement has been recommended but not implemented |
| Partially Addressed - Design Only | The control is documented or designed, but implementation has not been established |
| Implemented - Evidence Required | Implementation is reported, but adequate supporting evidence is unavailable |
| Implemented - Pending Validation | Implementation evidence exists, but effectiveness has not been validated |
| Implemented - Validated | Sufficient evidence supports implementation and the defined validation criteria |
| Not Applicable - Justified | The control is not applicable and the rationale has been documented |

The status must reflect the available evidence. A control must not be marked validated solely because its documentation exists.

## 8. Control Assessment and Validation Matrix

The following matrix identifies representative controls and their proposed assessment requirements.

| Assessment ID | Control Area | Related Risks | Validation Approach | Required Evidence |
|---|---|---|---|---|
| CA-01 | Cybersecurity Governance | R-01, R-04 | Review governance documentation and approvals | EV-001, EV-002 |
| CA-02 | Asset Management | R-04, R-13, R-15 | Review asset records and ownership | EV-003, EV-004 |
| CA-03 | Privileged Access | R-01, R-05 | Review access permissions and approval records | EV-005, EV-006 |
| CA-04 | Remote Access | R-05, R-09 | Review remote access controls and session records | EV-007, EV-008 |
| CA-05 | Network Segmentation | R-04, R-12 | Review architecture and authorised segmentation tests | EV-009, EV-010, EV-011 |
| CA-06 | PLC Configuration Integrity | R-08, R-13 | Review configuration baselines and change records | EV-012, EV-024 |
| CA-07 | Engineering Workstation Security | R-07, R-14 | Review endpoint configuration and access | EV-013 |
| CA-08 | Vulnerability Management | R-13, R-15 | Review vulnerability records and treatment decisions | EV-014 |
| CA-09 | Security Monitoring | R-02, R-10, R-11 | Review log sources and detection validation | EV-015, EV-016, EV-017, EV-018 |
| CA-10 | Incident Response | R-01, R-05, R-08 | Review response procedures and exercise results | EV-019, EV-020, EV-027 |
| CA-11 | Backup Protection | R-03, R-15 | Review backup controls and restoration results | EV-021, EV-022 |
| CA-12 | Third-Party Security | R-09 | Review supplier assessments and access approvals | EV-008, EV-023 |
| CA-13 | Change Management | R-08, R-13 | Review change approvals and configuration records | EV-012, EV-024 |
| CA-14 | Evidence Governance | All applicable risks | Review evidence ownership and assessment records | EV-025, EV-029, EV-030 |
| CA-15 | Business Continuity | R-02, R-03, R-06 | Review recovery plans and exercise evidence | EV-022, EV-026 |

All validation approaches are proposed. No assessment results are implied by this matrix.

## 9. Evidence Evaluation Methodology

Evidence should be reviewed using the following criteria.

### 9.1 Authenticity

Can the source of the evidence be identified?

### 9.2 Integrity

Is there reasonable assurance that the evidence has not been altered without authorisation?

### 9.3 Completeness

Does the evidence contain sufficient information to support the assessment?

### 9.4 Relevance

Does the evidence directly relate to the control being evaluated?

### 9.5 Accuracy

Does the evidence correctly represent the system, process or activity?

### 9.6 Currency

Is the evidence sufficiently current for the assessment?

### 9.7 Traceability

Can the evidence be linked to a control, asset, owner, risk and assessment finding?

Evidence should not be accepted merely because a file or screenshot has been provided.

## 10. Control Validation Procedures

### 10.1 Governance Controls

Validation activities may include:

- Reviewing approved policies.
- Verifying assigned responsibilities.
- Reviewing management approvals.
- Examining risk acceptance records.
- Checking governance review records.

### 10.2 Access Management Controls

Validation activities may include:

- Reviewing account inventories.
- Examining privileged permissions.
- Reviewing access approval records.
- Verifying account review evidence.
- Examining relevant authentication logs.

### 10.3 Network Security Controls

Validation activities may include:

- Reviewing network architecture.
- Reviewing approved communication flows.
- Examining security gateway configurations.
- Reviewing network monitoring evidence.
- Conducting authorised laboratory segmentation tests.

### 10.4 Industrial Configuration Controls

Validation activities may include:

- Reviewing approved PLC configuration baselines.
- Examining engineering change records.
- Comparing authorised configuration versions.
- Reviewing engineering access permissions.
- Examining backup and recovery evidence.

Production configuration changes must not be performed solely for assessment purposes.

### 10.5 Security Monitoring Controls

Validation activities may include:

- Confirming that supported log sources generate telemetry.
- Reviewing Wazuh alerts.
- Reviewing Suricata detection events.
- Testing detection rules in an isolated laboratory.
- Verifying that monitoring components are operational.
- Reviewing alert investigation records.

A configured detection rule does not prove that the detection is effective. The intended event must be generated or replayed in an authorised test environment and the resulting detection verified.

### 10.6 Incident Response Controls

Validation activities may include:

- Reviewing incident response policies.
- Reviewing playbooks.
- Conducting tabletop exercises.
- Reviewing incident escalation procedures.
- Evaluating evidence handling.
- Recording lessons learned.

### 10.7 Backup and Recovery Controls

Validation activities may include:

- Reviewing backup configurations.
- Reviewing backup completion records.
- Conducting authorised restoration tests.
- Verifying restored data integrity.
- Reviewing operational recovery acceptance.

A successful backup job does not independently demonstrate successful restoration.

## 11. IT/OT-Specific Assessment Considerations

Industrial cybersecurity assessment requires additional considerations because manufacturing systems support physical processes and operational availability.

### 11.1 Operational Safety

Personnel and process safety must take priority over cybersecurity testing.

### 11.2 Availability

Controls must be evaluated in the context of industrial service availability and manufacturing continuity.

### 11.3 Passive Monitoring

Passive monitoring should be preferred where active scanning or intrusive testing could disrupt industrial equipment.

### 11.4 Vendor Dependencies

Assessment must consider vendor-supported configurations, maintenance restrictions and product lifecycle limitations.

### 11.5 Engineering Approval

Testing involving PLCs, SCADA, HMIs or industrial network infrastructure requires appropriate authorisation and engineering review.

### 11.6 Recovery Validation

Recovery activities must be coordinated with OT Operations and relevant safety authorities before returning systems to operation.

### 11.7 Zones and Conduits

Control assessment should consider the security requirements of each industrial zone and the communication pathways between zones.

Purdue levels and IEC 62443 zones are related architectural concepts but are not interchangeable. A zone may include assets across different Purdue levels when justified by a documented risk assessment.

## 12. Assessment Finding Classification

Findings should be classified according to their security significance.

| Finding Classification | Description |
|---|---|
| Critical | A serious control weakness that may expose critical systems or create significant safety, operational or security consequences |
| High | A significant weakness requiring priority corrective action |
| Medium | A control weakness requiring planned improvement |
| Low | A limited weakness or documentation inconsistency |
| Observation | An improvement opportunity that is not necessarily a control failure |

Finding classification should consider risk, operational impact, affected assets, existing safeguards and available evidence.

## 13. Assessment Finding Register

The following are illustrative assessment scenarios, not actual findings.

| Finding ID | Scenario | Related Risk | Suggested Classification | Proposed Action |
|---|---|---|---|---|
| FIND-01 | Privileged access review evidence unavailable | R-01 | High | Establish access review and approval records |
| FIND-02 | IT/OT segmentation evidence incomplete | R-04 | High | Validate approved network boundaries |
| FIND-03 | Vendor access review records unavailable | R-09 | High | Establish vendor access governance |
| FIND-04 | PLC configuration baseline not demonstrated | R-08 | High | Establish configuration baselines |
| FIND-05 | OT monitoring coverage not fully demonstrated | R-10 | High | Validate supported log sources |
| FIND-06 | Backup restoration evidence unavailable | R-03 | High | Conduct authorised restoration testing |
| FIND-07 | Engineering workstation security evidence incomplete | R-07 | Medium | Review endpoint security requirements |
| FIND-08 | Vulnerability treatment records incomplete | R-13 | Medium | Establish vulnerability governance |
| FIND-09 | Incident exercise evidence unavailable | R-05 | Medium | Conduct an authorised tabletop exercise |
| FIND-10 | Security evidence ownership incomplete | Multiple | Low | Assign evidence owners |

These scenarios must not be presented as findings from a real organisation or completed audit.

## 14. Corrective Action Tracking

Every confirmed assessment finding should be linked to a corrective action.

The following tracking structure may be used.

| Field | Description |
|---|---|
| Finding ID | Unique assessment finding identifier |
| Corrective Action ID | Related improvement action |
| Finding Description | Summary of the identified weakness |
| Root Cause | Identified underlying cause |
| Corrective Action | Proposed remediation |
| Action Owner | Accountable owner |
| Target Status | Proposed completion state |
| Evidence Reference | Supporting remediation evidence |
| Validation Result | Assessment of remediation effectiveness |
| Closure Approval | Authorised closure decision |

Corrective actions must remain open until the required remediation evidence has been reviewed and accepted.

## 15. Assessment Reporting

The final assessment report should include:

1. Assessment objectives.
2. Assessment scope.
3. Referenced frameworks.
4. Assessment methodology.
5. Controls reviewed.
6. Evidence reviewed.
7. Assessment limitations.
8. Control status.
9. Identified findings.
10. Risk implications.
11. Corrective action recommendations.
12. Management decisions.
13. Residual risk considerations.
14. Validation and closure status.

Assessment conclusions must distinguish between documented controls, implemented controls and independently validated controls.

## 16. Control Assessment Record Template

Use this template when assessing an individual control.

| Field | Details |
|---|---|
| Assessment ID | |
| Control ID | |
| Framework Reference | |
| Control Objective | |
| Related Risk | |
| Control Owner | |
| Assessment Scope | |
| Design Assessment | |
| Implementation Assessment | |
| Operating Effectiveness Assessment | |
| Evidence References | |
| Evidence Quality | |
| Identified Weaknesses | |
| Assessment Result | |
| Recommended Improvement | |
| Reviewer | |
| Review Date | |
| Approval Status | |

## 17. Control Validation Test Register

The following proposed tests support future validation activities.

| Test ID | Control Area | Test Objective | Expected Result |
|---|---|---|---|
| CV-01 | Governance | Verify policy approval records | Appropriate approval is documented |
| CV-02 | Asset Management | Review asset ownership | Relevant assets have assigned owners |
| CV-03 | Access Management | Review privileged access | Privileged permissions are authorised |
| CV-04 | Remote Access | Review vendor access approvals | External access is controlled |
| CV-05 | Network Security | Validate laboratory segmentation | Only approved communication is permitted |
| CV-06 | PLC Integrity | Review simulated configuration changes | Changes are recorded and traceable |
| CV-07 | Endpoint Security | Review workstation security settings | Required security configurations are present |
| CV-08 | Vulnerability Management | Review vulnerability records | Risks and treatment decisions are documented |
| CV-09 | Security Monitoring | Generate an authorised laboratory event | Expected telemetry is collected |
| CV-10 | Detection Engineering | Validate a Wazuh rule | Expected alert is generated |
| CV-11 | Network Monitoring | Validate a Suricata rule | Expected network event is detected when visible to the sensor |
| CV-12 | Incident Response | Conduct a tabletop exercise | Response responsibilities and escalation are demonstrated |
| CV-13 | Backup and Recovery | Conduct a controlled restoration test | Restored data is verified |
| CV-14 | Change Management | Review a simulated change record | Approval and verification are documented |
| CV-15 | Business Continuity | Review an authorised recovery exercise | Recovery activities and acceptance are recorded |

All tests are proposed. A test should be marked successful only after execution and evidence review.

## 18. Assessment Result Summary Template

Use this summary when actual assessment results become available.

| Assessment Result | Number of Controls |
|---|---:|
| Not Assessed | |
| Proposed | |
| Partially Addressed - Design Only | |
| Implemented - Evidence Required | |
| Implemented - Pending Validation | |
| Implemented - Validated | |
| Not Applicable - Justified | |

Do not populate the summary with assumed implementation or validation results.

## 19. Governance and Review

The assessment framework should be reviewed when:

- Security controls change.
- New IT/OT assets are introduced.
- Industrial architecture changes.
- New vulnerabilities are identified.
- Security incidents occur.
- New regulatory or contractual requirements apply.
- Evidence identifies control weaknesses.
- Corrective actions are completed.

Assessment findings should be communicated to the appropriate control owners and management representatives.

## 20. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- The assessment methodology is proposed.
- No formal audit has been performed.
- No real manufacturing systems have been assessed.
- No control implementation is claimed.
- No control effectiveness has been independently validated.
- All illustrative findings are hypothetical.
- Framework mappings do not establish compliance or certification.
- Industrial testing requires appropriate authorisation and safety controls.

## 21. References

1. ISO/IEC 27001:2022 — Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 — Information Security Controls Guidance.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial industrial cybersecurity control assessment and validation framework | Durvank Shashank Mhatre |

---

**End of Document**
