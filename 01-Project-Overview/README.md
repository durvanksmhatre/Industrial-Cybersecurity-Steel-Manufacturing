# 01 — Project Overview

## Introduction

This section establishes the foundation of the Industrial Cybersecurity for Steel Manufacturing project.

It defines the fictional manufacturing organisation, project objectives, scope, assumptions, methodology, limitations and expected outcomes.

The purpose is to establish a clear understanding of the industrial environment before developing its network architecture, identifying assets, assessing cybersecurity risks and implementing security controls.

The project follows an independent, educational and simulation-based approach.

---

## Project Purpose

Steel manufacturing environments depend on interconnected information technology (IT), operational technology (OT), industrial control systems and supporting business applications.

These systems support manufacturing operations, process monitoring, engineering activities, business management and operational decision-making.

Cybersecurity incidents affecting these environments may have consequences beyond information confidentiality, including operational disruption, loss of visibility, equipment availability and manufacturing continuity.

This project explores how a structured cybersecurity approach can help protect such environments through:

- Industrial network security
- IT/OT segmentation
- Asset identification and classification
- Cybersecurity risk assessment
- Security monitoring and threat detection
- Incident response
- Governance, Risk and Compliance (GRC)
- Business continuity and disaster recovery

---

## Fictional Organisation

**Organisation:** SteelWorks Manufacturing Ltd.

**Industry:** Integrated Steel Manufacturing

**Environment:** Corporate IT and Industrial OT

**Project Type:** Independent cybersecurity portfolio and laboratory simulation

SteelWorks Manufacturing Ltd. is a fictional organisation created to represent a generic integrated steel manufacturing environment.

The organisation is used as the reference scenario for designing industrial cybersecurity architecture, identifying critical assets, assessing risks and developing security monitoring capabilities.

It does not represent the actual infrastructure, network architecture, security posture or operational procedures of any real manufacturing organisation.

---

## Project Objectives

The project aims to:

1. Understand the relationship between corporate IT and industrial OT environments.
2. Design a Purdue-inspired industrial network architecture.
3. Define security zones, communication boundaries and segmentation principles.
4. Identify and classify critical industrial and corporate assets.
5. Assess cybersecurity threats, vulnerabilities and operational risks.
6. Develop appropriate risk treatment recommendations.
7. Build an isolated virtual industrial cybersecurity laboratory.
8. Implement security monitoring using Wazuh and Suricata.
9. Develop and validate simulated threat detection scenarios.
10. Document industrial incident response procedures.
11. Map relevant security controls to ISO/IEC 27001 and ISA/IEC 62443.
12. Develop business continuity and disaster recovery considerations.
13. Produce a final technical report supported by documented evidence.

---

## Project Scope

### In Scope

**Industrial and OT Security**
- Industrial control system security concepts
- Purdue-inspired network architecture
- IT/OT segmentation
- Industrial DMZ
- OT Security Gateway
- SCADA, HMI and PLC security considerations
- Secure remote access
- Industrial network monitoring

**Security Operations**
- SIEM deployment and configuration
- Endpoint security monitoring
- Network intrusion detection
- Log collection and analysis
- Detection engineering
- Alert investigation
- Incident response documentation

**Governance, Risk and Compliance**
- IT/OT asset classification
- Cybersecurity risk assessment
- Risk treatment planning
- ISO/IEC 27001 control mapping
- ISA/IEC 62443 security principles
- NIST Cybersecurity Framework mapping
- Security gap assessment
- Vendor and third-party risk considerations

**Business Continuity**
- Backup planning
- Disaster recovery considerations
- Recovery objectives
- Tabletop exercises
- Operational resilience

### Out of Scope

The project will not include:

- Access to real manufacturing organisation networks.
- Security testing against JSW Steel or any other real organisation.
- Scanning or exploitation of production industrial systems.
- Interaction with real production PLCs, SCADA equipment or manufacturing processes.
- Use of confidential corporate information.
- Claims of formal certification, compliance or independent audit.
- Deployment of proposed controls into a real production environment.

---

## Project Methodology

The project follows a structured lifecycle:

**Understand → Design → Identify → Assess → Implement → Monitor → Respond → Improve**

| Phase | Activity | Expected Output |
|---|---|---|
| 1 | Project foundation | Project charter and scope |
| 2 | Architecture design | IT/OT network architecture |
| 3 | Asset identification | Asset inventory |
| 4 | Risk assessment | Risk register and treatment plan |
| 5 | Laboratory development | Isolated virtual environment |
| 6 | Security monitoring | SIEM and IDS monitoring |
| 7 | Threat detection | Detection rules and test evidence |
| 8 | Incident response | Playbooks and incident reports |
| 9 | GRC assessment | Framework mapping and gap assessment |
| 10 | Business continuity | Backup and recovery documentation |
| 11 | Final documentation | Technical and executive report |

---

## Security Standards and Frameworks

The project will reference:

- NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
- ISA/IEC 62443 — Security for Industrial Automation and Control Systems.
- ISO/IEC 27001:2022 — Information Security Management Systems.
- ISO/IEC 27002:2022 — Information Security Controls.
- NIST Cybersecurity Framework 2.0.

These references will guide the design and assessment activities. Their use does not imply that the fictional organisation is certified or compliant.

---

## Expected Deliverables

The project is expected to produce:

1. Project charter and executive summary.
2. Industrial IT/OT network architecture diagrams.
3. Industrial asset inventory and classification register.
4. Cybersecurity risk assessment and treatment plan.
5. Isolated virtual security laboratory.
6. Wazuh monitoring configuration and evidence.
7. Suricata detection configuration and evidence.
8. Threat detection test cases and investigation reports.
9. Industrial incident response playbooks.
10. ISO 27001 and IEC 62443 control mapping.
11. Business continuity and disaster recovery documentation.
12. Final project report.

---

## Project Status and Evidence Management

The project will distinguish between four activity states:

| Status | Meaning |
|---|---|
| Planned | Activity has been defined but not started |
| Implemented | Activity or configuration has been completed |
| Tested | Activity has been tested and supporting evidence recorded |
| Not Tested | Activity exists but has not been validated |

Screenshots, configuration files, logs, diagrams and assessment records will be maintained as supporting evidence where appropriate.

No implementation or test result will be claimed without evidence.

---

## Project Limitations

This project is an educational simulation rather than a production deployment.

The fictional environment cannot represent every operational, engineering, safety or regulatory requirement of a real steel manufacturing facility.

Proposed security controls and architecture decisions must be evaluated by qualified personnel before any real-world implementation.

---

## Ethical and Safety Considerations

All practical activities will be performed within a controlled and isolated virtual laboratory.

The project will not interact with real production systems, industrial equipment or unauthorised networks.

Operational availability, safety, integrity and responsible security practices will remain important considerations throughout the project.

---

## Related Project Sections

- [Main Project Repository](../README.md)
- [Industrial Network Architecture](../02-Industrial-Network-Architecture/)
- [Asset Inventory](../03-Asset-Inventory/)
- [Risk Assessment](../04-Risk-Assessment/)
- [Security Lab](../05-Security-Lab/)
- [Threat Detection](../06-Threat-Detection/)
- [Incident Response](../07-Incident-Response/)
- [ISO 27001 and IEC 62443](../08-ISO27001-IEC62443/)
- [Business Continuity](../09-Business-Continuity/)
- [Final Report](../10-Final-Report/)

---

**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Section:** 01 — Project Overview  
**Purpose:** Independent Educational and Professional Portfolio Project