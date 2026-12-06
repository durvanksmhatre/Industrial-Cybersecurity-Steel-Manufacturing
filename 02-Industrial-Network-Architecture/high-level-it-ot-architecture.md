# High-Level IT/OT Network Architecture

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | High-Level IT/OT Network Architecture |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Network Architecture Design |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the high-level conceptual network architecture for the fictional organisation, SteelWorks Manufacturing Ltd.

The architecture illustrates how corporate Information Technology (IT) systems interact with industrial Operational Technology (OT) environments through controlled network boundaries.

It combines the Purdue-inspired reference model, Industrial Demilitarised Zone (Industrial DMZ), OT Security Gateway, supervisory systems, industrial controllers and manufacturing processes into a single logical design.

The primary objective is to demonstrate how an industrial manufacturing organisation can support necessary business and operational connectivity while reducing unnecessary exposure of critical industrial systems.

## 3. Architecture Design Objectives

The architecture is designed to:

- Establish logical separation between corporate IT and industrial OT.
- Introduce an Industrial DMZ as a controlled intermediary.
- Position the OT Security Gateway at the IT/OT security boundary.
- Restrict unnecessary communication between network zones.
- Support authorised exchange of business and operational information.
- Protect supervisory systems and industrial controllers.
- Provide visibility into relevant network and security activities.
- Support secure engineering and third-party access.
- Consider manufacturing availability, process integrity and personnel safety.

## 4. Architecture Overview

The conceptual architecture consists of the following major zones:

1. External Enterprise Connectivity
2. Corporate IT Network
3. Industrial DMZ
4. OT Operations Network
5. Supervisory Control Network
6. Basic Control Network
7. Physical Manufacturing Process

Each zone has a distinct operational purpose and security requirement.

Communication between zones must be based on documented business or operational needs and protected through appropriate security controls.

## 5. High-Level Architecture Diagram

The following diagram represents the logical architecture.

```text
                   EXTERNAL ENTERPRISE CONNECTIVITY
                         (PURDUE LEVEL 5)
                                  |
                         Approved External
                           Connectivity
                                  |
                     +-----------------------+
                     |   PERIMETER SECURITY  |
                     +-----------------------+
                                  |
                                  |
                    CORPORATE IT NETWORK
                         (LEVEL 4)
             +----------------------------------+
             | ERP / Business Applications      |
             | Active Directory / Identity      |
             | Corporate Servers                |
             | Email / User Endpoints            |
             | Backup Infrastructure            |
             | Central Security Monitoring      |
             +----------------------------------+
                                  |
                         Controlled Access
                                  |
             +----------------------------------+
             |       INDUSTRIAL DMZ             |
             |          (LEVEL 3.5)              |
             |                                  |
             | Secure Jump Server               |
             | Data Transfer Relay              |
             | Historian Data Exchange          |
             | Monitoring / Log Relay           |
             +----------------------------------+
                                  |
                     OT SECURITY GATEWAY
                Controlled IT/OT Security Boundary
                                  |
                                  |
                    INDUSTRIAL OT NETWORK
                                  |
                         OPERATIONS LEVEL
                         (LEVEL 3)
             +----------------------------------+
             | Manufacturing Operations         |
             | Industrial Historian             |
             | Production Reporting             |
             | Operational Applications         |
             +----------------------------------+
                                  |
                                  |
                       SUPERVISORY LEVEL
                         (LEVEL 2)
             +----------------------------------+
             | SCADA Servers                    |
             | Human-Machine Interfaces (HMI)   |
             | Operator Workstations            |
             | Engineering Workstations         |
             +----------------------------------+
                                  |
                                  |
                          BASIC CONTROL
                           (LEVEL 1)
             +----------------------------------+
             | PLCs                             |
             | Industrial Controllers          |
             | Control Interfaces               |
             +----------------------------------+
                                  |
                                  |
                       PHYSICAL PROCESS
                           (LEVEL 0)
             +----------------------------------+
             | Sensors                          |
             | Actuators                        |
             | Motors / Valves                  |
             | Industrial Machinery             |
             +----------------------------------+
                                  |
                                  |
                       STEEL MANUFACTURING
                            OPERATIONS
```

**Diagram interpretation:**

- Corporate IT supports business operations and enterprise services.
- The Industrial DMZ provides controlled intermediary services.
- The OT Security Gateway enforces the designed boundary between the Industrial DMZ and OT environment.
- OT Level 3 supports site-level operational information and manufacturing management.
- OT Levels 2 and 1 support supervisory control and basic industrial control.
- Level 0 represents the physical manufacturing process.

The diagram is conceptual. Actual network interfaces, redundancy, routing, security appliances and communication directions require separate technical design and validation.

## 6. Corporate IT Network – Level 4

The corporate IT network supports the organisation's business and administrative functions.

### Representative Components

| Asset | Function | Security Importance |
|---|---|---|
| ERP System | Enterprise resource and business management | Protect business and production-related information |
| Active Directory | Central identity and authentication | Protect identities and privileged accounts |
| Corporate Servers | Host enterprise applications and services | Maintain service availability and system integrity |
| Email Services | Business communication | Reduce phishing and account compromise risks |
| User Endpoints | Employee access to business systems | Protect against malware and unauthorised activity |
| Backup Infrastructure | Business data and system recovery | Support resilience and recovery |
| SIEM Platform | Central security event analysis | Support monitoring and investigation |

### Security Requirements

- Centralised identity management.
- Strong authentication.
- Privileged access restrictions.
- Endpoint security monitoring.
- Vulnerability and patch management.
- Controlled access to the Industrial DMZ.
- Backup protection and recovery testing.

## 7. Industrial DMZ – Level 3.5

The Industrial DMZ acts as a controlled intermediary between corporate IT and industrial OT.

Its purpose is to reduce direct connectivity between enterprise systems and industrial control environments.

### Representative Components

| Component | Function | Security Consideration |
|---|---|---|
| Secure Jump Server | Controlled administrative access | Restrict and monitor privileged sessions |
| Data Transfer Relay | Transfers approved information | Restrict data sources, destinations and services |
| Historian Data Exchange | Makes approved operational data available to enterprise systems | Avoid unnecessary direct historian access |
| Monitoring Relay | Forwards relevant security events | Protect log integrity and availability |
| Remote Access Services | Supports approved remote administration | Require authorisation and strong authentication |

### Security Requirements

- Dedicated and segmented network zone.
- Restricted inbound and outbound communication.
- Hardened systems and services.
- Strong authentication and access control.
- Central logging and monitoring.
- Controlled data transfer.
- No unrestricted routing through the DMZ.

## 8. OT Security Gateway

The OT Security Gateway represents the primary controlled security boundary between the Industrial DMZ and the industrial OT environment.

It is a conceptual security function in this architecture. It does not imply that one appliance alone provides complete industrial security.

### Primary Responsibilities

- Enforce authorised communication between network zones.
- Restrict unnecessary network connections.
- Apply documented communication policies.
- Support monitoring of boundary traffic.
- Reduce direct exposure of industrial assets.
- Support controlled administrative access pathways.

### Security Design Considerations

- Default-deny approach where technically and operationally appropriate.
- Explicitly authorised communication rules.
- Restricted management access.
- Logging of relevant security events.
- Change control for security policy modifications.
- Redundancy and availability considerations where required.

**Important:** The OT Security Gateway must be designed around validated industrial communication requirements. Blocking legitimate control or operational traffic could disrupt manufacturing processes.

## 9. Industrial OT Network – Levels 3, 2 and 1

The industrial OT environment contains systems that support manufacturing operations, supervisory control and industrial automation.

### 9.1 Level 3 – Operations Management

Representative systems:

- Manufacturing Operations Management (MOM).
- Manufacturing Execution System (MES), where applicable.
- Industrial historian.
- Production reporting.
- Operational databases.

Security requirements:

- Restricted administrative access.
- Operational data protection.
- Controlled communication with supervisory systems.
- System monitoring.
- Configuration and backup management.

### 9.2 Level 2 – Supervisory Control

Representative systems:

- SCADA servers.
- HMIs.
- Operator workstations.
- Engineering workstations.
- Supervisory applications.

Security requirements:

- Restricted operator and engineering access.
- Application and endpoint protection where supported.
- Monitoring of privileged activities.
- Controlled access to controllers.
- Approved configuration changes.
- Operationally safe monitoring practices.

### 9.3 Level 1 – Basic Control

Representative systems:

- PLCs.
- Industrial controllers.
- Control interfaces.

Security requirements:

- Restricted programming access.
- Protection of controller configurations.
- Authorised engineering changes.
- Monitoring of relevant communication.
- Appropriate configuration backup.
- No unsupported security agents or intrusive scans.

## 10. Physical Manufacturing Process – Level 0

Level 0 represents the physical industrial process and equipment involved in steel manufacturing.

For this educational project, the generic process includes:

1. Raw Material Handling.
2. Iron Making.
3. Steel Making.
4. Continuous Casting.
5. Rolling and Finishing.
6. Quality Control.
7. Warehouse and Dispatch.

Representative physical components include sensors, actuators, motors, valves, industrial machinery and process equipment.

Cybersecurity considerations at this level must account for process safety, equipment reliability and physical security.

## 11. Security Monitoring Architecture

Security monitoring supports the detection and investigation of suspicious activities across the enterprise and industrial environments.

### Representative Monitoring Sources

| Source | Example Security Information |
|---|---|
| Corporate Endpoints | Authentication, process and endpoint security events |
| Identity Services | Login failures, privilege changes and account activity |
| Corporate Servers | System events and administrative activity |
| Industrial DMZ Systems | Jump server access and data transfer activity |
| OT Network Monitoring | Relevant network communication and protocol observations |
| SCADA Systems | Supported system and application events |
| Engineering Workstations | Administrative and configuration activity |

### Monitoring Approach

- Use Wazuh for supported endpoint and system log monitoring.
- Use Suricata for network intrusion detection in suitable monitored network segments.
- Use Wireshark for controlled packet analysis in the isolated lab.
- Forward relevant logs through approved collection pathways.
- Correlate events to support investigation and incident response.

Monitoring capabilities will depend on system compatibility, available telemetry and the limitations of the simulated environment.

Active security agents and intrusive monitoring methods must not be assumed suitable for every industrial device.

## 12. Remote Access Architecture Considerations

Remote access to industrial systems must follow a controlled pathway.

The conceptual access model is:

```text
Authorised Remote User
          |
   Secure Authentication
          |
   Approved Remote Access
          |
   Industrial DMZ Jump Server
          |
   Authorisation and Session Control
          |
   OT Security Gateway
          |
   Approved OT Destination
```

Security requirements include:

- Formal access approval.
- Strong authentication and MFA where supported.
- Named user accounts.
- Least-privilege access.
- Session monitoring and logging.
- Restricted destination access.
- Access revocation when no longer required.
- Operational approval before changes to industrial systems.

This pathway is a conceptual model, not an implementation-ready remote access configuration.

## 13. Architecture Security Requirements Summary

| ID | Security Requirement | Priority |
|---|---|---|
| ARCH-01 | Separate corporate IT and industrial OT environments | High |
| ARCH-02 | Establish a controlled Industrial DMZ | High |
| ARCH-03 | Restrict communication between network zones | High |
| ARCH-04 | Implement controlled IT/OT boundary protection | High |
| ARCH-05 | Restrict privileged and engineering access | High |
| ARCH-06 | Monitor relevant security events | High |
| ARCH-07 | Secure approved remote access pathways | High |
| ARCH-08 | Maintain appropriate backup and recovery arrangements | High |
| ARCH-09 | Document and control architecture changes | Medium |
| ARCH-10 | Consider availability and process safety in security decisions | High |

Priorities are preliminary project design priorities, not results of a formal risk assessment.

## 14. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is entirely fictional.
- The architecture is designed for educational and portfolio purposes.
- No actual industrial network topology or configuration is represented.
- The architecture is not a production deployment blueprint.
- Specific protocols, ports, VLANs, firewall policies and IP addresses will require separate technical validation.
- Actual industrial equipment capabilities may differ from the conceptual design.
- No real industrial control equipment will be accessed or tested.
- Security controls must be validated against operational and safety requirements before any real-world implementation.

## 15. Standards and References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001:2022: https://www.iso.org/standard/27001

## 16. Conclusion

The high-level IT/OT architecture establishes how enterprise business systems, the Industrial DMZ and industrial control environments are logically organised.

It introduces the OT Security Gateway as a controlled IT/OT security boundary and identifies the responsibilities of the major industrial network zones.

This architecture will serve as the foundation for documenting specific communication flows, remote access requirements and security boundaries.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)

**Document History**

| Version | Description |
|---|---|
| 1.0 | Initial high-level IT/OT architecture documentation |
