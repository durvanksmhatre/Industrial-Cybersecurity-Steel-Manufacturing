# Industrial IT/OT Asset Dependency Matrix

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Industrial IT/OT Asset Dependency Matrix |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document identifies and records conceptual dependencies between representative enterprise IT, industrial OT, network infrastructure, cybersecurity and supporting infrastructure assets within the fictional SteelWorks Manufacturing Ltd. environment.

Asset dependency analysis helps establish how systems interact, which services support critical operations and how an incident affecting one asset could influence other assets or business processes.

The matrix provides supporting information for:

- Business impact analysis.
- Industrial cybersecurity risk assessment.
- Attack path and exposure analysis.
- Incident response planning.
- Business continuity and recovery planning.
- Security architecture and control selection.

All dependencies documented here are conceptual and intended for educational portfolio demonstration.

## 3. Dependency Concepts

An asset dependency exists when one system requires another asset, service or infrastructure component to perform its intended function.

The following dependency categories are considered.

| Dependency Type | Description | Example |
|---|---|---|
| Authentication | A system requires an identity or authentication service. | ERP depends on Active Directory. |
| Application | A system requires another application or software service. | ERP depends on an application server. |
| Database | A system requires access to a database. | ERP depends on a database server. |
| Network | A system requires network connectivity. | SCADA depends on OT network infrastructure. |
| Process Control | A system exchanges process information or control signals with another component. | HMI communicates with a PLC. |
| Data | A system requires information collected or produced by another asset. | Operations management uses historian data. |
| Infrastructure | A system requires supporting physical or virtual infrastructure. | Virtual machines depend on a virtualisation host. |
| Security Monitoring | A system provides information to security monitoring infrastructure. | Supported endpoints forward events to a SIEM. |
| Recovery | A system depends on backup or recovery services. | Business servers depend on backup infrastructure for restoration. |

## 4. Dependency Relationship Model

The following conceptual relationship illustrates how business and industrial systems may depend on one another.

```text
Enterprise Business Operations
             |
             v
        ERP System
             |
     +-------+-------+
     |               |
     v               v
Identity Services  Database Server
     |
     v
Corporate IT Infrastructure
     |
     v
Industrial DMZ
     |
     v
Controlled IT/OT Communication
     |
     v
Manufacturing Operations
     |
     v
      SCADA
     |
     v
      HMI
     |
     v
      PLC
     |
     v
Sensors and Actuators
     |
     v
Industrial Process
```

This is a simplified conceptual dependency illustration, not a detailed network communication diagram. Actual dependencies depend on system design and operational requirements.

## 5. Asset Dependency Matrix

The following matrix identifies representative dependency relationships using the asset IDs defined in `asset-register.md`.

| Asset ID | Asset Name | Depends On | Dependency Type | Operational Purpose |
|---|---|---|---|---|
| SWM-IT-001 | ERP System | SWM-IT-002, SWM-IT-003, SWM-IT-007 | Authentication, Application, Database | Supports enterprise business operations. |
| SWM-IT-003 | Corporate Application Server | SWM-IT-002, SWM-IT-007, SWM-INF-001 | Authentication, Database, Infrastructure | Hosts business applications and supporting services. |
| SWM-IT-004 | Employee Workstations | SWM-IT-002, SWM-NET-001 | Authentication, Network | Provides employee access to authorised business systems. |
| SWM-IT-005 | Email and Communication System | SWM-IT-002, SWM-IT-003, SWM-NET-001 | Authentication, Application, Network | Supports corporate communication. |
| SWM-IT-006 | File Server | SWM-IT-002, SWM-INF-002 | Authentication, Infrastructure | Provides shared organisational storage. |
| SWM-IT-007 | Database Server | SWM-INF-001, SWM-INF-002 | Infrastructure, Storage | Provides database services to supported applications. |
| SWM-IT-008 | Backup Server | SWM-INF-001, SWM-INF-002, SWM-INF-004 | Infrastructure, Storage, Recovery | Supports enterprise backup and restoration. |
| SWM-OT-001 | Manufacturing Operations Management System | SWM-OT-002, SWM-NET-002 | Data, Network | Supports manufacturing operations coordination. |
| SWM-OT-002 | Industrial Historian | SWM-OT-003, SWM-NET-002 | Data, Network | Collects and stores industrial process information. |
| SWM-OT-003 | SCADA Server | SWM-OT-006, SWM-NET-002 | Process Control, Network | Supports supervisory monitoring and control. |
| SWM-OT-004 | Human-Machine Interface | SWM-OT-003, SWM-OT-006, SWM-NET-002 | Application, Process Control, Network | Provides operator interaction with industrial systems. |
| SWM-OT-005 | Engineering Workstation | SWM-OT-006, SWM-NET-002 | Engineering, Network | Supports authorised controller engineering activities. |
| SWM-OT-006 | Programmable Logic Controller | SWM-OT-007, SWM-OT-008 | Process Control | Interacts with industrial sensors and actuators. |
| SWM-OT-007 | Industrial Sensors | SWM-OT-006 | Process Data | Provide measurements to industrial control systems. |
| SWM-OT-008 | Industrial Actuators | SWM-OT-006 | Control Output | Execute physical actions based on control signals. |
| SWM-NET-005 | Remote Access Jump Server | SWM-NET-003, SWM-NET-004 | Network, Security Boundary | Supports approved remote access to designated systems. |
| SWM-NET-006 | Data Transfer Relay | SWM-NET-003, SWM-NET-004 | Data Transfer, Network | Supports controlled exchange of approved information. |
| SWM-SEC-001 | SIEM Platform | SWM-SEC-004, Supported Log Sources | Security Monitoring, Data | Analyses collected security events. |
| SWM-SEC-002 | Endpoint Detection and Response Platform | Supported Endpoints, SWM-NET-001 | Security Monitoring, Network | Supports endpoint visibility and threat detection. |
| SWM-SEC-003 | Network Intrusion Detection System | SWM-NET-001, SWM-NET-002 | Network Monitoring | Monitors supported network traffic. |
| SWM-SEC-004 | Centralised Log Management | Supported Log Sources, SWM-INF-002 | Data, Storage | Stores system and security logs. |
| SWM-SEC-005 | Vulnerability Management Platform | Authorised Assessment Targets, SWM-NET-001 | Security Assessment, Network | Supports approved vulnerability management activities. |
| SWM-INF-001 | Virtualisation Host | SWM-INF-003 | Infrastructure, Power | Provides virtual compute services. |
| SWM-INF-002 | Storage Infrastructure | SWM-INF-003 | Infrastructure, Power | Provides storage services. |
| SWM-INF-004 | Backup Storage | SWM-INF-003 | Infrastructure, Power | Retains backup data for recovery purposes. |

**Note:** Not every asset requires a direct dependency on another individually inventoried asset. Some relationships refer to supporting services, authorised data sources or infrastructure that are outside the current inventory scope.

## 6. Critical Dependency Analysis

The following dependencies deserve particular attention because of their potential effect on important business or manufacturing functions.

### 6.1 Identity Services Dependency

**Primary asset:** SWM-IT-002 — Active Directory

Identity services support authentication and access to multiple enterprise systems.

Potential consequences of disruption include:

- Difficulty accessing business applications.
- Authentication failures.
- Administrative access complications.
- Disruption to dependent enterprise services.

Security considerations:

- Protect privileged accounts.
- Enforce appropriate access controls.
- Monitor authentication activity.
- Maintain protected recovery capabilities.

### 6.2 OT Network Dependency

**Primary asset:** SWM-NET-002 — OT Network Switch

Industrial systems depend on reliable and appropriately segmented network connectivity.

Potential consequences of disruption include:

- Loss of communication between supervisory systems and controllers.
- Reduced operational visibility.
- Disruption to supported industrial functions.

Security considerations:

- Apply appropriate network segmentation.
- Restrict unauthorised network changes.
- Monitor network availability and configuration changes.
- Maintain approved configuration backups.

### 6.3 SCADA and Controller Dependency

**Primary assets:** SWM-OT-003 and SWM-OT-006

SCADA systems and controllers support supervisory monitoring and industrial control functions.

Potential consequences of disruption include:

- Reduced visibility into process conditions.
- Loss of supervisory communication.
- Disruption to operator workflows.

Security considerations:

- Restrict engineering and administrative access.
- Protect controller logic and configurations.
- Monitor authorised changes.
- Maintain validated recovery procedures.

### 6.4 Remote Access Dependency

**Primary asset:** SWM-NET-005 — Remote Access Jump Server

The jump server provides a controlled access point for approved remote administration.

Potential consequences of compromise include:

- Unauthorised access attempts against protected environments.
- Misuse of privileged sessions.
- Exposure of systems reachable through authorised access pathways.

Security considerations:

- Require approved access.
- Apply strong authentication where supported.
- Restrict permitted destinations.
- Monitor and record privileged sessions.
- Review access permissions regularly.

### 6.5 Security Monitoring Dependency

**Primary asset:** SWM-SEC-001 — SIEM Platform

The SIEM depends on supported log sources and centralised logging infrastructure.

Potential consequences of disruption include:

- Reduced security visibility.
- Delayed detection of suspicious activity.
- Incomplete investigation evidence.

Security considerations:

- Monitor log collection health.
- Protect log integrity.
- Alert on important monitoring failures.
- Maintain appropriate retention and recovery arrangements.

## 7. Dependency Risk Considerations

Dependency analysis helps identify risks that may affect multiple assets.

| Dependency Risk ID | Dependency Area | Potential Risk | Security Consideration |
|---|---|---|---|
| DEP-01 | Identity Services | Identity service compromise could affect multiple enterprise systems. | Privileged access protection and authentication monitoring. |
| DEP-02 | OT Network Connectivity | Network failure or unauthorised changes could disrupt industrial communication. | Segmentation, configuration control and monitoring. |
| DEP-03 | SCADA and PLC Communication | Loss of communication could reduce supervisory visibility or disrupt operations. | Controlled access, change management and recovery planning. |
| DEP-04 | Remote Access Infrastructure | Compromise could expose privileged access pathways. | MFA, authorisation, session monitoring and access reviews. |
| DEP-05 | Security Monitoring | Log collection failure could reduce detection capabilities. | Monitoring health checks and protected log storage. |
| DEP-06 | Backup Infrastructure | Backup failure or compromise could affect recovery capability. | Backup protection, access restrictions and restoration testing. |
| DEP-07 | Power Infrastructure | Loss of supporting power could affect dependent IT and OT services. | Resilience, maintenance and continuity planning. |

These are conceptual dependency risks, not confirmed vulnerabilities or observed incidents.

## 8. Dependency Mapping and Validation

For this portfolio project, dependency relationships will be validated against:

- The conceptual IT/OT architecture.
- The industrial asset register.
- The documented network communication flows.
- The Purdue-inspired network zones.
- The fictional manufacturing process model.

A relationship should only be recorded when it has a reasonable functional or architectural basis.

In a real industrial environment, dependency validation would require authorised architecture reviews, system documentation, asset owner confirmation and carefully controlled technical assessment.

## 9. Relationship with Other Project Sections

This document supports the following project areas:

| Project Section | Relationship |
|---|---|
| Industrial Network Architecture | Provides the conceptual network and system structure. |
| Asset Inventory | Identifies the assets and their assigned identifiers. |
| Risk Assessment | Helps identify cascading impacts and dependent assets. |
| Security Lab | Helps determine which dependencies can be represented in simulation. |
| Threat Detection | Helps identify security events affecting critical dependencies. |
| Incident Response | Supports impact analysis and incident prioritisation. |
| Business Continuity | Helps identify recovery priorities and service dependencies. |

## 10. Assumptions and Limitations

- The dependency relationships are conceptual.
- The fictional organisation has no verified production infrastructure.
- Actual system communication paths may differ from the relationships described.
- Dependencies may be direct or indirect.
- Some supporting services are represented conceptually rather than as individually inventoried assets.
- Safety-related dependencies require specialist engineering assessment.
- No active testing or discovery of real industrial assets is performed.

## 11. Conclusion

Understanding asset dependencies is essential for evaluating the broader impact of cybersecurity incidents and infrastructure failures.

The dependency matrix establishes how representative enterprise IT, industrial OT, network, security and supporting infrastructure assets relate to one another.

These relationships will support more accurate risk analysis, incident impact assessment and business continuity planning throughout the project.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Industrial IT/OT Asset Dependency Matrix  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. The dependency relationships are conceptual and do not represent verified production architecture or infrastructure belonging to any real manufacturing organisation.
