# Executive Summary

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Executive Summary |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Author | Durvank Shashank Mhatre |
| Version | 1.0 |
| Status | Initial Draft |
| Classification | Public Portfolio Documentation |

---

## 2. Project Overview

Industrial manufacturing environments increasingly depend on interconnected Information Technology (IT) and Operational Technology (OT) systems.

In steel manufacturing, enterprise applications, industrial control systems, engineering workstations, supervisory control systems and network infrastructure support different stages of production.

This connectivity creates operational benefits but also introduces cybersecurity risks. A security incident affecting an industrial environment may disrupt production, compromise operational information, affect equipment availability and create potential safety concerns.

The **Industrial Cybersecurity for Steel Manufacturing** project is an independent educational portfolio project designed to explore these challenges through a fictional integrated steel manufacturing organisation, **SteelWorks Manufacturing Ltd.**

The project combines industrial network security, Security Operations Centre (SOC) practices, threat detection, incident response and Governance, Risk and Compliance (GRC) principles.

It aims to demonstrate how cybersecurity can be approached from both technical and organisational perspectives in a manufacturing environment.

---

## 3. Business and Security Context

Steel manufacturing depends on the reliable operation of interconnected systems and processes.

The fictional organisation is assumed to use:

- Enterprise Resource Planning (ERP) systems.
- Centralised identity and access management.
- Windows and Linux servers.
- Programmable Logic Controllers (PLCs).
- Supervisory Control and Data Acquisition (SCADA) systems.
- Human-Machine Interfaces (HMIs).
- Engineering workstations.
- Industrial historians.
- Network monitoring and security solutions.
- Backup and recovery infrastructure.

These systems have different operational requirements and security priorities.

For example, corporate IT systems may prioritise information confidentiality and business application availability, while industrial OT environments require particular attention to operational availability, integrity, safety and process reliability.

A unified cybersecurity approach must recognise these differences rather than treating IT and OT as identical environments.

---

## 4. Project Objectives

The project has the following primary objectives:

1. Understand the cybersecurity requirements of a representative steel manufacturing environment.
2. Design a conceptual IT/OT network architecture using industrial segmentation principles.
3. Identify and classify representative IT and OT assets.
4. Perform a structured cybersecurity risk assessment.
5. Develop an isolated virtual security laboratory.
6. Implement and evaluate security monitoring using Wazuh and other suitable tools.
7. Develop network threat detection capabilities using Suricata and Wireshark.
8. Create industrial cybersecurity incident response scenarios and procedures.
9. Map relevant security requirements to recognised frameworks and standards.
10. Develop business continuity and recovery recommendations.
11. Produce technical documentation and evidence demonstrating project implementation and validation.

---

## 5. Security Approach

The project follows an integrated approach consisting of five major security areas.

### 5.1 Industrial Network Security

A conceptual industrial network architecture will be developed using a Purdue-inspired reference model.

The design will consider:

- Separation of corporate IT and industrial OT environments.
- Controlled communication between network zones.
- Industrial DMZ implementation.
- OT Security Gateway placement.
- Restricted remote access.
- Monitoring of approved communication pathways.
- Protection of industrial control systems.

The architecture will focus on reducing unnecessary connectivity and limiting the potential impact of security incidents.

### 5.2 Asset and Risk Management

Representative IT and OT assets will be identified and documented.

The risk assessment will consider:

- Asset criticality.
- Threat identification.
- Vulnerability identification.
- Likelihood and impact.
- Inherent risk.
- Existing or proposed security controls.
- Risk treatment decisions.
- Residual risk.
- Monitoring and review.

The assessment will use a documented methodology and clearly identified assumptions.

### 5.3 Security Monitoring and Threat Detection

An isolated virtual laboratory will be used to explore security monitoring and detection.

The planned technical environment includes:

- VMware Workstation Pro.
- Windows and Ubuntu virtual machines.
- Wazuh for security monitoring and event analysis.
- Suricata for network intrusion detection.
- Wireshark for network traffic analysis.
- OpenPLC or another suitable industrial process simulation tool.

The project will develop detection scenarios, investigate generated security events and document the results.

All experiments will remain within the authorised laboratory environment.

### 5.4 Incident Response

The project will develop incident response procedures for representative industrial cybersecurity scenarios.

These scenarios may include:

- Suspicious privileged account activity.
- Unauthorised remote access attempts.
- Malware affecting an IT endpoint.
- Suspicious communication involving an industrial network zone.
- Unauthorised changes to simulated industrial configurations.
- Loss of security monitoring visibility.

The response approach will consider identification, analysis, containment, eradication where appropriate, recovery and lessons learned.

Industrial response decisions will account for operational continuity and safety. Actions that could disrupt industrial processes will not be treated as ordinary IT response actions.

### 5.5 Governance, Risk and Compliance

The project will use recognised cybersecurity frameworks and standards as references.

The main references are:

- ISO/IEC 27001:2022 — Information Security Management Systems.
- ISO/IEC 27002:2022 — Information Security Controls.
- ISA/IEC 62443 series — Industrial Automation and Control Systems Security.
- NIST Cybersecurity Framework 2.0 — Cybersecurity risk management.
- NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

The project will map relevant requirements to proposed controls, supporting documentation and available laboratory evidence.

This is an educational control-mapping and gap-analysis exercise, not a formal certification or compliance assessment.

---

## 6. Expected Deliverables

The project is organised into the following deliverable areas:

| Area | Expected Deliverable |
|---|---|
| Project Overview | Project charter, organisation profile, scope and methodology. |
| Industrial Architecture | Conceptual IT/OT architecture and network segmentation documentation. |
| Asset Inventory | Representative IT/OT asset register and classification. |
| Risk Assessment | Risk register, scoring methodology and treatment recommendations. |
| Security Lab | Documented virtual laboratory and technical configurations. |
| Threat Detection | Detection use cases, rules, alerts and validation evidence. |
| Incident Response | Industrial incident scenarios and response procedures. |
| Security Frameworks | ISO 27001, IEC 62443 and NIST CSF mapping. |
| Business Continuity | Business impact considerations and recovery recommendations. |
| Final Report | Consolidated technical findings, evidence and recommendations. |

---

## 7. Expected Benefits

The project is intended to demonstrate the following capabilities:

**Industrial Cybersecurity Understanding**
- Understanding of the differences between IT and OT environments.
- Awareness of industrial network segmentation.
- Understanding of industrial assets and their dependencies.
- Awareness of availability and safety considerations.

**Technical Security Skills**
- Security event collection and investigation.
- Endpoint monitoring.
- Network traffic analysis.
- Intrusion detection.
- Detection engineering fundamentals.
- Laboratory-based incident investigation.

**Governance and Risk Skills**
- Asset identification and classification.
- Cybersecurity risk assessment.
- Security control mapping.
- Policy and procedure documentation.
- Risk treatment recommendations.
- Evidence-based gap analysis.

**Operational Security Skills**
- Incident response planning.
- Security monitoring and escalation.
- Recovery considerations.
- Documentation and reporting.

---

## 8. Project Success Criteria

The project will be considered successfully completed when the following outcomes have been demonstrated:

1. A documented fictional manufacturing environment and clearly defined project scope.
2. A complete conceptual IT/OT network architecture.
3. A structured asset inventory with documented classifications.
4. A risk assessment containing justified risk ratings and treatment recommendations.
5. A functioning isolated virtual security laboratory.
6. Demonstrable security event collection and investigation.
7. Documented network detection scenarios with validation evidence.
8. At least one complete industrial cybersecurity incident response scenario.
9. Documented security framework and control mappings.
10. Business continuity and recovery recommendations.
11. A final report that distinguishes proposed designs, implemented controls, tested capabilities and outstanding limitations.

Success will be based on documented work and evidence rather than unsupported claims.

---

## 9. Project Limitations and Safety

This project is entirely educational and uses a fictional organisation.

It is not affiliated with, endorsed by or based on confidential information from JSW Steel or any other real manufacturing organisation.

The project will not involve:

- Access to real manufacturing networks.
- Testing against live PLCs or SCADA systems.
- Unauthorised scanning or penetration testing.
- Modification of production equipment.
- Collection of confidential industrial information.

All technical experiments will be conducted within an isolated and controlled virtual laboratory.

The project does not claim formal ISO/IEC 27001 certification, ISA/IEC 62443 certification or independent security audit status.

---

## 10. Conclusion

Industrial cybersecurity requires more than deploying security tools. It requires understanding manufacturing operations, identifying critical assets, managing risk, securing IT/OT communication, monitoring threats and preparing for incidents without overlooking operational continuity and safety.

This project brings these areas together through a structured educational environment based on a fictional steel manufacturing organisation.

By combining industrial architecture, asset management, risk assessment, technical security monitoring, incident response and governance, the project aims to demonstrate a practical foundation in Industrial Cybersecurity.

The final portfolio will provide documented designs, technical implementations, test results and evidence of the learning and validation process.

---

## 11. References

1. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001 — Information Security Management Systems: https://www.iso.org/standard/27001

---

## 12. Document Review and Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 06 December 2026 | Initial document creation. | Durvank Shashank Mhatre |

---

**End of Document**
