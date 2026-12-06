# Purdue Model and Industrial Network Zones

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Purdue Model and Industrial Network Zones |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Industrial Network Architecture |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the conceptual industrial network structure of SteelWorks Manufacturing Ltd. using a Purdue-inspired reference architecture.

The model organises enterprise IT, industrial operations and control systems into logical levels. It also identifies the purpose of each level, representative assets, security responsibilities and communication boundaries.

The primary objective is to demonstrate how an industrial manufacturing environment can be logically segmented to reduce unnecessary connectivity and protect critical operational systems.

**Important:** The Purdue model is a reference architecture, not a universal or mandatory network design. Real industrial environments may use different architectures depending on their processes, technologies and operational requirements.

## 3. Understanding the Purdue Model

The Purdue Enterprise Reference Architecture is commonly used to describe the relationship between enterprise information systems and industrial control environments.

For this project, the architecture uses the following conceptual levels:

- **Level 5:** External enterprise connectivity.
- **Level 4:** Corporate business IT.
- **Level 3.5:** Industrial DMZ.
- **Level 3:** Site operations and manufacturing operations management.
- **Level 2:** Supervisory control.
- **Level 1:** Basic control.
- **Level 0:** Physical industrial process.

The Industrial DMZ is represented at Level 3.5 as a security boundary between enterprise IT and industrial OT.

## 4. Purdue Levels and Their Responsibilities

### 4.1 Level 5 – External Enterprise Connectivity

**Purpose:** Represents approved external connectivity required by the organisation.

**Representative systems and services:**
- Approved cloud services.
- External business service providers.
- Authorised remote connectivity services.
- External support platforms.

**Security considerations:**
- Restrict external exposure.
- Use approved and monitored connection pathways.
- Apply strong authentication.
- Review third-party connectivity.
- Prevent direct unrestricted access to industrial control systems.

**Primary security objective:** Protect the organisation from threats originating outside its managed environment.

### 4.2 Level 4 – Corporate IT Network

**Purpose:** Supports enterprise business operations, administration and organisational services.

**Representative systems:**
- Enterprise Resource Planning (ERP).
- Active Directory and identity services.
- Corporate application servers.
- Email and collaboration services.
- Business databases.
- Backup infrastructure.
- Corporate endpoint systems.
- Security monitoring infrastructure.

**Security considerations:**
- Centralised identity and access management.
- Endpoint protection and security monitoring.
- Privileged access management.
- Patch and vulnerability management.
- Backup protection.
- Controlled connectivity to the Industrial DMZ.

**Primary security objective:** Protect business information, enterprise services and organisational operations.

### 4.3 Level 3.5 – Industrial Demilitarised Zone

**Purpose:** Provides a controlled intermediary between the corporate IT environment and industrial OT operations.

The Industrial DMZ reduces the need for direct communication between enterprise IT and sensitive industrial systems.

**Representative systems:**
- Secure jump server.
- Historian data replication services.
- Data transfer relay.
- Monitoring and log forwarding relay.
- Approved remote access infrastructure.

**Security considerations:**
- Separate network interfaces and controlled access paths.
- Restrict permitted source and destination systems.
- Harden all hosted systems.
- Apply strong authentication and authorisation.
- Monitor administrative activity.
- Review and document data exchange requirements.
- Avoid unrestricted routing through the DMZ.

**Primary security objective:** Control and monitor communication between enterprise IT and industrial OT.

### 4.4 Level 3 – Site Operations and Manufacturing Operations

**Purpose:** Supports manufacturing operations management, site-level coordination and operational information services.

**Representative systems:**
- Manufacturing Operations Management (MOM) systems.
- Manufacturing Execution System (MES), where applicable.
- Industrial historian.
- Production reporting systems.
- Operational databases.
- Site-level monitoring and management services.

**Security considerations:**
- Restrict access to authorised operational personnel.
- Monitor access to production information.
- Protect historian and operational databases.
- Control data exchange with Level 2.
- Maintain appropriate backup and recovery arrangements.
- Apply controlled configuration and change management.

**Primary security objective:** Protect manufacturing operations information and site-level operational services.

### 4.5 Level 2 – Supervisory Control

**Purpose:** Provides supervisory visibility and operator interaction with industrial processes.

**Representative systems:**
- Supervisory Control and Data Acquisition (SCADA) servers.
- Human-Machine Interfaces (HMIs).
- Operator workstations.
- Supervisory applications.
- Engineering workstations, where their functions are assigned to this zone.

**Security considerations:**
- Restrict operator and engineering access.
- Protect supervisory applications and endpoints.
- Monitor administrative activity.
- Control communication with Level 1.
- Manage software and configuration changes.
- Avoid unnecessary connectivity to corporate IT.
- Use passive monitoring where appropriate.

**Primary security objective:** Protect supervisory systems and the integrity of operator interactions.

### 4.6 Level 1 – Basic Control

**Purpose:** Performs direct control functions through industrial controllers.

**Representative systems:**
- Programmable Logic Controllers (PLCs).
- Remote Terminal Units (RTUs), where applicable.
- Industrial controllers.
- Control system interfaces.
- Controller engineering interfaces.

**Security considerations:**
- Restrict programming and configuration access.
- Authorise engineering changes.
- Maintain approved controller configurations and backups where supported.
- Monitor relevant communication.
- Prevent unauthorised modification of control logic.
- Consider device limitations before introducing security agents or active scanning.

**Primary security objective:** Protect the integrity and availability of industrial control functions.

### 4.7 Level 0 – Physical Industrial Process

**Purpose:** Represents the physical manufacturing process and the equipment interacting with it.

**Representative components:**
- Temperature sensors.
- Pressure sensors.
- Flow sensors.
- Level sensors.
- Motors.
- Valves.
- Actuators.
- Industrial machinery.
- Physical process equipment.

**Security considerations:**
- Protect equipment and control interfaces from unauthorised physical access.
- Maintain process safety.
- Protect the integrity of sensor and actuator signals.
- Apply appropriate physical security controls.
- Coordinate cybersecurity activities with operational safety requirements.

**Primary security objective:** Maintain safe and reliable physical manufacturing operations.

## 5. Network Zone Summary

| Purdue Level | Zone | Main Function | Representative Assets |
|---|---|---|---|
| Level 5 | External Connectivity | Approved external services | Cloud and third-party services |
| Level 4 | Corporate IT | Business operations | ERP, identity services, email |
| Level 3.5 | Industrial DMZ | Controlled IT/OT exchange | Jump server, data relay |
| Level 3 | Site Operations | Manufacturing management | MES, historian, operational databases |
| Level 2 | Supervisory Control | Process supervision | SCADA, HMI, operator workstations |
| Level 1 | Basic Control | Industrial control | PLCs, controllers |
| Level 0 | Physical Process | Physical manufacturing | Sensors, actuators, machinery |

## 6. Security Boundaries and Trust Zones

The architecture uses logical security boundaries to separate environments with different operational and security requirements.

### 6.1 External-to-Corporate Boundary

Separates approved external connectivity from internal enterprise services.

Controls may include:
- Perimeter security controls.
- Secure remote access.
- Strong authentication.
- External connection monitoring.
- Third-party access approval.

### 6.2 Corporate IT-to-Industrial DMZ Boundary

Controls the movement of authorised information from corporate IT into the Industrial DMZ.

Controls may include:
- Network access restrictions.
- Explicitly permitted communication.
- Identity and access controls.
- Security monitoring.
- Controlled administrative access.

### 6.3 Industrial DMZ-to-OT Boundary

Protects the industrial environment from unnecessary enterprise connectivity.

Controls may include:
- OT Security Gateway.
- Strictly controlled communication pathways.
- Approved jump server access.
- Restricted data transfer.
- Monitoring of boundary activity.

### 6.4 Internal OT Boundaries

Separates operational systems, supervisory control, basic control and physical processes according to their requirements.

Controls may include:
- Internal network segmentation.
- Restricted engineering access.
- Controller access protection.
- Controlled industrial protocols.
- Passive network monitoring.
- Approved change management.

## 7. Conceptual Network Communication Rules

The following rules establish the intended communication approach.

| Source Zone | Destination Zone | Intended Communication | Security Approach |
|---|---|---|---|
| Level 5 | Level 4 | Approved external business services | Controlled and monitored |
| Level 4 | Level 3.5 | Approved business data exchange | Restricted and authenticated |
| Level 3.5 | Level 3 | Approved operational data exchange | Explicitly authorised |
| Level 3 | Level 2 | Required production and supervisory information | Restricted and documented |
| Level 2 | Level 1 | Industrial control communication | Operationally approved and tightly controlled |
| Level 1 | Level 0 | Controller interaction with physical equipment | Process and safety controlled |

These entries describe conceptual communication requirements. They do not authorise unrestricted bidirectional connectivity. Actual communication direction, protocols, ports and device dependencies must be established through operational requirements and risk assessment.

## 8. Engineering and Vendor Access Considerations

Engineering and third-party vendor access requires additional controls because it may provide access to sensitive industrial systems.

The conceptual architecture requires:

- Approved access requests.
- Identified and authorised personnel.
- Strong authentication where supported.
- Controlled access through designated infrastructure.
- Least-privilege permissions.
- Monitoring and recording of relevant sessions.
- Defined access duration and revocation procedures.
- Appropriate operational approval before engineering changes.

Vendor access must not create an uncontrolled pathway from external networks into the industrial control environment.

## 9. Architecture Limitations

- The model represents a fictional steel manufacturing organisation.
- The architecture is conceptual and not a verified industrial deployment.
- Purdue levels are used as a reference for logical organisation.
- Not every industrial asset necessarily fits into a single fixed level.
- Actual network boundaries depend on equipment, process requirements and risk.
- Specific IP addresses, VLANs, firewall rules and industrial protocols will be documented only when supported by the educational lab design.
- No real industrial equipment or production network will be tested.

## 10. Standards and References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001:2022: https://www.iso.org/standard/27001

## 11. Conclusion

The Purdue-inspired architecture provides a structured way to understand and organise the fictional organisation's enterprise IT and industrial OT environments.

By identifying the responsibilities of each level and defining the boundaries between them, the organisation can establish a foundation for controlled communication, network segmentation, asset protection and security monitoring.

This model will guide the development of the high-level IT/OT architecture diagram and the detailed communication flow documentation.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)

**Document History**

| Version | Description |
|---|---|
| 1.0 | Initial Purdue model and network zones documentation |
