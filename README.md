# Industrial Cybersecurity for Steel Manufacturing
### IT/OT Security Operations, Threat Detection & Governance, Risk and Compliance

## Project Overview

This repository contains an independent Industrial Cybersecurity portfolio project focused on designing, assessing and simulating cybersecurity controls within a fictional integrated steel manufacturing environment.

The project explores the security challenges associated with connecting corporate Information Technology (IT) environments with Operational Technology (OT) systems that support industrial manufacturing processes.

It combines industrial network security, Security Operations Centre (SOC) capabilities, threat detection, incident response, cybersecurity risk management and governance frameworks.

The objective is to develop practical knowledge of how cybersecurity principles can be applied to industrial environments while considering operational availability, safety, reliability and business continuity.

**This is an educational simulation and independent portfolio project. It is not affiliated with, endorsed by, or based on confidential information from JSW Steel or any other real manufacturing organisation.**

---

## Project Objectives

The project aims to:

1. Design a documented IT/OT cybersecurity architecture for a fictional steel manufacturing environment.
2. Understand industrial network segmentation, security zones and communication boundaries.
3. Identify, classify and assess critical IT and OT assets.
4. Conduct cybersecurity risk assessments and develop risk treatment plans.
5. Build an isolated virtual industrial cybersecurity laboratory.
6. Implement security monitoring using Wazuh and Suricata.
7. Develop and test simulated cybersecurity threat detection scenarios.
8. Document industrial incident response procedures and investigation workflows.
9. Map security controls to ISO/IEC 27001, ISA/IEC 62443 and NIST Cybersecurity Framework.
10. Develop business continuity, backup and disaster recovery documentation.

---

## Project Scope

The project covers three interconnected cybersecurity domains.

### 1. Industrial and OT Security

- Industrial control system security fundamentals
- IT/OT network architecture
- Purdue-inspired reference architecture
- Industrial network segmentation
- Industrial DMZ and OT Security Gateway
- SCADA, HMI and PLC security considerations
- Secure remote access and vendor access
- Industrial asset visibility and protection

### 2. Security Operations and Threat Detection

- Security Information and Event Management (SIEM)
- Endpoint and network security monitoring
- Wazuh SIEM implementation
- Suricata intrusion detection
- Network traffic analysis using Wireshark
- Detection engineering and alert investigation
- Incident response procedures and reporting

### 3. Governance, Risk and Compliance

- Industrial cybersecurity risk assessment
- Asset classification and criticality
- ISO/IEC 27001:2022 control mapping
- ISA/IEC 62443 security principles
- NIST Cybersecurity Framework 2.0
- Security gap assessment
- Third-party and vendor risk management
- Business continuity and disaster recovery

---

## Technology Stack

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtual laboratory environment |
| Wazuh | Security monitoring and SIEM |
| Suricata | Network intrusion detection |
| Wireshark | Network packet analysis |
| OpenPLC | Simulated industrial control environment |
| Windows | Endpoint monitoring and security testing |
| Ubuntu Linux | Security services and monitoring |
| draw.io | Network architecture and security diagrams |
| Git and GitHub | Project documentation and version control |

Additional tools may be introduced when required by specific project activities.

---

## Security Standards and Frameworks

The project uses the following references:

- NIST SP 800-82 Rev. 3 — Guide to Operational Technology (OT) Security
- ISA/IEC 62443 — Security for Industrial Automation and Control Systems
- ISO/IEC 27001:2022 — Information Security Management Systems
- ISO/IEC 27002:2022 — Information Security Controls
- NIST Cybersecurity Framework 2.0

These references guide the project's architecture, security assessment and control mapping. Their inclusion does not constitute certification or a formal compliance assessment.

---

## Repository Structure

```text
Industrial-Cybersecurity-Steel-Manufacturing/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── 01-Project-Overview/
│
├── 02-Industrial-Network-Architecture/
│
├── 03-Asset-Inventory/
│
├── 04-Risk-Assessment/
│
├── 05-Security-Lab/
│
├── 06-Threat-Detection/
│
├── 07-Incident-Response/
│
├── 08-ISO27001-IEC62443/
│
├── 09-Business-Continuity/
│
└── 10-Final-Report/
```

Each section will contain its own technical documentation, diagrams, assessment records, configurations and supporting evidence as the project progresses.

---

## Project Methodology

The project follows a structured approach:

**Understand → Design → Identify → Assess → Implement → Monitor → Respond → Improve**

1. Establish the fictional industrial environment and project scope.
2. Design the IT/OT architecture and security boundaries.
3. Identify and classify industrial and corporate assets.
4. Assess cybersecurity risks and determine appropriate treatments.
5. Build an isolated virtual laboratory.
6. Implement and validate security monitoring and detection scenarios.
7. Develop incident response and investigation procedures.
8. Map security controls to relevant standards and frameworks.
9. Document business continuity and recovery considerations.
10. Consolidate the findings into a final technical report.

---

## Evidence and Validation

Project claims will be supported by relevant documentation and evidence wherever practical.

Evidence may include:

- Architecture diagrams
- Asset inventory records
- Risk assessment spreadsheets
- Virtual laboratory configurations
- Wazuh alerts and investigation screenshots
- Suricata detection logs
- Network traffic analysis
- Simulated incident reports
- Security control mappings
- Recovery and tabletop exercise records

Project activities will be clearly labelled as **Planned, Implemented, Tested or Not Tested**.

No implementation or test result will be claimed without supporting evidence.

---

## Safety, Ethics and Limitations

This project is conducted exclusively for educational and portfolio purposes.

- All laboratory activities will take place in an isolated virtual environment.
- No testing, scanning or unauthorised access will be performed against real industrial systems.
- No real production PLCs, SCADA systems or manufacturing processes will be accessed or controlled.
- No confidential organisational information, credentials or proprietary configurations will be used.
- Industrial control activities will be simulated using appropriate laboratory tools.
- Safety, availability and operational continuity will remain key considerations in the proposed security designs.

The fictional organisation, architecture, assets, scenarios and assessment findings are created solely for this project.

---

## Project Status

**Current stage:** Project foundation and documentation.

The repository is being developed progressively. Planned activities will only be marked as implemented or tested after the corresponding work has been completed and documented.

---

## Author's Objective

The objective of this project is to develop practical, multidisciplinary knowledge of Industrial Cybersecurity by combining OT security, SOC operations, threat detection, incident response and GRC.

It is intended to demonstrate an understanding of the relationship between cybersecurity, industrial infrastructure and manufacturing operations through structured documentation and hands-on simulation.

---

## References

- [NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [ISA/IEC 62443 Series of Standards](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards)
- [ISO/IEC 27001](https://www.iso.org/standard/27001)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Suricata Documentation](https://docs.suricata.io/)
- [OpenPLC Documentation](https://openplcproject.com/)

---

**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Focus:** IT/OT Security | SOC | Threat Detection | Incident Response | GRC  
**Purpose:** Independent Educational and Professional Portfolio Project