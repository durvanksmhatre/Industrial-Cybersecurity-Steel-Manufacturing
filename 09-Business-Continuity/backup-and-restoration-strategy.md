# Backup and Restoration Strategy

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Backup and Restoration Strategy |
| Document ID | BCDR-06 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to establish a proposed backup and restoration strategy for protecting essential organisational information, enterprise IT services, industrial OT configurations and supporting infrastructure.

The strategy aims to:

- Reduce the risk of permanent data loss.
- Support business continuity and disaster recovery.
- Protect critical industrial configurations.
- Improve resilience against ransomware and destructive attacks.
- Establish backup security requirements.
- Define restoration and verification principles.
- Support recovery of essential IT and OT services.
- Maintain evidence of backup and restoration activities.

## 3. Scope

This strategy covers backup and restoration considerations for the following environments.

| Environment | Representative Information and Systems |
|---|---|
| Enterprise IT | ERP data, business documents, application data and server configurations |
| Identity Infrastructure | Directory service configurations and authorised recovery information |
| Industrial OT | Approved PLC project files, SCADA configurations and HMI configurations |
| Engineering | Engineering workstation configurations and project files |
| Historian | Industrial process history and relevant supporting data |
| Network Infrastructure | Approved network device configurations and security policies |
| Cybersecurity | Wazuh configurations, Suricata rules and monitoring configurations |
| Virtual Infrastructure | VMware virtual machine configurations and relevant virtual machine data |
| Documentation | Recovery procedures, asset inventories and security documentation |

Actual backup coverage must be determined through asset ownership, business impact and technical dependency assessments.

## 4. Backup and Restoration Objectives

The objectives are to:

1. Protect essential business and industrial information.
2. Maintain recoverable copies of critical configurations.
3. Reduce the impact of ransomware and data corruption.
4. Protect backup infrastructure from unauthorised access.
5. Establish appropriate backup frequency and retention requirements.
6. Verify backup integrity and recoverability.
7. Support controlled restoration of IT and OT systems.
8. Maintain separation between production systems and backup infrastructure.
9. Preserve relevant recovery evidence.
10. Improve organisational recovery readiness.

## 5. Backup Principles

### 5.1 Availability

Essential data and configurations should have appropriate backup coverage.

### 5.2 Integrity

Backup data should be protected against unauthorised alteration and corruption.

### 5.3 Confidentiality

Sensitive backup information should be protected using appropriate access controls and encryption.

### 5.4 Separation

Backup infrastructure should be appropriately separated from production environments.

### 5.5 Recoverability

Backup success should be evaluated through restoration testing, not merely successful backup-job completion.

### 5.6 Least Privilege

Backup administration should be restricted to authorised personnel.

### 5.7 OT Safety

Industrial configurations must only be restored or applied by authorised engineering personnel following applicable operational and safety procedures.

## 6. Backup Architecture

The proposed conceptual backup architecture is:

**Production Systems → Controlled Backup Process → Protected Backup Repository → Recovery Environment → Validation → Authorised Restoration**

The architecture should support:

- Controlled data transfer.
- Restricted backup administration.
- Protected backup repositories.
- Offline or immutable recovery copies where technically supported.
- Backup integrity verification.
- Recovery access control.
- Documented restoration procedures.

Backup systems should not provide unrestricted connectivity between enterprise IT and industrial OT networks.

For industrial environments, backup and data transfer mechanisms should be designed according to operational requirements and approved network boundaries.

## 7. Backup Types

The following backup types may be considered.

| Backup Type | Description | Primary Use |
|---|---|---|
| Full Backup | Copies all selected data | Complete recovery baseline |
| Incremental Backup | Copies changes since the previous backup | Efficient storage and recovery |
| Differential Backup | Copies changes since the last full backup | Simplified recovery chains |
| Configuration Backup | Preserves approved system configurations | Infrastructure and engineering recovery |
| Application Backup | Preserves application data and supporting information | Business application recovery |
| System Image Backup | Captures a system image | System-level restoration |
| Offline Backup | Maintains a copy disconnected from normal network access | Protection against network-based compromise |
| Immutable Backup | Uses storage protections that prevent modification or deletion for a defined period | Ransomware resilience |

Backup types should be selected according to system criticality, recovery requirements and available technology.

## 8. Backup Coverage Requirements

### 8.1 Enterprise IT

The organisation should consider backing up:

- ERP application data.
- Business application databases.
- File server information.
- Directory service recovery information.
- Server configurations.
- Essential business documents.
- Relevant application configurations.

### 8.2 Industrial OT

The organisation should consider protecting:

- Approved PLC engineering project files.
- SCADA configuration files.
- HMI configuration files.
- Historian configurations.
- Engineering workstation configurations.
- Industrial network device configurations.
- Relevant system documentation.

Industrial backups must be managed carefully because incorrect or outdated configurations can affect physical processes.

### 8.3 Cybersecurity Infrastructure

Backup coverage should consider:

- Wazuh manager configuration.
- Wazuh custom detection rules.
- Suricata configuration files.
- Custom Suricata signatures.
- Security monitoring configurations.
- Relevant dashboards and reports.
- Essential log management configurations.

Security logs should also be protected according to evidence retention and investigation requirements.

### 8.4 Documentation

The organisation should maintain protected copies of:

- Business continuity plans.
- Disaster recovery plans.
- Asset inventories.
- Network architecture documentation.
- Risk registers.
- Incident response procedures.
- Recovery instructions.

## 9. Backup Frequency and Retention

Backup frequency and retention should be determined through the Business Impact Analysis and approved recovery requirements.

The following table provides illustrative planning considerations only.

| Data Category | Illustrative Backup Approach | Retention Consideration |
|---|---|---|
| Critical business databases | Frequent backups and transaction-log protection where supported | Business and regulatory requirements |
| Enterprise servers | Regular full and incremental backups | Recovery requirements |
| ERP data | Application-consistent backups | Business data retention requirements |
| PLC engineering projects | Backup after authorised configuration changes | Approved engineering records |
| SCADA/HMI configurations | Backup after authorised changes | Configuration history requirements |
| Historian data | Regular application-consistent or data-level backups | Operational and business requirements |
| Network configurations | Backup after authorised changes | Configuration history requirements |
| Security configurations | Backup after approved changes | Security recovery requirements |
| Project documentation | Version-controlled repository and protected copies | Documentation requirements |

These are not approved backup schedules or actual retention periods.

## 10. The 3-2-1 Backup Principle

The organisation may adopt the 3-2-1 backup principle as a baseline:

- Maintain at least three copies of important data.
- Store copies across at least two different storage types or media.
- Maintain at least one copy offsite or otherwise separated from the primary environment.

For stronger ransomware resilience, the organisation should additionally consider immutable or offline backup copies.

The suitability of this approach depends on data sensitivity, recovery requirements, network architecture and available infrastructure.

## 11. Backup Security Controls

Backup infrastructure should be protected through appropriate security controls.

| Control | Security Requirement |
|---|---|
| Access Control | Restrict backup access to authorised users |
| MFA | Use multi-factor authentication for administrative access where supported |
| Privileged Access | Apply controlled privileged account management |
| Encryption | Protect sensitive backup data at rest and in transit |
| Network Segmentation | Separate backup infrastructure from production networks |
| Immutability | Protect selected recovery copies from unauthorised modification |
| Offline Storage | Maintain disconnected recovery copies where appropriate |
| Monitoring | Monitor backup access and administrative activities |
| Logging | Record backup failures, deletion attempts and configuration changes |
| Integrity Verification | Verify backup integrity using appropriate mechanisms |
| Malware Protection | Assess recovery data for potential malicious content |
| Physical Security | Protect physical backup media and storage infrastructure |

Backup administration credentials should not be shared with ordinary production system accounts.

## 12. Backup Administration and Responsibilities

| Role | Responsibility |
|---|---|
| Senior Management | Provides governance and resources |
| IT Infrastructure Manager | Oversees enterprise backup arrangements |
| Backup Administrator | Manages backup jobs and repositories |
| OT Operations Manager | Coordinates industrial backup requirements |
| OT Engineering Lead | Maintains approved engineering configuration backups |
| Information Security Manager | Reviews backup security requirements |
| Incident Response Manager | Coordinates backup-related incident investigation |
| Business Function Owners | Identify essential business data |
| Internal Audit / Compliance | Reviews relevant evidence and governance arrangements |

Backup ownership and responsibilities should be documented for each critical asset.

## 13. Backup Monitoring

Backup activities should be monitored to identify failures and suspicious behaviour.

Monitoring considerations include:

- Failed backup jobs.
- Unexpected backup deletions.
- Unauthorised backup configuration changes.
- Unusual administrative access.
- Backup repository capacity issues.
- Unexpected changes to retention settings.
- Backup integrity verification failures.
- Offline or immutable copy availability.
- Restoration failures.

Security events should be investigated according to the incident response framework.

Where supported, relevant backup security logs may be forwarded to the central monitoring environment.

## 14. Restoration Strategy

Restoration should follow a controlled process.

### Step 1 — Identify the Recovery Requirement

Determine:

- Which system or information must be restored?
- Which business function depends on it?
- What caused the disruption?
- Is the original environment trustworthy?
- What recovery point is required?

### Step 2 — Identify the Recovery Source

Select an approved backup based on:

- Backup date.
- Backup integrity.
- Recovery requirements.
- Data completeness.
- Security assessment.
- Configuration compatibility.

### Step 3 — Verify Backup Integrity

Perform appropriate integrity and security checks.

A backup should not be trusted solely because it exists.

### Step 4 — Prepare the Recovery Environment

Ensure that:

- The recovery environment is appropriately secured.
- Access is restricted.
- Network connectivity is controlled.
- Required monitoring is available.
- Restoration procedures are authorised.

### Step 5 — Perform Restoration

Restore the required data or systems using approved procedures.

### Step 6 — Validate Restoration

Validate:

- Data integrity.
- System functionality.
- Configuration correctness.
- Application availability.
- Security controls.
- Required dependencies.

### Step 7 — Obtain Authorisation

Obtain the required technical, business and operational approvals.

For industrial OT, engineering and operations approval is mandatory where the restoration affects industrial configurations or operational systems.

### Step 8 — Document the Outcome

Record:

- Recovery source.
- Restoration activity.
- Verification results.
- Responsible personnel.
- Approval records.
- Outstanding risks.

## 15. OT-Specific Backup and Restoration Requirements

Industrial environments require additional precautions.

### 15.1 PLC Configuration Protection

Approved engineering project files should be protected against unauthorised modification and loss.

Relevant records should identify:

- Controller or asset reference.
- Project file reference.
- Configuration version.
- Authorised change reference.
- Backup date.
- Responsible engineering function.
- Integrity verification result.

### 15.2 SCADA and HMI Protection

SCADA and HMI backup arrangements should consider:

- Application configuration.
- Screen and interface configuration.
- Alarm configuration.
- Communication settings.
- Supporting databases.
- Relevant system dependencies.

### 15.3 Engineering Workstations

Engineering workstation recovery should consider:

- Approved software versions.
- Engineering tools.
- Configuration files.
- Required project dependencies.
- Access controls.
- Security validation.

### 15.4 Industrial Restoration Restrictions

The following activities must not be performed independently by cybersecurity personnel:

- Loading PLC configurations.
- Modifying PLC logic.
- Resetting controllers.
- Changing process parameters.
- Reconnecting industrial equipment.
- Restarting manufacturing processes.

These activities require appropriate OT engineering, operational and safety authorisation.

### 15.5 Configuration Integrity

Before operational acceptance, engineering personnel should verify that restored configurations match approved and authorised records.

This document does not provide instructions for modifying real production control systems.

## 16. Ransomware and Backup Compromise Protection

The backup environment should be designed to reduce the possibility that a compromise of production systems also compromises recovery copies.

Recommended considerations include:

- Separate backup administrative accounts.
- MFA for privileged backup access.
- Immutable recovery copies where supported.
- Offline recovery copies.
- Restricted repository access.
- Monitoring of deletion and retention changes.
- Protected recovery credentials.
- Regular integrity verification.
- Documented recovery source selection.

If backup compromise is suspected, affected backup copies should not be used until their integrity and trustworthiness have been assessed.

## 17. Backup Restoration Scenarios

| Scenario ID | Scenario | Expected Recovery Consideration |
|---|---|---|
| BRS-01 | Enterprise ransomware | Identify trusted recovery points and restore validated systems |
| BRS-02 | ERP data corruption | Restore application-consistent data |
| BRS-03 | Identity infrastructure failure | Recover using approved identity recovery procedures |
| BRS-04 | PLC engineering file loss | Retrieve verified authorised engineering project files |
| BRS-05 | SCADA configuration loss | Restore validated configuration under OT authority |
| BRS-06 | Historian data loss | Recover available trusted historical data |
| BRS-07 | Backup repository compromise | Protect unaffected recovery copies and investigate |
| BRS-08 | Network configuration loss | Restore approved network configuration records |
| BRS-09 | Security monitoring configuration loss | Restore validated Wazuh and Suricata configurations |
| BRS-10 | Virtual machine failure | Restore or rebuild from trusted recovery sources |

These are illustrative scenarios, not evidence of actual backup or restoration activities.

## 18. Backup Validation and Testing

Backup validation should establish whether protected information can actually be recovered.

Proposed validation activities:

| Test ID | Validation Activity | Expected Evidence |
|---|---|---|
| BVT-01 | Verify backup job completion | Backup job report |
| BVT-02 | Verify backup integrity | Integrity verification result |
| BVT-03 | Restore sample business data | Restoration evidence |
| BVT-04 | Validate server recovery | System validation record |
| BVT-05 | Review immutable backup protection | Configuration evidence |
| BVT-06 | Review offline backup availability | Storage verification record |
| BVT-07 | Restore security configuration in a lab | Configuration validation record |
| BVT-08 | Review OT configuration backup records | Engineering verification evidence |
| BVT-09 | Review backup access permissions | Access review evidence |
| BVT-10 | Test recovery documentation | Exercise and review report |

All proposed tests must be authorised and performed in an appropriate environment.

No production OT testing is included in this educational project.

## 19. Backup and Restoration Evidence Register

The following information should be recorded for each backup or restoration activity.

| Field | Description |
|---|---|
| Record ID | Unique backup or restoration reference |
| Asset ID | Related asset identifier |
| Asset Name | System or information being protected |
| Backup Type | Full, incremental, differential or configuration |
| Backup Date | Date of backup creation |
| Backup Location | Approved storage location |
| Retention Requirement | Applicable retention requirement |
| Integrity Status | Verification result |
| Restoration Status | Not Tested, Successful, Failed or Pending |
| Responsible Owner | Accountable function |
| Evidence Reference | Related report or evidence file |
| Remarks | Relevant observations |

No actual backup success or restoration result should be recorded without supporting evidence.

## 20. Recovery Metrics

The following metrics should be monitored where applicable.

| Metric | Purpose |
|---|---|
| Backup Success Rate | Measures successful backup operations |
| Backup Failure Rate | Identifies unsuccessful backup operations |
| Backup Integrity Status | Tracks integrity verification results |
| Restoration Success Rate | Measures successful restoration activities |
| Actual Recovery Time | Measures time required to restore a service |
| Actual Recovery Point | Identifies the data point successfully recovered |
| Backup Coverage | Measures the extent of protected critical assets |
| Recovery Test Findings | Identifies weaknesses in recovery capability |

RTO and RPO targets should be established through the approved Business Impact Analysis.

Illustrative values in this portfolio project are not actual organisational targets or measured achievements.

## 21. Backup Policy Exceptions

Exceptions should be documented when a system cannot meet an established backup requirement.

Each exception should include:

- Affected asset.
- Business justification.
- Technical limitation.
- Associated risk.
- Compensating safeguards.
- Responsible owner.
- Authorisation.
- Review status.

Exceptions must be assessed and approved through organisational governance.

## 22. Limitations and Disclaimer

- SteelWorks Manufacturing Ltd. is fictional.
- This document is an educational portfolio deliverable.
- No actual backup infrastructure has been deployed through this document.
- No real backup jobs or restoration exercises are claimed.
- Backup frequency and retention examples are illustrative.
- Actual recovery arrangements require technical and management approval.
- Industrial configuration recovery requires authorised engineering and operational oversight.
- No certification or compliance claim is made.

## 23. References

1. Business Continuity Policy — BCDR-03.
2. Business Continuity Plan — BCDR-04.
3. Disaster Recovery Plan — BCDR-05.
4. Business Impact Analysis — BCDR-02.
5. Industrial Cybersecurity Asset Register — Project Folder 03.
6. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
7. ISO 22301:2019 — Business Continuity Management Systems.
8. ISO/IEC 27001:2022 — Information Security Management Systems.
9. ISO/IEC 27002:2022 — Information Security Controls Guidance.
10. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security.

## 24. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial proposed backup and restoration strategy | Durvank Shashank Mhatre |

---

**End of Document**
