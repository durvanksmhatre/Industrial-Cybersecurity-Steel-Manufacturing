# Project References and Resources

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Project References and Resources |
| Document ID | FR-06 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Reference Documentation |

---

## 2. Purpose

This document provides a consolidated list of standards, cybersecurity frameworks, technical publications, software documentation and learning resources referenced throughout the Industrial Cybersecurity for Steel Manufacturing project.

The purpose is to:

- Establish authoritative reference sources.
- Support technical and architectural decisions.
- Provide further reading for industrial cybersecurity concepts.
- Support risk management and security control mapping.
- Provide official documentation for laboratory technologies.
- Improve the traceability and credibility of project documentation.

Resources should be reviewed periodically to identify updates, revised editions and changes in technical guidance.

## 3. Industrial Cybersecurity and OT Security References

### REF-01 — NIST SP 800-82 Rev. 3

**Title:** Guide to Operational Technology (OT) Security

**Organisation:** National Institute of Standards and Technology (NIST)

**Publication:** September 2023

**Official resource:**

https://csrc.nist.gov/pubs/sp/800/82/r3/final

**Purpose and relevance:**

Provides guidance for securing operational technology while considering performance, reliability, availability and safety requirements.

Relevant project areas:

- Industrial network architecture.
- OT security controls.
- Industrial asset protection.
- Network segmentation.
- Remote access.
- Risk management.
- Security monitoring.
- Industrial incident response.

**Project usage:** Primary published OT security guidance.

**Reference note:** NIST SP 800-82 Rev. 4 is listed as a draft in NIST's publications catalogue. Monitor its publication status rather than treating the draft as a final standard.

### REF-02 — ISA/IEC 62443 Series

**Title:** Security for Industrial Automation and Control Systems

**Organisations:** International Society of Automation (ISA) and International Electrotechnical Commission (IEC)

**Official resource:**

https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

**Purpose and relevance:**

Provides a cybersecurity framework for industrial automation and control systems.

Important parts include:

| Standard | Subject |
|---|---|
| IEC 62443-2-1 | Security programme requirements for IACS asset owners |
| IEC 62443-2-4 | Security programme requirements for IACS service providers |
| IEC 62443-3-2 | Security risk assessment and system design |
| IEC 62443-3-3 | System security requirements and security levels |
| IEC 62443-4-1 | Secure product development lifecycle |
| IEC 62443-4-2 | Technical security requirements for IACS components |

**Project usage:**

- Industrial security architecture.
- Security zones and conduits.
- Risk assessment.
- Security requirements.
- Control mapping.
- Supplier and service-provider security.

The applicable edition and publication status of each individual standard should be verified before formal use.

### REF-03 — Purdue Enterprise Reference Architecture

**Subject:** Purdue-inspired industrial network architecture.

**Purpose and relevance:**

The Purdue model provides a reference for understanding hierarchical industrial architecture and the separation of enterprise and manufacturing environments.

**Project usage:**

- Purdue-inspired architecture levels.
- Enterprise IT and OT separation.
- Industrial DMZ design.
- Industrial communication boundaries.
- Security zone planning.

**Reference note:** The Purdue model is used as an architectural reference, not as a universal mandatory network design. Real industrial architectures should be designed around operational, safety and business requirements.

## 4. Information Security Standards

### REF-04 — ISO/IEC 27001:2022

**Title:** Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements

**Organisation:** International Organization for Standardization (ISO) and International Electrotechnical Commission (IEC)

**Official resource:**

https://www.iso.org/standard/27001

**Purpose and relevance:**

Defines requirements for establishing, implementing, maintaining and continually improving an Information Security Management System.

**Project usage:**

- Information security governance.
- Risk management.
- Security control assessment.
- Internal audit concepts.
- Continual improvement.
- Security evidence management.

### REF-05 — ISO/IEC 27002:2022

**Title:** Information Security, Cybersecurity and Privacy Protection — Information Security Controls

**Official resource:**

https://www.iso.org/standard/75652.html

**Purpose and relevance:**

Provides guidance for information security controls and their implementation.

**Project usage:**

- Security control interpretation.
- Access control.
- Asset management.
- Logging and monitoring.
- Incident management.
- Supplier security.
- Business continuity.

**Reference note:** ISO/IEC 27002 provides control guidance. It is not a standalone organisational certification standard.

## 5. Cybersecurity Frameworks and Threat Intelligence

### REF-06 — NIST Cybersecurity Framework 2.0

**Title:** The NIST Cybersecurity Framework (CSF) 2.0

**Organisation:** National Institute of Standards and Technology

**Official resource:**

https://www.nist.gov/cyberframework

**Publication:**

https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20

**Purpose and relevance:**

Provides a framework for managing and communicating cybersecurity risk.

The six CSF 2.0 functions are:

1. Govern
2. Identify
3. Protect
4. Detect
5. Respond
6. Recover

**Project usage:**

- Cybersecurity governance.
- Asset identification.
- Security protection.
- Threat detection.
- Incident response.
- Business continuity and recovery.

### REF-07 — MITRE ATT&CK for ICS

**Title:** MITRE ATT&CK for Industrial Control Systems

**Organisation:** MITRE

**Official resource:**

https://attack.mitre.org/matrices/ics/

**Additional resource:**

https://www.mitre.org/resources/attck-ics

**Purpose and relevance:**

Provides a knowledge base of adversary tactics and techniques relevant to industrial control systems.

**Project usage:**

- Industrial threat modelling.
- Threat-informed detection.
- Attack technique research.
- Detection use-case development.
- Incident investigation.
- Defensive coverage analysis.

MITRE ATT&CK should be used as a threat knowledge resource, not as proof that a particular attack has occurred in the fictional environment.

## 6. Security Monitoring and Laboratory Technologies

### REF-08 — Wazuh Documentation

**Technology:** Wazuh SIEM and XDR platform

**Official resource:**

https://documentation.wazuh.com/current/

**Quickstart:**

https://documentation.wazuh.com/current/quickstart.html

**Purpose and relevance:**

Provides technical guidance for deploying and managing Wazuh components, agents, security monitoring and alerting.

**Project usage:**

- Endpoint monitoring.
- Log collection.
- Security event analysis.
- Custom detection rules.
- Alert investigation.
- Security monitoring validation.

Use documentation corresponding to the installed Wazuh release when performing practical configuration.

### REF-09 — Suricata Documentation

**Technology:** Suricata Network IDS, IPS and Network Security Monitoring Engine

**Official resource:**

https://suricata.io/documentation/

**User guide:**

https://docs.suricata.io/en/

**Purpose and relevance:**

Provides guidance on installation, configuration, signature development, packet inspection and event analysis.

**Project usage:**

- Network intrusion detection.
- Detection signature development.
- Industrial network monitoring concepts.
- Alert investigation.
- Rule validation.
- Network security event analysis.

Use the documentation matching the installed Suricata version. Confirm that the sensor can actually observe the traffic being evaluated.

### REF-10 — Wireshark Documentation

**Technology:** Wireshark Network Protocol Analyzer

**Official resource:**

https://www.wireshark.org/docs/

**Purpose and relevance:**

Provides technical guidance for packet capture, protocol analysis, filtering and network troubleshooting.

**Project usage:**

- Network traffic inspection.
- Protocol identification.
- Communication analysis.
- Investigation evidence.
- Detection troubleshooting.

### REF-11 — OpenPLC Project

**Technology:** OpenPLC

**Project resource:**

https://www.openplcproject.com/

**Source repository:**

https://github.com/thiagoralves/OpenPLC_v3

**Purpose and relevance:**

Provides an open-source programmable logic controller environment for educational and simulation purposes.

**Project usage:**

- PLC simulation.
- Industrial communication concepts.
- OT security laboratory exercises.
- Simulated controller monitoring.

OpenPLC is used only as a simulated laboratory component. It must not be represented as a certified industrial safety system.

### REF-12 — VMware Workstation Pro

**Technology:** VMware Workstation Pro

**Official product resource:**

https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion

**Purpose and relevance:**

Provides a virtualisation platform for creating and operating isolated virtual machine environments.

**Project usage:**

- Laboratory virtual machines.
- Virtual network segmentation.
- Isolated testing environments.
- Security tool deployment.
- Laboratory snapshots and recovery.

Refer to the product documentation applicable to the installed release.

### REF-13 — draw.io

**Technology:** draw.io diagramming software

**Official documentation:**

https://www.drawio.com/docs/manual/

**Purpose and relevance:**

Provides tools for creating and maintaining technical diagrams.

**Project usage:**

- Industrial network architecture.
- Security boundary diagrams.
- Process flow diagrams.
- Asset dependency diagrams.
- Incident response workflows.

## 7. Supporting Technical and Security Resources

### REF-14 — NIST Computer Security Resource Center

**Official resource:**

https://csrc.nist.gov/

**Purpose:**

Provides publications, cybersecurity guidance, technical standards and research resources.

Relevant subjects:

- Security engineering.
- Risk management.
- Industrial cybersecurity.
- Security controls.
- Incident response.
- System security.

### REF-15 — CISA Industrial Control Systems Resources

**Organisation:** Cybersecurity and Infrastructure Security Agency

**Official resource:**

https://www.cisa.gov/topics/industrial-control-systems

**Purpose:**

Provides industrial control systems cybersecurity guidance, advisories and defensive resources.

**Project usage:**

- Industrial cybersecurity awareness.
- OT security recommendations.
- Threat and vulnerability awareness.
- Defensive security practices.

### REF-16 — GitHub Documentation

**Official resource:**

https://docs.github.com/

**Purpose:**

Provides guidance on repository management, version control, documentation and collaboration.

**Project usage:**

- Repository organisation.
- Markdown documentation.
- Commit history.
- Version control.
- Project presentation.

## 8. Mapping References to Project Sections

| Project Section | Primary References |
|---|---|
| 01 — Project Overview | NIST CSF 2.0, NIST SP 800-82 |
| 02 — Industrial Network Architecture | NIST SP 800-82, ISA/IEC 62443, Purdue reference architecture |
| 03 — Asset Inventory | ISO/IEC 27001, ISO/IEC 27002, NIST CSF |
| 04 — Risk Assessment | ISO/IEC 27001, ISA/IEC 62443, NIST CSF |
| 05 — Security Lab | Wazuh, Suricata, Wireshark, OpenPLC, VMware |
| 06 — Threat Detection | Wazuh, Suricata, Wireshark, MITRE ATT&CK for ICS |
| 07 — Incident Response | NIST SP 800-82, NIST CSF, ISO/IEC 27002 |
| 08 — ISO 27001 and IEC 62443 | ISO/IEC 27001, ISO/IEC 27002, ISA/IEC 62443, NIST CSF |
| 09 — Business Continuity | ISO/IEC 27001, ISO/IEC 27002, NIST CSF, NIST SP 800-82 |
| 10 — Final Report | All applicable project references |

## 9. Reference Management Guidelines

The following practices should be followed when using external references:

1. Prefer official standards organisations and original project documentation.
2. Verify publication dates and document revisions.
3. Use the edition applicable to the project requirement.
4. Avoid relying solely on unofficial summaries.
5. Distinguish draft publications from final publications.
6. Record relevant references in the associated project documents.
7. Avoid reproducing copyrighted standards text.
8. Use original explanations and summaries wherever possible.
9. Verify technical instructions against installed software versions.
10. Review important references when project documentation is updated.

## 10. Standards and Copyright Disclaimer

Standards and publications listed in this document remain the intellectual property of their respective owners.

This project does not reproduce complete copyrighted standards or claim ownership of third-party documentation.

The project uses references for independent educational study, conceptual analysis and portfolio documentation.

Framework mappings and control references do not establish organisational certification, formal compliance or successful independent audit results.

## 11. Reference Review Record

| Field | Details |
|---|---|
| Reference Review Date | 08 December 2026 |
| Prepared By | Durvank Shashank Mhatre |
| Review Scope | Standards, frameworks, tools and technical documentation |
| Review Status | Initial consolidated reference list |

Individual publication editions and software documentation should be rechecked when the corresponding technical work is performed.

## 12. Author

**Durvank Shashank Mhatre**

Industrial Cybersecurity | IT/OT Security | SOC | GRC

---

**End of Document**
