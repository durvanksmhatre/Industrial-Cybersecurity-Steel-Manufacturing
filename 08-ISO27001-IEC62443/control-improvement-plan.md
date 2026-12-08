# Industrial Cybersecurity Control Improvement Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Industrial Cybersecurity Control Improvement Plan |
| Document ID | GRC-07 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to define proposed cybersecurity improvement actions for the fictional SteelWorks Manufacturing Ltd. environment.

The plan translates the 15 potential gaps identified in the IT/OT Cybersecurity Gap Assessment into structured improvement activities.

It establishes:

- Proposed corrective and preventive actions.
- Security control objectives.
- Responsible organisational functions.
- Relevant cybersecurity risks.
- Relevant standards and frameworks.
- Implementation considerations.
- Evidence requirements.
- Validation criteria.
- Improvement tracking and governance.

The objective is to demonstrate a structured approach to improving cybersecurity across enterprise IT, industrial OT and supporting infrastructure.

This document describes proposed improvements. It does not establish that any control has been implemented or validated.

## 3. Scope

The improvement plan covers the following security domains:

1. Cybersecurity governance.
2. IT/OT asset management.
3. Identity and privileged access management.
4. Remote and vendor access.
5. Industrial network segmentation.
6. PLC and industrial configuration integrity.
7. OT endpoint security.
8. Vulnerability management.
9. Security monitoring.
10. Incident response.
11. Backup and recovery.
12. Third-party security.
13. Industrial change management.
14. Security evidence management.
15. Business continuity and operational resilience.

## 4. Improvement Planning Methodology

Each improvement action follows a consistent process.

### 4.1 Improvement Lifecycle

1. Identify the security gap.
2. Determine the associated cybersecurity risk.
3. Define the desired security outcome.
4. Select appropriate improvement measures.
5. Assign an accountable owner.
6. Identify implementation dependencies.
7. Define required evidence.
8. Establish validation criteria.
9. Record implementation progress.
10. Review residual risk and obtain appropriate approval.

### 4.2 Improvement Priority Classification

| Priority | Description |
|---|---|
| P1 | High-priority improvement addressing significant security exposure or critical operational dependencies |
| P2 | Important improvement supporting security governance, resilience and control maturity |
| P3 | Supporting improvement that strengthens consistency, documentation and continuous improvement |

These are project-specific planning priorities. They are not official ISO, IEC or NIST classifications.

### 4.3 Improvement Status

| Status | Meaning |
|---|---|
| Proposed | Improvement has been recommended |
| Approved | Appropriate authority has approved the improvement |
| In Progress | Work has started |
| Implemented - Pending Validation | Implementation is reported but effectiveness has not been validated |
| Validated | Supporting evidence demonstrates that the improvement meets its defined criteria |
| Deferred | Improvement has been postponed with documented justification |
| Rejected | Improvement has been rejected with documented justification |

## 5. Improvement Plan Register

The following register contains proposed actions addressing the 15 identified gaps.

| Action ID | Related Gap | Improvement Area | Priority | Proposed Owner |
|---|---|---|---|---|
| IMP-01 | GAP-01 | Establish IT/OT cybersecurity governance | P1 | Senior Management |
| IMP-02 | GAP-02 | Strengthen asset inventory governance | P2 | IT and OT Management |
| IMP-03 | GAP-03 | Improve privileged access management | P1 | IT Infrastructure and OT Operations |
| IMP-04 | GAP-04 | Strengthen remote and vendor access controls | P1 | OT Operations and Information Security |
| IMP-05 | GAP-05 | Validate IT/OT network segmentation | P1 | Network and Infrastructure Lead |
| IMP-06 | GAP-06 | Protect PLC configuration integrity | P1 | OT Engineering Lead |
| IMP-07 | GAP-07 | Strengthen engineering workstation security | P2 | OT Engineering and IT Security |
| IMP-08 | GAP-08 | Establish OT vulnerability management | P2 | Information Security and OT Engineering |
| IMP-09 | GAP-09 | Improve IT/OT security monitoring coverage | P1 | SOC Lead |
| IMP-10 | GAP-10 | Validate IT/OT incident response | P1 | Incident Response Manager |
| IMP-11 | GAP-11 | Strengthen backup protection and restoration | P1 | IT Infrastructure Manager |
| IMP-12 | GAP-12 | Establish third-party security assurance | P2 | Information Security and Vendor Management |
| IMP-13 | GAP-13 | Improve industrial change management | P2 | OT Engineering Lead |
| IMP-14 | GAP-14 | Establish security evidence governance | P2 | Information Security Manager |
| IMP-15 | GAP-15 | Improve industrial business continuity and recovery | P2 | Business Continuity Manager |

## 6. Detailed Control Improvement Actions

### IMP-01: Establish IT/OT Cybersecurity Governance

**Related gap:** GAP-01

**Objective:**

Establish formal cybersecurity governance across enterprise IT and industrial OT.

**Proposed improvement actions:**

- Define an IT/OT cybersecurity governance structure.
- Establish management accountability.
- Approve relevant cybersecurity policies.
- Assign risk owners.
- Define risk acceptance authority.
- Establish management reporting.
- Review cybersecurity responsibilities.
- Include operational safety in industrial security decisions.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.1, A.5.2.
- IEC 62443-2-1.
- NIST CSF 2.0 — GV.RR, GV.PO, GV.OV.

**Responsible functions:** Senior Management and Information Security Manager.

**Required evidence:**

- Approved cybersecurity policies.
- Governance responsibility matrix.
- Risk ownership register.
- Management review records.
- Risk acceptance approvals.

**Validation criteria:**

- Responsibilities are documented.
- Required approvals are recorded.
- Risk owners are assigned.
- Governance records are available for review.

### IMP-02: Strengthen Asset Inventory Governance

**Related gap:** GAP-02

**Objective:**

Maintain accurate and accountable IT/OT asset records.

**Proposed improvement actions:**

- Maintain a central asset register.
- Assign an accountable owner to each asset.
- Record technical custodians.
- Identify asset dependencies.
- Classify asset criticality.
- Establish asset lifecycle procedures.
- Review asset records following approved changes.
- Identify unsupported and legacy technology.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.9.
- IEC 62443-2-1.
- NIST CSF 2.0 — ID.AM.

**Responsible functions:** IT Infrastructure Manager and OT Operations Manager.

**Required evidence:**

- Updated asset register.
- Asset ownership records.
- Asset classification records.
- Asset review records.
- Asset lifecycle procedures.

**Validation criteria:**

- Assets have unique identifiers.
- Ownership is documented.
- Criticality is assigned using a defined method.
- Important dependencies are recorded.
- Review results are traceable.

### IMP-03: Improve Privileged Access Management

**Related gap:** GAP-03

**Objective:**

Reduce the risk of unauthorised privileged access to enterprise and industrial systems.

**Proposed improvement actions:**

- Identify privileged accounts.
- Establish role-based access.
- Apply least privilege.
- Strengthen authentication.
- Restrict administrative accounts.
- Review privileged permissions.
- Monitor privileged activity.
- Separate standard user and administrative activities where appropriate.
- Establish controlled access for engineering systems.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.15, A.5.16, A.5.18, A.8.2, A.8.5.
- IEC 62443-3-3 — FR-1 and FR-2.
- NIST CSF 2.0 — PR.AA.

**Responsible functions:** IT Infrastructure Manager and OT Operations Manager.

**Required evidence:**

- Privileged account inventory.
- Access approval records.
- Permission review records.
- Authentication configurations.
- Privileged activity logs.

**Validation criteria:**

- Privileged accounts have documented owners.
- Access is authorised.
- Permissions align with assigned responsibilities.
- Review and monitoring evidence is available.

### IMP-04: Strengthen Remote and Vendor Access Controls

**Related gap:** GAP-04

**Objective:**

Ensure that external access to industrial systems is controlled, authorised and monitored.

**Proposed improvement actions:**

- Establish a formal vendor access procedure.
- Require documented access approvals.
- Apply appropriate authentication controls.
- Restrict access to approved destinations.
- Use controlled remote access infrastructure.
- Route approved access through the Industrial DMZ.
- Monitor relevant sessions.
- Review vendor access permissions.
- Revoke access when no longer required.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.19, A.5.20, A.5.21, A.5.22.
- IEC 62443-2-4.
- IEC 62443-3-3 — FR-1, FR-2 and FR-5.
- NIST CSF 2.0 — GV.SC, PR.AA.

**Responsible functions:** OT Operations Manager and Information Security Manager.

**Required evidence:**

- Vendor access register.
- Access approval records.
- Remote access logs.
- Session monitoring records.
- Vendor security review records.

**Validation criteria:**

- Access requires approval.
- Access is restricted to authorised systems.
- Authentication requirements are documented.
- Access activity is recorded where technically supported.
- Unnecessary access can be revoked.

### IMP-05: Validate IT/OT Network Segmentation

**Related gap:** GAP-05

**Objective:**

Reduce unauthorised communication between enterprise IT, the Industrial DMZ and OT environments.

**Proposed improvement actions:**

- Review industrial network zones.
- Document required conduits.
- Identify permitted communication flows.
- Review OT Security Gateway responsibilities.
- Restrict unnecessary network communication.
- Validate Industrial DMZ boundaries.
- Review remote access pathways.
- Establish network monitoring at relevant boundaries.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.20, A.8.21, A.8.22.
- IEC 62443-3-2.
- IEC 62443-3-3 — FR-5.
- NIST CSF 2.0 — PR.IR.

**Responsible function:** Network and Infrastructure Lead.

**Required evidence:**

- Network architecture diagrams.
- Zone and conduit register.
- Approved communication flows.
- Gateway configuration evidence.
- Segmentation validation records.

**Validation criteria:**

- Security boundaries are documented.
- Communication is restricted to approved flows.
- Unauthorised pathways are identified.
- Monitoring visibility is assessed.
- Changes are approved by appropriate IT/OT authorities.

All testing must be conducted in an authorised environment. Active testing against real production OT systems requires specific engineering approval and safety assessment.

### IMP-06: Protect PLC Configuration Integrity

**Related gap:** GAP-06

**Objective:**

Prevent and detect unauthorised changes to PLC configurations.

**Proposed improvement actions:**

- Establish approved PLC engineering access.
- Maintain configuration baselines.
- Require documented change approval.
- Protect engineering tools and credentials.
- Record authorised configuration changes.
- Maintain approved backups.
- Validate configuration changes.
- Establish recovery procedures.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.9, A.8.32.
- IEC 62443-3-3 — FR-2 and FR-3.
- NIST CSF 2.0 — PR.PS, DE.CM.

**Responsible function:** OT Engineering Lead.

**Required evidence:**

- PLC configuration records.
- Engineering access approvals.
- Change requests.
- Configuration comparison reports.
- Backup and restoration records.

**Validation criteria:**

- Authorised configurations are identifiable.
- Engineering access is controlled.
- Configuration changes are traceable.
- Recovery procedures are documented.

### IMP-07: Strengthen OT Engineering Workstation Security

**Related gap:** GAP-07

**Objective:**

Protect engineering workstations used to manage industrial control systems.

**Proposed improvement actions:**

- Maintain an approved software inventory.
- Apply secure configuration.
- Restrict administrative access.
- Deploy appropriate endpoint protection where supported.
- Monitor relevant security events.
- Control removable media.
- Review system updates and vulnerabilities.
- Restrict unnecessary connectivity.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.1, A.8.7, A.8.8, A.8.9.
- IEC 62443-3-3 — FR-1, FR-2 and FR-3.
- NIST CSF 2.0 — PR.PS.

**Responsible functions:** OT Engineering Lead and IT Security Team.

**Required evidence:**

- Endpoint inventory.
- Approved software records.
- Endpoint security configurations.
- Access review records.
- Security monitoring alerts.

**Validation criteria:**

- Workstations have assigned owners.
- Unnecessary access is restricted.
- Security configurations are reviewed.
- Monitoring capabilities are verified.

### IMP-08: Establish OT Vulnerability Management

**Related gap:** GAP-08

**Objective:**

Identify, evaluate and manage vulnerabilities affecting industrial systems without unnecessarily disrupting operations.

**Proposed improvement actions:**

- Maintain an OT vulnerability register.
- Review vendor security advisories.
- Identify unsupported systems.
- Prioritise vulnerabilities using risk and operational context.
- Evaluate compensating controls.
- Establish approved remediation procedures.
- Record patching and mitigation decisions.
- Coordinate changes with OT Operations.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.8.
- IEC 62443-2-1.
- IEC 62443-3-2.
- NIST CSF 2.0 — ID.RA, PR.PS.

**Responsible functions:** Information Security Manager and OT Engineering Lead.

**Required evidence:**

- Vulnerability register.
- Vendor advisories.
- Risk assessment records.
- Remediation approvals.
- Compensating control records.

**Validation criteria:**

- Vulnerabilities are documented.
- Risk prioritisation is traceable.
- Remediation decisions are approved.
- Outstanding vulnerabilities have assigned owners.

### IMP-09: Improve IT/OT Security Monitoring Coverage

**Related gap:** GAP-09

**Objective:**

Improve visibility of relevant security events across enterprise IT, industrial OT and network infrastructure.

**Proposed improvement actions:**

- Maintain a log source inventory.
- Onboard supported endpoint telemetry.
- Configure relevant Wazuh monitoring.
- Configure Suricata network monitoring.
- Validate sensor traffic visibility.
- Review industrial log availability.
- Monitor security infrastructure health.
- Establish alert triage procedures.
- Document monitoring gaps.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.15, A.8.16.
- IEC 62443-3-3 — FR-6.
- NIST CSF 2.0 — DE.CM, DE.AE.

**Responsible function:** SOC Lead.

**Required evidence:**

- Log source inventory.
- Wazuh alert records.
- Suricata event records.
- Detection validation reports.
- Monitoring coverage matrix.
- Monitoring availability records.

**Validation criteria:**

- Supported sources generate expected telemetry.
- Detection rules are validated.
- Network visibility is demonstrated.
- Monitoring gaps are documented.
- Alerts can be investigated.

### IMP-10: Validate IT/OT Incident Response

**Related gap:** GAP-10

**Objective:**

Improve the organisation's ability to identify, coordinate and respond to cybersecurity incidents safely.

**Proposed improvement actions:**

- Review incident response policies.
- Assign response responsibilities.
- Validate severity classification.
- Conduct authorised tabletop exercises.
- Review IT/OT escalation procedures.
- Validate evidence handling.
- Review containment decision authority.
- Record improvement actions.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.24, A.5.25, A.5.26, A.5.27.
- IEC 62443-2-1.
- IEC 62443-3-3 — FR-6.
- NIST CSF 2.0 — RS.MA, RS.AN, RS.CO, RS.MI.

**Responsible function:** Incident Response Manager.

**Required evidence:**

- Exercise records.
- Incident response test reports.
- Investigation records.
- Escalation records.
- Corrective action register.

**Validation criteria:**

- Roles are understood.
- Escalation procedures are followed.
- Evidence is recorded appropriately.
- OT operational authority is respected.
- Lessons learned are documented.

### IMP-11: Strengthen Backup Protection and Restoration

**Related gap:** GAP-11

**Objective:**

Protect backup infrastructure and establish confidence in restoration capabilities.

**Proposed improvement actions:**

- Define backup requirements.
- Restrict backup administration.
- Protect backup repositories.
- Consider offline or otherwise isolated backup copies where appropriate.
- Monitor backup activity.
- Establish restoration procedures.
- Conduct controlled restoration testing.
- Protect industrial configuration backups.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.13, A.8.14.
- IEC 62443-3-3 — FR-7.
- NIST CSF 2.0 — PR.IR, RC.RP.

**Responsible functions:** IT Infrastructure Manager and Business Continuity Manager.

**Required evidence:**

- Backup policy.
- Backup job records.
- Access configurations.
- Restoration test reports.
- Integrity verification records.

**Validation criteria:**

- Backup completion is monitored.
- Access is restricted.
- Restoration is tested.
- Restored systems are verified before operational acceptance.

### IMP-12: Establish Third-Party Security Assurance

**Related gap:** GAP-12

**Objective:**

Manage cybersecurity risks introduced through suppliers, vendors and external service providers.

**Proposed improvement actions:**

- Maintain a vendor inventory.
- Identify vendors with access to IT/OT systems.
- Define supplier security requirements.
- Review relevant vendor security practices.
- Include security obligations in contracts.
- Review remote access permissions.
- Establish security incident notification expectations.
- Record supplier risk decisions.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.19, A.5.20, A.5.21, A.5.22.
- IEC 62443-2-4.
- NIST CSF 2.0 — GV.SC.

**Responsible functions:** Information Security Manager and Vendor Management.

**Required evidence:**

- Vendor inventory.
- Supplier assessments.
- Contractual security requirements.
- Access approvals.
- Vendor review records.

**Validation criteria:**

- Relevant vendors are identified.
- Security requirements are documented.
- Access is authorised.
- Supplier risks are reviewed.

### IMP-13: Improve Industrial Change Management

**Related gap:** GAP-13

**Objective:**

Ensure industrial system changes are reviewed, authorised, tested and documented.

**Proposed improvement actions:**

- Establish a formal change request process.
- Assess cybersecurity and operational risks.
- Require appropriate approval.
- Review dependencies.
- Define testing requirements.
- Establish rollback arrangements.
- Record configuration changes.
- Verify system operation after approved changes.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.9, A.8.32.
- IEC 62443-3-3 — FR-3.
- NIST CSF 2.0 — PR.PS.

**Responsible function:** OT Engineering Lead.

**Required evidence:**

- Change request records.
- Approval records.
- Test reports.
- Configuration baselines.
- Post-change verification records.

**Validation criteria:**

- Changes are traceable.
- Required approvals are recorded.
- Testing is documented.
- Rollback requirements are considered.
- Operational acceptance is recorded.

### IMP-14: Establish Security Evidence Governance

**Related gap:** GAP-14

**Objective:**

Establish a reliable and traceable process for managing cybersecurity control evidence.

**Proposed improvement actions:**

- Maintain a central control evidence register.
- Assign evidence owners.
- Define evidence naming conventions.
- Record evidence sources.
- Establish review and validation status.
- Protect sensitive evidence.
- Track outstanding evidence requests.
- Maintain change history.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.33, A.5.35, A.5.36.
- NIST CSF 2.0 — GV.OV, ID.IM.

**Responsible function:** Information Security Manager.

**Required evidence:**

- Security control evidence register.
- Evidence ownership records.
- Review records.
- Validation reports.
- Corrective action records.

**Validation criteria:**

- Evidence has an identifiable source.
- Evidence is linked to relevant controls.
- Ownership and review status are recorded.
- Assessment conclusions are supported by evidence.

### IMP-15: Improve Industrial Business Continuity and Recovery

**Related gap:** GAP-15

**Objective:**

Strengthen the ability to restore industrial services safely following cybersecurity or infrastructure disruption.

**Proposed improvement actions:**

- Identify critical manufacturing dependencies.
- Establish recovery priorities.
- Define restoration procedures.
- Coordinate recovery with OT Operations.
- Validate backup integrity.
- Conduct authorised recovery exercises.
- Define operational acceptance criteria.
- Document recovery lessons learned.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.29, A.5.30, A.8.13, A.8.14.
- IEC 62443-3-3 — FR-7.
- NIST CSF 2.0 — RC.RP, RC.CO.

**Responsible functions:** Business Continuity Manager and OT Operations Manager.

**Required evidence:**

- Business continuity plans.
- Disaster recovery procedures.
- Recovery test reports.
- Backup validation records.
- Operational acceptance approvals.
- Lessons-learned records.

**Validation criteria:**

- Recovery priorities are documented.
- Recovery responsibilities are assigned.
- Restoration procedures are tested.
- OT Operations approves the return to operation.
- Recovery weaknesses are tracked.

## 7. Consolidated Framework Mapping

| Improvement ID | ISO/IEC 27001 | IEC 62443 | NIST CSF 2.0 |
|---|---|---|---|
| IMP-01 | A.5.1, A.5.2 | 2-1 | Govern |
| IMP-02 | A.5.9 | 2-1 | Identify |
| IMP-03 | A.5.15, A.5.16, A.8.2, A.8.5 | 3-3 | Protect |
| IMP-04 | A.5.19-A.5.22 | 2-4, 3-3 | Govern, Protect |
| IMP-05 | A.8.20-A.8.22 | 3-2, 3-3 | Protect |
| IMP-06 | A.8.9, A.8.32 | 3-3 | Protect, Detect |
| IMP-07 | A.8.1, A.8.7-A.8.9 | 3-3 | Protect |
| IMP-08 | A.8.8 | 2-1, 3-2 | Identify, Protect |
| IMP-09 | A.8.15, A.8.16 | 3-3 | Detect |
| IMP-10 | A.5.24-A.5.27 | 2-1, 3-3 | Respond |
| IMP-11 | A.8.13, A.8.14 | 3-3 | Protect, Recover |
| IMP-12 | A.5.19-A.5.22 | 2-4 | Govern |
| IMP-13 | A.8.9, A.8.32 | 3-3 | Protect |
| IMP-14 | A.5.33, A.5.35, A.5.36 | 2-1 | Govern, Identify |
| IMP-15 | A.5.29, A.5.30, A.8.13, A.8.14 | 3-3 | Recover |

The mapping is illustrative and identifies relevant framework relationships. It does not establish that each improvement fully satisfies the referenced requirements.

## 8. Improvement Dependencies

Some improvements depend on other activities being established first.

| Improvement | Important Dependencies |
|---|---|
| IMP-01 | Management approval and organisational responsibilities |
| IMP-02 | Asset ownership and inventory governance |
| IMP-03 | Identity services and approved access roles |
| IMP-04 | Network architecture and remote access infrastructure |
| IMP-05 | Approved architecture and communication requirements |
| IMP-06 | PLC inventory and engineering change management |
| IMP-07 | Engineering workstation inventory and operational approval |
| IMP-08 | Asset inventory and vulnerability information |
| IMP-09 | Log source availability and monitoring architecture |
| IMP-10 | Incident response roles and approved procedures |
| IMP-11 | Backup inventory and recovery requirements |
| IMP-12 | Vendor inventory and procurement governance |
| IMP-13 | Asset ownership and engineering responsibilities |
| IMP-14 | Control mapping and evidence ownership |
| IMP-15 | Business impact and recovery requirements |

## 9. Improvement Tracking Register

Use the following structure to track actual progress if improvements are performed in an authorised environment.

| Action ID | Status | Owner | Evidence Reference | Validation Result |
|---|---|---|---|---|
| IMP-01 | Proposed | Senior Management | Pending | Not Validated |
| IMP-02 | Proposed | IT and OT Management | Pending | Not Validated |
| IMP-03 | Proposed | IT Infrastructure and OT Operations | Pending | Not Validated |
| IMP-04 | Proposed | OT Operations and Information Security | Pending | Not Validated |
| IMP-05 | Proposed | Network and Infrastructure Lead | Pending | Not Validated |
| IMP-06 | Proposed | OT Engineering Lead | Pending | Not Validated |
| IMP-07 | Proposed | OT Engineering and IT Security | Pending | Not Validated |
| IMP-08 | Proposed | Information Security and OT Engineering | Pending | Not Validated |
| IMP-09 | Proposed | SOC Lead | Pending | Not Validated |
| IMP-10 | Proposed | Incident Response Manager | Pending | Not Validated |
| IMP-11 | Proposed | IT Infrastructure Manager | Pending | Not Validated |
| IMP-12 | Proposed | Information Security and Vendor Management | Pending | Not Validated |
| IMP-13 | Proposed | OT Engineering Lead | Pending | Not Validated |
| IMP-14 | Proposed | Information Security Manager | Pending | Not Validated |
| IMP-15 | Proposed | Business Continuity Manager | Pending | Not Validated |

## 10. Improvement Effectiveness Metrics

The following metrics may be used to evaluate future improvement effectiveness.

| Metric | Purpose |
|---|---|
| Asset Ownership Coverage | Measure the proportion of registered assets with assigned owners |
| Privileged Access Review Coverage | Measure completion of privileged access reviews |
| Vendor Access Review Coverage | Measure review of external access permissions |
| Network Segmentation Validation | Track validation of approved security boundaries |
| Vulnerability Remediation Status | Track identified vulnerabilities and treatment decisions |
| Monitoring Coverage | Measure visibility across supported assets and log sources |
| Detection Validation Rate | Track successfully validated detection scenarios |
| Incident Response Exercise Results | Evaluate response process effectiveness |
| Backup Restoration Success | Measure validated restoration results |
| Recovery Validation Coverage | Track tested recovery procedures |
| Evidence Completeness | Measure availability of required control evidence |
| Open Improvement Actions | Track outstanding corrective and preventive actions |

Metrics should be interpreted in context. A high completion percentage alone does not establish that a security control is effective.

## 11. Governance and Review

The proposed improvement plan should be governed through:

- Assigned action owners.
- Management oversight.
- Documented approval decisions.
- Risk-based prioritisation.
- Evidence-based status updates.
- Change management.
- Review of residual risk.
- Escalation of unresolved issues.
- Lessons learned and continuous improvement.

Changes affecting industrial operations must be reviewed and authorised by the appropriate OT and operational safety authorities.

## 12. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All improvement actions are proposed.
- No implementation is claimed.
- No control effectiveness has been established.
- No formal compliance or certification assessment has been performed.
- Framework mappings are illustrative.
- Actual implementation requires technical assessment, approval and evidence.
- OT changes must consider system availability and operational safety.

## 13. References

1. ISO/IEC 27001:2022 — Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 — Information Security Controls Guidance.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final

## 14. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial industrial cybersecurity control improvement plan | Durvank Shashank Mhatre |

---

**End of Document**
