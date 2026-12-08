# Industrial Cybersecurity Risk Treatment Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Risk Treatment Plan |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |
| Risks Covered | R-01 to R-15 |

## 2. Purpose

This document defines the proposed treatment measures for the cybersecurity risks identified in the Industrial Cybersecurity Risk Register.

The treatment plan translates risk assessment findings into practical security recommendations for the fictional SteelWorks Manufacturing Ltd. environment.

It covers enterprise IT, industrial Operational Technology (OT), network infrastructure, cybersecurity systems and supporting infrastructure.

The objective is to reduce the likelihood or potential impact of identified risks through appropriate technical, operational and governance controls.

All treatment measures are proposed recommendations for an educational portfolio project. They are not evidence of implemented controls or verified security improvements.

## 3. Risk Treatment Objectives

The treatment plan aims to:

- Address the 15 identified cybersecurity risk scenarios.
- Recommend appropriate preventive, detective and corrective controls.
- Strengthen enterprise IT and industrial OT security.
- Improve identity and privileged access management.
- Strengthen network segmentation and remote access security.
- Protect industrial control system integrity and availability.
- Improve security monitoring and incident detection.
- Strengthen backup and recovery capabilities.
- Establish treatment ownership and accountability.
- Define evidence and validation requirements.

## 4. Risk Treatment Approach

The project uses four recognised risk treatment options.

| Treatment Option | Description |
|---|---|
| Mitigate | Introduce or strengthen controls to reduce likelihood or impact. |
| Avoid | Eliminate or discontinue an activity that creates unacceptable risk. |
| Transfer | Share defined financial or contractual consequences through appropriate arrangements. |
| Accept | Retain a risk through an authorised and documented decision. |

The 15 risks in the current register are primarily assigned the Mitigate treatment strategy.

This does not mean that every risk must be addressed through the same controls. Treatment must be appropriate to the asset, threat scenario, operational requirements and potential consequences.

## 5. Risk Treatment Summary

| Risk ID | Risk Title | Inherent Risk | Proposed Treatment | Priority |
|---|---|---|---|---|
| R-01 | Enterprise Identity Compromise | High | Strengthen identity and privileged access security. | High |
| R-02 | Enterprise Server Ransomware | High | Improve endpoint protection, patching and recovery. | High |
| R-03 | Backup Infrastructure Compromise | High | Protect backup administration and recovery data. | High |
| R-04 | Inadequate IT/OT Network Segmentation | High | Strengthen industrial network boundaries. | High |
| R-05 | Unauthorised SCADA Access | High | Restrict and monitor SCADA access. | High |
| R-06 | HMI Service Disruption | High | Improve HMI hardening and availability protection. | High |
| R-07 | Engineering Workstation Compromise | High | Secure engineering access and configuration activities. | High |
| R-08 | Unauthorised PLC Configuration Changes | High | Protect PLC configurations and engineering changes. | High |
| R-09 | Third-Party Remote Access Compromise | High | Strengthen vendor access governance. | High |
| R-10 | Security Monitoring Visibility Loss | High | Improve logging, monitoring and alert handling. | High |
| R-11 | Industrial Historian Data Compromise | Medium | Protect historian data and access. | Medium |
| R-12 | Industrial Network Availability Disruption | Medium | Improve network resilience and monitoring. | Medium |
| R-13 | Exploitation of Legacy OT Technology | High | Apply lifecycle and vulnerability risk management. | High |
| R-14 | Unauthorised Disclosure of Engineering Information | Medium | Strengthen engineering information protection. | Medium |
| R-15 | Virtualisation Infrastructure Compromise | High | Harden virtualisation management and infrastructure. | High |

Priority reflects the inherent risk assessment and proposed treatment importance. Actual implementation order should also consider operational dependencies, safety requirements, available resources and authorised management decisions.

## 6. Detailed Risk Treatment Plans

### R-01 — Enterprise Identity Compromise

**Affected Asset:** SWM-IT-002 — Active Directory

**Treatment Objective:** Reduce the possibility of unauthorised access through compromised or misused enterprise credentials.

**Proposed Security Controls:**

- Multi-factor authentication for privileged and sensitive access.
- Role-based access control.
- Least-privilege permissions.
- Privileged Access Management (PAM).
- Periodic privileged account reviews.
- Monitoring of authentication and administrative activity.
- Secure management of service accounts.

**Recommended Actions:**

1. Review privileged accounts and administrative permissions.
2. Identify unnecessary or excessive access.
3. Define appropriate role-based access groups.
4. Introduce stronger authentication requirements.
5. Establish procedures for privileged account monitoring.
6. Review and document access changes.

**Responsible Function:** IT Infrastructure Manager.

**Required Evidence:**

- Privileged account inventory.
- Access review records.
- Authentication policy documentation.
- Privileged access management records.
- Identity monitoring reports.

**Validation Criteria:**

- Privileged access is restricted to authorised roles.
- Authentication requirements are documented.
- Access review evidence is available.
- Administrative activity can be monitored.

### R-02 — Enterprise Server Ransomware

**Affected Asset:** SWM-IT-003 — Enterprise Server

**Treatment Objective:** Reduce the likelihood and impact of ransomware affecting enterprise services.

**Proposed Security Controls:**

- Endpoint Detection and Response (EDR).
- Security patch management.
- Secure system configuration.
- Application control where appropriate.
- Network segmentation.
- Centralised security logging.
- Tested backup and recovery procedures.

**Recommended Actions:**

1. Establish an enterprise server hardening baseline.
2. Maintain an approved software and patch inventory.
3. Deploy suitable endpoint security monitoring.
4. Restrict unnecessary administrative access.
5. Monitor suspicious file and process activity.
6. Verify that recovery procedures are documented and tested.

**Responsible Function:** IT Infrastructure Manager.

**Required Evidence:**

- Server configuration baseline.
- Patch management records.
- EDR deployment and alert records.
- Access control documentation.
- Backup restoration test results.

**Validation Criteria:**

- Server security configuration can be reviewed.
- Endpoint monitoring coverage is documented.
- Patch status is tracked.
- Recovery evidence is available.

### R-03 — Backup Infrastructure Compromise

**Affected Assets:** SWM-IT-008 — Backup Server; SWM-INF-004 — Backup Storage

**Treatment Objective:** Protect recovery data against unauthorised access, deletion, modification and ransomware.

**Proposed Security Controls:**

- Immutable or offline backup copies where appropriate.
- Separate backup administration accounts.
- MFA for backup administration.
- Restricted access to backup storage.
- Backup integrity monitoring.
- Regular restoration testing.
- Protected backup management interfaces.

**Recommended Actions:**

1. Identify critical backup repositories.
2. Separate backup administration from ordinary enterprise administration.
3. Restrict backup deletion and modification privileges.
4. Evaluate immutable or offline backup options.
5. Monitor backup job failures and suspicious activity.
6. Perform controlled restoration tests.
7. Document recovery dependencies and responsibilities.

**Responsible Function:** IT Infrastructure Manager.

**Required Evidence:**

- Backup architecture.
- Backup access control records.
- Backup job monitoring reports.
- Restoration test reports.
- Backup retention and protection policies.

**Validation Criteria:**

- Backup access is appropriately restricted.
- Recovery copies are protected against unauthorised modification.
- Restoration tests demonstrate recoverability.
- Backup failures are monitored and investigated.

### R-04 — Inadequate IT/OT Network Segmentation

**Affected Assets:** SWM-NET-003 — Industrial DMZ Security Gateway; SWM-NET-004 — OT Security Gateway

**Treatment Objective:** Prevent unauthorised communication between enterprise IT, the Industrial DMZ and industrial OT environments.

**Proposed Security Controls:**

- Zone-based network segmentation.
- Deny-by-default boundary policies.
- Approved communication flows.
- Controlled Industrial DMZ services.
- Network access restrictions.
- Network security monitoring.
- Periodic boundary rule reviews.

**Recommended Actions:**

1. Review the conceptual IT/OT network architecture.
2. Identify required communication pathways.
3. Document approved source, destination and business purpose for each flow.
4. Restrict unnecessary cross-zone communication.
5. Review Industrial DMZ service placement.
6. Establish approval and change management for boundary rule modifications.
7. Monitor relevant network boundary activity.

**Responsible Function:** Network Security Manager.

**Required Evidence:**

- Approved network architecture.
- Network zone documentation.
- Communication flow register.
- Firewall and gateway rule review records.
- Network monitoring evidence.

**Validation Criteria:**

- Network boundaries are documented.
- Approved communication paths have defined business purposes.
- Unnecessary communication is restricted.
- Boundary changes are authorised and recorded.

**OT Safety Consideration:** Changes to industrial network boundaries must be reviewed and authorised by appropriate OT engineering and operations personnel. Security testing must not disrupt real production systems.

### R-05 — Unauthorised SCADA Access

**Affected Asset:** SWM-OT-003 — SCADA Server

**Treatment Objective:** Restrict access to supervisory systems and protect industrial monitoring and control functions.

**Proposed Security Controls:**

- Role-based access control.
- Strong authentication.
- Least-privilege administration.
- Controlled remote access.
- Secure configuration management.
- Appropriate security logging.
- Network segmentation.

**Recommended Actions:**

1. Identify authorised SCADA users and administrators.
2. Document required operational permissions.
3. Remove unnecessary access where approved.
4. Restrict administrative connectivity to approved pathways.
5. Monitor authentication and administrative events.
6. Establish configuration backup and change review procedures.

**Responsible Function:** OT Operations Manager.

**Required Evidence:**

- SCADA access control matrix.
- Approved user inventory.
- Administrative access records.
- Configuration management records.
- Security monitoring records.

**Validation Criteria:**

- Authorised roles and permissions are documented.
- Access pathways are restricted.
- Administrative activity is recorded.
- Configuration changes follow approved procedures.

### R-06 — HMI Service Disruption

**Affected Asset:** SWM-OT-004 — Human-Machine Interface

**Treatment Objective:** Improve HMI availability and protect operator access to supervisory information.

**Proposed Security Controls:**

- Secure system configuration.
- Restricted user access.
- Vendor-supported software lifecycle management.
- Availability monitoring.
- Approved backup and recovery arrangements.
- Controlled software installation.
- Documented operational fallback procedures.

**Recommended Actions:**

1. Document HMI system dependencies.
2. Establish an approved configuration baseline.
3. Review authorised operator and administrator access.
4. Identify software lifecycle and support requirements.
5. Monitor service availability.
6. Document recovery and alternative operating procedures with OT operations personnel.

**Responsible Function:** OT Operations Manager.

**Required Evidence:**

- HMI configuration baseline.
- Access control records.
- Software support information.
- Availability monitoring records.
- Recovery procedure documentation.

**Validation Criteria:**

- HMI security requirements are documented.
- Access permissions are reviewed.
- Availability monitoring is available.
- Recovery arrangements are reviewed by OT operations.

### R-07 — Engineering Workstation Compromise

**Affected Asset:** SWM-OT-005 — Engineering Workstation

**Treatment Objective:** Protect engineering workstations and prevent unauthorised access to industrial engineering functions.

**Proposed Security Controls:**

- Dedicated engineering accounts.
- Least-privilege access.
- Approved software installation.
- Endpoint protection compatible with OT requirements.
- Controlled removable media.
- Configuration backups.
- Engineering change approval.

**Recommended Actions:**

1. Identify authorised engineering users.
2. Review administrative permissions.
3. Establish an approved software inventory.
4. Restrict unauthorised application installation.
5. Establish removable media handling requirements.
6. Protect engineering project files and configurations.
7. Require authorised review of engineering changes.

**Responsible Function:** OT Engineering Manager.

**Required Evidence:**

- Engineering workstation inventory.
- Access control records.
- Approved software list.
- Removable media policy.
- Engineering change records.
- Configuration backup evidence.

**Validation Criteria:**

- Engineering access is limited to authorised personnel.
- Software and removable media requirements are documented.
- Engineering changes are traceable.
- Configuration recovery information is maintained.

### R-08 — Unauthorised PLC Configuration Changes

**Affected Asset:** SWM-OT-006 — Programmable Logic Controller

**Treatment Objective:** Protect PLC configurations and prevent unauthorised changes to industrial control logic.

**Proposed Security Controls:**

- Restricted engineering access.
- Authorised change management.
- Configuration backup.
- Change logging where supported.
- Approved engineering procedures.
- Appropriate network access restrictions.
- Independent engineering validation where required.

**Recommended Actions:**

1. Identify personnel authorised to modify PLC configurations.
2. Establish an approved engineering change process.
3. Maintain controlled backups of approved configurations.
4. Record and review configuration changes.
5. Require appropriate validation before operational use.
6. Maintain a recovery procedure for approved configurations.

**Responsible Function:** OT Engineering Manager.

**Required Evidence:**

- PLC asset and configuration inventory.
- Engineering access approvals.
- Configuration backup records.
- Change management records.
- Engineering validation documentation.

**Validation Criteria:**

- PLC modification access is restricted.
- Approved configuration records are maintained.
- Changes are authorised and traceable.
- Recovery procedures are documented.

**Safety Consideration:** PLC configuration changes can affect physical processes. Any real-world validation must follow approved engineering and operational safety procedures.

### R-09 — Third-Party Remote Access Compromise

**Affected Asset:** SWM-NET-005 — Remote Access Infrastructure

**Treatment Objective:** Ensure supplier and vendor remote access is controlled, authorised and monitored.

**Proposed Security Controls:**

- MFA.
- Formal access approval.
- Time-limited access where practical.
- Controlled jump server access.
- Restricted destination systems.
- Session logging and monitoring.
- Supplier security requirements.
- Periodic vendor access reviews.

**Recommended Actions:**

1. Maintain an inventory of third-party remote access accounts.
2. Establish a formal approval process.
3. Require appropriate authentication.
4. Restrict access to approved systems and services.
5. Review access after vendor work is completed.
6. Monitor remote sessions.
7. Establish procedures for revoking access.

**Responsible Function:** Network Security Manager.

**Required Evidence:**

- Vendor access register.
- Remote access policy.
- Approval records.
- Session logs.
- Supplier security agreements.
- Periodic access review records.

**Validation Criteria:**

- Vendor accounts have identifiable owners and business purposes.
- Access requires appropriate approval.
- Remote sessions are monitored.
- Unnecessary or expired access is removed.

### R-10 — Security Monitoring Visibility Loss

**Affected Assets:** SWM-SEC-001 — SIEM Platform; SWM-SEC-003 — Intrusion Detection System

**Treatment Objective:** Improve security event collection, monitoring coverage and alert investigation.

**Proposed Security Controls:**

- Centralised logging.
- SIEM monitoring.
- IDS health monitoring.
- Log integrity protection.
- Defined alert escalation.
- Monitoring coverage reviews.
- Detection rule validation.

**Recommended Actions:**

1. Identify important log sources across IT and OT.
2. Document expected log collection coverage.
3. Monitor SIEM and IDS service health.
4. Establish alert severity and escalation criteria.
5. Define investigation and evidence preservation procedures.
6. Review detection rules for relevant threat scenarios.
7. Document monitoring gaps and remediation actions.

**Responsible Function:** SOC Manager.

**Required Evidence:**

- Log source inventory.
- SIEM ingestion records.
- IDS monitoring records.
- Alert investigation reports.
- Detection rule documentation.
- Monitoring coverage reviews.

**Validation Criteria:**

- Important log sources are documented.
- Monitoring failures can be identified.
- Alerts have defined investigation responsibilities.
- Detection rules are reviewed and validated using authorised lab evidence.

### R-11 — Industrial Historian Data Compromise

**Affected Asset:** SWM-OT-002 — Industrial Historian

**Treatment Objective:** Protect the confidentiality and integrity of historical industrial process information.

**Proposed Security Controls:**

- Role-based access control.
- Restricted administrative access.
- Appropriate logging.
- Data integrity protection.
- Controlled data transfer.
- Secure configuration management.

**Recommended Actions:**

1. Identify authorised historian users.
2. Review administrative permissions.
3. Restrict unnecessary access to historical data.
4. Document approved data transfer pathways.
5. Monitor important administrative and data access events.
6. Establish suitable data backup and recovery requirements.

**Responsible Function:** OT Operations Manager.

**Required Evidence:**

- Historian access matrix.
- Data transfer architecture.
- Access review records.
- Relevant monitoring records.
- Backup and recovery documentation.

**Validation Criteria:**

- Access permissions are documented.
- Data transfer pathways are controlled.
- Relevant events are logged.
- Recovery requirements are documented.

### R-12 — Industrial Network Availability Disruption

**Affected Asset:** SWM-NET-002 — OT Network Switch

**Treatment Objective:** Improve industrial network resilience and visibility into network availability.

**Proposed Security Controls:**

- Approved network architecture.
- Network health monitoring.
- Appropriate redundancy design.
- Controlled network configuration changes.
- Configuration backups.
- Documented recovery procedures.

**Recommended Actions:**

1. Identify critical network dependencies.
2. Document network availability requirements.
3. Review appropriate redundancy options with network and OT engineering teams.
4. Maintain approved network configurations.
5. Monitor network health and connectivity.
6. Document recovery procedures.

**Responsible Function:** Network Operations Manager.

**Required Evidence:**

- Network architecture.
- Network configuration records.
- Network monitoring reports.
- Approved change records.
- Recovery procedure documentation.

**Validation Criteria:**

- Important network dependencies are documented.
- Network health is monitored.
- Configuration changes are traceable.
- Recovery procedures are reviewed.

### R-13 — Exploitation of Legacy OT Technology

**Affected Assets:** SWM-OT-003 — SCADA Server; SWM-OT-004 — HMI; SWM-OT-006 — PLC

**Treatment Objective:** Reduce exposure associated with unsupported or difficult-to-update industrial technology.

**Proposed Security Controls:**

- OT asset lifecycle management.
- Vendor security advisory monitoring.
- Risk-based vulnerability assessment.
- Compensating security controls.
- Controlled patch testing.
- Network segmentation.
- Approved system upgrade planning.

**Recommended Actions:**

1. Maintain an inventory of industrial software and firmware versions.
2. Identify vendor support and lifecycle information.
3. Review relevant security advisories.
4. Assess vulnerabilities in the context of operational requirements.
5. Evaluate compensating controls where patching is not immediately feasible.
6. Document upgrade and replacement considerations.
7. Require OT engineering approval for changes.

**Responsible Function:** OT Engineering Manager.

**Required Evidence:**

- OT software and firmware inventory.
- Vendor lifecycle information.
- Vulnerability assessment records.
- Patch assessment documentation.
- Compensating control records.
- Approved change documentation.

**Validation Criteria:**

- Technology lifecycle status is documented.
- Relevant vulnerabilities are assessed.
- Treatment decisions have technical justification.
- Compensating controls are reviewed.

**OT Safety Consideration:** Patching or replacing industrial technology must be evaluated for compatibility, process availability and safety. Routine IT patching assumptions must not be applied blindly to OT systems.

### R-14 — Unauthorised Disclosure of Engineering Information

**Affected Asset:** SWM-OT-005 — Engineering Workstation

**Treatment Objective:** Protect sensitive engineering documentation, technical configurations and industrial information.

**Proposed Security Controls:**

- Least-privilege access.
- Secure document storage.
- Controlled removable media.
- Appropriate data handling procedures.
- Access logging.
- Information classification.
- Secure data transfer.

**Recommended Actions:**

1. Identify sensitive engineering information.
2. Define appropriate information classifications.
3. Restrict access according to engineering responsibilities.
4. Establish secure storage and sharing requirements.
5. Document removable media handling requirements.
6. Review access and information handling practices.

**Responsible Function:** OT Engineering Manager.

**Required Evidence:**

- Information classification records.
- Engineering document access matrix.
- Data handling procedures.
- Removable media records.
- Access monitoring evidence.

**Validation Criteria:**

- Sensitive engineering information is identified.
- Access is restricted to authorised users.
- Handling requirements are documented.
- Relevant access activity can be reviewed.

### R-15 — Virtualisation Infrastructure Compromise

**Affected Asset:** SWM-INF-001 — Virtualisation Infrastructure

**Treatment Objective:** Protect virtualisation management systems and reduce the impact of unauthorised access.

**Proposed Security Controls:**

- Restricted management access.
- MFA.
- Administrative role separation.
- Secure configuration baselines.
- Patch management.
- Management network isolation.
- Configuration backups.
- Security event monitoring.

**Recommended Actions:**

1. Identify virtualisation management interfaces.
2. Review administrative accounts and permissions.
3. Restrict management access to authorised pathways.
4. Establish secure configuration requirements.
5. Review software and platform support status.
6. Monitor administrative activity.
7. Protect virtualisation configuration backups.

**Responsible Function:** IT Infrastructure Manager.

**Required Evidence:**

- Virtualisation asset inventory.
- Administrative access records.
- Configuration baseline.
- Patch management records.
- Monitoring reports.
- Configuration backup evidence.

**Validation Criteria:**

- Management access is restricted.
- Administrative privileges are documented.
- Configuration requirements are defined.
- Relevant security events are monitored.

## 7. Cross-Cutting Security Improvement Areas

Some security improvements address multiple risks and should be considered as shared control initiatives.

| Improvement Area | Related Risk IDs | Expected Security Benefit |
|---|---|---|
| Identity and Privileged Access Management | R-01, R-05, R-07, R-09, R-15 | Reduces unauthorised access and privilege abuse. |
| Network Segmentation | R-04, R-05, R-09, R-12, R-13 | Restricts unnecessary communication and limits exposure. |
| Endpoint and System Protection | R-02, R-06, R-07, R-13 | Improves protection of enterprise and industrial systems. |
| Backup and Recovery | R-02, R-03, R-06, R-12, R-15 | Improves recovery preparedness. |
| Security Monitoring | R-01, R-02, R-05, R-09, R-10, R-11, R-15 | Improves visibility and incident detection. |
| Change Management | R-06, R-07, R-08, R-12, R-13 | Protects system integrity and operational stability. |
| Third-Party Governance | R-09, R-14 | Improves supplier access and information protection. |
| Vulnerability and Lifecycle Management | R-02, R-06, R-13, R-15 | Reduces exposure to known and unsupported technology weaknesses. |

## 8. Treatment Tracking Register

The following register provides a consolidated view of treatment ownership and evidence requirements.

All treatment statuses are initially set to Proposed.

| Risk ID | Responsible Function | Treatment Status | Evidence Required |
|---|---|---|---|
| R-01 | IT Infrastructure Manager | Proposed | Identity and privileged access reviews. |
| R-02 | IT Infrastructure Manager | Proposed | EDR, patching and recovery evidence. |
| R-03 | IT Infrastructure Manager | Proposed | Backup protection and restoration records. |
| R-04 | Network Security Manager | Proposed | Segmentation and communication flow reviews. |
| R-05 | OT Operations Manager | Proposed | SCADA access and monitoring records. |
| R-06 | OT Operations Manager | Proposed | HMI configuration and availability evidence. |
| R-07 | OT Engineering Manager | Proposed | Engineering access and change records. |
| R-08 | OT Engineering Manager | Proposed | PLC configuration and approval records. |
| R-09 | Network Security Manager | Proposed | Vendor access approvals and session records. |
| R-10 | SOC Manager | Proposed | SIEM, IDS and alert investigation evidence. |
| R-11 | OT Operations Manager | Proposed | Historian access and data integrity records. |
| R-12 | Network Operations Manager | Proposed | Network monitoring and recovery evidence. |
| R-13 | OT Engineering Manager | Proposed | Lifecycle and vulnerability assessment records. |
| R-14 | OT Engineering Manager | Proposed | Information classification and access records. |
| R-15 | IT Infrastructure Manager | Proposed | Virtualisation hardening and access evidence. |

## 9. Treatment Validation and Closure Criteria

A risk treatment should not be considered complete merely because a recommendation has been documented.

The following stages should be considered:

| Stage | Description | Required Evidence |
|---|---|---|
| Proposed | A treatment recommendation has been documented. | Risk treatment plan. |
| Approved | The appropriate authority has approved the treatment. | Approval record. |
| Implemented | The control has been deployed or the required process established. | Implementation evidence. |
| Validated | The control has been assessed to determine whether it operates as intended. | Test or review results. |
| Monitored | The control is subject to ongoing oversight. | Monitoring and review records. |

A treatment may require further remediation if validation identifies gaps.

Risk closure and residual risk acceptance must follow the applicable governance process.

## 10. Risk Treatment Governance

Risk treatment responsibilities are divided between business owners, technical teams and security functions.

### Risk Owners

- Review treatment recommendations.
- Confirm business priorities.
- Coordinate required approvals.
- Review residual risk.
- Escalate risks requiring acceptance.

### Technical Teams

- Evaluate technical feasibility.
- Design and implement approved controls.
- Maintain configuration and implementation evidence.
- Support validation activities.

### Security Team

- Provide security recommendations.
- Support control assessment.
- Review monitoring and detection requirements.
- Coordinate risk reporting and escalation.

### OT Operations and Engineering

- Review proposed changes affecting industrial systems.
- Consider process availability and safety requirements.
- Authorise appropriate operational changes.
- Support validation of industrial security measures.

## 11. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All risks and treatments are educational examples.
- Treatment recommendations are not evidence of implementation.
- Treatment effectiveness has not been established.
- No real industrial equipment has been modified or tested.
- Implementation requires appropriate technical and operational approval.
- Safety-related changes require specialist review.
- Actual treatment priorities may differ according to business risk appetite and operational constraints.

## 12. References

The treatment approach is informed by:

1. ISO/IEC 27001:2022 — Information Security Management Systems.
2. ISO/IEC 27002:2022 — Information Security Controls.
3. NIST Cybersecurity Framework 2.0.
4. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
5. ISA/IEC 62443 series — Industrial Automation and Control Systems Security.

Reference resources:

- https://www.iso.org/standard/27001
- https://www.nist.gov/cyberframework
- https://csrc.nist.gov/pubs/sp/800/82/r3/final
- https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 13. Conclusion

The risk treatment plan translates the 15 identified cybersecurity risk scenarios into proposed security improvement actions.

It establishes treatment objectives, recommended controls, responsible functions, evidence requirements and validation criteria across enterprise IT and industrial OT.

The plan provides a foundation for accountable risk management and supports the subsequent assessment of residual cybersecurity risk.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Industrial Cybersecurity Risk Treatment Plan  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. All treatment measures are recommendations for a fictional environment and do not represent implemented or verified security controls at JSW Steel or any other real organisation.
