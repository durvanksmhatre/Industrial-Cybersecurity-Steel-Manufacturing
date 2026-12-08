# Industrial IT/OT Asset Register

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Industrial IT/OT Asset Register |
| Classification | Educational / Portfolio Project |
| Version | 1.0 |

## 2. Purpose

This document establishes a structured inventory of representative enterprise IT, industrial OT, network, security and supporting infrastructure assets within the fictional SteelWorks Manufacturing Ltd. environment.

The register identifies each asset's purpose, category, environment, Purdue-inspired level, responsible ownership function, business criticality, CIA requirements and dependencies.

The asset identifiers established in this document will be used consistently throughout the subsequent risk assessment and security documentation.

All assets are fictional or representative. They do not describe verified infrastructure belonging to a real manufacturing organisation.

## 3. Asset Identification Convention

Each asset is assigned a unique identifier using the following format:

`SWM-[CATEGORY]-[NUMBER]`

| Prefix | Asset Category |
|---|---|
| IT | Enterprise Information Technology |
| OT | Operational Technology |
| NET | Network Infrastructure |
| SEC | Cybersecurity |
| INF | Supporting Infrastructure |

Examples:

- `SWM-IT-001`
- `SWM-OT-001`
- `SWM-NET-001`
- `SWM-SEC-001`
- `SWM-INF-001`

## 4. Asset Register

The following register contains representative assets for the fictional steel manufacturing environment.

### 4.1 Enterprise IT Assets

| Asset ID | Asset Name | Description | Environment | Purdue Level | Responsible Function | Criticality |
|---|---|---|---|---|---|---|
| SWM-IT-001 | ERP System | Supports procurement, finance, inventory and enterprise resource planning. | Corporate IT | Level 4 | Enterprise IT | High |
| SWM-IT-002 | Active Directory | Provides centralised identity, authentication and directory services. | Corporate IT | Level 4 | IT Infrastructure | Critical |
| SWM-IT-003 | Corporate Application Server | Hosts internal business applications and services. | Corporate IT | Level 4 | IT Infrastructure | High |
| SWM-IT-004 | Employee Workstations | Provides employee access to approved business applications and services. | Corporate IT | Level 4 | End-User Computing | Medium |
| SWM-IT-005 | Email and Communication System | Supports corporate email and business communication. | Corporate IT | Level 4 | Enterprise IT | High |
| SWM-IT-006 | File Server | Stores and provides access to organisational documents and shared files. | Corporate IT | Level 4 | IT Infrastructure | High |
| SWM-IT-007 | Database Server | Stores structured business application information. | Corporate IT | Level 4 | Database Administration | High |
| SWM-IT-008 | Backup Server | Supports backup and restoration of enterprise systems and information. | Corporate IT | Level 4 | IT Infrastructure | Critical |

### 4.2 Industrial OT Assets

| Asset ID | Asset Name | Description | Environment | Purdue Level | Responsible Function | Criticality |
|---|---|---|---|---|---|---|
| SWM-OT-001 | Manufacturing Operations Management System | Supports production planning, execution and operational coordination. | Industrial OT | Level 3 | Manufacturing Operations | High |
| SWM-OT-002 | Industrial Historian | Collects and stores industrial process and operational data. | Industrial OT | Level 3 | OT Operations | High |
| SWM-OT-003 | SCADA Server | Provides supervisory monitoring and control functions for industrial processes. | Industrial OT | Level 2 | OT Operations | Critical |
| SWM-OT-004 | Human-Machine Interface | Provides operator interaction with industrial control systems. | Industrial OT | Level 2 | Process Operations | Critical |
| SWM-OT-005 | Engineering Workstation | Supports authorised engineering activities and controller configuration. | Industrial OT | Level 2 | OT Engineering | Critical |
| SWM-OT-006 | Programmable Logic Controller | Executes control logic for industrial equipment and processes. | Industrial OT | Level 1 | OT Engineering | Critical |
| SWM-OT-007 | Industrial Sensors | Provide measurements and process information to industrial control systems. | Industrial OT | Level 0 | Instrumentation and Control | High |
| SWM-OT-008 | Industrial Actuators | Perform physical actions based on authorised control signals. | Industrial OT | Level 0 | Instrumentation and Control | Critical |

### 4.3 Network Infrastructure Assets

| Asset ID | Asset Name | Description | Environment | Purdue Level | Responsible Function | Criticality |
|---|---|---|---|---|---|---|
| SWM-NET-001 | Enterprise Network Switch | Provides connectivity for corporate IT systems. | Corporate IT | Level 4 | Network Operations | High |
| SWM-NET-002 | OT Network Switch | Provides network connectivity for industrial OT systems. | Industrial OT | Levels 2–3 | OT Network Engineering | Critical |
| SWM-NET-003 | Industrial DMZ Security Gateway | Enforces controlled communication across the Industrial DMZ security boundary. | Industrial DMZ | Level 3.5 | Network Security | Critical |
| SWM-NET-004 | OT Security Gateway | Enforces authorised communication between designated IT/DMZ and OT network zones. | Industrial OT Boundary | Boundary between Levels 3.5 and 3 | OT Network Security | Critical |
| SWM-NET-005 | Remote Access Jump Server | Provides a controlled access point for authorised remote administration. | Industrial DMZ | Level 3.5 | OT Security | High |
| SWM-NET-006 | Data Transfer Relay | Supports controlled transfer of approved information between network zones. | Industrial DMZ | Level 3.5 | IT/OT Infrastructure | High |

### 4.4 Cybersecurity and Monitoring Assets

| Asset ID | Asset Name | Description | Environment | Purdue Level | Responsible Function | Criticality |
|---|---|---|---|---|---|---|
| SWM-SEC-001 | SIEM Platform | Collects and analyses security events from supported systems and network sources. | Security Monitoring | Centralised / Multiple Levels | SOC | High |
| SWM-SEC-002 | Endpoint Detection and Response Platform | Supports endpoint visibility, threat detection and response. | IT / Supported OT Endpoints | Multiple Levels | SOC | High |
| SWM-SEC-003 | Network Intrusion Detection System | Monitors network traffic for suspicious or potentially malicious activity. | IT / OT Monitoring Zones | Multiple Levels | Network Security | High |
| SWM-SEC-004 | Centralised Log Management | Stores and supports analysis of system and security logs. | Security Monitoring | Multiple Levels | SOC | High |
| SWM-SEC-005 | Vulnerability Management Platform | Supports authorised vulnerability identification and tracking. | Corporate IT / Controlled OT Assessment | Multiple Levels | Vulnerability Management | Medium |

### 4.5 Supporting Infrastructure Assets

| Asset ID | Asset Name | Description | Environment | Purdue Level | Responsible Function | Criticality |
|---|---|---|---|---|---|---|
| SWM-INF-001 | Virtualisation Host | Provides compute resources for supported virtual machines and lab systems. | Supporting Infrastructure | Not Applicable | IT Infrastructure | High |
| SWM-INF-002 | Storage Infrastructure | Provides storage capacity for business and supporting systems. | Supporting Infrastructure | Not Applicable | IT Infrastructure | High |
| SWM-INF-003 | Power Backup Infrastructure | Supports continuity of power for designated critical infrastructure. | Plant / Supporting Infrastructure | Not Applicable | Facilities and Engineering | Critical |
| SWM-INF-004 | Backup Storage | Stores backup copies for recovery and continuity purposes. | Supporting Infrastructure | Not Applicable | IT Infrastructure | Critical |

## 5. Asset Criticality Classification

The following classifications are used throughout the register.

| Classification | Meaning |
|---|---|
| Critical | Disruption could significantly affect manufacturing operations, essential services or safety-related functions. |
| High | Disruption could substantially affect important business or operational activities. |
| Medium | Disruption could affect departmental operations but may have manageable alternatives. |
| Low | Disruption would have limited operational or business impact. |

Criticality is a preliminary conceptual assessment. It is not a measured operational impact rating.

## 6. CIA Requirements

Confidentiality, Integrity and Availability requirements will be assessed for each asset.

| Rating | Meaning |
|---|---|
| High | Strong protection or dependable operation is required. |
| Medium | Protection or availability is important, with some acceptable operational flexibility. |
| Low | Limited confidentiality, integrity or availability requirements apply. |

The following considerations guide CIA assessment:

- **Confidentiality:** Protection against unauthorised disclosure.
- **Integrity:** Protection against unauthorised modification or destruction.
- **Availability:** Ability to provide required services and functions when needed.

For industrial OT systems, process integrity and availability require particular attention. Safety-related functions also require dedicated engineering and safety assessments; a CIA rating alone does not establish safety integrity.

## 7. Asset Ownership Model

Asset ownership is assigned to a responsible organisational function rather than an individual employee.

Representative ownership functions include:

| Ownership Function | Responsibility |
|---|---|
| Enterprise IT | Corporate applications and enterprise services. |
| IT Infrastructure | Servers, identity services, storage and backup. |
| OT Operations | Industrial supervisory systems and operational platforms. |
| OT Engineering | Controllers, engineering workstations and industrial control systems. |
| Network Operations | Enterprise and industrial network infrastructure. |
| Network Security | Security gateways, network segmentation and network security controls. |
| SOC | Security monitoring, event analysis and incident coordination. |
| Facilities and Engineering | Supporting physical infrastructure and power systems. |

## 8. Asset Dependency Relationships

Assets often depend on other systems to provide their intended functions.

The following table identifies representative dependencies.

| Asset ID | Asset | Depends On | Dependency Description |
|---|---|---|---|
| SWM-IT-001 | ERP System | SWM-IT-002, SWM-IT-003, SWM-IT-007 | Requires identity, application and database services. |
| SWM-IT-006 | File Server | SWM-IT-002, SWM-INF-002 | Requires identity services and storage infrastructure. |
| SWM-OT-001 | Manufacturing Operations Management System | SWM-OT-002, SWM-NET-002 | Requires operational data and OT network connectivity. |
| SWM-OT-003 | SCADA Server | SWM-OT-006, SWM-NET-002 | Requires controller communication and OT network connectivity. |
| SWM-OT-004 | Human-Machine Interface | SWM-OT-003, SWM-OT-006 | Requires supervisory and controller communication. |
| SWM-OT-006 | Programmable Logic Controller | SWM-OT-007, SWM-OT-008 | Interacts with sensors and actuators as part of the control process. |
| SWM-NET-005 | Remote Access Jump Server | SWM-NET-003, SWM-NET-004 | Requires approved access pathways and security boundaries. |
| SWM-SEC-001 | SIEM Platform | SWM-SEC-004, Supported Log Sources | Requires accessible and appropriately configured event sources. |
| SWM-INF-001 | Virtualisation Host | SWM-INF-003 | Depends on supporting power infrastructure. |

These dependencies are conceptual relationships and do not establish mandatory implementation or communication paths.

## 9. Asset Inventory Limitations

- The inventory is based on a fictional steel manufacturing environment.
- Asset names and functions are representative rather than verified.
- No real IP addresses, hostnames, credentials or network configurations are documented.
- Asset criticality is preliminary and based on conceptual business impact.
- Asset ownership represents organisational functions rather than confirmed personnel.
- Asset dependencies require further validation in a real environment.
- Safety-related systems require separate specialist assessment.
- The inventory does not constitute a complete or verified production asset discovery exercise.

## 10. Conclusion

The asset register establishes a structured record of representative IT, OT, network, cybersecurity and supporting infrastructure assets within the fictional SteelWorks Manufacturing Ltd. environment.

The assigned asset identifiers, ownership functions, criticality classifications and dependency relationships will support traceability throughout the project.

This register will serve as a key input to the subsequent industrial cybersecurity risk assessment.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Industrial IT/OT Asset Register  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. It does not represent a verified asset inventory or actual infrastructure belonging to any real manufacturing organisation.
