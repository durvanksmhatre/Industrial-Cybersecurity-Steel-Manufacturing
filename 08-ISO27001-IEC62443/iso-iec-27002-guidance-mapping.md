# ISO/IEC 27002:2022 Security Control Guidance Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | ISO/IEC 27002:2022 Guidance Mapping |
| Document ID | GRC-03 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to explain how selected ISO/IEC 27002:2022 information security control guidance can be applied to the fictional SteelWorks Manufacturing Ltd. environment.

The document translates selected security control concepts into practical recommendations for:

- Enterprise IT security.
- Industrial OT security.
- IT/OT network boundaries.
- Identity and access management.
- Network security.
- Security monitoring.
- Vulnerability management.
- Incident response.
- Backup and recovery.
- Supplier and remote access security.

The guidance supports the ISO/IEC 27001:2022 Annex A control mapping documented in `iso-iec-27001-control-mapping.md`.

This is an educational mapping exercise. It does not establish that the fictional organisation has implemented the controls or conforms to ISO/IEC 27002.

## 3. Scope

The mapping covers the following environments.

### 3.1 Enterprise IT

- Identity infrastructure.
- Active Directory.
- Enterprise servers.
- Employee workstations.
- Business applications.
- Backup systems.
- Security monitoring infrastructure.

### 3.2 Industrial OT

- SCADA systems.
- Human-Machine Interfaces.
- Programmable Logic Controllers.
- Engineering workstations.
- Industrial historians.
- Industrial network infrastructure.

### 3.3 IT/OT Boundary

- Industrial DMZ.
- OT Security Gateway.
- Remote access infrastructure.
- Industrial jump servers.
- Controlled communication pathways.
- Security monitoring systems.

## 4. Guidance Mapping Methodology

The following approach is used:

1. Identify relevant ISO/IEC 27001:2022 Annex A control references.
2. Review the associated control guidance in ISO/IEC 27002:2022.
3. Identify where the control is relevant to the fictional IT/OT environment.
4. Define a practical security recommendation.
5. Identify responsible organisational functions.
6. Link the recommendation to existing cybersecurity risks.
7. Identify expected implementation evidence.
8. Define how the control could be validated.

The descriptions below are concise original interpretations. They are not copied from the ISO standard.

## 5. Organisational Control Guidance

Organisational controls establish the governance and management arrangements needed to protect information and associated assets.

| Control ID | Control Area | Practical Application | Responsible Function | Related Risks |
|---|---|---|---|---|
| A.5.1 | Information security policies | Establish approved security policies covering enterprise IT, industrial OT, remote access, privileged access and incident reporting | Information Security Manager | R-01, R-04, R-05 |
| A.5.2 | Security roles and responsibilities | Assign clear ownership for IT assets, OT systems, network boundaries and security monitoring | Senior Management / Information Security Manager | R-01, R-05, R-09 |
| A.5.3 | Segregation of duties | Separate security administration, industrial engineering and production operation responsibilities where appropriate | IT and OT Management | R-01, R-07, R-08 |
| A.5.7 | Threat intelligence | Review relevant threat information to identify risks affecting manufacturing and industrial control systems | Security Team | R-02, R-07, R-13 |
| A.5.9 | Asset inventory | Maintain an accurate register of enterprise, industrial, network and security assets | Asset Owners / IT and OT Teams | R-04, R-05, R-15 |
| A.5.12 | Information classification | Classify business information, engineering documentation, system configurations and sensitive operational records | Information Owners | R-03, R-14 |
| A.5.15 | Access control | Establish access rules based on job responsibilities and system sensitivity | IT Security / OT Management | R-01, R-05, R-09 |
| A.5.16 | Identity management | Manage account creation, modification, review and removal through controlled processes | Identity Management Team | R-01, R-05 |
| A.5.18 | Access rights | Review user and administrator permissions and remove unnecessary access | Asset Owners / IT and OT Management | R-01, R-05, R-07 |
| A.5.19 | Supplier security | Assess third-party cybersecurity risks before allowing access to organisational systems | Procurement / Security Team | R-09, R-13 |
| A.5.20 | Supplier agreements | Define security obligations, access conditions and incident notification expectations in relevant agreements | Legal / Procurement / Security | R-09 |
| A.5.22 | Supplier service monitoring | Review vendor access, service changes and security performance | Service Owners / Security Team | R-09, R-10 |
| A.5.24 | Incident response preparation | Establish incident response roles, procedures, escalation and reporting arrangements | Incident Response Manager | R-01, R-05, R-09 |
| A.5.25 | Security event assessment | Establish criteria for reviewing alerts and determining whether an incident has occurred | SOC Lead | R-01, R-05, R-10 |
| A.5.26 | Incident response | Coordinate investigation, containment, eradication and recovery activities | Incident Response Manager | R-01, R-02, R-05 |
| A.5.27 | Lessons learned | Review incidents and track corrective actions to improve security controls | Incident Response Manager | R-01, R-05, R-10 |
| A.5.28 | Evidence collection | Preserve relevant logs, alerts, system records and investigation evidence | SOC / Incident Response Team | R-01, R-05, R-10 |
| A.5.30 | ICT readiness for business continuity | Define recovery capabilities for critical IT services supporting manufacturing operations | IT Infrastructure / Business Continuity Manager | R-02, R-03, R-15 |

## 6. People Control Guidance

People-related controls support secure behaviour and clarify individual responsibilities.

| Control ID | Control Area | Practical Application | Responsible Function | Related Risks |
|---|---|---|---|---|
| A.6.3 | Security awareness and training | Provide security awareness training for employees and role-specific training for administrators and OT engineers | Human Resources / Security Team | R-01, R-05, R-07 |
| A.6.5 | Responsibilities after employment changes | Remove or modify access when personnel leave or change responsibilities | Human Resources / IT and OT Management | R-01, R-05 |
| A.6.6 | Confidentiality agreements | Establish appropriate confidentiality obligations for personnel and contractors | Human Resources / Legal | R-09, R-14 |
| A.6.7 | Remote working | Define secure remote access requirements for authorised employees and contractors | IT Security / OT Management | R-05, R-09 |
| A.6.8 | Security event reporting | Provide a clear process for employees and industrial operators to report suspicious activity | SOC / Incident Response Team | R-01, R-05, R-10 |

### Practical Example: OT Security Awareness

Personnel working in an industrial environment should understand:

- Why PLC and SCADA systems require controlled access.
- Why unknown USB devices should not be connected to industrial systems.
- Why unauthorised configuration changes must be reported.
- Why vendor remote access requires approval.
- Why cybersecurity actions must not interfere with process safety.
- How to report suspicious activity.

## 7. Physical Control Guidance

Physical controls protect facilities, equipment, information and supporting infrastructure.

| Control ID | Control Area | Practical Application | Responsible Function | Related Risks |
|---|---|---|---|---|
| A.7.1 | Physical security perimeters | Establish controlled boundaries around sensitive server rooms and industrial control areas | Facilities / OT Management | R-05, R-08 |
| A.7.2 | Physical entry | Restrict access to critical IT and OT locations to authorised personnel | Facilities / Asset Owners | R-05, R-08 |
| A.7.4 | Physical security monitoring | Consider appropriate monitoring of access to sensitive facilities | Facilities / Security Team | R-05, R-13 |
| A.7.5 | Environmental protection | Protect critical infrastructure against environmental and physical hazards | Facilities / Infrastructure Team | R-12, R-15 |
| A.7.8 | Equipment protection | Secure servers, network devices, engineering workstations and control equipment | IT and OT Management | R-05, R-08, R-15 |
| A.7.10 | Storage media | Control removable media used for engineering files, backups and system configurations | IT Security / OT Engineering | R-03, R-08, R-14 |
| A.7.11 | Supporting utilities | Consider power, cooling and environmental dependencies for critical infrastructure | Facilities / Infrastructure Team | R-12, R-15 |
| A.7.12 | Cabling security | Protect network and power cabling against unauthorised access and damage | Network Team / Facilities | R-04, R-12 |

### Practical Example: Removable Media in OT

A proposed removable-media security process may include:

1. Restricting use of removable media to authorised personnel.
2. Scanning media using an approved process on an appropriate system.
3. Recording approved transfers where required.
4. Preventing uncontrolled media movement between IT and OT.
5. Maintaining records of authorised engineering file transfers.

The process must be designed around the operational requirements and supported technologies of the actual environment.

## 8. Technological Control Guidance

Technological controls address the technical protection of information systems, endpoints, networks and applications.

| Control ID | Control Area | Practical Application | Responsible Function | Related Risks |
|---|---|---|---|---|
| A.8.1 | Endpoint security | Apply appropriate endpoint protection and configuration controls to supported IT endpoints | IT Security | R-01, R-02, R-07 |
| A.8.2 | Privileged access | Restrict administrator permissions and monitor privileged account activity | IT Security / OT Management | R-01, R-05, R-07 |
| A.8.3 | Information access restriction | Limit access to systems, files and engineering information according to authorisation | System Owners | R-01, R-05, R-14 |
| A.8.5 | Secure authentication | Use appropriate authentication mechanisms and protect privileged credentials | Identity Management Team | R-01, R-05, R-09 |
| A.8.7 | Malware protection | Apply suitable malware protection to supported endpoints and systems | IT Security | R-02, R-07, R-15 |
| A.8.8 | Vulnerability management | Identify and assess vulnerabilities using methods appropriate to IT and OT operational constraints | Vulnerability Management / OT Engineering | R-07, R-13, R-15 |
| A.8.9 | Configuration management | Maintain approved system configurations and record configuration changes | IT and OT Engineering | R-04, R-08, R-15 |
| A.8.13 | Information backup | Maintain protected backups of important business information and approved industrial configurations | Infrastructure / OT Engineering | R-03, R-15 |
| A.8.14 | Redundancy | Consider appropriate redundancy for services and infrastructure supporting critical operations | Infrastructure / OT Management | R-02, R-12, R-15 |
| A.8.15 | Logging | Collect relevant system, authentication and security logs | SOC / IT and OT Teams | R-01, R-05, R-10 |
| A.8.16 | Monitoring | Review endpoint and network telemetry for suspicious or abnormal activity | SOC | R-01, R-05, R-09, R-10 |
| A.8.17 | Clock synchronisation | Maintain appropriate time synchronisation for reliable event correlation | Infrastructure / OT Engineering | R-01, R-05, R-10 |
| A.8.18 | Privileged utility programs | Restrict tools that can make sensitive system or configuration changes | IT Security / OT Engineering | R-01, R-07, R-08 |
| A.8.19 | Software installation | Restrict and document software installation on operational systems | IT and OT Management | R-02, R-07, R-13 |
| A.8.20 | Network security | Apply appropriate protections to enterprise and industrial network infrastructure | Network Team | R-04, R-09, R-12 |
| A.8.21 | Network service security | Define security requirements for network services and communication pathways | Network Team | R-04, R-09, R-12 |
| A.8.22 | Network segregation | Separate enterprise IT, Industrial DMZ and OT environments according to security requirements | Network Team / OT Management | R-04, R-05, R-09 |
| A.8.23 | Web filtering | Apply appropriate web access restrictions to supported enterprise systems | IT Security | R-02, R-07 |
| A.8.24 | Cryptography | Protect sensitive information and communications using appropriate cryptographic controls | IT Security / Network Team | R-01, R-09, R-14 |
| A.8.27 | Secure architecture | Incorporate security engineering principles into IT/OT system architecture | Security Architecture / OT Engineering | R-04, R-05, R-13 |
| A.8.32 | Change management | Require authorised, documented and reviewed changes to systems and industrial configurations | IT and OT Management | R-04, R-07, R-08 |

## 9. Practical IT/OT Security Scenarios

This section translates the control guidance into representative industrial security scenarios.

### Scenario 1: Privileged Account Compromise

**Risk:** R-01 — Enterprise Identity Compromise.

**Relevant controls:**

- A.5.15 — Access control.
- A.5.16 — Identity management.
- A.5.18 — Access rights.
- A.8.2 — Privileged access rights.
- A.8.5 — Secure authentication.
- A.8.15 — Logging.
- A.8.16 — Monitoring activities.

**Proposed implementation approach:**

- Restrict administrator access to authorised personnel.
- Review privileged account assignments.
- Protect authentication credentials.
- Monitor privileged account activity.
- Investigate unexpected administrative actions.

**Potential evidence:**

- Access approval records.
- Privileged account inventory.
- Authentication logs.
- Security monitoring alerts.
- Access review records.

### Scenario 2: Unauthorised Vendor Remote Access

**Risk:** R-09 — Third-Party Remote Access Compromise.

**Relevant controls:**

- A.5.19 — Information security in supplier relationships.
- A.5.20 — Information security within supplier agreements.
- A.5.22 — Monitoring supplier services.
- A.5.15 — Access control.
- A.6.7 — Remote working.
- A.8.20 — Network security.
- A.8.22 — Segregation of networks.

**Proposed implementation approach:**

- Approve vendor access before granting connectivity.
- Use controlled remote access infrastructure.
- Restrict access to authorised destinations.
- Review vendor activity.
- Revoke access when no longer required.

**Potential evidence:**

- Vendor access approvals.
- Remote access records.
- Jump server logs.
- Network security gateway records.
- Access review documentation.

### Scenario 3: Inadequate IT/OT Segmentation

**Risk:** R-04 — Inadequate IT/OT Network Segmentation.

**Relevant controls:**

- A.5.14 — Information transfer.
- A.8.20 — Network security.
- A.8.21 — Security of network services.
- A.8.22 — Segregation of networks.
- A.8.27 — Secure system architecture.

**Proposed implementation approach:**

- Define security zones.
- Identify approved communication paths.
- Use an Industrial DMZ for controlled information exchange.
- Restrict unnecessary network communication.
- Monitor relevant boundary traffic.

**Potential evidence:**

- Network architecture diagrams.
- Approved communication flow register.
- Firewall or gateway configuration records.
- Network validation results.
- Monitoring records.

### Scenario 4: Suspected PLC Configuration Manipulation

**Risk:** R-08 — Unauthorised PLC Configuration Changes.

**Relevant controls:**

- A.5.15 — Access control.
- A.5.18 — Access rights.
- A.8.2 — Privileged access rights.
- A.8.9 — Configuration management.
- A.8.15 — Logging.
- A.8.16 — Monitoring activities.
- A.8.32 — Change management.

**Proposed implementation approach:**

- Restrict engineering access.
- Maintain approved configuration records.
- Require authorised change approval.
- Review available engineering activity logs.
- Coordinate investigations with OT Operations.

**Potential evidence:**

- Approved engineering change records.
- PLC configuration backups or comparisons.
- Engineering workstation access logs.
- Investigation records.
- Operational approval records.

**Safety restriction:** Never modify or isolate a production PLC as an unapproved security test. Industrial changes must be authorised by appropriate OT and safety personnel.

### Scenario 5: Backup Infrastructure Compromise

**Risk:** R-03 — Backup Infrastructure Compromise.

**Relevant controls:**

- A.5.29 — Information security during disruption.
- A.5.30 — ICT readiness for business continuity.
- A.8.13 — Information backup.
- A.8.14 — Redundancy of information processing facilities.
- A.8.15 — Logging.
- A.8.16 — Monitoring activities.

**Proposed implementation approach:**

- Restrict access to backup systems.
- Protect backup copies against unauthorised modification.
- Monitor backup administration activity.
- Validate backup integrity.
- Conduct controlled restoration tests.

**Potential evidence:**

- Backup job records.
- Backup access permissions.
- Integrity verification records.
- Restoration test reports.
- Recovery approvals.

### Scenario 6: Security Monitoring Failure

**Risk:** R-10 — Security Monitoring Visibility Loss.

**Relevant controls:**

- A.5.24 — Incident management preparation.
- A.5.25 — Security event assessment.
- A.8.15 — Logging.
- A.8.16 — Monitoring activities.
- A.8.17 — Clock synchronisation.

**Proposed implementation approach:**

- Monitor the availability of security monitoring services.
- Identify missing endpoint telemetry.
- Review monitoring system health.
- Record visibility gaps.
- Escalate significant monitoring outages.

**Potential evidence:**

- Wazuh service health records.
- Agent connection status.
- Suricata service and interface status.
- Monitoring alerts.
- Incident and corrective action records.

## 10. Responsibility and Ownership

| Function | Main Responsibility |
|---|---|
| Senior Management | Approve security direction and provide oversight |
| Information Security Manager | Coordinate security governance and control management |
| IT Infrastructure Team | Maintain enterprise systems and supporting infrastructure |
| OT Operations | Protect production availability and operational safety |
| OT Engineering | Maintain industrial control configurations and engineering security |
| Network Team | Manage network segmentation and boundary controls |
| SOC | Monitor security events and investigate alerts |
| Business Continuity Team | Coordinate continuity and recovery requirements |
| Procurement / Legal | Address supplier security requirements |

Control ownership must be formally assigned by the organisation in a real implementation.

## 11. Evidence and Validation Requirements

The following evidence categories should be considered when evaluating control effectiveness.

| Security Area | Potential Evidence | Validation Approach |
|---|---|---|
| Governance | Approved security policies | Review approval and ownership |
| Asset management | Asset register | Verify asset records and ownership |
| Identity management | User and privileged account records | Review access authorisation |
| Remote access | Access approvals and session records | Verify access restrictions |
| Network segmentation | Architecture and configuration evidence | Validate approved communication paths |
| Vulnerability management | Assessment and remediation records | Review risk-based remediation |
| Logging | System and security event records | Confirm relevant telemetry collection |
| Monitoring | Alerts and investigation records | Review detection and escalation |
| Backup | Backup and restoration records | Review controlled restoration results |
| Incident response | Incident records and playbook exercises | Review documented response activities |

Evidence must be authentic, relevant, appropriately protected and linked to the control being assessed.

A written recommendation alone is not evidence of successful implementation.

## 12. Relationship With Other Project Documents

| Project Document | Relationship |
|---|---|
| `asset-register.md` | Identifies the assets to which controls may apply |
| `asset-classification-and-criticality.md` | Supports control prioritisation |
| `industrial-cybersecurity-risk-register.md` | Connects controls with identified risks |
| `risk-treatment-plan.md` | Documents proposed risk treatment actions |
| `high-level-it-ot-architecture.md` | Provides the proposed security architecture |
| `network-communication-flows.md` | Defines intended communication pathways |
| `wazuh-deployment-and-configuration.md` | Supports endpoint security monitoring design |
| `suricata-deployment-and-configuration.md` | Supports network intrusion detection design |
| `detection-use-cases.md` | Defines proposed security monitoring scenarios |
| `incident-response-plan.md` | Defines the incident response process |
| `business continuity documentation` | Supports recovery and resilience planning |

## 13. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- The control applications are proposed recommendations.
- No real production implementation has been verified.
- No formal ISO/IEC 27002 assessment has been conducted.
- Actual control applicability depends on the organisation's scope and risk assessment.
- OT controls must be adapted to operational availability and safety requirements.
- Control effectiveness requires implementation evidence and validation.
- The authoritative ISO publication must be consulted for complete control guidance.

## 14. References

1. ISO/IEC 27001:2022 – Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 – Information Security Controls: https://www.iso.org/standard/75652.html
3. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
4. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 15. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial ISO/IEC 27002:2022 guidance mapping | Durvank Shashank Mhatre |

---

**End of Document**
