# Project Charter
## Industrial Cybersecurity for Steel Manufacturing

**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Project Focus:** IT/OT Security Operations, Threat Detection and GRC  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Project Type:** Independent Educational and Professional Portfolio Project  
**Project Status:** Foundation and Design Phase  
**Document Version:** 1.0

---

# 1. Project Background

Modern steel manufacturing environments depend on interconnected Information Technology (IT), Operational Technology (OT), industrial control systems and business applications.

These systems support essential activities such as production monitoring, process control, engineering operations, inventory management, quality assurance and supply chain coordination.

The increasing connectivity between corporate IT networks and industrial OT environments introduces cybersecurity challenges that require consideration of both information security and operational requirements.

Unlike conventional enterprise IT environments, industrial environments have additional requirements concerning operational availability, process integrity, physical safety, reliability and continuity.

A cybersecurity incident affecting an industrial environment may therefore have consequences extending beyond data loss or unauthorised access.

This project has been established to explore these challenges through the design, assessment and simulation of cybersecurity controls within a fictional integrated steel manufacturing environment.

# 2. Project Purpose

The purpose of this project is to design and demonstrate a structured Industrial Cybersecurity approach that combines:

- Industrial and OT network security.
- IT/OT architecture and segmentation.
- Asset identification and classification.
- Cybersecurity risk assessment.
- Security monitoring and threat detection.
- Security Operations Centre (SOC) workflows.
- Incident response and investigation.
- Governance, Risk and Compliance (GRC).
- Business continuity and disaster recovery.

The project aims to develop practical knowledge of how cybersecurity controls can support the protection and resilience of industrial manufacturing environments.

# 3. Project Vision

To develop a comprehensive, evidence-supported Industrial Cybersecurity portfolio that demonstrates an understanding of industrial infrastructure, cybersecurity operations, risk management and operational resilience.

The project will connect technical security implementation with business and manufacturing requirements.

# 4. Project Objectives

The following objectives define the intended outcomes.

| ID | Objective | Expected Outcome |
|---|---|---|
| OBJ-01 | Design an industrial IT/OT architecture | Documented network architecture |
| OBJ-02 | Define network security boundaries | Segmentation and communication design |
| OBJ-03 | Identify critical assets | IT/OT asset inventory |
| OBJ-04 | Assess cybersecurity risks | Risk register and treatment plan |
| OBJ-05 | Develop an isolated security laboratory | Virtual industrial security environment |
| OBJ-06 | Implement security monitoring | Wazuh and Suricata monitoring |
| OBJ-07 | Develop detection scenarios | Tested detection rules and evidence |
| OBJ-08 | Document incident response | Industrial incident response playbooks |
| OBJ-09 | Map cybersecurity controls | ISO 27001 and IEC 62443 mapping |
| OBJ-10 | Develop continuity procedures | Backup and recovery documentation |
| OBJ-11 | Consolidate project findings | Final technical and executive report |

# 5. Project Scope

## 5.1 Included Activities

### Industrial and OT Security
- Study of industrial control system security.
- Purdue-inspired reference architecture.
- IT/OT network segmentation.
- Industrial DMZ design.
- OT Security Gateway considerations.
- SCADA, HMI and PLC security concepts.
- Secure remote access and vendor access.
- Industrial network monitoring considerations.

### Security Operations
- Virtual security laboratory development.
- Wazuh SIEM implementation.
- Suricata intrusion detection.
- Wireshark network traffic analysis.
- Endpoint and network telemetry.
- Detection engineering.
- Alert triage and investigation.
- Incident reporting.

### Governance, Risk and Compliance
- Asset classification and criticality assessment.
- Cybersecurity risk identification.
- Likelihood and impact assessment.
- Risk treatment planning.
- ISO/IEC 27001 control mapping.
- ISA/IEC 62443 security principles.
- NIST Cybersecurity Framework mapping.
- Security gap assessment.
- Third-party and vendor security considerations.

### Business Continuity
- Backup strategy.
- Recovery planning.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Disaster recovery considerations.
- Tabletop exercises.

## 5.2 Excluded Activities

The following activities are explicitly outside the project scope:

- Accessing or testing real JSW Steel infrastructure.
- Accessing confidential industrial or corporate information.
- Scanning or exploiting production networks.
- Testing real industrial control equipment.
- Changing configurations on operational manufacturing systems.
- Performing activities that could affect real production processes.
- Claiming formal certification or compliance.
- Claiming that the project is an official organisational security assessment.

# 6. Project Environment

The project uses a fictional integrated steel manufacturing organisation named SteelWorks Manufacturing Ltd.

The reference manufacturing process includes:

1. Raw Material Handling.
2. Iron Making.
3. Steel Making.
4. Continuous Casting.
5. Rolling and Finishing.
6. Quality Control.
7. Warehouse and Dispatch.

The simulated environment will include representative corporate IT and industrial OT assets, such as:

**Corporate IT**
- ERP systems.
- Active Directory and identity services.
- Business servers.
- Employee endpoints.
- Backup infrastructure.
- Network security devices.

**Industrial OT**
- Programmable Logic Controllers (PLCs).
- Supervisory Control and Data Acquisition (SCADA).
- Human-Machine Interfaces (HMIs).
- Engineering workstations.
- Industrial historians.
- Industrial network infrastructure.

These assets are representative examples for the simulation and do not describe any real manufacturing facility.

# 7. Project Stakeholders and Responsibilities

The following roles represent the stakeholders in the fictional project scenario.

| Stakeholder | Responsibility |
|---|---|
| Project Owner | Defines project direction and objectives |
| IT Security Team | Corporate IT security requirements |
| OT Engineering Team | Industrial system and operational requirements |
| SOC Team | Monitoring, detection and investigation |
| GRC Team | Risk assessment and control governance |
| Network Team | Network architecture and segmentation |
| Operations Team | Manufacturing availability and continuity |
| Management | Reviews priorities and project outcomes |

These are scenario roles, not confirmed departments or individuals at any real organisation.

# 8. Project Methodology

The project will follow a structured lifecycle.

**Phase 1 — Foundation**

Define the fictional organisation, project objectives, scope, assumptions and limitations.

**Phase 2 — Architecture Design**

Develop a Purdue-inspired IT/OT architecture, security zones, communication boundaries and network segmentation design.

**Phase 3 — Asset Identification**

Identify, classify and document the representative IT and OT assets.

**Phase 4 — Risk Assessment**

Identify threats and vulnerabilities, evaluate risks and document appropriate treatment options.

**Phase 5 — Laboratory Development**

Build an isolated virtual environment using appropriate security and industrial simulation tools.

**Phase 6 — Security Monitoring**

Implement centralised monitoring, network intrusion detection and endpoint telemetry collection.

**Phase 7 — Detection and Investigation**

Develop controlled detection scenarios, examine alerts and document investigation results.

**Phase 8 — Incident Response**

Develop response procedures, playbooks and simulated incident reports.

**Phase 9 — GRC Assessment**

Map proposed controls to relevant security frameworks and document assessment findings.

**Phase 10 — Business Continuity**

Develop backup, recovery and operational resilience procedures.

**Phase 11 — Final Reporting**

Consolidate technical implementation, evidence, limitations and recommendations.

# 9. Technology and Tools

| Technology | Intended Purpose |
|---|---|
| VMware Workstation Pro | Virtualisation and laboratory isolation |
| Wazuh | SIEM and endpoint security monitoring |
| Suricata | Network intrusion detection |
| Wireshark | Network traffic analysis |
| OpenPLC | Industrial control simulation |
| Windows | Endpoint monitoring |
| Ubuntu Linux | Security services and monitoring |
| draw.io | Network architecture diagrams |
| GitHub | Documentation and version control |

Tool selection may be adjusted based on compatibility, safety and laboratory requirements.

# 10. Security Standards and References

The project will reference the following standards and frameworks:

- NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
- ISA/IEC 62443 — Industrial Automation and Control Systems Security.
- ISO/IEC 27001:2022 — Information Security Management Systems.
- ISO/IEC 27002:2022 — Information Security Controls.
- NIST Cybersecurity Framework 2.0.

These references will support architecture decisions, risk assessment and control mapping. They do not constitute certification, formal compliance or an independent audit.

# 11. Project Deliverables

The project is expected to produce:

| Deliverable ID | Deliverable |
|---|---|
| DEL-01 | Project charter and overview |
| DEL-02 | Industrial IT/OT architecture |
| DEL-03 | Asset inventory and classification |
| DEL-04 | Cybersecurity risk register |
| DEL-05 | Virtual security laboratory |
| DEL-06 | Security monitoring implementation |
| DEL-07 | Detection rules and investigation evidence |
| DEL-08 | Incident response playbooks |
| DEL-09 | GRC control mapping and gap assessment |
| DEL-10 | Business continuity documentation |
| DEL-11 | Final technical report |

# 12. Project Success Criteria

The project will be evaluated against the following criteria:

1. The fictional environment and project boundaries are clearly documented.
2. The industrial architecture identifies relevant IT/OT zones and communication boundaries.
3. Critical assets are identified and classified.
4. Cybersecurity risks are assessed using a documented and repeatable methodology.
5. The virtual laboratory is isolated and its configuration is documented.
6. Security monitoring collects relevant telemetry.
7. Detection scenarios are tested and supported by evidence.
8. Incident response procedures address industrial operational considerations.
9. Security controls are mapped to relevant standards.
10. Business continuity and recovery procedures are documented.
11. The final report accurately reflects completed work, test results and limitations.

# 13. Project Governance and Evidence

Project documentation will be maintained through GitHub version control.

Changes will be committed as meaningful project milestones.

Technical evidence will be recorded using:

- Architecture diagrams.
- Configuration files.
- Screenshots.
- Security alerts.
- Investigation notes.
- Test results.
- Risk assessment records.
- Control assessment records.

Each activity will be labelled according to its actual status:

- Planned.
- Implemented.
- Tested.
- Not Tested.

Any limitations, assumptions or deviations will be documented rather than hidden.

# 14. Assumptions and Constraints

## Assumptions

- The organisation is fictional.
- The manufacturing process represents a generic integrated steel manufacturing environment.
- Industrial systems will be simulated.
- The laboratory will use virtual machines and controlled virtual networks.
- Security controls will be designed with industrial availability and safety in mind.

## Constraints

- No access to real industrial infrastructure.
- No confidential corporate information.
- Limited representation of actual industrial hardware and processes.
- Virtual laboratory results may not fully represent production behaviour.
- Proposed security controls require professional engineering review before real-world implementation.

# 15. Ethical and Safety Commitment

All activities will be conducted for legitimate educational and portfolio purposes.

The project will use isolated virtual systems and controlled simulations.

No unauthorised scanning, exploitation, access or testing of real industrial infrastructure will be performed.

Safety, operational availability, integrity and responsible security practices will remain central considerations throughout the project.

# 16. Project Completion

The project will be considered complete when the planned documentation, laboratory activities, assessments, detection exercises and final report have been completed to the extent defined in the project scope.

The final report will distinguish between proposed designs, implemented configurations, tested activities and unvalidated assumptions.

---

## Document Control

| Field | Value |
|---|---|
| Document | Project Charter |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Version | 1.0 |
| Status | Initial Draft |
| Owner | Durvank Shashank Mhatre |
| Review | To be performed as the project develops |
| Classification | Public Portfolio Documentation |

**Disclaimer:** This project is an independent educational simulation. It is not affiliated with, endorsed by, or based on confidential information from JSW Steel or any other real manufacturing organisation.
