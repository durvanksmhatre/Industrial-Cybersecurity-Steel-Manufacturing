# Asset Classification and Criticality Assessment

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Asset Classification and Criticality Methodology |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the methodology used to classify and assess the business criticality of representative IT and OT assets identified in the Industrial IT/OT Asset Register.

Asset classification helps establish the importance of systems, devices and infrastructure to business operations and manufacturing activities.

The assessment considers:

- Asset category and operational function.
- Business and manufacturing importance.
- Confidentiality requirements.
- Integrity requirements.
- Availability requirements.
- Operational dependencies.
- Potential consequences of asset disruption or compromise.

The methodology provides a consistent foundation for prioritising assets and identifying cybersecurity risks.

## 3. Asset Classification Categories

Assets are grouped according to their primary technical and operational functions.

| Category | Description | Representative Assets |
|---|---|---|
| IT | Enterprise information technology systems and applications. | ERP, Active Directory, email and file servers. |
| OT | Systems involved in monitoring, controlling or supporting industrial processes. | SCADA, HMI, PLCs and historians. |
| NET | Network connectivity and boundary infrastructure. | Switches, security gateways and jump servers. |
| SEC | Cybersecurity monitoring and protection systems. | SIEM, IDS and EDR platforms. |
| INF | Supporting infrastructure required by IT and OT services. | Virtualisation, storage and power backup. |

An asset is assigned one primary category in the asset register, even when it supports multiple environments.

## 4. Business Criticality Assessment

Business criticality represents the importance of an asset to organisational operations.

Each asset is assigned one of four classifications.

| Classification | Description | General Impact |
|---|---|---|
| Critical | Essential to manufacturing operations, important infrastructure or safety-related functions. | Disruption could cause severe operational consequences. |
| High | Supports important business or operational activities. | Disruption could substantially affect operations. |
| Medium | Supports departmental or supporting activities. | Disruption could cause manageable operational difficulties. |
| Low | Supports activities with limited operational dependency. | Disruption would have relatively limited consequences. |

### 4.1 Criticality Assessment Factors

The assessment considers:

1. Manufacturing impact.
2. Business service dependency.
3. Operational continuity.
4. Availability requirements.
5. Dependency on other systems.
6. Potential financial and productivity consequences.
7. Potential safety or environmental implications.

Safety-related consequences require specialist assessment and must not be determined solely through this cybersecurity classification.

### 4.2 Criticality Assessment Rules

- Critical assets require strong protection and recovery considerations.
- High-criticality assets require appropriate preventive, detective and recovery controls.
- Medium-criticality assets require controls proportionate to their business function.
- Low-criticality assets must still receive baseline security protection.
- Criticality should be reviewed when business functions, system dependencies or operational requirements change.

## 5. Confidentiality, Integrity and Availability Classification

The CIA triad is used to assess the security requirements of each asset.

### 5.1 Confidentiality

Confidentiality concerns protection against unauthorised access or disclosure.

| Rating | Description |
|---|---|
| High | Unauthorised disclosure could expose sensitive business information, privileged credentials, engineering information or security configurations. |
| Medium | Unauthorised disclosure could expose internal operational or business information. |
| Low | The asset contains information with limited confidentiality requirements. |

### 5.2 Integrity

Integrity concerns protection against unauthorised modification, manipulation or destruction.

| Rating | Description |
|---|---|
| High | Unauthorised modification could affect industrial control, important business records, system configurations or operational decisions. |
| Medium | Unauthorised modification could disrupt departmental or supporting activities. |
| Low | Unauthorised modification would have relatively limited consequences. |

### 5.3 Availability

Availability concerns ensuring that systems and services remain accessible when required.

| Rating | Description |
|---|---|
| High | Disruption could affect essential manufacturing operations, critical infrastructure or important business services. |
| Medium | Disruption could affect business or operational activities but may allow limited alternatives. |
| Low | Disruption would have limited operational consequences. |

### 5.4 Special Considerations for Industrial OT

Industrial environments have different operational requirements from conventional enterprise IT environments.

The assessment therefore gives particular attention to:

- Availability of industrial control systems.
- Integrity of controller logic and process information.
- Reliability of supervisory monitoring.
- Availability of engineering and operational services.
- Dependencies between controllers, sensors and actuators.
- Potential effects of disruption on manufacturing continuity.

Confidentiality remains important, particularly for engineering documentation, privileged access and sensitive operational information.

A CIA classification does not replace functional safety engineering, safety integrity assessments or operational hazard analysis.

## 6. Asset Classification Assessment Method

The following process is used to assess each asset.

**Step 1 — Identify the Asset**

Use the unique asset ID and asset name from `asset-register.md`.

**Step 2 — Understand Its Function**

Identify the business process, manufacturing activity or technical service supported by the asset.

**Step 3 — Identify Dependencies**

Determine which systems, services or infrastructure components depend on the asset and which components the asset itself requires.

**Step 4 — Assess Business Criticality**

Evaluate the consequences of asset disruption or compromise.

**Step 5 — Assess Confidentiality**

Determine the sensitivity of information handled or stored by the asset.

**Step 6 — Assess Integrity**

Evaluate the consequences of unauthorised modification or manipulation.

**Step 7 — Assess Availability**

Determine the operational importance of maintaining the asset's availability.

**Step 8 — Record and Review**

Document the assessment and review its consistency against the asset's function and dependencies.

## 7. Assessment Register

The following table provides the CIA and business criticality assessments for the representative assets documented in `asset-register.md`.

### 7.1 Enterprise IT Assets

| Asset ID | Asset Name | Criticality | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| SWM-IT-001 | ERP System | High | High | High | High |
| SWM-IT-002 | Active Directory | Critical | High | High | High |
| SWM-IT-003 | Corporate Application Server | High | Medium | High | High |
| SWM-IT-004 | Employee Workstations | Medium | Medium | Medium | Medium |
| SWM-IT-005 | Email and Communication System | High | High | Medium | High |
| SWM-IT-006 | File Server | High | High | High | High |
| SWM-IT-007 | Database Server | High | High | High | High |
| SWM-IT-008 | Backup Server | Critical | High | High | High |

### 7.2 Industrial OT Assets

| Asset ID | Asset Name | Criticality | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| SWM-OT-001 | Manufacturing Operations Management System | High | Medium | High | High |
| SWM-OT-002 | Industrial Historian | High | Medium | High | High |
| SWM-OT-003 | SCADA Server | Critical | Medium | High | High |
| SWM-OT-004 | Human-Machine Interface | Critical | Low | High | High |
| SWM-OT-005 | Engineering Workstation | Critical | High | High | High |
| SWM-OT-006 | Programmable Logic Controller | Critical | Low | High | High |
| SWM-OT-007 | Industrial Sensors | High | Low | High | High |
| SWM-OT-008 | Industrial Actuators | Critical | Low | High | High |

### 7.3 Network Infrastructure Assets

| Asset ID | Asset Name | Criticality | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| SWM-NET-001 | Enterprise Network Switch | High | Low | High | High |
| SWM-NET-002 | OT Network Switch | Critical | Low | High | High |
| SWM-NET-003 | Industrial DMZ Security Gateway | Critical | High | High | High |
| SWM-NET-004 | OT Security Gateway | Critical | High | High | High |
| SWM-NET-005 | Remote Access Jump Server | High | High | High | High |
| SWM-NET-006 | Data Transfer Relay | High | Medium | High | High |

### 7.4 Cybersecurity and Monitoring Assets

| Asset ID | Asset Name | Criticality | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| SWM-SEC-001 | SIEM Platform | High | High | High | High |
| SWM-SEC-002 | Endpoint Detection and Response Platform | High | Medium | High | High |
| SWM-SEC-003 | Network Intrusion Detection System | High | Medium | High | High |
| SWM-SEC-004 | Centralised Log Management | High | High | High | High |
| SWM-SEC-005 | Vulnerability Management Platform | Medium | High | High | Medium |

### 7.5 Supporting Infrastructure Assets

| Asset ID | Asset Name | Criticality | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| SWM-INF-001 | Virtualisation Host | High | High | High | High |
| SWM-INF-002 | Storage Infrastructure | High | High | High | High |
| SWM-INF-003 | Power Backup Infrastructure | Critical | Low | High | High |
| SWM-INF-004 | Backup Storage | Critical | High | High | High |

## 8. Assessment Interpretation

The ratings in this document are preliminary, qualitative assessments based on the fictional organisation's conceptual architecture.

They are not derived from a real business impact analysis, operational measurements, safety assessment or verified production requirements.

Some assets may have different CIA requirements depending on deployment, information handled, redundancy, architecture and business context.

For example:

- A PLC may have relatively low confidentiality requirements but very high integrity and availability requirements.
- An engineering workstation may have high confidentiality and integrity requirements because of its access to engineering tools and controller configurations.
- A backup server may require high confidentiality and integrity because backup data can contain sensitive information and is essential for recovery.
- A SIEM platform may require high integrity to preserve the reliability of security monitoring and investigation records.

## 9. Relationship with Risk Assessment

The asset classification and criticality assessment will support the risk assessment process.

The assessment results will help determine:

- Which assets require priority risk analysis.
- Which threats could have the greatest business consequences.
- Which assets require stronger access controls.
- Which systems need enhanced monitoring.
- Which assets require resilient backup and recovery arrangements.
- Which security controls should receive priority.

Business criticality and CIA ratings are related but distinct. They must not be treated as interchangeable measurements.

## 10. Review and Maintenance

In a real organisation, asset classification should be reviewed when:

- New assets are introduced.
- Existing systems are replaced or upgraded.
- Manufacturing processes change.
- Asset dependencies change.
- Security incidents reveal previously unidentified impacts.
- Business continuity requirements change.
- New operational or regulatory requirements apply.

For this educational project, changes to the fictional architecture or asset register should be reflected consistently in the assessment documentation.

## 11. Conclusion

A consistent asset classification methodology helps organisations understand the operational importance and security requirements of their IT and OT environments.

By assessing business criticality and confidentiality, integrity and availability requirements, this document establishes a structured basis for prioritising cybersecurity risks and selecting proportionate security controls.

The assessment will be used as an input to the project's industrial cybersecurity risk assessment.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Asset Classification and Criticality Assessment  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. Its assessments are conceptual and do not represent verified classifications or impact ratings for any real manufacturing organisation.
