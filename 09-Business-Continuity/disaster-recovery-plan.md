# Disaster Recovery Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Disaster Recovery Plan |
| Document ID | BCDR-05 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this Disaster Recovery Plan (DRP) is to establish a proposed framework for restoring critical IT infrastructure, industrial OT supporting systems, business applications, network services and essential data following a major disruption.

The plan addresses technology-related incidents that may affect the availability, integrity or recoverability of organisational systems.

Potential disruptions include:

- Ransomware and destructive malware.
- Enterprise server failures.
- Identity infrastructure compromise.
- Network infrastructure outages.
- Industrial network disruption.
- SCADA or HMI supporting system failures.
- Engineering workstation compromise.
- Historian service disruption.
- Backup infrastructure compromise.
- Data corruption or loss.
- Physical infrastructure damage.

The plan emphasises controlled restoration, system integrity verification, operational authorisation and industrial safety.

## 3. Scope

The plan covers the following technology environments.

| Environment | Representative Systems |
|---|---|
| Enterprise IT | ERP, Active Directory, business servers and applications |
| Industrial OT | SCADA, HMI, PLCs, engineering workstations and historian |
| Network Infrastructure | Enterprise switches, routers, firewalls and OT Security Gateway |
| Industrial DMZ | Jump hosts, data transfer relays and monitoring relays |
| Cybersecurity | Wazuh, Suricata, security monitoring and logging infrastructure |
| Backup Infrastructure | Backup servers, repositories and configuration backups |
| Virtual Infrastructure | VMware virtual machines and supporting virtual networks |

The plan does not replace approved manufacturer instructions, engineering procedures, plant operating procedures or emergency response arrangements.

## 4. Disaster Recovery Objectives

The objectives are to:

1. Establish a structured technology recovery approach.
2. Protect critical business and manufacturing dependencies.
3. Restore essential IT services using trusted recovery sources.
4. Support controlled restoration of industrial supporting systems.
5. Protect industrial configuration integrity.
6. Verify backup availability and integrity.
7. Prevent reinfection or reintroduction of compromised systems.
8. Maintain appropriate cybersecurity monitoring during recovery.
9. Validate restored systems before operational acceptance.
10. Document recovery activities and outstanding risks.

## 5. Disaster Recovery Principles

### 5.1 Safety First

Personnel and process safety take priority over technology restoration.

### 5.2 Trusted Recovery Sources

Systems should only be restored using approved, verified and sufficiently trusted recovery sources.

### 5.3 Dependency-Based Recovery

Recovery order should consider business priorities, technical dependencies and manufacturing process dependencies.

### 5.4 Security Before Connectivity

Restored systems must undergo appropriate security validation before being reconnected to operational or enterprise networks.

### 5.5 Controlled OT Restoration

Industrial systems must only be restored or modified under the authority of appropriate OT operations, engineering and safety personnel.

### 5.6 Evidence Preservation

Relevant incident evidence should be preserved in coordination with cybersecurity incident response.

### 5.7 Documented Authorisation

Significant restoration and operational acceptance decisions should be recorded.

## 6. Disaster Recovery Governance

| Role | Responsibility |
|---|---|
| Senior Management | Authorises major recovery decisions and resources |
| Business Continuity Manager | Coordinates business continuity and disaster recovery activities |
| IT Infrastructure Manager | Coordinates enterprise IT recovery |
| OT Operations Manager | Coordinates industrial operational recovery |
| OT Engineering Lead | Validates industrial engineering configurations |
| Information Security Manager | Oversees security validation and recovery risks |
| Incident Response Manager | Coordinates cybersecurity investigation and containment |
| Application Owners | Validate recovered business applications |
| Network Administrator | Supports approved network restoration |
| Backup Administrator | Coordinates backup verification and restoration |
| Business Function Owners | Validate restored business services |

Specific personnel and decision-making authority must be defined by the actual organisation.

## 7. Disaster Recovery Activation

### 7.1 Activation Scenarios

The DRP may be considered for activation when:

- Critical IT infrastructure becomes unavailable.
- A major ransomware incident affects essential services.
- Important business data is corrupted or lost.
- Backup infrastructure is compromised.
- Industrial supporting systems become unavailable.
- Network infrastructure experiences significant failure.
- Engineering configuration integrity is compromised.
- Normal recovery procedures are insufficient.

### 7.2 Initial Assessment

The recovery team should establish:

1. What systems are affected?
2. Which business functions depend on them?
3. Is the event ongoing?
4. Is there evidence of malicious activity?
5. Are backup systems affected?
6. Are industrial processes impacted?
7. Are safety concerns present?
8. Which recovery activities require authorisation?

### 7.3 Activation Authority

Formal disaster recovery activation should follow the organisation's approved governance structure.

The IT Infrastructure Manager may coordinate enterprise technology recovery, while the OT Operations Manager coordinates operational recovery.

Major recovery decisions should be escalated to the authorised management function.

## 8. Recovery Phases

The proposed recovery methodology follows these phases.

### Phase 1 — Incident Stabilisation

- Confirm the nature and scope of the disruption.
- Coordinate with incident response personnel.
- Protect personnel and process safety.
- Prevent further damage using authorised actions.
- Preserve relevant evidence.
- Identify potentially compromised systems.

### Phase 2 — Recovery Assessment

- Identify affected systems and services.
- Review asset criticality.
- Assess business and manufacturing dependencies.
- Identify available backup sources.
- Determine recovery requirements.
- Establish preliminary restoration priorities.

### Phase 3 — Recovery Environment Preparation

- Prepare approved recovery infrastructure.
- Verify administrative access.
- Validate network isolation and segmentation.
- Review backup integrity.
- Confirm trusted installation and configuration sources.
- Establish required monitoring.

### Phase 4 — System Restoration

- Restore systems according to approved priorities.
- Apply authorised configurations.
- Restore required data.
- Validate system functionality.
- Apply required security controls.

### Phase 5 — Security Validation

- Review system integrity.
- Check relevant security logs.
- Verify endpoint protection and monitoring.
- Review privileged access.
- Confirm network restrictions.
- Check for indicators of compromise.

### Phase 6 — Operational Validation

- Obtain relevant technical and business-owner validation.
- Obtain OT engineering and operational approval where applicable.
- Confirm system dependencies.
- Validate readiness before operational use.

### Phase 7 — Recovery Closure

- Document recovery outcomes.
- Record unresolved issues.
- Confirm business acceptance.
- Update incident and recovery records.
- Identify corrective actions.

## 9. Recovery Priorities

Recovery priorities should be based on the Business Impact Analysis and critical asset dependencies.

| Priority | Recovery Category | Representative Systems |
|---|---|---|
| Priority 1 | Essential recovery foundations | Trusted backup access, core infrastructure, critical identity and recovery services |
| Priority 2 | Essential security and network services | Security monitoring, approved network services and Industrial DMZ supporting services |
| Priority 3 | Critical manufacturing supporting systems | SCADA/HMI supporting infrastructure, historian and engineering support systems |
| Priority 4 | Business applications | ERP, business servers and supporting applications |
| Priority 5 | Supporting services | Non-critical applications, reporting and administrative services |

This is an illustrative recovery model, not a universal restoration sequence.

Actual priorities must be determined by the incident, process safety, dependencies, system architecture and authorised management decisions.

Industrial process recovery may require a different sequence from IT service recovery.

## 10. Enterprise IT Recovery Procedures

### 10.1 Identity Infrastructure

Recovery considerations:

- Assess identity infrastructure integrity.
- Identify compromised privileged accounts.
- Verify trusted recovery sources.
- Restore directory services using approved procedures.
- Review administrative access.
- Validate authentication.
- Confirm security logging.

Identity infrastructure should not be considered trustworthy until relevant compromise indicators have been assessed.

### 10.2 Enterprise Servers

Recovery considerations:

- Identify affected servers.
- Determine whether systems require rebuild or restoration.
- Verify operating system and application sources.
- Restore required data.
- Apply approved security configurations.
- Validate application functionality.
- Review system logs.

### 10.3 ERP and Business Applications

Recovery considerations:

- Confirm application dependencies.
- Identify the last trusted data recovery point.
- Restore application services.
- Validate data integrity.
- Confirm user access controls.
- Obtain application-owner acceptance.

### 10.4 Enterprise Network Infrastructure

Recovery considerations:

- Review affected network components.
- Verify approved configurations.
- Confirm routing and segmentation requirements.
- Validate firewall and access control policies.
- Review connectivity before restoring services.

## 11. Industrial OT Recovery Procedures

Industrial OT recovery requires additional engineering and operational oversight.

### 11.1 OT Recovery Assessment

The OT Operations Manager and OT Engineering Lead should assess:

- Affected industrial assets.
- Manufacturing process dependencies.
- PLC and SCADA availability.
- HMI functionality.
- Engineering workstation integrity.
- Historian availability.
- Industrial network status.
- Potential configuration manipulation.
- Safety and operational constraints.

### 11.2 SCADA and HMI Recovery

Before restoring SCADA or HMI supporting systems:

- Identify the affected components.
- Confirm trusted software and configuration sources.
- Review relevant backup integrity.
- Verify communication dependencies.
- Review access controls.
- Validate monitoring.
- Obtain appropriate operational acceptance.

### 11.3 PLC Configuration Recovery

PLC configuration recovery must be handled by authorised OT engineering personnel.

Considerations include:

- Identifying the affected controller.
- Confirming the approved engineering project.
- Verifying configuration integrity.
- Reviewing authorised change records.
- Validating compatibility with the connected process.
- Following approved engineering and safety procedures.

This project does not provide instructions for modifying or restoring production PLC logic.

### 11.4 Historian Recovery

Historian recovery should consider:

- Data availability.
- Data integrity.
- Timestamp consistency.
- Connectivity with approved data sources.
- Data transfer restrictions.
- Required monitoring and access controls.

### 11.5 OT Network Recovery

Industrial network recovery should verify:

- Approved network segmentation.
- Industrial communication requirements.
- OT Security Gateway policies.
- Industrial DMZ boundaries.
- Approved remote access arrangements.
- Monitoring visibility.
- Absence of unintended enterprise-to-OT connectivity.

### 11.6 Mandatory OT Safety Restrictions

Cybersecurity personnel must not independently:

- Reset industrial controllers.
- Modify PLC logic.
- Change process setpoints.
- Isolate SCADA or HMI systems.
- Disconnect industrial network equipment.
- Restart manufacturing equipment.
- Shut down manufacturing processes.

Any such action requires the relevant operational, engineering and safety authority.

## 12. Backup Recovery and Integrity Verification

Before using a backup for restoration, the recovery team should assess:

| Verification Area | Requirement |
|---|---|
| Backup Source | Confirm approved source and ownership |
| Integrity | Verify available integrity checks |
| Completeness | Confirm required files and configurations are present |
| Currency | Identify the backup creation and recovery point |
| Security | Assess whether the backup may have been compromised |
| Malware | Perform appropriate security checks |
| Access | Restrict restoration privileges |
| Documentation | Record the verification outcome |

A successful backup job does not automatically prove that a backup is recoverable or trustworthy.

Backup restoration must follow the separate Backup and Restoration Strategy.

## 13. Network Isolation and Recovery Connectivity

Network isolation may be necessary during recovery, but it must be performed through authorised procedures.

The recovery team should:

- Identify affected network segments.
- Assess dependencies before changing connectivity.
- Obtain appropriate approval.
- Preserve required monitoring.
- Verify segmentation boundaries.
- Restrict unnecessary communication.
- Document network changes.
- Validate connectivity before returning systems to service.

OT isolation decisions must involve authorised operational and engineering personnel.

## 14. Cybersecurity Validation

Restored systems should undergo appropriate security validation.

Validation should consider:

- Endpoint protection status.
- Security monitoring connectivity.
- Relevant system logs.
- Privileged account integrity.
- Authentication controls.
- Patch and configuration status.
- Network access restrictions.
- Indicators of compromise.
- Backup integrity.
- Approved software and configuration versions.

Security validation should be coordinated with incident response personnel.

## 15. Recovery Validation and Acceptance

Recovery should not be considered complete solely because a system starts successfully.

The relevant technical and business owners should validate:

1. System availability.
2. Data integrity.
3. Configuration integrity.
4. Required application functionality.
5. Network communication requirements.
6. Security control effectiveness.
7. Dependency availability.
8. Operational readiness.
9. Outstanding risks.
10. Required authorisations.

For OT systems, operational acceptance must include the relevant OT operations, engineering and safety personnel.

## 16. Disaster Recovery Scenarios

| Scenario ID | Scenario | Recovery Focus |
|---|---|---|
| DR-01 | Enterprise ransomware | Trusted IT restoration and security validation |
| DR-02 | Identity infrastructure failure | Identity recovery and privileged access validation |
| DR-03 | ERP server failure | Application and data restoration |
| DR-04 | Industrial network disruption | Approved network recovery and OT coordination |
| DR-05 | SCADA/HMI supporting system failure | Controlled industrial system recovery |
| DR-06 | PLC configuration integrity incident | Engineering verification and authorised recovery |
| DR-07 | Historian service failure | Historian restoration and data integrity |
| DR-08 | Backup infrastructure compromise | Protection and validation of trusted recovery sources |
| DR-09 | Wazuh monitoring disruption | Security monitoring restoration |
| DR-10 | Suricata sensor disruption | Network security visibility restoration |

These scenarios are proposed planning scenarios, not actual incidents.

## 17. Disaster Recovery Documentation

The recovery team should maintain:

- Recovery activation records.
- System impact assessments.
- Asset and dependency records.
- Recovery source verification records.
- Backup restoration records.
- Configuration validation records.
- Network change records.
- Security validation results.
- Operational acceptance records.
- Recovery completion reports.
- Corrective action records.

Evidence should be stored securely and associated with the relevant incident or recovery reference.

## 18. Disaster Recovery Testing

The organisation should evaluate recovery readiness through controlled exercises.

Proposed activities include:

| Test ID | Test Activity | Expected Evidence |
|---|---|---|
| DRT-01 | Enterprise server restoration exercise | Restoration and service validation record |
| DRT-02 | Identity recovery tabletop | Recovery decision and access validation record |
| DRT-03 | Backup integrity verification | Verification results |
| DRT-04 | Business application recovery exercise | Application acceptance record |
| DRT-05 | OT recovery tabletop | Operational and engineering decision record |
| DRT-06 | Historian recovery exercise | Data integrity and availability record |
| DRT-07 | Security monitoring recovery | Wazuh and Suricata validation record |
| DRT-08 | Recovery communication exercise | Communication and escalation record |

All tests must be authorised and appropriately scoped.

No testing should be performed against real production industrial systems as part of this educational project.

## 19. Disaster Recovery Metrics

The following metrics should be considered.

| Metric | Meaning |
|---|---|
| Recovery Time Objective (RTO) | Target time within which a service or function should be restored |
| Recovery Point Objective (RPO) | Target maximum period of data loss measured in time |
| Maximum Tolerable Period of Disruption (MTPD) | Maximum period a business function can be disrupted before the impact becomes unacceptable |
| Actual Recovery Time | Time actually required to restore a service |
| Actual Recovery Point | Actual point in time to which data was successfully restored |

RTO, RPO and MTPD values in the project Business Impact Analysis are illustrative planning assumptions. They are not approved organisational targets or measured recovery achievements.

Actual objectives require business-owner assessment and management approval.

## 20. Recovery Closure

A recovery activity may be closed when:

- The affected service has been restored or formally accepted as unavailable.
- Required technical validation is complete.
- Security concerns have been addressed or documented.
- Operational approval has been obtained where applicable.
- Outstanding risks are recorded.
- Recovery evidence has been preserved.
- Relevant stakeholders have been informed.
- Corrective actions have been assigned.

Closure of a recovery activity does not automatically mean that the underlying incident investigation is complete.

## 21. Limitations and Disclaimer

- SteelWorks Manufacturing Ltd. is fictional.
- This document is a proposed educational disaster recovery framework.
- No actual disaster recovery capability has been implemented.
- No real production system has been restored or tested.
- Recovery sequences are illustrative and depend on actual system architecture.
- Technical procedures require organisational and engineering approval.
- OT restoration must follow applicable plant operating and safety procedures.
- No certification or compliance claim is made.

## 22. References

1. Business Continuity Policy — BCDR-03.
2. Business Continuity Plan — BCDR-04.
3. Business Impact Analysis — BCDR-02.
4. Asset Register — Project Folder 03.
5. Industrial Cybersecurity Risk Register — Project Folder 04.
6. Backup and Restoration Strategy — BCDR-07.
7. ISO 22301:2019 — Business Continuity Management Systems.
8. ISO/IEC 27001:2022 — Information Security Management Systems.
9. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security.
10. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

## 23. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial proposed Disaster Recovery Plan | Durvank Shashank Mhatre |

---

**End of Document**
