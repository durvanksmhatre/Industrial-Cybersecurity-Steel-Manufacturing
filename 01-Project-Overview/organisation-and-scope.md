# Organisation Profile and Project Scope

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Organisation Profile and Project Scope |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Author | Durvank Shashank Mhartre |
| Version | 1.0 |
| Status | Initial Draft |
| Classification | Public Portfolio Documentation |

---

## 2. Organisation Overview

### 2.1 Fictional Organisation

**SteelWorks Manufacturing Ltd.** is a fictional integrated steel manufacturing organisation created for this educational industrial cybersecurity project.

The organisation represents a generic steel manufacturing environment in which business IT systems, industrial control systems, operational technology, engineering workstations and manufacturing processes work together to support production.

The fictional environment is designed to demonstrate how cybersecurity risks can affect manufacturing operations, business continuity, production availability, safety and information confidentiality.

This organisation does not represent the actual infrastructure, security architecture, network configuration or operational practices of any real steel manufacturer.

### 2.2 Business Activities

For this project, SteelWorks Manufacturing Ltd. is assumed to perform the following activities:

- Raw material handling and preparation.
- Iron production.
- Steel production.
- Continuous casting.
- Rolling and finishing.
- Product quality inspection.
- Warehousing and dispatch.
- Production planning and operational management.

The organisation depends on the availability and reliability of its industrial systems to maintain manufacturing operations.

### 2.3 Organisational Objectives

The fictional organisation has the following business objectives:

1. Maintain continuous and reliable manufacturing operations.
2. Protect industrial control systems and critical operational assets.
3. Prevent unauthorised access to corporate and industrial networks.
4. Protect business, engineering and operational information.
5. Maintain production visibility and operational monitoring.
6. Improve incident detection and response capabilities.
7. Reduce cybersecurity risks affecting manufacturing operations.
8. Maintain business continuity and recovery capabilities.

---

## 3. Manufacturing Process Overview

The project uses a generic integrated steel manufacturing process model.

The following stages represent the simplified manufacturing environment used throughout this portfolio.

| Stage | Process | Description |
|---|---|---|
| 1 | Raw Material Handling | Receiving, storage and preparation of raw materials. |
| 2 | Iron Making | Production of molten iron using the selected manufacturing process. |
| 3 | Steel Making | Processing molten iron and other materials to produce steel. |
| 4 | Continuous Casting | Converting molten steel into semi-finished products. |
| 5 | Rolling and Finishing | Shaping steel into the required dimensions and product forms. |
| 6 | Quality Control | Inspecting and verifying product quality. |
| 7 | Warehouse and Dispatch | Storing finished products and managing distribution. |

**Important:** This is a simplified educational process model. Actual steel manufacturing routes, equipment and process configurations vary between facilities.

---

## 4. Organisational Functions and Departments

The fictional organisation contains several business and operational functions.

| Department / Function | Primary Responsibilities |
|---|---|
| Corporate IT | Enterprise systems, user accounts, servers and IT infrastructure. |
| Information Security | Cybersecurity governance, monitoring and risk management. |
| Plant Operations | Manufacturing activities and production supervision. |
| OT Engineering | Industrial controllers, engineering workstations and control-system maintenance. |
| Maintenance | Equipment maintenance and operational reliability. |
| Quality Assurance | Product inspection and quality management. |
| Supply Chain | Procurement, supplier coordination and material management. |
| Human Resources | Employee records and workforce administration. |
| Finance and Administration | Financial operations and business administration. |
| Business Continuity | Recovery planning and operational resilience. |

These functions are representative roles for the fictional organisation and are not intended to reproduce the organisational structure of a real company.

---

## 5. Information Technology (IT) Environment

Corporate IT supports business operations, enterprise applications, communication and information management.

The project considers the following representative IT assets:

| IT Asset | Purpose |
|---|---|
| ERP System | Enterprise resource planning and business operations. |
| Active Directory | Centralised identity and access management. |
| Windows Servers | Hosting business applications and infrastructure services. |
| Linux Servers | Hosting selected applications and supporting services. |
| Database Servers | Storing business and operational information. |
| Backup Infrastructure | Protecting and recovering business data. |
| Email Services | Internal and external business communication. |
| SIEM Platform | Centralised security monitoring and event analysis. |
| Endpoint Detection and Response (EDR) | Monitoring and detecting endpoint threats. |
| Network Infrastructure | Supporting corporate connectivity and communication. |

The IT environment is considered an important dependency for business operations and selected industrial support activities.

---

## 6. Operational Technology (OT) Environment

Operational Technology supports the monitoring and control of physical industrial processes.

The project considers the following representative OT assets:

| OT Asset | Purpose |
|---|---|
| PLC | Executes control logic for industrial equipment and processes. |
| SCADA System | Provides supervisory monitoring and control. |
| HMI | Allows operators to interact with industrial processes. |
| Engineering Workstation | Supports engineering activities and controller configuration. |
| Industrial Historian | Stores historical process and operational data. |
| Industrial Sensors | Measure process conditions such as temperature, pressure and level. |
| Actuators | Perform physical actions based on control signals. |
| Industrial Switches | Support communication between industrial systems. |
| OT Security Gateway | Provides a controlled boundary for approved IT/OT communications. |
| Industrial Monitoring System | Supports visibility into industrial network activity. |

These assets are representative components used to explain industrial cybersecurity concepts. Their actual deployment and configuration will depend on the simulated architecture developed later.

---

## 7. IT/OT Dependencies

Modern manufacturing environments may require controlled communication between business IT and industrial OT systems.

For this project, the following dependencies are considered:

| Dependency | Business / Operational Purpose | Security Consideration |
|---|---|---|
| ERP and Production Systems | Production planning and reporting. | Restrict access and protect business information. |
| Historian and Reporting Systems | Sharing approved operational data. | Control data flows across network boundaries. |
| Identity Services | Managing authorised users. | Apply least privilege and protect privileged accounts. |
| Engineering Workstations | Maintaining industrial control systems. | Restrict access and monitor engineering activities. |
| Remote Vendor Access | Supporting approved maintenance activities. | Require controlled access, authentication and logging. |
| Backup Infrastructure | Supporting data and system recovery. | Protect backups from unauthorised access and ransomware. |
| SIEM and Monitoring | Supporting security visibility and incident investigation. | Collect appropriate logs without disrupting operations. |

Communication between IT and OT must be based on operational requirements, approved pathways and appropriate security controls.

Direct, unrestricted communication between corporate IT and industrial control networks is not assumed or permitted in the proposed security design.

---

## 8. Project Scope

### 8.1 In-Scope Areas

The project will cover the following areas:

**A. Industrial Network Architecture**
- Development of a conceptual IT/OT network architecture.
- Purdue-inspired industrial network segmentation.
- Industrial DMZ design.
- Controlled IT/OT communication.
- OT Security Gateway placement.
- Remote access security considerations.

**B. Asset Management**
- Identification of representative IT and OT assets.
- Asset categorisation and classification.
- Business and operational criticality.
- Asset ownership and dependencies.
- Security requirements for critical assets.

**C. Cybersecurity Risk Assessment**
- Identification of potential threats.
- Identification of vulnerabilities and weaknesses.
- Likelihood and impact assessment.
- Inherent risk evaluation.
- Risk treatment recommendations.
- Residual risk evaluation.

**D. Security Lab**
- Isolated virtual cybersecurity laboratory.
- Windows and Linux virtual machines.
- Wazuh security monitoring.
- Suricata network intrusion detection.
- Wireshark traffic analysis.
- OpenPLC or other suitable industrial simulation tools.

**E. Threat Detection and Monitoring**
- Security event collection.
- Endpoint monitoring.
- Network traffic analysis.
- Detection rule development.
- Alert investigation.
- Detection validation using safe simulated activity.

**F. Incident Response**
- Industrial cybersecurity incident scenarios.
- Incident identification and classification.
- Containment considerations.
- Investigation and evidence handling.
- Recovery and post-incident review.

**G. Governance, Risk and Compliance**
- ISO/IEC 27001:2022 control mapping.
- ISA/IEC 62443 reference mapping.
- NIST Cybersecurity Framework 2.0 alignment.
- Security policy development.
- Risk and control documentation.
- Evidence-based gap analysis.

**H. Business Continuity**
- Identification of critical business and operational dependencies.
- Backup and recovery considerations.
- Business continuity scenarios.
- Disaster recovery recommendations.
- Recovery objectives and prioritisation.

---

## 9. Out-of-Scope Areas

The following activities are explicitly excluded:

1. Testing, scanning or attacking real industrial networks.
2. Accessing actual JSW Steel or any other manufacturer's internal infrastructure.
3. Connecting the project laboratory to live production control systems.
4. Modifying real PLC logic or industrial equipment configurations.
5. Performing penetration testing against real manufacturing facilities.
6. Conducting physical security testing at industrial facilities.
7. Obtaining confidential organisational information.
8. Claiming formal ISO/IEC 27001 certification or compliance.
9. Claiming an official ISA/IEC 62443 assessment or certification.
10. Claiming that a real industrial facility has been audited or secured.

All technical experiments will remain within the isolated educational laboratory.

---

## 10. Project Environment Boundaries

The project will use three conceptual environments.

### 10.1 Corporate IT Environment

Represents enterprise infrastructure, business applications, identity services, endpoints and centralised security monitoring.

### 10.2 Industrial OT Environment

Represents industrial control systems, engineering workstations, supervisory systems and simulated manufacturing processes.

### 10.3 Security Laboratory Environment

Represents the isolated virtual environment used to conduct controlled experiments, collect evidence and validate cybersecurity detection capabilities.

The laboratory is not a production environment and must not be treated as a substitute for testing in an authorised industrial test facility.

---

## 11. Key Security Priorities

The project will prioritise the following security objectives:

| Priority | Security Objective | Reason |
|---|---|---|
| 1 | Availability | Manufacturing operations depend on reliable industrial systems. |
| 2 | Integrity | Unauthorised changes to control logic or process data may affect operations. |
| 3 | Confidentiality | Business, employee and engineering information must be protected. |
| 4 | Safety | Cybersecurity decisions must consider potential physical and operational consequences. |
| 5 | Resilience | The organisation must be able to respond to incidents and recover operations. |

The relative importance of these objectives will depend on the asset and its operational context. In industrial environments, availability and safety require particular consideration.

---

## 12. Assumptions and Limitations

The project uses the following assumptions:

- SteelWorks Manufacturing Ltd. is entirely fictional.
- The manufacturing process is a simplified educational representation.
- All IT and OT assets are representative rather than actual plant assets.
- Network architecture and communication paths are conceptual until implemented in the laboratory.
- Threat scenarios are educational scenarios, not claims of real incidents.
- Risk ratings are project-defined estimates and must be supported by documented reasoning.
- Security controls will be evaluated through documentation and laboratory evidence where practical.
- Not every industrial security control can be fully implemented or validated in a virtual environment.

---

## 13. Expected Outcome

This project aims to produce a practical and documented industrial cybersecurity portfolio demonstrating the relationship between manufacturing operations, IT/OT architecture, cybersecurity risk management, threat detection, incident response and governance.

The final deliverables will include:

- Documented organisational profile and project scope.
- Conceptual industrial network architecture.
- IT/OT asset inventory.
- Cybersecurity risk assessment.
- Isolated virtual security laboratory.
- Threat detection use cases and validation evidence.
- Industrial incident response procedures.
- Security framework and control mapping.
- Business continuity and recovery recommendations.
- Final technical and management report.

The project will distinguish between proposed designs, implemented configurations, tested capabilities and documented recommendations.

---

## 14. Document Review and Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 06 December 2026 | Initial document creation. | Durvank Shashank Mhatre |

---

**End of Document**
