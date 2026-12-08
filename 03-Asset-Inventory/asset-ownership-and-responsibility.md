# Industrial IT/OT Asset Ownership and Responsibility

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Asset Ownership and Responsibility Matrix |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the conceptual ownership and responsibility model for the enterprise IT, industrial OT, network, cybersecurity and supporting infrastructure assets identified in the Industrial IT/OT Asset Register.

Clear accountability helps ensure that assets are appropriately managed, maintained, protected, monitored and recovered.

This document establishes responsibilities for:

- Business asset ownership.
- Technical administration.
- Operational maintenance.
- Cybersecurity oversight.
- Security monitoring.
- Risk management.
- Backup and recovery.
- Asset lifecycle management.

The responsibility model is designed for the fictional SteelWorks Manufacturing Ltd. environment and is intended for educational and portfolio demonstration.

## 3. Ownership and Responsibility Concepts

Different teams may have different responsibilities for the same asset.

The following roles are distinguished.

### 3.1 Asset Owner

The asset owner is the business or operational function accountable for the asset's purpose, business value, criticality and appropriate use.

Responsibilities include:

- Confirming the asset's business purpose.
- Approving appropriate access requirements.
- Confirming business criticality.
- Supporting risk assessments.
- Reviewing significant asset changes.
- Ensuring that appropriate ownership information is maintained.

### 3.2 Technical Custodian

The technical custodian is responsible for the technical administration and maintenance of the asset.

Responsibilities include:

- System configuration and maintenance.
- Applying approved security updates.
- Managing technical access.
- Maintaining technical documentation.
- Supporting backup and restoration.
- Reporting technical issues and vulnerabilities.

### 3.3 Security Team

The security team provides cybersecurity oversight and monitoring.

Responsibilities include:

- Security monitoring and event analysis.
- Vulnerability management coordination.
- Security incident coordination.
- Access review support.
- Security control assessment.
- Risk identification and reporting.

### 3.4 Operational User

Operational users interact with systems to perform their authorised business or manufacturing responsibilities.

Responsibilities include:

- Following approved operating procedures.
- Protecting credentials.
- Reporting suspicious activity.
- Using only authorised systems and access.
- Reporting system abnormalities.

## 4. Organisational Responsibility Model

The fictional organisation uses the following representative functions.

| Function | Primary Responsibility |
|---|---|
| Executive Management | Strategic oversight, resource approval and organisational risk governance. |
| Enterprise IT | Management of corporate applications and IT services. |
| IT Infrastructure | Servers, identity services, storage, backup and virtualisation. |
| OT Operations | Availability and operational use of industrial systems. |
| OT Engineering | Industrial controllers, engineering workstations and control configurations. |
| Network Operations | Enterprise and industrial network administration. |
| Network Security | Network segmentation, security gateways and boundary protection. |
| Security Operations Centre (SOC) | Security monitoring, detection, investigation and incident coordination. |
| Facilities and Engineering | Physical infrastructure, power and supporting facilities. |
| Business Process Owners | Business requirements, process accountability and impact assessment. |

These are conceptual organisational functions rather than confirmed departments or personnel.

## 5. Asset Ownership Matrix

The following matrix assigns representative ownership and technical responsibility to the assets in `asset-register.md`.

### 5.1 Enterprise IT Assets

| Asset ID | Asset Name | Asset Owner | Technical Custodian | Security Oversight |
|---|---|---|---|---|
| SWM-IT-001 | ERP System | Enterprise Business Owner | Enterprise IT | SOC |
| SWM-IT-002 | Active Directory | IT Infrastructure | Identity Administration | SOC |
| SWM-IT-003 | Corporate Application Server | Enterprise IT | IT Infrastructure | SOC |
| SWM-IT-004 | Employee Workstations | Department Managers | End-User Computing | SOC |
| SWM-IT-005 | Email and Communication System | Enterprise IT | Messaging Administration | SOC |
| SWM-IT-006 | File Server | Enterprise IT | IT Infrastructure | SOC |
| SWM-IT-007 | Database Server | Application or Data Owner | Database Administration | SOC |
| SWM-IT-008 | Backup Server | IT Infrastructure | Backup Administration | SOC |

### 5.2 Industrial OT Assets

| Asset ID | Asset Name | Asset Owner | Technical Custodian | Security Oversight |
|---|---|---|---|---|
| SWM-OT-001 | Manufacturing Operations Management System | Manufacturing Operations | OT Applications Team | OT Security / SOC |
| SWM-OT-002 | Industrial Historian | OT Operations | OT Systems Engineering | OT Security / SOC |
| SWM-OT-003 | SCADA Server | OT Operations | OT Systems Engineering | OT Security |
| SWM-OT-004 | Human-Machine Interface | Process Operations | OT Engineering | OT Security |
| SWM-OT-005 | Engineering Workstation | OT Engineering | OT Engineering | OT Security |
| SWM-OT-006 | Programmable Logic Controller | Process Operations | OT Engineering | OT Security |
| SWM-OT-007 | Industrial Sensors | Process Operations | Instrumentation and Control | OT Engineering |
| SWM-OT-008 | Industrial Actuators | Process Operations | Instrumentation and Control | OT Engineering |

### 5.3 Network Infrastructure Assets

| Asset ID | Asset Name | Asset Owner | Technical Custodian | Security Oversight |
|---|---|---|---|---|
| SWM-NET-001 | Enterprise Network Switch | IT Infrastructure | Network Operations | Network Security |
| SWM-NET-002 | OT Network Switch | OT Operations | OT Network Engineering | OT Security |
| SWM-NET-003 | Industrial DMZ Security Gateway | Network Security | Network Operations | Security Architecture |
| SWM-NET-004 | OT Security Gateway | OT Operations | OT Network Security | Security Architecture |
| SWM-NET-005 | Remote Access Jump Server | OT Security | IT/OT Infrastructure | SOC |
| SWM-NET-006 | Data Transfer Relay | IT/OT Infrastructure | Systems Administration | Network Security |

### 5.4 Cybersecurity and Monitoring Assets

| Asset ID | Asset Name | Asset Owner | Technical Custodian | Security Oversight |
|---|---|---|---|---|
| SWM-SEC-001 | SIEM Platform | Security Operations | SIEM Administration | Security Management |
| SWM-SEC-002 | Endpoint Detection and Response Platform | Security Operations | Endpoint Security Administration | Security Management |
| SWM-SEC-003 | Network Intrusion Detection System | Network Security | Network Security Engineering | Security Management |
| SWM-SEC-004 | Centralised Log Management | Security Operations | Log Management Administration | Security Management |
| SWM-SEC-005 | Vulnerability Management Platform | Security Management | Vulnerability Management Team | Security Management |

### 5.5 Supporting Infrastructure Assets

| Asset ID | Asset Name | Asset Owner | Technical Custodian | Security Oversight |
|---|---|---|---|---|
| SWM-INF-001 | Virtualisation Host | IT Infrastructure | Virtualisation Administration | SOC |
| SWM-INF-002 | Storage Infrastructure | IT Infrastructure | Storage Administration | SOC |
| SWM-INF-003 | Power Backup Infrastructure | Facilities and Engineering | Electrical Maintenance | Facilities Management |
| SWM-INF-004 | Backup Storage | IT Infrastructure | Backup Administration | SOC |

## 6. Responsibility Assignment Matrix

The RACI model is used to clarify participation in important asset management and security activities.

- **R — Responsible:** Performs the activity.
- **A — Accountable:** Ultimately answerable for the activity.
- **C — Consulted:** Provides input or specialist advice.
- **I — Informed:** Receives relevant updates.

| Activity | Asset Owner | Technical Custodian | SOC / Security | OT Operations | Management |
|---|---|---|---|---|---|
| Asset identification | A | R | C | C | I |
| Asset classification | A | C | R | C | I |
| Business criticality assessment | A | C | C | R | I |
| Technical configuration | I | A/R | C | C | I |
| Access approval | A | R | C | C | I |
| Security monitoring | I | C | A/R | C | I |
| Vulnerability assessment coordination | A | R | R | C | I |
| Risk assessment | A | C | R | C | I |
| Incident response coordination | I | R | A/R | R | I |
| Backup and recovery | A | R | C | R | I |
| Asset retirement | A | R | C | C | I |
| Risk acceptance | R | C | C | C | A |

**RACI interpretation:** The table is a conceptual responsibility model. Actual assignments should be formally approved and adapted to the organisation's governance structure. Where several teams participate, their specific tasks should be documented in the relevant procedures.

## 7. Asset Lifecycle Responsibilities

Asset ownership should continue throughout the asset lifecycle.

| Lifecycle Stage | Key Responsibility | Expected Activity |
|---|---|---|
| Planning | Asset Owner | Identify business requirements and intended use. |
| Acquisition | Asset Owner / Technical Custodian | Review technical and security requirements. |
| Deployment | Technical Custodian | Apply approved configuration and documentation. |
| Operation | Asset Owner / Technical Custodian | Maintain asset functionality and ownership information. |
| Monitoring | SOC / Security Team | Monitor supported assets for security events. |
| Maintenance | Technical Custodian | Perform approved maintenance and configuration changes. |
| Review | Asset Owner | Reassess criticality, access and business relevance. |
| Retirement | Asset Owner / Technical Custodian | Approve decommissioning and protect or dispose of information appropriately. |

## 8. Security and Governance Responsibilities

### 8.1 Access Management

- Asset owners define business access requirements.
- Technical custodians implement approved access permissions.
- Privileged access should be restricted and appropriately monitored.
- Access should be reviewed when responsibilities change.
- Remote access to OT environments must follow the approved access model.

### 8.2 Vulnerability Management

- Security teams coordinate vulnerability identification and prioritisation.
- Technical custodians assess the relevance and applicability of findings.
- OT Engineering evaluates potential operational and safety impacts before OT remediation.
- Asset owners support remediation prioritisation.
- Approved exceptions should be documented and reviewed.

### 8.3 Security Monitoring

- SOC personnel review security events from supported assets.
- Technical custodians support log integration and troubleshooting.
- OT Operations and Engineering provide process context for relevant alerts.
- Monitoring limitations should be documented.

### 8.4 Incident Response

- SOC coordinates security detection and investigation activities.
- Technical custodians support technical containment and recovery.
- OT Operations assesses potential manufacturing impact.
- OT Engineering evaluates control-system implications.
- Management supports escalation and business decisions.

Actions affecting industrial control systems must be coordinated with authorised OT personnel and applicable safety procedures.

## 9. Ownership Review and Maintenance

Ownership and responsibility information should be reviewed when:

- New assets are introduced.
- Assets are transferred between departments.
- System responsibilities change.
- Technical custodians change.
- Assets are upgraded, replaced or retired.
- Security incidents reveal unclear accountability.
- Organisational responsibilities change.

For this portfolio project, changes to the fictional asset register should be reflected consistently in this document.

## 10. Assumptions and Limitations

- All assets and organisational functions are fictional or representative.
- Named roles represent organisational functions, not real employees.
- The ownership model is conceptual.
- The RACI assignments are illustrative and have not been formally approved by a real organisation.
- Some assets may require multiple technical custodians.
- Actual accountability should be defined through formal organisational governance.
- OT responsibilities must account for process availability and safety.

## 11. Conclusion

Clear asset ownership and responsibility are essential for effective industrial cybersecurity governance.

By identifying asset owners, technical custodians and security oversight functions, this document establishes accountability for the management and protection of representative enterprise IT and industrial OT assets.

The responsibility model will support risk management, security operations, incident response and business continuity activities throughout the project.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Asset Ownership and Responsibility Matrix  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. Its ownership assignments and governance arrangements are illustrative and do not represent the organisational structure of any real manufacturing organisation.
