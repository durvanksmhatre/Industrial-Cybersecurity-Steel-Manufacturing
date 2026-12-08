# ISO/IEC 27001:2022 Annex A Control Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | ISO/IEC 27001:2022 Annex A Control Mapping |
| Document ID | GRC-02 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to map selected ISO/IEC 27001:2022 Annex A information security controls to the fictional SteelWorks Manufacturing Ltd. environment.

The mapping identifies how selected controls relate to:

- Enterprise IT infrastructure.
- Industrial OT infrastructure.
- IT/OT network boundaries.
- Information security governance.
- Asset management.
- Access management.
- Threat detection.
- Incident response.
- Business continuity.
- Cybersecurity risk management.

The document connects the existing project deliverables with relevant ISO/IEC 27001:2022 Annex A controls.

This is an educational control-mapping exercise. It is not a formal Statement of Applicability (SoA), certification assessment or compliance audit.

## 3. Assessment Scope

The mapping considers the following environments.

### 3.1 Enterprise IT

- Enterprise identity infrastructure.
- Active Directory.
- Enterprise servers.
- Employee workstations.
- Business applications.
- Backup infrastructure.
- Security monitoring systems.

### 3.2 Industrial OT

- SCADA systems.
- Human-Machine Interfaces.
- Programmable Logic Controllers.
- Engineering workstations.
- Industrial historians.
- Industrial network infrastructure.
- Manufacturing process monitoring systems.

### 3.3 IT/OT Boundary

- Industrial DMZ.
- OT Security Gateway.
- Remote access infrastructure.
- Industrial jump servers.
- Network segmentation.
- Controlled data exchange.

## 4. Mapping Methodology

The mapping follows these activities:

1. Identify selected Annex A controls relevant to the project.
2. Understand the general purpose of each control.
3. Identify the IT/OT environment where the control may apply.
4. Identify relevant assets and cybersecurity risks.
5. Link each control to existing project documentation.
6. Identify the type of evidence required.
7. Assign a preliminary assessment status.
8. Identify areas requiring further assessment or validation.

The control descriptions in this document are concise interpretations, not reproductions of the ISO standard.

## 5. Control Assessment Status

The following statuses are used:

| Status | Meaning |
|---|---|
| Not Assessed | No control assessment has been completed |
| Proposed | A control or improvement has been recommended |
| Partially Addressed - Design Only | The proposed architecture or documentation addresses the control concept, but implementation has not been verified |
| Implemented - Evidence Required | Implementation is reported or observed, but supporting evidence is incomplete |
| Implemented - Validated | Implementation and effectiveness have been validated with supporting evidence |
| Not Applicable - Justified | The control is excluded with a documented and defensible justification |

**Initial assessment rule:** The mappings below are proposed. They do not establish that any control is implemented or effective.

## 6. Organisational Controls — Annex A.5

Organisational controls establish governance, accountability, risk management, supplier security, incident management and information security procedures.

| Control ID | Control Name | Project Application | Related Risks | Supporting Project Documentation |
|---|---|---|---|---|
| A.5.1 | Policies for information security | Establish information security and topic-specific security policies for enterprise IT and OT environments | R-01, R-04, R-05 | 01-Project-Overview; 07-Incident-Response |
| A.5.2 | Information security roles and responsibilities | Define security ownership, operational responsibilities and accountability | R-01, R-05, R-09 | 03-Asset-Inventory; 07-Incident-Response |
| A.5.3 | Segregation of duties | Separate administrative, operational, engineering and security responsibilities where appropriate | R-01, R-05, R-08 | 03-Asset-Inventory; 07-Incident-Response |
| A.5.7 | Threat intelligence | Use relevant threat information to inform industrial cybersecurity risk assessments and detection priorities | R-02, R-07, R-09, R-13 | 04-Risk-Assessment; 06-Threat-Detection |
| A.5.8 | Information security in project management | Incorporate security requirements into industrial architecture and technology projects | R-04, R-07, R-15 | 01-Project-Overview; 02-Industrial-Network-Architecture |
| A.5.9 | Inventory of information and other associated assets | Maintain an inventory of IT, OT, network, security and infrastructure assets | R-04, R-05, R-07, R-15 | 03-Asset-Inventory |
| A.5.10 | Acceptable use of information and other associated assets | Establish acceptable-use expectations for users, administrators and engineering personnel | R-01, R-07, R-14 | 01-Project-Overview; 07-Incident-Response |
| A.5.12 | Classification of information | Classify information according to sensitivity and business importance | R-03, R-14 | 03-Asset-Inventory; 04-Risk-Assessment |
| A.5.14 | Information transfer | Protect information exchanged between enterprise IT, Industrial DMZ and OT environments | R-04, R-09, R-14 | 02-Industrial-Network-Architecture |
| A.5.15 | Access control | Define access restrictions for enterprise systems, industrial systems and network boundaries | R-01, R-05, R-07, R-09 | 02-Industrial-Network-Architecture; 04-Risk-Assessment |
| A.5.16 | Identity management | Manage user and privileged identities throughout their lifecycle | R-01, R-05, R-09 | 04-Risk-Assessment; 06-Threat-Detection |
| A.5.17 | Authentication information | Protect passwords, authentication secrets and other authentication information | R-01, R-05, R-09 | 04-Risk-Assessment; 07-Incident-Response |
| A.5.18 | Access rights | Grant, review, modify and revoke access according to authorised responsibilities | R-01, R-05, R-07, R-09 | 03-Asset-Inventory; 07-Incident-Response |
| A.5.19 | Information security in supplier relationships | Address cybersecurity risks associated with third-party suppliers and service providers | R-09, R-13 | 04-Risk-Assessment; 07-Incident-Response |
| A.5.20 | Addressing information security within supplier agreements | Define security responsibilities and access conditions in supplier agreements | R-09 | 04-Risk-Assessment; 07-Incident-Response |
| A.5.21 | Managing information security in the ICT supply chain | Consider security risks associated with technology suppliers and service dependencies | R-09, R-13, R-15 | 04-Risk-Assessment; 03-Asset-Inventory |
| A.5.22 | Monitoring, review and change management of supplier services | Review supplier access, service changes and relevant security performance | R-09, R-10 | 06-Threat-Detection; 07-Incident-Response |
| A.5.24 | Information security incident management planning and preparation | Establish incident response policies, roles, procedures and readiness arrangements | R-01, R-05, R-09, R-10 | 07-Incident-Response |
| A.5.25 | Assessment and decision on information security events | Assess alerts and determine whether they represent security incidents | R-01, R-05, R-10 | 06-Threat-Detection; 07-Incident-Response |
| A.5.26 | Response to information security incidents | Establish coordinated incident response and containment procedures | R-01, R-02, R-05, R-09, R-13 | 07-Incident-Response |
| A.5.27 | Learning from information security incidents | Record lessons learned and identify corrective improvements | R-01, R-05, R-09, R-10 | 07-Incident-Response |
| A.5.28 | Collection of evidence | Preserve and document relevant incident investigation evidence | R-01, R-05, R-10 | 06-Threat-Detection; 07-Incident-Response |
| A.5.29 | Information security during disruption | Maintain appropriate information security during operational disruptions | R-02, R-03, R-06, R-12 | 07-Incident-Response; 09-Business-Continuity |
| A.5.30 | ICT readiness for business continuity | Maintain and validate ICT capabilities required to support continuity and recovery | R-02, R-03, R-15 | 09-Business-Continuity |
| A.5.31 | Legal, statutory, regulatory and contractual requirements | Identify applicable security, privacy, contractual and regulatory obligations | R-09, R-14 | 01-Project-Overview; 08-ISO27001-IEC62443 |
| A.5.35 | Independent review of information security | Establish an independent review approach for security governance and control effectiveness | R-04, R-10, R-15 | 08-ISO27001-IEC62443; 10-Final-Report |
| A.5.36 | Compliance with policies, rules and standards for information security | Review adherence to approved security policies and requirements | R-01, R-04, R-09 | 08-ISO27001-IEC62443 |
| A.5.37 | Documented operating procedures | Maintain documented procedures for security-sensitive activities | R-05, R-06, R-08, R-09 | 02-Industrial-Network-Architecture; 07-Incident-Response |

## 7. People Controls — Annex A.6

People controls address personnel responsibilities, awareness, remote working and security event reporting.

| Control ID | Control Name | Project Application | Related Risks | Supporting Project Documentation |
|---|---|---|---|---|
| A.6.3 | Information security awareness, education and training | Provide security awareness and role-specific training for IT, OT and engineering personnel | R-01, R-05, R-07, R-09 | 01-Project-Overview; 07-Incident-Response |
| A.6.5 | Responsibilities after termination or change of employment | Review access and responsibilities when personnel leave or change roles | R-01, R-05, R-09 | 03-Asset-Inventory; 04-Risk-Assessment |
| A.6.6 | Confidentiality or non-disclosure agreements | Establish confidentiality obligations for employees, contractors and suppliers | R-09, R-14 | 04-Risk-Assessment; 07-Incident-Response |
| A.6.7 | Remote working | Establish security requirements for personnel accessing organisational resources remotely | R-05, R-09 | 02-Industrial-Network-Architecture |
| A.6.8 | Information security event reporting | Provide channels for reporting suspicious activity and potential security incidents | R-01, R-05, R-09, R-10 | 06-Threat-Detection; 07-Incident-Response |

## 8. Physical Controls — Annex A.7

Physical controls protect facilities, equipment, infrastructure and physical access to sensitive environments.

| Control ID | Control Name | Project Application | Related Risks | Supporting Project Documentation |
|---|---|---|---|---|
| A.7.1 | Physical security perimeters | Define controlled boundaries around server rooms, network facilities and industrial control areas | R-05, R-08, R-13 | 03-Asset-Inventory; 04-Risk-Assessment |
| A.7.2 | Physical entry | Restrict entry to sensitive IT and OT facilities to authorised personnel | R-05, R-08 | 03-Asset-Inventory; 04-Risk-Assessment |
| A.7.4 | Physical security monitoring | Consider monitoring and recording access to sensitive facilities | R-05, R-08, R-13 | 03-Asset-Inventory; 06-Threat-Detection |
| A.7.5 | Protecting against physical and environmental threats | Protect critical equipment against environmental and physical hazards | R-12, R-15 | 04-Risk-Assessment; 09-Business-Continuity |
| A.7.8 | Equipment siting and protection | Protect servers, network devices and industrial control equipment against physical damage or unauthorised access | R-05, R-12, R-15 | 03-Asset-Inventory; 04-Risk-Assessment |
| A.7.10 | Storage media | Protect removable and other storage media containing sensitive information or configurations | R-03, R-08, R-14 | 03-Asset-Inventory; 09-Business-Continuity |
| A.7.11 | Supporting utilities | Consider power, cooling and other utility dependencies for critical infrastructure | R-12, R-15 | 03-Asset-Inventory; 09-Business-Continuity |
| A.7.12 | Cabling security | Protect power and data cabling against damage, interception and unauthorised access | R-04, R-12 | 02-Industrial-Network-Architecture; 03-Asset-Inventory |

## 9. Technological Controls — Annex A.8

Technological controls address the security of endpoints, identities, networks, applications, information processing and monitoring systems.

| Control ID | Control Name | Project Application | Related Risks | Supporting Project Documentation |
|---|---|---|---|---|
| A.8.1 | User endpoint devices | Protect employee workstations and other user endpoint devices | R-01, R-02, R-07 | 03-Asset-Inventory; 05-Security-Lab |
| A.8.2 | Privileged access rights | Restrict and monitor administrative access to critical systems | R-01, R-05, R-07, R-08 | 04-Risk-Assessment; 06-Threat-Detection |
| A.8.3 | Information access restriction | Restrict access to information and system resources according to authorisation | R-01, R-05, R-14 | 02-Industrial-Network-Architecture; 04-Risk-Assessment |
| A.8.5 | Secure authentication | Use appropriate authentication mechanisms for users and privileged accounts | R-01, R-05, R-09 | 04-Risk-Assessment; 06-Threat-Detection |
| A.8.7 | Protection against malware | Protect supported endpoints and systems against malicious software | R-02, R-07, R-15 | 05-Security-Lab; 06-Threat-Detection |
| A.8.8 | Management of technical vulnerabilities | Identify, evaluate and manage technical vulnerabilities using operationally appropriate procedures | R-02, R-07, R-13, R-15 | 04-Risk-Assessment; 05-Security-Lab |
| A.8.9 | Configuration management | Establish controlled and documented configurations for systems and network devices | R-04, R-05, R-08, R-15 | 02-Industrial-Network-Architecture; 05-Security-Lab |
| A.8.13 | Information backup | Protect important information and configurations through appropriate backup arrangements | R-03, R-15 | 04-Risk-Assessment; 09-Business-Continuity |
| A.8.14 | Redundancy of information processing facilities | Consider redundancy for critical information processing services | R-02, R-12, R-15 | 03-Asset-Inventory; 09-Business-Continuity |
| A.8.15 | Logging | Generate and maintain relevant security and system logs | R-01, R-02, R-05, R-10 | 05-Security-Lab; 06-Threat-Detection |
| A.8.16 | Monitoring activities | Monitor systems and networks for suspicious or abnormal activity | R-01, R-05, R-09, R-10 | 05-Security-Lab; 06-Threat-Detection |
| A.8.17 | Clock synchronization | Maintain appropriate time synchronisation across relevant systems to support event correlation | R-01, R-05, R-10 | 05-Security-Lab; 06-Threat-Detection |
| A.8.18 | Use of privileged utility programs | Restrict and control powerful system utilities that can bypass normal security controls | R-01, R-07, R-08 | 04-Risk-Assessment; 06-Threat-Detection |
| A.8.19 | Installation of software on operational systems | Control software installation on enterprise and industrial systems | R-02, R-07, R-13 | 04-Risk-Assessment; 05-Security-Lab |
| A.8.20 | Networks security | Protect network infrastructure and communication pathways | R-04, R-09, R-12 | 02-Industrial-Network-Architecture |
| A.8.21 | Security of network services | Define and review security requirements for network services | R-04, R-09, R-12 | 02-Industrial-Network-Architecture |
| A.8.22 | Segregation of networks | Separate networks according to security requirements and operational purpose | R-04, R-05, R-09 | 02-Industrial-Network-Architecture |
| A.8.23 | Web filtering | Apply appropriate web access restrictions to supported enterprise systems | R-02, R-07 | 04-Risk-Assessment; 05-Security-Lab |
| A.8.24 | Use of cryptography | Use appropriate cryptographic protections for sensitive information and communications | R-01, R-09, R-14 | 02-Industrial-Network-Architecture; 04-Risk-Assessment |
| A.8.27 | Secure system architecture and engineering principles | Apply security engineering principles to IT/OT architecture and system design | R-04, R-05, R-07, R-13 | 02-Industrial-Network-Architecture |
| A.8.32 | Change management | Control and document changes to systems, network configurations and industrial control environments | R-04, R-07, R-08, R-13 | 02-Industrial-Network-Architecture; 05-Security-Lab; 07-Incident-Response |

## 10. Mapping Summary

The selected controls address the major security areas relevant to the fictional steel manufacturing environment.

| Control Theme | Main Security Areas |
|---|---|
| Organisational | Governance, asset management, access control, supplier security, incident response and continuity |
| People | Security awareness, personnel responsibilities, remote working and event reporting |
| Physical | Facility access, equipment protection, environmental threats and storage media |
| Technological | Endpoint protection, authentication, vulnerability management, logging, monitoring and network segmentation |

The mapping is intended to connect the project's existing technical and governance documents with relevant ISO/IEC 27001:2022 Annex A controls.

It is not an exhaustive reproduction of all 93 Annex A controls.

## 11. Priority Control Areas

Based on the project's existing risk register, the following control areas deserve particular attention.

| Priority Area | Relevant Controls | Related Risks | Reason |
|---|---|---|---|
| Identity and privileged access | A.5.15, A.5.16, A.5.17, A.5.18, A.8.2, A.8.5 | R-01, R-05, R-09 | Reduce the risk of compromised or excessive access |
| IT/OT segmentation | A.5.14, A.8.20, A.8.21, A.8.22 | R-04, R-09 | Restrict unauthorised communication between environments |
| Vulnerability and configuration management | A.8.8, A.8.9, A.8.19, A.8.32 | R-07, R-08, R-13 | Improve control over system weaknesses and changes |
| Logging and monitoring | A.8.15, A.8.16, A.8.17 | R-01, R-05, R-10 | Improve visibility and investigation capabilities |
| Incident response | A.5.24, A.5.25, A.5.26, A.5.27, A.5.28 | R-01, R-02, R-05, R-09 | Establish coordinated detection, response and evidence handling |
| Backup and recovery | A.5.29, A.5.30, A.8.13, A.8.14 | R-02, R-03, R-15 | Support resilience and recovery |
| Supplier security | A.5.19, A.5.20, A.5.21, A.5.22 | R-09, R-13 | Address third-party and supply chain exposure |

Priority is a project planning consideration, not an official ISO control classification.

## 12. Evidence Requirements

A control assessment must be supported by relevant evidence.

Potential evidence includes:

| Control Area | Example Evidence |
|---|---|
| Security governance | Approved policies, assigned responsibilities and review records |
| Asset management | Maintained asset inventory and ownership records |
| Access management | Access review records, account configurations and approval records |
| Supplier security | Supplier assessments, contractual requirements and access records |
| Network security | Approved network architecture, firewall configuration evidence and segmentation test records |
| Vulnerability management | Vulnerability assessment reports and remediation records |
| Logging and monitoring | Wazuh alerts, Suricata logs and documented investigation records |
| Incident response | Incident records, playbook exercises and post-incident reviews |
| Backup and recovery | Backup logs, restoration test records and recovery approvals |
| Change management | Change requests, approvals, implementation records and validation evidence |

The existence of a written procedure is not sufficient by itself to demonstrate that a control operates effectively.

## 13. Control Mapping Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- The mapping is based on the proposed project design and documentation.
- Selected controls are not a complete assessment of all 93 Annex A controls.
- Applicability must be determined through an organisation-specific risk assessment and formal Statement of Applicability process.
- Actual implementation and effectiveness have not been established through this mapping.
- No formal ISO/IEC 27001 audit or certification assessment has been conducted.
- Industrial control requirements must be evaluated against the actual OT environment and its operational and safety requirements.
- The control names are used as references; the authoritative standard must be consulted for complete requirements.

## 14. References

1. ISO/IEC 27001:2022 – Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 – Information Security Controls: https://www.iso.org/standard/75652.html
3. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
4. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 15. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial ISO/IEC 27001:2022 Annex A control mapping | Durvank Shashank Mhatre |

---

**End of Document**
