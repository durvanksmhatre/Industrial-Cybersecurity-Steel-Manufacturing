# Industrial Network Architecture – Design Principles

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Industrial Network Architecture – Design Principles |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Architecture Design Documentation |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document establishes the fundamental security and architectural principles for designing the conceptual IT/OT network environment of SteelWorks Manufacturing Ltd.

The principles provide a consistent foundation for network segmentation, communication control, remote access, monitoring, identity management and protection of industrial assets.

The architecture is designed around the operational requirements of a steel manufacturing environment, where cybersecurity controls must support manufacturing availability, process reliability and personnel safety.

## 3. Architecture Design Objectives

The architecture must:

- Separate enterprise IT systems from industrial OT systems.
- Establish clearly defined network zones and security boundaries.
- Minimise unnecessary communication between network segments.
- Protect critical industrial assets from unauthorised access.
- Provide controlled pathways for operational data exchange.
- Support secure and accountable remote access.
- Enable appropriate security monitoring and incident investigation.
- Preserve manufacturing availability and operational safety.
- Support risk-based security decisions and continuous improvement.

## 4. Core Architecture Principles

### 4.1 Network Segmentation

**Principle:** Separate systems according to their operational purpose, security requirements and risk.

Corporate IT, Industrial DMZ and OT environments must be organised into distinct logical network zones.

Segmentation reduces unnecessary connectivity and helps limit the spread of security incidents.

**Design considerations:**

- Separate corporate business systems from industrial control environments.
- Establish controlled boundaries between IT and OT.
- Separate supervisory systems from basic control environments where technically and operationally appropriate.
- Restrict communication between zones to documented business and operational requirements.
- Review segmentation as systems and operational requirements change.

**Expected outcome:** Reduced attack surface and improved containment of security incidents.

### 4.2 Defence in Depth

**Principle:** Use multiple complementary security controls to protect critical systems.

No individual security control should be treated as sufficient protection for the entire industrial environment.

**Design considerations:**

- Network segmentation and boundary protection.
- Strong identity and access management.
- Endpoint protection where supported.
- Security monitoring and event analysis.
- Secure configuration and change management.
- Backup and recovery capabilities.
- Incident response procedures.

**Expected outcome:** Improved resilience when an individual security control fails or is bypassed.

### 4.3 Least Privilege Access

**Principle:** Users, services and systems must receive only the permissions necessary to perform their authorised responsibilities.

**Design considerations:**

- Separate standard user and privileged accounts.
- Restrict administrative access to authorised personnel.
- Apply role-based access control where appropriate.
- Review access permissions periodically.
- Avoid shared accounts wherever practical.
- Protect privileged credentials and administrative sessions.

**Expected outcome:** Reduced risk of unauthorised access, accidental changes and privilege misuse.

### 4.4 Controlled IT/OT Communication

**Principle:** Communication between enterprise IT and industrial OT must be explicitly authorised, restricted and monitored.

IT and OT systems have different operational requirements. Connectivity should exist only where there is a justified business or operational need.

**Design considerations:**

- Avoid unrestricted routing between IT and OT.
- Use the Industrial DMZ as a controlled intermediary.
- Document permitted communication pathways.
- Restrict unnecessary inbound connections to OT.
- Monitor relevant boundary traffic.
- Review communication requirements before approving new connections.

**Expected outcome:** Reduced exposure of industrial systems to enterprise network threats.

### 4.5 Industrial DMZ Protection

**Principle:** Use an Industrial DMZ to support controlled information exchange between enterprise IT and industrial OT.

The Industrial DMZ must not be treated as an unrestricted transit network.

**Representative components:**

- Secure jump server.
- Data transfer relay.
- Historian replication or data exchange services.
- Monitoring and log forwarding components.
- Approved remote access services.

**Design considerations:**

- Separate Industrial DMZ systems from both corporate IT and OT networks.
- Restrict access to authorised services.
- Apply appropriate authentication and access controls.
- Monitor administrative activity and data transfers.
- Harden systems hosted within the DMZ.
- Avoid using DMZ systems as general-purpose workstations.

**Expected outcome:** Reduced direct exposure of OT assets while supporting necessary data exchange.

### 4.6 Secure Remote Access

**Principle:** Remote access to industrial environments must be authorised, controlled, authenticated and monitored.

**Design considerations:**

- Require formal approval for remote access.
- Use MFA where technically supported.
- Route access through approved access infrastructure.
- Apply least privilege and role-based permissions.
- Restrict access to approved systems and services.
- Record relevant administrative sessions and activities.
- Disable access when no longer required.
- Apply additional controls to third-party vendor access.

**Expected outcome:** Improved accountability and reduced risk associated with remote connectivity.

### 4.7 Secure Configuration and Change Management

**Principle:** Changes to industrial network components and security configurations must be controlled and documented.

**Design considerations:**

- Maintain an approved configuration baseline.
- Document proposed network and system changes.
- Assess operational and cybersecurity risks before implementation.
- Obtain appropriate authorisation.
- Validate changes through suitable testing.
- Maintain rollback or recovery procedures.
- Record completed changes and their outcomes.

**Expected outcome:** Reduced risk of accidental disruption, unauthorised configuration changes and operational instability.

### 4.8 Security Monitoring and Visibility

**Principle:** Maintain appropriate visibility into security-relevant activities across IT, DMZ and OT environments.

**Design considerations:**

- Collect relevant logs from supported systems.
- Monitor authentication and privileged access activity.
- Review network boundary events.
- Identify suspicious communication patterns.
- Correlate relevant events using a central monitoring platform.
- Preserve evidence for investigation.
- Prefer passive monitoring where active techniques could affect industrial availability.

**Expected outcome:** Improved detection, investigation and response capabilities.

### 4.9 Availability and Operational Safety

**Principle:** Cybersecurity controls must not compromise the safety or reliable operation of industrial processes.

Industrial environments have availability and safety requirements that may differ from conventional IT environments.

**Design considerations:**

- Evaluate operational impact before introducing security controls.
- Avoid disruptive testing against production equipment.
- Consider system performance and resource limitations.
- Use approved maintenance and change procedures.
- Maintain suitable backup and recovery arrangements.
- Coordinate security activities with operational stakeholders.
- Prioritise personnel safety and process stability.

**Expected outcome:** Security improvements that respect industrial operational requirements.

### 4.10 Secure Data Exchange

**Principle:** Business and operational data must move between environments through controlled and authorised mechanisms.

**Design considerations:**

- Identify the business purpose of each data flow.
- Define the source, destination and direction of communication.
- Restrict access to required services and protocols.
- Protect sensitive information during transfer.
- Monitor relevant transfer activity.
- Avoid unnecessary direct access to industrial systems from enterprise applications.

**Expected outcome:** Controlled information exchange without creating unnecessary network exposure.

## 5. Security Requirements by Network Zone

| Network Zone | Primary Security Requirements |
|---|---|
| External Connectivity | Approved connections, restricted exposure and appropriate monitoring |
| Corporate IT | Identity security, endpoint protection, access control and central logging |
| Industrial DMZ | Hardened systems, controlled data exchange and restricted administrative access |
| OT Level 3 | Restricted access, operational monitoring and controlled system administration |
| OT Level 2 | Protected supervisory systems, authorised operator access and monitoring |
| OT Level 1 | Restricted controller access, engineering controls and change management |
| OT Level 0 | Physical and process safety, equipment reliability and appropriate physical protection |

These requirements are conceptual design considerations. Their implementation must be evaluated against actual equipment capabilities, operational constraints and risk.

## 6. Architecture Decision Rules

The following rules will guide future architecture decisions:

1. Every network connection must have a documented purpose.
2. Unnecessary communication between network zones must be restricted.
3. Direct external access to industrial control systems must not be permitted in the conceptual design.
4. The Industrial DMZ must provide controlled communication pathways rather than unrestricted network transit.
5. Administrative access must be restricted to authorised users.
6. Security monitoring must consider the availability requirements of industrial systems.
7. Changes affecting critical OT systems must follow controlled change management.
8. Security controls must be selected according to risk, technical feasibility and operational impact.
9. Architecture decisions must be documented and traceable.
10. No design decision should imply verified security or regulatory compliance without supporting assessment evidence.

## 7. Standards and Reference Alignment

The principles are informed by the following publications and frameworks:

| Reference | Relevance |
|---|---|
| NIST SP 800-82 Rev. 3 | Security guidance for Operational Technology environments |
| ISA/IEC 62443 Series | Industrial automation and control system security |
| ISO/IEC 27001:2022 | Information security management system requirements |
| ISO/IEC 27002:2022 | Information security controls guidance |
| NIST Cybersecurity Framework 2.0 | Cybersecurity risk management outcomes |
| Purdue Enterprise Reference Architecture | Reference model for organising industrial network levels |

These references inform the design. Their inclusion does not establish certification, formal compliance or conformance with every requirement.

## 8. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is a fictional organisation.
- The architecture is conceptual and intended for educational demonstration.
- The design does not represent a verified real-world industrial network.
- Actual network implementation would require technical validation and operational approval.
- Security controls may need modification based on equipment capabilities and vendor requirements.
- Safety and availability take priority over intrusive security testing.
- No real production systems will be tested or modified.

## 9. Conclusion

These architecture design principles establish a consistent security foundation for the SteelWorks Manufacturing Ltd. conceptual industrial network.

They will guide the development of the Purdue-inspired network zones, high-level IT/OT architecture, communication flows and remote access model.

The resulting architecture will provide a structured foundation for the project's subsequent asset identification, risk assessment, monitoring and incident response activities.

## 10. References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology (OT) Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. ISO/IEC 27001:2022: https://www.iso.org/standard/27001
4. NIST Cybersecurity Framework: https://www.nist.gov/cyberframework

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)

**Document History**

| Version | Description |
|---|---|
| 1.0 | Initial architecture design principles document |
