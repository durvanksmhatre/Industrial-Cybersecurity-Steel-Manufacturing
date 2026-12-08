# Industrial IT/OT Asset Inventory Summary

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Asset Inventory Summary |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Executive Overview

This document provides a consolidated overview of the representative enterprise IT, industrial OT, network infrastructure, cybersecurity and supporting infrastructure assets identified within the fictional SteelWorks Manufacturing Ltd. environment.

The inventory establishes a structured understanding of the systems and components that support enterprise services and industrial manufacturing operations.

The assessment includes:

- Asset identification and categorisation.
- Business criticality classification.
- Confidentiality, Integrity and Availability (CIA) requirements.
- Asset ownership and technical responsibility.
- Inter-asset dependency relationships.
- Preliminary cybersecurity and operational considerations.

The inventory contains **31 representative assets** across five asset categories.

All assets and assessments are fictional and intended for educational cybersecurity portfolio demonstration.

## 3. Asset Inventory Overview

The following table summarises the asset distribution.

| Asset Category | Number of Assets | Description |
|---|---:|---|
| Enterprise IT | 8 | Business applications, identity services, workstations and enterprise infrastructure. |
| Industrial OT | 8 | Manufacturing operations, supervisory control and industrial process components. |
| Network Infrastructure | 6 | Network connectivity, security gateways and controlled remote access infrastructure. |
| Cybersecurity and Monitoring | 5 | SIEM, EDR, IDS, log management and vulnerability management systems. |
| Supporting Infrastructure | 4 | Virtualisation, storage, power backup and backup storage. |
| **Total** | **31** | **Representative IT/OT assets.** |

### 3.1 Asset Distribution

<escape>```text
Enterprise IT                  8
Industrial OT                  8
Network Infrastructure         6
Cybersecurity and Monitoring   5
Supporting Infrastructure      4
                               --
Total                         31
```</escape>

The inventory gives equal representation to enterprise IT and industrial OT while also documenting the infrastructure and security capabilities that support them.

## 4. Business Criticality Summary

Each asset has been assigned a preliminary business criticality classification.

| Criticality | Number of Assets | Description |
|---|---:|---|
| Critical | 12 | Assets whose disruption could have severe operational or business consequences. |
| High | 17 | Assets supporting important business or manufacturing activities. |
| Medium | 2 | Assets whose disruption could affect operations but may have manageable alternatives. |
| Low | 0 | No assets currently assigned this classification. |
| **Total** | **31** | **All inventoried assets classified.** |

### 4.1 Critical Assets

The following assets have been assigned Critical business criticality:

| Asset ID | Asset Name | Primary Importance |
|---|---|---|
| SWM-IT-002 | Active Directory | Supports enterprise identity and authentication services. |
| SWM-IT-008 | Backup Server | Supports enterprise recovery capabilities. |
| SWM-OT-003 | SCADA Server | Supports industrial supervisory monitoring and control. |
| SWM-OT-004 | Human-Machine Interface | Supports operator interaction with industrial systems. |
| SWM-OT-005 | Engineering Workstation | Supports authorised engineering and controller configuration activities. |
| SWM-OT-006 | Programmable Logic Controller | Executes industrial control logic. |
| SWM-OT-008 | Industrial Actuators | Perform physical actions within industrial processes. |
| SWM-NET-002 | OT Network Switch | Supports industrial network connectivity. |
| SWM-NET-003 | Industrial DMZ Security Gateway | Enforces security controls at the Industrial DMZ boundary. |
| SWM-NET-004 | OT Security Gateway | Enforces controlled communication across designated IT/OT boundaries. |
| SWM-INF-003 | Power Backup Infrastructure | Supports power continuity for designated infrastructure. |
| SWM-INF-004 | Backup Storage | Retains data required for recovery. |

These assets should receive particular attention during subsequent risk assessment and security control planning.

Criticality represents preliminary business importance, not an assertion that every listed asset has the same operational impact or recovery requirement.

## 5. CIA Assessment Overview

The asset classification document assigns confidentiality, integrity and availability ratings to all 31 assets.

The assessment follows three principles:

### Confidentiality

Protect sensitive business information, privileged credentials, engineering documentation and security configurations against unauthorised disclosure.

### Integrity

Protect industrial control logic, system configurations, business records and operational information against unauthorised modification.

### Availability

Maintain the availability of important enterprise services, industrial control systems, supporting infrastructure and recovery capabilities.

### 5.1 Industrial OT Considerations

The OT assets require particular attention to integrity and availability.

For example:

- PLC integrity is important because unauthorised changes could affect industrial control behaviour.
- SCADA availability supports supervisory visibility and operational activities.
- HMI availability supports operator interaction.
- Engineering workstation integrity helps protect authorised engineering activities.
- Sensor and actuator reliability supports the physical process.

Safety-related functions require separate specialist engineering assessment. CIA ratings alone do not establish safety integrity.

## 6. Asset Ownership Overview

The inventory uses functional ownership rather than assigning assets to individual employees.

The principal ownership and responsibility functions include:

| Function | Responsibility |
|---|---|
| Enterprise IT | Corporate applications and enterprise services. |
| IT Infrastructure | Identity, servers, storage, virtualisation and backup. |
| OT Operations | Industrial operational systems and manufacturing availability. |
| OT Engineering | Controllers, engineering workstations and industrial control configurations. |
| Network Operations | Enterprise and industrial network infrastructure. |
| Network Security | Security gateways, segmentation and network protection. |
| SOC | Security monitoring, detection and incident coordination. |
| Facilities and Engineering | Power and supporting physical infrastructure. |
| Business Process Owners | Business requirements, criticality and operational impact. |

Detailed ownership assignments are maintained in `asset-ownership-and-responsibility.md`.

## 7. Important Asset Dependencies

The inventory identifies several important dependencies.

| Dependency Area | Related Assets | Importance |
|---|---|---|
| Enterprise Identity | SWM-IT-002 | Supports authentication and access to multiple enterprise services. |
| Enterprise Applications | SWM-IT-001, SWM-IT-003, SWM-IT-007 | Supports business applications and information processing. |
| OT Network Connectivity | SWM-NET-002 | Supports communication between designated industrial systems. |
| Industrial Supervisory Control | SWM-OT-003, SWM-OT-004, SWM-OT-006 | Supports monitoring and control activities. |
| Remote Access | SWM-NET-003, SWM-NET-004, SWM-NET-005 | Provides controlled access pathways for authorised administration. |
| Security Monitoring | SWM-SEC-001, SWM-SEC-004 | Supports centralised security event collection and analysis. |
| Backup and Recovery | SWM-IT-008, SWM-INF-004 | Supports recovery of protected information and services. |
| Supporting Infrastructure | SWM-INF-001, SWM-INF-002, SWM-INF-003 | Provides compute, storage and power support. |

A failure or compromise affecting a dependency may have consequences beyond the directly affected asset.

Detailed relationships are documented in `asset-dependency-matrix.md`.

## 8. Key Cybersecurity Observations

The asset inventory highlights several areas requiring attention in subsequent project stages.

### 8.1 Identity and Privileged Access

Enterprise identity services and privileged administrative access are important security considerations.

Relevant assets:

- SWM-IT-002
- SWM-OT-005
- SWM-NET-005

### 8.2 Industrial Network Protection

Industrial network infrastructure and security boundaries are important for maintaining controlled IT/OT communication.

Relevant assets:

- SWM-NET-002
- SWM-NET-003
- SWM-NET-004
- SWM-NET-006

### 8.3 Industrial Control System Protection

Industrial supervisory and control assets require careful access management, configuration protection and operational monitoring.

Relevant assets:

- SWM-OT-003
- SWM-OT-004
- SWM-OT-005
- SWM-OT-006

### 8.4 Security Monitoring

Effective detection depends on appropriate event collection, network visibility and monitoring availability.

Relevant assets:

- SWM-SEC-001
- SWM-SEC-002
- SWM-SEC-003
- SWM-SEC-004

### 8.5 Backup and Recovery

Backup infrastructure must be protected against unauthorised access, modification and disruption.

Relevant assets:

- SWM-IT-008
- SWM-INF-004

These observations identify areas for further assessment. They are not confirmed vulnerabilities or findings from a real security audit.

## 9. Asset Inventory Documentation

The following documents form the complete asset inventory section.

| Document | Purpose |
|---|---|
| [Asset Register](asset-register.md) | Records the 31 representative assets and their identifiers, functions and ownership categories. |
| [Asset Classification and Criticality](asset-classification-and-criticality.md) | Defines the classification methodology and CIA and criticality assessments. |
| [Asset Dependency Matrix](asset-dependency-matrix.md) | Documents relationships and dependencies between representative assets. |
| [Asset Ownership and Responsibility](asset-ownership-and-responsibility.md) | Defines asset ownership, technical custodianship and RACI responsibilities. |
| [Asset Inventory Summary](asset-inventory-summary.md) | Consolidates the asset inventory findings and key observations. |

## 10. Relationship with Subsequent Project Activities

The asset inventory provides the foundation for the next project activities.

| Project Section | How the Inventory Will Be Used |
|---|---|
| Risk Assessment | Identify threats, vulnerabilities, impacts and risk priorities for inventoried assets. |
| Security Lab | Select representative systems and technologies for controlled simulation. |
| Threat Detection | Identify relevant monitoring sources and detection opportunities. |
| Incident Response | Support asset impact analysis and incident prioritisation. |
| ISO 27001 / IEC 62443 | Support asset-related security governance and control considerations. |
| Business Continuity | Identify important services, dependencies and recovery priorities. |

## 11. Assumptions and Limitations

- The organisation and all assets are fictional or representative.
- The inventory is based on the conceptual architecture developed for this project.
- No real production asset discovery or scanning has been performed.
- Business criticality and CIA ratings are preliminary qualitative assessments.
- Ownership assignments represent organisational functions.
- Dependency relationships require validation in an actual operational environment.
- The inventory is not a verified record of a real manufacturing organisation.

## 12. Conclusion

The industrial asset inventory establishes a structured understanding of the fictional organisation's enterprise IT, industrial OT, network, cybersecurity and supporting infrastructure.

The 31 representative assets have been identified, categorised and assessed using business criticality, CIA requirements, ownership and dependency considerations.

This inventory provides a foundation for the next major project activity: **Industrial Cybersecurity Risk Assessment**.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Asset Inventory Summary  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. All asset information and assessments are conceptual and do not represent verified infrastructure or security findings from any real manufacturing organisation.
