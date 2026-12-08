# Industrial Cybersecurity Incident Lessons Learned

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Lessons Learned |
| Document ID | IR-LESSONS-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This document establishes a proposed lessons-learned framework for reviewing cybersecurity incidents, authorised exercises and simulated security events within the fictional SteelWorks Manufacturing Ltd. environment.

The purpose is to identify what worked well, understand response weaknesses, improve security controls and strengthen organisational incident response capabilities.

The review process focuses on:

- Evaluating incident detection and response effectiveness.
- Identifying technical and procedural weaknesses.
- Assessing IT/OT coordination.
- Reviewing evidence collection and communication.
- Identifying improvements to security controls.
- Updating risk assessments and detection use cases.
- Improving incident response procedures.
- Strengthening business continuity and recovery readiness.

## 3. Scope

The lessons-learned framework covers incidents and authorised exercises involving:

- Enterprise IT infrastructure.
- Industrial OT systems.
- IT/OT network boundaries.
- Identity and access management.
- Security monitoring infrastructure.
- Remote access systems.
- Backup and recovery infrastructure.
- Incident communication and escalation.
- Business continuity and recovery.

## 4. Lessons-Learned Principles

| Principle | Requirement |
|---|---|
| Continuous Improvement | Use findings to improve security and response capabilities |
| Evidence-Based Review | Base conclusions on documented evidence |
| Accountability | Assign corrective actions to responsible owners |
| Safety First | Consider personnel and process safety in OT reviews |
| Cross-Functional Collaboration | Involve relevant IT, OT and security teams |
| Root Cause Focus | Address underlying causes rather than only symptoms |
| Measurable Improvement | Define validation criteria for corrective actions |
| Documentation | Maintain review records and action tracking |
| No-Blame Learning | Focus on improving processes and controls rather than assigning blame without evidence |

## 5. Lessons-Learned Review Triggers

A review may be initiated following:

- A confirmed cybersecurity incident.
- A significant suspected security incident.
- A ransomware or malware investigation.
- An identity or privileged account compromise.
- Unauthorised remote access.
- Suspicious IT/OT network communication.
- Suspected PLC configuration manipulation.
- SCADA or HMI service disruption.
- Backup infrastructure compromise.
- Security monitoring failure.
- An authorised incident response tabletop exercise.
- An isolated security laboratory simulation.

A review should also consider recurring security alerts and unresolved corrective actions.

## 6. Lessons-Learned Review Process

The proposed review process follows these stages:

1. Incident or exercise completion.
2. Evidence and incident record collection.
3. Review of the incident timeline.
4. Assessment of detection effectiveness.
5. Assessment of investigation and containment.
6. Review of IT/OT coordination.
7. Assessment of recovery and verification.
8. Identification of root causes and contributing factors.
9. Development of corrective and preventive actions.
10. Assignment of action owners.
11. Validation of corrective actions.
12. Documentation and closure of the review.

```text
Incident or Security Exercise
            |
            v
   Collect Incident Records
            |
            v
     Review Response Actions
            |
            v
   Identify Strengths and Gaps
            |
            v
     Analyse Root Causes
            |
            v
   Develop Improvement Actions
            |
            v
     Assign Action Owners
            |
            v
     Validate Improvements
            |
            v
      Close Review Record
```

## 7. Review Areas

### 7.1 Detection Effectiveness

Evaluate whether:

- The incident was detected through available monitoring.
- Relevant logs were collected.
- Security alerts were generated correctly.
- Detection rules produced useful results.
- False positives were appropriately investigated.
- Monitoring gaps delayed investigation.
- Relevant IT and OT assets had sufficient visibility.

Relevant project references:

- `06-Threat-Detection/threat-detection-strategy.md`
- `06-Threat-Detection/detection-use-cases.md`
- `06-Threat-Detection/detection-coverage-matrix.md`
- `05-Security-Lab/wazuh-deployment-and-configuration.md`
- `05-Security-Lab/suricata-deployment-and-configuration.md`

### 7.2 Investigation Effectiveness

Evaluate whether:

- The incident was correctly classified.
- Relevant assets were identified.
- Investigation findings were evidence-based.
- The incident scope was appropriately assessed.
- IT/OT dependencies were considered.
- Evidence was preserved.
- The root cause was investigated.

### 7.3 Containment Effectiveness

Evaluate whether:

- Containment decisions were authorised.
- The response limited further impact.
- Unnecessary disruption was avoided.
- Relevant stakeholders were involved.
- OT operational dependencies were considered.
- Safety requirements were maintained.

### 7.4 Recovery Effectiveness

Evaluate whether:

- Recovery actions were appropriately authorised.
- System integrity was verified.
- Backup availability was assessed.
- Relevant security controls were restored.
- OT engineering verification was obtained where applicable.
- Remaining risks were documented.

### 7.5 Communication and Coordination

Evaluate whether:

- The correct personnel were notified.
- Escalation was appropriate.
- IT and OT teams communicated effectively.
- Management received relevant information.
- Decisions and approvals were documented.
- External communication was appropriately authorised.

## 8. Representative Lessons-Learned Scenarios

The following scenarios are illustrative examples for the fictional environment. They are not records of incidents that actually occurred.

### Scenario LL-01: Enterprise Ransomware

**Related Risk:** R-02 — Enterprise Server Ransomware

**Potential Observation:**

Endpoint monitoring identifies suspicious file modification activity on an enterprise server.

**Potential Lessons:**

- Improve endpoint monitoring coverage.
- Review privileged account restrictions.
- Verify backup protection.
- Improve ransomware investigation procedures.
- Validate recovery procedures.

**Recommended Improvements:**

- Review Wazuh file integrity monitoring.
- Assess endpoint security coverage.
- Review backup access controls.
- Validate recovery evidence.
- Update the ransomware response playbook.

### Scenario LL-02: Compromised Privileged Account

**Related Risk:** R-01 — Enterprise Identity Compromise

**Potential Observation:**

Suspicious privileged account activity is identified during security monitoring.

**Potential Lessons:**

- Improve privileged access monitoring.
- Review account lifecycle procedures.
- Strengthen authentication controls.
- Improve privileged activity logging.

**Recommended Improvements:**

- Review privileged group membership.
- Assess MFA coverage.
- Review PAM monitoring.
- Improve detection of suspicious account changes.

### Scenario LL-03: Unauthorised Vendor Remote Access

**Related Risk:** R-09 — Third-Party Remote Access Compromise

**Potential Observation:**

An unapproved or suspicious remote access session is identified.

**Potential Lessons:**

- Improve third-party access governance.
- Review vendor account permissions.
- Strengthen access approval procedures.
- Improve remote session monitoring.

**Recommended Improvements:**

- Review vendor access registers.
- Validate jump server controls.
- Review remote access logs.
- Improve session approval and revocation procedures.

### Scenario LL-04: IT/OT Network Boundary Violation

**Related Risk:** R-04 — Inadequate IT/OT Network Segmentation

**Potential Observation:**

Unexpected communication is detected between enterprise IT and an industrial network zone.

**Potential Lessons:**

- Improve network segmentation validation.
- Review approved communication pathways.
- Improve monitoring at network boundaries.
- Strengthen change management.

**Recommended Improvements:**

- Review Industrial DMZ controls.
- Validate OT Security Gateway policies.
- Review network communication documentation.
- Improve network monitoring visibility.

### Scenario LL-05: Suspected PLC Configuration Manipulation

**Related Risk:** R-08 — Unauthorised PLC Configuration Changes

**Potential Observation:**

An unexpected controller configuration change is identified.

**Potential Lessons:**

- Improve engineering access governance.
- Strengthen configuration management.
- Improve engineering workstation security.
- Maintain approved configuration records.

**Recommended Improvements:**

- Review engineering access permissions.
- Verify configuration backup procedures.
- Review change approval records.
- Improve authorised engineering activity monitoring.

Any production controller investigation or configuration correction must remain under authorised OT engineering and operational control.

### Scenario LL-06: SCADA/HMI Service Disruption

**Related Risk:** R-06 — HMI Service Disruption

**Potential Observation:**

A supervisory system becomes unavailable or loses required visibility.

**Potential Lessons:**

- Improve monitoring of industrial application availability.
- Review operational fallback procedures.
- Improve system dependency documentation.
- Strengthen recovery verification.

**Recommended Improvements:**

- Review SCADA and HMI health monitoring.
- Document operational dependencies.
- Review recovery procedures.
- Validate engineering and operator coordination.

### Scenario LL-07: Backup Infrastructure Compromise

**Related Risk:** R-03 — Backup Infrastructure Compromise

**Potential Observation:**

Suspicious administrative activity is identified on backup infrastructure.

**Potential Lessons:**

- Improve backup access governance.
- Strengthen backup isolation.
- Improve backup monitoring.
- Validate recovery copies.

**Recommended Improvements:**

- Review backup administrator privileges.
- Assess protection of backup storage.
- Review backup audit logs.
- Perform authorised recovery validation.

### Scenario LL-08: Security Monitoring Failure

**Related Risk:** R-10 — Security Monitoring Visibility Loss

**Potential Observation:**

The SOC identifies missing telemetry or a monitoring service interruption.

**Potential Lessons:**

- Improve monitoring availability.
- Strengthen agent health monitoring.
- Review sensor visibility.
- Improve escalation for monitoring failures.

**Recommended Improvements:**

- Review Wazuh agent connectivity.
- Verify Suricata sensor visibility.
- Monitor log ingestion.
- Establish documented monitoring recovery checks.

## 9. Lessons-Learned Register

The following register provides a proposed structure for recording improvement opportunities.

| Lesson ID | Related Risk | Observation | Recommended Improvement | Priority |
|---|---|---|---|---|
| LL-01 | R-02 | Potential gaps in endpoint visibility | Review endpoint monitoring coverage | High |
| LL-02 | R-01 | Privileged account monitoring needs review | Strengthen privileged activity monitoring | High |
| LL-03 | R-09 | Vendor access governance requires validation | Improve remote access approval and monitoring | High |
| LL-04 | R-04 | Network boundary monitoring may be insufficient | Validate IT/OT segmentation and visibility | High |
| LL-05 | R-08 | Engineering change visibility requires improvement | Strengthen PLC configuration governance | High |
| LL-06 | R-06 | Industrial application availability needs review | Improve SCADA/HMI monitoring and recovery procedures | Medium |
| LL-07 | R-03 | Backup protection requires validation | Review backup security and recovery readiness | High |
| LL-08 | R-10 | Monitoring availability requires improvement | Strengthen SIEM and sensor health monitoring | High |

**Important:** These are proposed improvement opportunities, not confirmed findings from actual incidents or completed exercises. Priority values are illustrative.

## 10. Corrective and Preventive Action Register

Each accepted improvement should be tracked until it has been implemented and appropriately validated.

| Action ID | Related Lesson | Corrective or Preventive Action | Responsible Function | Status | Validation Evidence |
|---|---|---|---|---|---|
| CAPA-01 | LL-01 | Review endpoint monitoring coverage | IT / Security | Proposed | Monitoring coverage review |
| CAPA-02 | LL-02 | Review privileged access monitoring | Security / IT | Proposed | Privileged access assessment |
| CAPA-03 | LL-03 | Review vendor remote access governance | Network / Security | Proposed | Access control review |
| CAPA-04 | LL-04 | Validate IT/OT network boundaries | Network / OT | Proposed | Architecture and configuration review |
| CAPA-05 | LL-05 | Review engineering change controls | OT Engineering | Proposed | Change management evidence |
| CAPA-06 | LL-06 | Review SCADA/HMI availability monitoring | OT / IT | Proposed | Monitoring validation |
| CAPA-07 | LL-07 | Validate backup security and recovery | IT / Business Continuity | Proposed | Recovery test evidence |
| CAPA-08 | LL-08 | Validate monitoring infrastructure availability | SOC / IT | Proposed | Monitoring health evidence |

### 10.1 Action Status Definitions

| Status | Meaning |
|---|---|
| Proposed | Improvement identified but not approved |
| Approved | Action formally authorised |
| In Progress | Implementation has started |
| Implemented | Action has been implemented |
| Validated | Implementation has been tested and evidence reviewed |
| Closed | Required implementation and validation activities are complete |
| Deferred | Action postponed with documented justification |
| Rejected | Action not approved, with rationale recorded |

An action must not be marked implemented or validated without supporting evidence.

## 11. Root Cause Analysis

Root cause analysis should identify why an incident occurred and what conditions allowed it to affect the organisation.

Potential contributing factors include:

- Weak authentication controls.
- Excessive privileges.
- Inadequate network segmentation.
- Insecure remote access.
- Insufficient patch management.
- Inadequate endpoint protection.
- Insufficient logging.
- Inadequate backup protection.
- Weak change management.
- Insufficient network visibility.
- Inadequate vendor governance.
- Unsupported or legacy technology.

The investigation should distinguish:

1. Direct cause.
2. Contributing technical factors.
3. Contributing procedural factors.
4. Detection and response gaps.
5. Underlying organisational weaknesses.

Root cause conclusions must be supported by available evidence.

## 12. Integration with Other Project Sections

Lessons learned should be used to improve the other components of this portfolio project.

| Project Section | Potential Improvement |
|---|---|
| 02 - Industrial Network Architecture | Review segmentation and communication boundaries |
| 03 - Asset Inventory | Update asset information, ownership and dependencies |
| 04 - Risk Assessment | Reassess affected risks and treatment plans |
| 05 - Security Lab | Improve monitoring and validation scenarios |
| 06 - Threat Detection | Update detection rules and coverage |
| 07 - Incident Response | Improve policies, procedures and playbooks |
| 08 - ISO27001-IEC62443 | Review relevant control mappings and gaps |
| 09 - Business Continuity | Improve backup and recovery arrangements |
| 10 - Final Report | Include verified findings and improvement recommendations |

## 13. Review and Approval Responsibilities

| Role | Responsibility |
|---|---|
| Incident Response Manager | Coordinates the lessons-learned review |
| SOC Lead | Reviews detection and investigation effectiveness |
| Information Security Manager | Oversees security improvement recommendations |
| IT Infrastructure Manager | Reviews enterprise IT corrective actions |
| OT Operations Manager | Reviews industrial operational impact |
| OT Engineering Lead | Reviews industrial technical and configuration findings |
| Network and Infrastructure Lead | Reviews network and segmentation improvements |
| Business Continuity Manager | Reviews recovery and continuity improvements |
| Senior Management | Approves significant organisational improvements where required |

Corrective actions affecting production OT systems must be reviewed and approved by the appropriate operational and engineering authorities.

## 14. Lessons-Learned Metrics

The organisation may use the following measures to evaluate improvement effectiveness.

| Metric | Purpose |
|---|---|
| Corrective Action Completion | Tracks accepted improvement actions |
| Validation Completion | Measures actions supported by verification evidence |
| Recurring Incident Rate | Identifies repeated incident patterns |
| Detection Coverage Improvement | Evaluates monitoring improvements |
| Incident Documentation Completeness | Assesses the quality of incident records |
| Recovery Validation Results | Evaluates recovery readiness |
| Risk Treatment Progress | Tracks improvements against identified risks |
| IT/OT Coordination Effectiveness | Evaluates cross-functional response |

Metrics should be based on reliable records and interpreted in the context of incident complexity.

## 15. Lessons-Learned Review Template

Use the following structure when conducting an actual review or authorised exercise.

### Review Identification

| Field | Details |
|---|---|
| Review ID | [Enter review ID] |
| Related Incident ID | [Enter incident ID] |
| Review Type | [Actual Incident / Tabletop Exercise / Lab Simulation] |
| Review Date | [Enter date] |
| Review Coordinator | [Enter role] |
| Participating Functions | [Enter participants or functions] |

### Review Findings

**What happened?**

[Describe the incident or exercise.]

**What worked well?**

[Document effective processes and controls.]

**What did not work as expected?**

[Document gaps and weaknesses.]

**What was the root cause?**

[Document the evidence-supported conclusion or state that it remains undetermined.]

**What should be improved?**

[Document recommended improvements.]

**Who is responsible?**

[Assign the appropriate action owner.]

**How will improvement be validated?**

[Define the required validation method and evidence.]

### Review Approval

| Role | Approval Status | Record Reference |
|---|---|---|
| Incident Response Manager | [Approved / Pending] | [Reference] |
| Information Security Manager | [Approved / Pending / N/A] | [Reference] |
| Relevant IT or OT Owner | [Approved / Pending / N/A] | [Reference] |

## 16. Evidence Management

Suggested evidence structure:

```text
07-Incident-Response/
└── evidence/
    └── lessons-learned/
        ├── review-records/
        ├── lessons-register/
        ├── corrective-actions/
        ├── validation-evidence/
        └── approval-records/
```

Evidence must be:

- Genuine and traceable.
- Properly documented.
- Protected from unauthorised modification.
- Sanitised before public disclosure.
- Linked to the relevant incident or exercise.
- Retained according to applicable requirements.

## 17. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- All scenarios and improvement opportunities are illustrative.
- No actual production incident is represented.
- No completed corrective action is claimed.
- No formal organisational review or approval is claimed.
- All improvements require appropriate approval before implementation.
- OT changes require operational and engineering coordination.
- Lessons learned should be based on verified evidence.
- Laboratory simulations do not establish production readiness.

## 18. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 19. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident lessons-learned framework | Durvank Shashank Mhatre |
