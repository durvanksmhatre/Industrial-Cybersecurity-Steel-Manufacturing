# Industrial Network Communication Flows

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Industrial Network Communication Flows |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Network Communication Documentation |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document identifies and describes the conceptual communication pathways between corporate IT systems, the Industrial DMZ and industrial OT environments within the fictional organisation, SteelWorks Manufacturing Ltd.

It establishes the purpose of communication, the systems involved, the intended direction of data exchange and the security controls required to protect these interactions.

The objective is to demonstrate how industrial network communication can be controlled without unnecessarily exposing critical manufacturing systems.

**Important:** The communication flows documented here represent conceptual requirements. They are not verified production traffic or implementation-ready firewall rules.

## 3. Communication Design Principles

All communication between network zones must follow these principles:

1. **Business or Operational Justification:** Every communication pathway must have a documented purpose.
2. **Least Privilege:** Systems should communicate only with authorised destinations and services.
3. **Controlled Network Boundaries:** Communication between IT and OT must pass through designated security boundaries.
4. **Minimum Exposure:** Unnecessary network services and connections must be restricted.
5. **Monitoring and Logging:** Relevant communication and security events should be monitored.
6. **Availability Protection:** Security controls must not disrupt essential manufacturing communication.
7. **Documented Approval:** New or modified communication pathways must undergo appropriate review and approval.
8. **Secure Data Exchange:** Information must be transferred through approved and appropriately protected mechanisms.

## 4. Network Zones Involved

| Zone | Purdue Level | Description |
|---|---|---|
| External Enterprise Connectivity | Level 5 | Approved external services and connectivity |
| Corporate IT | Level 4 | Business applications, identity services and enterprise systems |
| Industrial DMZ | Level 3.5 | Controlled intermediary for IT/OT information exchange |
| OT Operations | Level 3 | Manufacturing management and operational information systems |
| Supervisory Control | Level 2 | SCADA, HMI and operator systems |
| Basic Control | Level 1 | PLCs and industrial controllers |
| Physical Process | Level 0 | Sensors, actuators and manufacturing equipment |

## 5. Communication Flow Classification

Communication flows are classified according to their purpose.

| Flow Category | Description | Example |
|---|---|---|
| Business Data Exchange | Enterprise information required for business operations | Production reports |
| Identity and Authentication | Authentication and identity-related services | Approved user authentication |
| Operational Data Exchange | Manufacturing information shared between operational systems | Historian data |
| Supervisory Communication | Communication supporting industrial supervision | SCADA and controller interaction |
| Engineering Access | Authorised engineering and maintenance activities | Approved PLC configuration access |
| Security Monitoring | Security telemetry and event forwarding | Log forwarding to SIEM |
| Remote Access | Approved external administrative access | Vendor maintenance session |
| Backup and Recovery | Transfer and storage of protected backup information | System configuration backups |

## 6. Defined Communication Flows

### 6.1 Flow CF-01: External Services to Corporate IT

**Source:** External Enterprise Connectivity (Level 5)

**Destination:** Approved Corporate IT services (Level 4)

**Purpose:** Support approved external business services and enterprise connectivity.

**Example communication:**
- Access to approved cloud services.
- External business application connectivity.
- Approved remote workforce access.

**Security controls:**
- Perimeter security controls.
- Strong authentication where applicable.
- Approved connection policies.
- Monitoring of external connections.
- Restriction of unnecessary inbound access.

**Security concern:** External compromise could provide an entry point into corporate IT.

**Design requirement:** External connectivity must not provide unrestricted access to the Industrial DMZ or OT environment.

### 6.2 Flow CF-02: Corporate IT to Industrial DMZ

**Source:** Corporate IT (Level 4)

**Destination:** Approved Industrial DMZ services (Level 3.5)

**Purpose:** Exchange authorised enterprise and operational information.

**Example communication:**
- Approved business data transfer.
- Access to authorised reporting services.
- Delivery of approved information to intermediary systems.

**Security controls:**
- Controlled network boundary.
- Explicitly authorised source and destination systems.
- Restricted services.
- Authentication and access control.
- Logging of relevant activity.

**Security concern:** Compromised enterprise systems could attempt to access intermediary systems.

**Design requirement:** Only documented and approved communication pathways should be permitted.

### 6.3 Flow CF-03: Industrial DMZ to OT Operations

**Source:** Industrial DMZ (Level 3.5)

**Destination:** Approved OT operations systems (Level 3)

**Purpose:** Provide controlled exchange of information needed for manufacturing operations and reporting.

**Example communication:**
- Historian data exchange.
- Approved production information transfer.
- Controlled access to designated operational services.

**Security controls:**
- OT Security Gateway.
- Restricted communication policies.
- Destination-specific authorisation.
- Monitoring of boundary traffic.
- Controlled data exchange services.

**Security concern:** Unrestricted access could expose operational systems to enterprise threats.

**Design requirement:** Only validated operational communication should cross the IT/OT boundary.

### 6.4 Flow CF-04: OT Operations to Supervisory Systems

**Source:** OT Operations (Level 3)

**Destination:** Supervisory Control (Level 2)

**Purpose:** Support operational coordination and the exchange of manufacturing information.

**Example communication:**
- Production information exchange.
- Approved operational reporting.
- Historian data collection from supervisory systems.

**Security controls:**
- Internal OT segmentation.
- Restricted access to operational services.
- Monitoring of relevant communication.
- Approved configuration and change management.

**Security concern:** Unauthorised access could affect manufacturing information and supervisory operations.

**Design requirement:** Communication must be restricted to validated operational dependencies.

### 6.5 Flow CF-05: Supervisory Systems to Basic Control

**Source:** Supervisory Control (Level 2)

**Destination:** Basic Control (Level 1)

**Purpose:** Support supervisory monitoring and authorised control of industrial equipment.

**Example communication:**
- SCADA interaction with PLCs.
- HMI data exchange with controllers.
- Approved engineering and diagnostic activities.

**Security controls:**
- Restricted controller access.
- Approved industrial communication.
- Engineering access authorisation.
- Passive monitoring where suitable.
- Controlled configuration changes.

**Security concern:** Unauthorised communication or modification could affect industrial control functions.

**Design requirement:** Only operationally required and validated communication should be permitted.

### 6.6 Flow CF-06: Basic Control to Physical Process

**Source:** Basic Control (Level 1)

**Destination:** Physical Process (Level 0)

**Purpose:** Enable industrial controllers to interact with physical manufacturing equipment.

**Example communication:**
- Controller signals to actuators.
- Sensor data received by controllers.
- Control of motors and valves.

**Security controls:**
- Physical access protection.
- Controller configuration protection.
- Process safety controls.
- Appropriate equipment maintenance.
- Monitoring of relevant control activity.

**Security concern:** Unauthorised modification or disruption could affect process integrity and physical safety.

**Design requirement:** Control interactions must be governed by validated operational and safety requirements.

### 6.7 Flow CF-07: OT Systems to Security Monitoring

**Source:** Approved OT monitoring sources

**Destination:** Designated monitoring and log collection infrastructure

**Purpose:** Provide security visibility into relevant OT activities.

**Example telemetry:**
- Supported system logs.
- Authentication events.
- Security alerts.
- Network monitoring observations.
- Administrative activity.

**Security controls:**
- Approved collection mechanisms.
- Restricted log access.
- Secure log transfer.
- Time synchronisation where supported.
- Log integrity and retention controls.

**Security concern:** Inadequate visibility could delay detection and investigation.

**Design requirement:** Monitoring must be designed around device compatibility and operational safety. Passive collection should be preferred where active collection could affect system availability.

### 6.8 Flow CF-08: Remote User to Industrial DMZ

**Source:** Authorised remote user

**Destination:** Approved Industrial DMZ access infrastructure

**Purpose:** Support authorised remote administration and maintenance.

**Example communication:**
- Approved vendor maintenance.
- Remote engineering support.
- Authorised administrative sessions.

**Security controls:**
- Formal access approval.
- Strong authentication and MFA where supported.
- Named user accounts.
- Secure remote access infrastructure.
- Session monitoring and logging.
- Access revocation.

**Security concern:** Uncontrolled remote access could provide an external pathway into sensitive industrial systems.

**Design requirement:** Remote users must not receive unrestricted direct connectivity to industrial control assets.

### 6.9 Flow CF-09: Industrial DMZ Jump Server to Approved OT Destination

**Source:** Approved Industrial DMZ jump server

**Destination:** Specifically authorised OT system

**Purpose:** Provide controlled administrative access for approved engineering or maintenance activities.

**Example communication:**
- Access to an authorised engineering workstation.
- Approved maintenance of designated OT systems.

**Security controls:**
- Named user authentication.
- Least-privilege permissions.
- Destination restrictions.
- Session logging and monitoring.
- Operational approval.
- Change management.

**Security concern:** A compromised jump server or privileged session could be used to access sensitive OT systems.

**Design requirement:** Access must be restricted to approved destinations and activities. The jump server must not function as an unrestricted bridge between networks.

## 7. Communication Flow Register

The following register summarises the conceptual communication requirements.

| Flow ID | Source | Destination | Purpose | Security Priority |
|---|---|---|---|---|
| CF-01 | Level 5 | Level 4 | Approved external business connectivity | High |
| CF-02 | Level 4 | Level 3.5 | Enterprise data exchange | High |
| CF-03 | Level 3.5 | Level 3 | Operational information exchange | High |
| CF-04 | Level 3 | Level 2 | Operations and supervisory data | High |
| CF-05 | Level 2 | Level 1 | Supervisory and control communication | Critical |
| CF-06 | Level 1 | Level 0 | Physical process interaction | Critical |
| CF-07 | OT monitoring sources | Monitoring infrastructure | Security telemetry | High |
| CF-08 | Remote user | Level 3.5 | Approved remote access | High |
| CF-09 | DMZ jump server | Approved OT destination | Controlled administration | High |

Priorities represent preliminary design importance, not formal risk ratings.

## 8. Communication Restrictions

The conceptual architecture establishes the following restrictions:

- No unrestricted direct communication from external networks to OT.
- No unrestricted direct routing between corporate IT and OT.
- No general-purpose browsing from industrial control systems.
- No unauthorised access to PLCs or engineering workstations.
- No unrestricted use of the Industrial DMZ as a transit network.
- No shared administrative access without accountability.
- No unapproved vendor or third-party connections.
- No undocumented network communication pathways.
- No unnecessary services or protocols across security boundaries.

Any required exception must be justified, documented, approved and monitored.

## 9. Communication Approval and Change Management

New or modified communication pathways must follow a controlled review process.

### Required Review Information

| Review Field | Description |
|---|---|
| Flow ID | Unique communication identifier |
| Business Justification | Reason the communication is required |
| Source Asset | Originating system |
| Destination Asset | Receiving system |
| Communication Direction | Direction of data exchange |
| Service or Protocol | Required service, where validated |
| Operational Impact | Potential effect on manufacturing |
| Security Assessment | Identified risks and required controls |
| Approval | Authorised technical and operational approval |
| Review Status | Proposed, approved, rejected or retired |

### Approval Principles

1. Confirm the business or operational requirement.
2. Identify source and destination assets.
3. Validate the communication requirement with system owners.
4. Assess cybersecurity and operational risks.
5. Define appropriate security controls.
6. Obtain approval before implementation.
7. Test through an approved and safe process.
8. Document and review the resulting configuration.

## 10. Monitoring and Validation

Communication pathways should be reviewed through appropriate monitoring and validation activities.

Potential activities include:

- Reviewing available network logs.
- Analysing relevant packet captures in the isolated lab.
- Reviewing IDS alerts.
- Identifying unexpected communication patterns.
- Verifying approved communication against documented requirements.
- Investigating unauthorised connection attempts.
- Reviewing communication changes.

For this portfolio project, validation will be performed using isolated virtual machines and simulated systems. No real production industrial traffic will be collected or tested.

## 11. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All communication flows are conceptual.
- Specific IP addresses, ports, protocols and firewall rules are not established by this document.
- Actual communication requirements depend on equipment, applications and operational processes.
- Some industrial communication may require specialised protocols and timing characteristics.
- Security monitoring must account for industrial device limitations.
- No real production network will be accessed or modified.
- No formal compliance or security assurance is claimed.

## 12. Standards and References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001:2022: https://www.iso.org/standard/27001

## 13. Conclusion

Documented network communication flows help establish which connections are necessary, why they exist and how they should be protected.

By defining communication requirements between enterprise IT, the Industrial DMZ and OT systems, SteelWorks Manufacturing Ltd. can apply a more controlled and risk-based approach to industrial network security.

This communication register will support future architecture validation, risk assessment, security monitoring and incident response activities.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)

**Document History**

| Version | Description |
|---|---|
| 1.0 | Initial network communication flows documentation |
