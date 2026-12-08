# IEC 62443 Industrial Cybersecurity Requirements Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | IEC 62443 Industrial Cybersecurity Requirements Mapping |
| Document ID | GRC-04 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to map relevant concepts and security requirements from the IEC 62443 series to the fictional SteelWorks Manufacturing Ltd. industrial environment.

IEC 62443 addresses cybersecurity risks associated with Industrial Automation and Control Systems (IACS).

This document examines how industrial cybersecurity requirements and concepts can be applied to:

- Industrial network architecture.
- Enterprise IT and OT segmentation.
- Industrial DMZ security.
- SCADA and HMI protection.
- PLC and engineering workstation security.
- Industrial access control.
- Vendor and remote access.
- Security monitoring.
- Industrial incident response.
- System availability and recovery.

The mapping connects IEC 62443 concepts with the project's existing architecture, asset inventory, risk assessment, security laboratory and incident response documentation.

This is an educational mapping exercise. It is not an IEC 62443 certification, conformity assessment or verified implementation.

## 3. Assessment Scope

### 3.1 Industrial OT Environment

The assessment considers the following representative systems:

| Asset ID | Asset | Security Considerations |
|---|---|---|
| SWM-OT-002 | Industrial Historian | Data integrity, access restrictions and availability |
| SWM-OT-003 | SCADA System | Supervisory control access, system integrity and monitoring |
| SWM-OT-004 | HMI System | Operator access, availability and configuration protection |
| SWM-OT-005 | Engineering Workstation | Privileged access, engineering tools and configuration changes |
| SWM-OT-006 | PLC System | Controller access, configuration integrity and operational availability |

These are representative assets from the project's fictional asset inventory.

### 3.2 Network and Security Infrastructure

The assessment also considers:

- Industrial DMZ.
- OT Security Gateway.
- Industrial network infrastructure.
- Remote access infrastructure.
- Industrial jump servers.
- Security monitoring systems.
- Controlled communication pathways.

### 3.3 Enterprise IT Dependencies

Relevant enterprise IT dependencies include:

- Identity and authentication services.
- Enterprise servers.
- Security monitoring infrastructure.
- Backup infrastructure.
- Approved remote access services.

These dependencies are considered because industrial environments may rely on enterprise services for identity, monitoring, administration and recovery.

## 4. IEC 62443 Series Overview

The IEC 62443 series contains publications addressing different aspects of industrial automation and control system security.

The following parts are particularly relevant to this project.

| Standard | General Focus | Project Application |
|---|---|---|
| IEC 62443-2-1 | Establishing an IACS cybersecurity management system | OT security governance and programme management |
| IEC 62443-2-4 | Security programme requirements for IACS service providers | Vendor and service provider security |
| IEC 62443-3-2 | Security risk assessment and system design for IACS | Industrial risk assessment, zones and conduits |
| IEC 62443-3-3 | System security requirements and security levels | Technical security requirements for industrial systems |
| IEC 62443-4-1 | Secure product development lifecycle requirements | Security practices for industrial product development |
| IEC 62443-4-2 | Technical security requirements for IACS components | Security capabilities of industrial components |

### 4.1 Application to This Project

The project primarily focuses on:

- IEC 62443-2-1 for industrial cybersecurity governance.
- IEC 62443-2-4 for supplier and service provider considerations.
- IEC 62443-3-2 for industrial risk assessment and architecture.
- IEC 62443-3-3 for system-level security requirements.

IEC 62443-4-1 and IEC 62443-4-2 are included as supporting references because product development and component security are relevant to industrial technology procurement and deployment.

This project does not perform product certification or component conformity testing.

## 5. Industrial Security Architecture: Zones and Conduits

### 5.1 Security Zones

IEC 62443 uses zones to group industrial assets that share common security requirements.

A zone may be defined according to factors such as:

- Operational function.
- Business purpose.
- Security requirements.
- System criticality.
- Communication requirements.
- Risk exposure.

The fictional SteelWorks architecture uses the following proposed security zones.

| Zone ID | Zone Name | Representative Systems | Security Objective |
|---|---|---|---|
| Z-01 | Enterprise IT Zone | Identity services, enterprise servers and business applications | Protect enterprise information and services |
| Z-02 | Industrial DMZ Zone | Jump servers, controlled data exchange and monitoring relays | Control communication between IT and OT |
| Z-03 | OT Operations Zone | Industrial operations and historian services | Protect industrial operational systems |
| Z-04 | Supervisory Control Zone | SCADA and HMI systems | Protect supervisory monitoring and control |
| Z-05 | Basic Control Zone | PLC and associated control components | Protect industrial control functions |
| Z-06 | Security Monitoring Zone | Security monitoring and analysis infrastructure | Support security visibility and investigation |

These zones are conceptual groupings for the portfolio architecture. A real deployment would require detailed system identification, risk assessment and security requirement definition.

### 5.2 Security Conduits

A conduit represents a controlled communication pathway between zones.

The project identifies the following conceptual conduits.

| Conduit ID | Communication Path | Purpose | Security Requirements |
|---|---|---|---|
| C-01 | Enterprise IT to Industrial DMZ | Approved enterprise access and information exchange | Authentication, authorisation, logging and restricted services |
| C-02 | Industrial DMZ to OT Operations | Controlled exchange of approved operational information | Restricted communication and monitoring |
| C-03 | OT Operations to Supervisory Control | Required operational communication | Approved endpoints and controlled protocols |
| C-04 | Supervisory Control to Basic Control | Industrial control communication | Operational authorisation and strict communication restrictions |
| C-05 | OT Zones to Security Monitoring | Security event and monitoring information transfer | Controlled data collection and monitoring |
| C-06 | Approved Remote Access to Industrial DMZ | Authorised remote administration and engineering access | Strong authentication, approval and session monitoring |

The actual communication requirements must be established through an engineering and security assessment.

### 5.3 Zones and Conduits Security Principles

The proposed architecture follows these principles:

1. Group systems according to their operational and security requirements.
2. Restrict communication between different security zones.
3. Permit only approved communication through defined conduits.
4. Avoid unrestricted routing between enterprise IT and OT.
5. Use the Industrial DMZ for controlled information exchange.
6. Monitor relevant network boundaries.
7. Review zone and conduit requirements when systems or operational needs change.
8. Consider operational safety and availability before modifying industrial communication paths.

## 6. IEC 62443-3-3 Foundational Requirements

IEC 62443-3-3 defines system security requirements organised around seven foundational requirements.

These foundational requirements provide a useful structure for evaluating industrial system security.

### FR-1: Identification and Authentication Control (IAC)

**Objective:** Ensure that users, devices and other entities can be appropriately identified and authenticated before accessing systems.

**Project application:**

- Identify authorised users and engineering personnel.
- Authenticate users accessing SCADA and HMI systems.
- Protect privileged accounts.
- Control remote engineering access.
- Manage authentication for supported industrial components.
- Review service and machine identities where applicable.

**Related assets:**

- SWM-OT-003 — SCADA System.
- SWM-OT-004 — HMI System.
- SWM-OT-005 — Engineering Workstation.
- SWM-OT-006 — PLC System.

**Related risks:**

- R-01 — Enterprise Identity Compromise.
- R-05 — Unauthorised SCADA Access.
- R-07 — Engineering Workstation Compromise.
- R-09 — Third-Party Remote Access Compromise.

**Potential evidence:**

- User account inventory.
- Access approval records.
- Authentication configuration.
- Remote access records.
- Privileged account review records.

### FR-2: Use Control (UC)

**Objective:** Restrict system and resource usage to authorised users, processes and devices.

**Project application:**

- Apply least privilege.
- Restrict engineering workstation access.
- Separate operator and administrator permissions.
- Control privileged actions.
- Restrict access to PLC programming and configuration functions.
- Review vendor access permissions.

**Related assets:**

- SWM-OT-003 — SCADA System.
- SWM-OT-004 — HMI System.
- SWM-OT-005 — Engineering Workstation.
- SWM-OT-006 — PLC System.

**Related risks:**

- R-01 — Enterprise Identity Compromise.
- R-05 — Unauthorised SCADA Access.
- R-07 — Engineering Workstation Compromise.
- R-08 — Unauthorised PLC Configuration Changes.
- R-09 — Third-Party Remote Access Compromise.

**Potential evidence:**

- Role and permission records.
- Privileged access reviews.
- Engineering access approvals.
- User activity logs.
- Vendor access records.

### FR-3: System Integrity (SI)

**Objective:** Protect system components and information against unauthorised modification and other integrity-related threats.

**Project application:**

- Protect PLC configurations.
- Control SCADA and HMI configuration changes.
- Maintain approved configuration records.
- Protect engineering workstations.
- Review software and firmware changes.
- Monitor relevant system integrity events.
- Apply controlled change management.

**Related assets:**

- SWM-OT-003 — SCADA System.
- SWM-OT-004 — HMI System.
- SWM-OT-005 — Engineering Workstation.
- SWM-OT-006 — PLC System.

**Related risks:**

- R-07 — Engineering Workstation Compromise.
- R-08 — Unauthorised PLC Configuration Changes.
- R-13 — Exploitation of Legacy OT Technology.

**Potential evidence:**

- Approved configuration baselines.
- Change approval records.
- Configuration comparison records.
- Security event logs.
- Engineering activity records.

### FR-4: Data Confidentiality (DC)

**Objective:** Protect information against unauthorised disclosure.

**Project application:**

- Protect engineering documentation.
- Restrict access to sensitive industrial information.
- Protect authentication secrets.
- Use appropriate cryptographic protections where supported.
- Control information transfers between IT and OT.
- Restrict access to sensitive historian and operational data.

**Related assets:**

- SWM-OT-002 — Industrial Historian.
- SWM-OT-003 — SCADA System.
- SWM-OT-005 — Engineering Workstation.

**Related risks:**

- R-09 — Third-Party Remote Access Compromise.
- R-11 — Industrial Historian Data Compromise.
- R-14 — Unauthorised Disclosure of Engineering Information.

**Potential evidence:**

- Access permissions.
- Data classification records.
- Approved information transfer procedures.
- Encryption configuration evidence.
- Access and transfer logs.

Cryptographic mechanisms must be selected according to industrial system capabilities and operational constraints.

### FR-5: Restricted Data Flow (RDF)

**Objective:** Restrict information and communication flows according to security requirements.

**Project application:**

- Separate enterprise IT and industrial OT networks.
- Define approved zones and conduits.
- Use the Industrial DMZ for controlled information exchange.
- Restrict unnecessary communication.
- Control remote access pathways.
- Monitor relevant network boundary traffic.

**Related assets:**

- SWM-NET-003.
- SWM-NET-004.
- SWM-NET-005.
- SWM-OT-003.
- SWM-OT-006.

**Related risks:**

- R-04 — Inadequate IT/OT Network Segmentation.
- R-05 — Unauthorised SCADA Access.
- R-09 — Third-Party Remote Access Compromise.
- R-12 — Industrial Network Availability Disruption.

**Potential evidence:**

- Network architecture diagrams.
- Zone and conduit documentation.
- Approved communication flow register.
- Network security gateway configurations.
- Network monitoring records.
- Segmentation validation results.

### FR-6: Timely Response to Events (TRE)

**Objective:** Detect and respond to security-related events in an appropriate and timely manner.

**Project application:**

- Collect relevant industrial security events.
- Monitor SCADA and HMI security events where available.
- Review engineering workstation activity.
- Monitor industrial network communication.
- Establish incident escalation procedures.
- Investigate suspicious events.
- Coordinate response between IT and OT teams.

**Related assets:**

- SWM-SEC-001.
- SWM-SEC-003.
- SWM-OT-003.
- SWM-OT-004.
- SWM-OT-005.
- SWM-OT-006.

**Related risks:**

- R-05 — Unauthorised SCADA Access.
- R-08 — Unauthorised PLC Configuration Changes.
- R-10 — Security Monitoring Visibility Loss.
- R-13 — Exploitation of Legacy OT Technology.

**Potential evidence:**

- Wazuh security alerts.
- Suricata event logs.
- Relevant industrial system logs.
- Investigation records.
- Incident response reports.
- Monitoring health records.

Monitoring capabilities depend on what the industrial systems actually expose and what the monitoring infrastructure can observe.

### FR-7: Resource Availability (RA)

**Objective:** Support the availability of industrial systems and their required resources.

**Project application:**

- Protect critical control system availability.
- Maintain appropriate backup arrangements.
- Consider redundancy for critical services.
- Protect industrial network infrastructure.
- Establish recovery procedures.
- Monitor service availability.
- Coordinate cybersecurity response with operational safety requirements.

**Related assets:**

- SWM-OT-002 — Industrial Historian.
- SWM-OT-003 — SCADA System.
- SWM-OT-004 — HMI System.
- SWM-OT-006 — PLC System.
- SWM-INF-004 — Backup Infrastructure.

**Related risks:**

- R-03 — Backup Infrastructure Compromise.
- R-06 — HMI Service Disruption.
- R-12 — Industrial Network Availability Disruption.
- R-15 — Virtualisation Infrastructure Compromise.

**Potential evidence:**

- Backup records.
- Recovery test records.
- System availability records.
- Approved redundancy architecture.
- Incident response and recovery documentation.
- Operational acceptance records.

## 7. Foundational Requirements Mapping Summary

| Foundational Requirement | Security Focus | Main Project Documents |
|---|---|---|
| FR-1 | Identification and Authentication Control | Asset Inventory, Risk Assessment, Remote Access Documentation |
| FR-2 | Use Control | Asset Inventory, Risk Assessment, Incident Response |
| FR-3 | System Integrity | Network Architecture, Security Lab, Threat Detection |
| FR-4 | Data Confidentiality | Asset Inventory, Risk Assessment, Network Architecture |
| FR-5 | Restricted Data Flow | Industrial Network Architecture, Communication Flows |
| FR-6 | Timely Response to Events | Threat Detection, Incident Response |
| FR-7 | Resource Availability | Risk Assessment, Security Lab, Business Continuity |

## 8. Security Levels and Risk Assessment

IEC 62443 uses security levels to express the degree of protection required against defined threat capabilities.

Security levels are considered within the context of a system's security requirements and risk assessment.

They should not be assigned simply because a system is labelled as critical or because it belongs to a particular Purdue level.

### 8.1 Security Level Considerations

A proper assessment should consider:

- Threat sources and capabilities.
- System architecture.
- Asset criticality.
- Vulnerabilities.
- Consequences of compromise.
- Operational requirements.
- Safety implications.
- Existing security controls.
- Required protection for each zone and conduit.

### 8.2 Project Limitation

This portfolio project does not assign official IEC 62443 security levels to SteelWorks assets, zones or conduits.

Any future security-level assessment would require a documented risk assessment using the applicable IEC 62443 methodology and appropriate technical evidence.

## 9. IEC 62443-3-2 Risk Assessment Application

IEC 62443-3-2 is particularly relevant to industrial system risk assessment and design.

The project uses its risk-based concepts to organise the following activities:

1. Define the industrial system under consideration.
2. Identify system boundaries.
3. Identify relevant assets and dependencies.
4. Identify threats and vulnerabilities.
5. Identify potential consequences.
6. Evaluate industrial cybersecurity risks.
7. Define zones and conduits.
8. Establish security requirements.
9. Document risk treatment decisions.

### 9.1 Project Integration

| IEC 62443-3-2 Concept | Existing Project Deliverable |
|---|---|
| System under consideration | `organization-and-scope.md` |
| Asset identification | `asset-register.md` |
| Asset criticality | `asset-classification-and-criticality.md` |
| Threat and vulnerability identification | `threat-and-vulnerability-assessment.md` |
| Risk evaluation | `industrial-cybersecurity-risk-register.md` |
| Risk treatment | `risk-treatment-plan.md` |
| Network zones and boundaries | `purdue-model-and-network-zones.md` |
| Communication pathways | `network-communication-flows.md` |
| Security improvements | `control-improvement-plan.md` |

The existing project risk assessment is a qualitative educational model. It must not be represented as a formal IEC 62443-3-2 assessment.

## 10. Industrial Security Requirements by Asset Category

| Asset Category | Security Requirements to Consider | Relevant Foundational Requirements |
|---|---|---|
| SCADA Systems | Authentication, role restrictions, integrity protection, monitoring and availability | FR-1, FR-2, FR-3, FR-6, FR-7 |
| HMI Systems | Operator access, configuration protection, monitoring and availability | FR-1, FR-2, FR-3, FR-6, FR-7 |
| PLC Systems | Controlled engineering access, configuration integrity and availability | FR-1, FR-2, FR-3, FR-5, FR-7 |
| Engineering Workstations | Privileged access, malware protection, configuration control and activity monitoring | FR-1, FR-2, FR-3, FR-6 |
| Industrial Historians | Access control, data integrity, confidentiality and availability | FR-1, FR-2, FR-3, FR-4, FR-7 |
| Industrial Network Infrastructure | Segmentation, restricted communication, monitoring and resilience | FR-3, FR-5, FR-6, FR-7 |
| Industrial DMZ | Controlled information transfer, remote access security and monitoring | FR-1, FR-2, FR-4, FR-5, FR-6 |

These are proposed security considerations, not verified system requirements for a real industrial installation.

## 11. Remote Access and Third-Party Security

Remote access is a significant consideration in industrial environments because external users may require authorised access for maintenance, engineering or support.

### 11.1 Proposed Remote Access Architecture

The proposed access path is:

Remote User  
→ Approved Authentication  
→ Controlled Remote Access Infrastructure  
→ Industrial DMZ  
→ Approved Jump Server  
→ OT Security Gateway  
→ Authorised OT Destination

### 11.2 Security Requirements

- Require documented approval for remote access.
- Use appropriate authentication.
- Restrict access to authorised destinations.
- Apply least privilege.
- Record relevant remote access activity.
- Monitor privileged sessions where technically supported.
- Review vendor access permissions.
- Revoke access when no longer required.
- Coordinate maintenance activities with OT Operations.

### 11.3 Relevant IEC 62443 Areas

- IEC 62443-2-1: Asset owner cybersecurity programme.
- IEC 62443-2-4: Service provider security programme requirements.
- IEC 62443-3-3: System-level security requirements.

## 12. Industrial Security Monitoring

Industrial security monitoring should consider the operational characteristics of OT systems.

Potential monitoring sources include:

- SCADA system logs.
- HMI system events.
- Engineering workstation logs.
- PLC configuration records, where available.
- Industrial network traffic.
- OT Security Gateway logs.
- Remote access records.
- Security monitoring platform alerts.

### 12.1 Project Monitoring Tools

| Tool | Intended Role |
|---|---|
| Wazuh | Endpoint telemetry, security event collection and alert investigation |
| Suricata | Network intrusion detection for traffic visible to the sensor |
| Wireshark | Controlled packet capture and protocol analysis |
| OpenPLC | Simulated industrial control environment |

### 12.2 Monitoring Limitations

- Wazuh agents do not automatically collect telemetry from every PLC or industrial controller.
- Suricata only detects network traffic visible to its monitoring interface.
- Industrial protocols may require specialised decoding and context.
- Some legacy systems may have limited logging capabilities.
- Active scanning may affect sensitive OT systems and must be evaluated before use.
- Monitoring must not interfere with operational safety or availability.

## 13. Relationship With Other Project Documents

| Project Section | IEC 62443 Relationship |
|---|---|
| 02 - Industrial Network Architecture | Zones, conduits and industrial security boundaries |
| 03 - Asset Inventory | Identification and classification of industrial assets |
| 04 - Risk Assessment | Threat, vulnerability and risk evaluation |
| 05 - Security Lab | Controlled technical simulation and validation |
| 06 - Threat Detection | Industrial monitoring and event detection |
| 07 - Incident Response | Industrial event response and recovery |
| 08 - Standards Mapping | Control and requirements mapping |
| 09 - Business Continuity | Availability and recovery considerations |
| 10 - Final Report | Consolidated security observations and recommendations |

## 14. Control Evidence Requirements

Potential evidence for future assessment includes:

| Security Area | Evidence Examples |
|---|---|
| Asset identification | Industrial asset inventory |
| Authentication | Account and authentication configuration records |
| Use control | Role and permission records |
| System integrity | Approved configuration baselines and change records |
| Data confidentiality | Access restrictions and cryptographic configuration evidence |
| Restricted data flow | Network diagrams, conduit register and gateway configurations |
| Event response | Security alerts, incident records and investigation evidence |
| Resource availability | Backup records, recovery validation and availability records |
| Remote access | Access approvals, session logs and vendor access reviews |
| Industrial risk assessment | Risk scenarios, zone definitions and risk treatment records |

Evidence must be collected from authorised systems and validated before being used to support an assessment conclusion.

## 15. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- This document is an educational IEC 62443 mapping.
- No real industrial production system has been assessed.
- No official IEC 62443 security level has been assigned.
- No certification or conformity assessment has been performed.
- No real PLC, SCADA or HMI system has been tested.
- Actual requirements depend on system architecture, risk assessment, operational needs and safety considerations.
- IEC 62443 publications must be consulted for their complete authoritative requirements.
- The mapping does not establish implementation or compliance.

## 16. References

1. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
2. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001:2022 – Information Security Management Systems: https://www.iso.org/standard/27001

## 17. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial IEC 62443 industrial cybersecurity requirements mapping | Durvank Shashank Mhatre |

---

**End of Document**
