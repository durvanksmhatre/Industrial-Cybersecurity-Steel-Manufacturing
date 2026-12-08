# Industrial Network Architecture

## 1. Overview

This section documents the conceptual industrial network architecture for the fictional organisation, **SteelWorks Manufacturing Ltd.**

The architecture demonstrates how enterprise Information Technology (IT) systems and industrial Operational Technology (OT) environments can be securely interconnected while maintaining appropriate security boundaries, operational reliability and controlled communication.

The design follows a **Purdue-inspired reference architecture**, incorporating network segmentation, an Industrial Demilitarised Zone (Industrial DMZ), controlled IT/OT communication and an OT Security Gateway.

This is an educational architecture model developed for cybersecurity learning and portfolio demonstration. It is not a production-ready industrial network design.

## 2. Architecture Objectives

The architecture aims to:

- Establish clear separation between corporate IT and industrial OT environments.
- Define logical network zones and security boundaries.
- Demonstrate the role of an Industrial DMZ in controlling communication.
- Restrict direct and unrestricted communication between IT and OT networks.
- Identify secure pathways for authorised data exchange.
- Support controlled remote access for authorised personnel and third-party vendors.
- Incorporate monitoring and security visibility across relevant network zones.
- Protect the availability, integrity and confidentiality of industrial systems.
- Consider operational safety and manufacturing continuity when designing security controls.

## 3. Architecture Scope

The conceptual architecture covers the following environments:

### 3.1 Corporate IT Environment

Representative systems include:

- Enterprise Resource Planning (ERP)
- Active Directory and identity services
- Corporate application servers
- Email and business communication systems
- Backup infrastructure
- Security monitoring infrastructure

### 3.2 Industrial DMZ

The Industrial DMZ acts as a controlled intermediary between enterprise IT and industrial OT environments.

Representative components include:

- Secure jump server
- Data transfer relay
- Historian data replication or transfer services
- Monitoring and log forwarding components
- Controlled remote access services

### 3.3 Industrial OT Environment

Representative systems include:

- Manufacturing operations management systems
- Industrial historians
- Supervisory Control and Data Acquisition (SCADA) systems
- Human-Machine Interfaces (HMIs)
- Engineering workstations
- Programmable Logic Controllers (PLCs)
- Sensors and actuators

## 4. Reference Architecture

The architecture uses a Purdue-inspired model to organise industrial systems into logical levels.

| Level | Environment | Representative Components |
|---|---|---|
| Level 5 | External Enterprise Connectivity | Approved external services |
| Level 4 | Corporate IT | ERP, identity services, business servers |
| Level 3.5 | Industrial DMZ | Jump server, data relay, monitoring relay |
| Level 3 | Site Operations | Operations management, historian |
| Level 2 | Supervisory Control | SCADA, HMI, operator workstations |
| Level 1 | Basic Control | PLCs and industrial controllers |
| Level 0 | Physical Process | Sensors, actuators and industrial equipment |

The Purdue model is used as a reference for organising the conceptual architecture. Actual industrial environments may use different structures depending on operational requirements, technology and risk.

## 5. High-Level IT/OT Architecture Diagram

The following diagram presents the conceptual network architecture, including the corporate IT environment, Industrial DMZ, OT Security Gateway and industrial control environment.

![Industrial IT/OT Network Architecture](industrial-it-ot-network-architecture.png)

**Architecture diagram files:**

- [View the PNG architecture diagram](industrial-it-ot-network-architecture.png)
- [Open the editable draw.io architecture source](industrial-it-ot-network-architecture.drawio)

The diagram is a conceptual representation intended for educational and portfolio purposes. It does not represent a verified production network configuration.

## 6. Core Security Design Principles

The architecture follows these principles:

1. **Network Segmentation:** Separate enterprise IT, Industrial DMZ and OT environments into controlled network zones.
2. **Controlled Communication:** Permit only authorised and documented communication between network zones.
3. **Least Privilege:** Grant users, systems and services only the access necessary for their responsibilities.
4. **Defence in Depth:** Apply multiple complementary security controls rather than depending on a single security mechanism.
5. **Secure Remote Access:** Require approved access pathways, strong authentication where supported, session monitoring and appropriate authorisation.
6. **Continuous Monitoring:** Collect and analyse relevant security events while considering the operational constraints of industrial environments.
7. **Operational Safety:** Avoid security activities that could disrupt industrial availability, process stability or physical safety.
8. **Secure Data Exchange:** Use controlled mechanisms for transferring business and operational information.

## 7. Architecture Documentation

The following documents provide further detail about the architecture and its security requirements.

| Document | Description |
|---|---|
| [Architecture Design Principles](architecture-design-principles.md) | Defines the architecture's design principles and security requirements. |
| [Purdue Model and Network Zones](purdue-model-and-network-zones.md) | Explains the Purdue-inspired levels, logical network zones and security boundaries. |
| [High-Level IT/OT Architecture](high-level-it-ot-architecture.md) | Presents the overall conceptual IT/OT architecture. |
| [Network Communication Flows](network-communication-flows.md) | Documents expected communication pathways, flow purposes and security restrictions. |
| [Remote Access and Security Boundaries](remote-access-and-security-boundaries.md) | Defines remote access considerations, access controls and network security boundaries. |

## 8. Expected Deliverables

This section includes the following architecture deliverables:

- Industrial network architecture documentation.
- Purdue-inspired network zoning model.
- High-level IT/OT architecture diagram.
- Editable draw.io architecture source.
- Industrial DMZ design representation.
- OT Security Gateway placement and security boundary explanation.
- Documented network communication flows.
- Remote access security model.
- Architecture assumptions and limitations.

## 9. Architecture Safety Considerations

- No real industrial network will be accessed or tested.
- No production PLC, SCADA, HMI or manufacturing equipment will be connected to the project lab.
- All technical demonstrations will use isolated virtual machines or simulated environments.
- No real company IP addresses, credentials, firewall configurations or confidential network information will be included.
- Active scanning and intrusive testing will not be performed against real industrial systems.
- Architecture diagrams represent conceptual security design, not verified production configurations.

## 10. Conclusion

A well-designed industrial network architecture establishes the foundation for effective OT cybersecurity.

By separating enterprise IT and industrial OT environments, controlling communication pathways and introducing appropriate security boundaries, the organisation can improve its security posture while considering the availability and safety requirements of manufacturing operations.

This architecture provides the foundation for the subsequent asset inventory, risk assessment, security lab, threat detection and incident response activities.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Architecture Documentation  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. It does not represent the architecture, systems or security configuration of any real manufacturing organisation.
