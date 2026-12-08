# Critical Manufacturing Process and Dependency Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Critical Manufacturing Process and Dependency Mapping |
| Document ID | BCDR-02 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to identify the major manufacturing processes within the fictional SteelWorks Manufacturing Ltd. environment and map their dependencies on enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting services.

Manufacturing processes rely on interconnected systems. A disruption affecting one system may influence several downstream operations.

Understanding these dependencies helps the organisation:

- Identify critical manufacturing processes.
- Understand relationships between production stages.
- Identify supporting IT and OT assets.
- Recognise single points of failure.
- Assess cascading disruption scenarios.
- Establish recovery priorities.
- Improve business continuity planning.
- Support disaster recovery planning.
- Identify security monitoring requirements.

This document presents a conceptual manufacturing process and technology dependency model. It is not a representation of any real steel plant.

## 3. Scope

The mapping covers the following manufacturing stages:

1. Raw Material Handling.
2. Iron Making.
3. Steel Making.
4. Continuous Casting.
5. Rolling and Finishing.
6. Quality Control.
7. Warehouse and Dispatch.

It also considers supporting technology:

- Enterprise resource planning.
- Identity and access management.
- SCADA.
- HMI.
- PLCs.
- Engineering workstations.
- Industrial historian.
- Enterprise and industrial networks.
- OT Security Gateway.
- Security monitoring.
- Backup and recovery infrastructure.

## 4. Manufacturing Process Overview

The fictional manufacturing workflow is represented as follows:

```text
Raw Material Handling
        |
        v
    Iron Making
        |
        v
    Steel Making
        |
        v
 Continuous Casting
        |
        v
 Rolling and Finishing
        |
        v
   Quality Control
        |
        v
 Warehouse and Dispatch
```

This is a simplified educational process model. Actual steel manufacturing routes, equipment arrangements and process dependencies vary by facility and production technology.

## 5. Manufacturing Process Register

| Process ID | Manufacturing Stage | Description | Proposed Criticality |
|---|---|---|---|
| MP-01 | Raw Material Handling | Receiving, storage and movement of raw materials | High |
| MP-02 | Iron Making | Production of molten iron through the applicable ironmaking process | Critical |
| MP-03 | Steel Making | Processing and refining of steel | Critical |
| MP-04 | Continuous Casting | Converting molten steel into semi-finished products | Critical |
| MP-05 | Rolling and Finishing | Processing semi-finished products into required dimensions and forms | Critical |
| MP-06 | Quality Control | Inspection and verification of product characteristics | High |
| MP-07 | Warehouse and Dispatch | Storage, identification and shipment of finished products | High |

Criticality classifications are preliminary and illustrative.

## 6. Process Dependency Mapping

### 6.1 MP-01: Raw Material Handling

**Process Description**

Raw material handling supports the receiving, storage, movement and preparation of materials required for manufacturing.

**Representative Dependencies**

- Material handling equipment.
- Industrial control systems.
- Operator interfaces.
- Industrial network connectivity.
- Inventory and enterprise management systems.
- Operational personnel.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-OT-001 | Industrial SCADA infrastructure | Process supervision |
| SWM-OT-003 | SCADA system | Supervisory visibility |
| SWM-OT-004 | HMI infrastructure | Operator interaction |
| SWM-OT-006 | PLC infrastructure | Industrial control |
| SWM-NET-004 | OT network infrastructure | Industrial communication |
| SWM-IT-001 | ERP system | Business and material information |

**Potential Disruption Consequences**

- Reduced visibility of material movement.
- Disruption to material coordination.
- Delays affecting downstream manufacturing.
- Inventory information inconsistencies.

**Continuity Considerations**

- Maintain approved operational contingency procedures.
- Preserve essential material and inventory information.
- Coordinate restoration with operations.
- Verify communication and control integrity before returning affected systems to service.

### 6.2 MP-02: Iron Making

**Process Description**

Iron making represents the production of molten iron through the applicable industrial process.

**Representative Dependencies**

- Process control infrastructure.
- Supervisory control.
- Operator interfaces.
- Industrial communication networks.
- Engineering support.
- Approved operational procedures.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-OT-003 | SCADA system | Process supervision |
| SWM-OT-004 | HMI infrastructure | Operator interaction |
| SWM-OT-005 | Engineering workstation | Engineering support |
| SWM-OT-006 | PLC infrastructure | Process control |
| SWM-NET-004 | OT network infrastructure | Industrial connectivity |
| SWM-SEC-003 | Industrial monitoring infrastructure | Security visibility |

**Potential Disruption Consequences**

- Reduced process visibility.
- Loss of supervisory capability.
- Potential manufacturing interruption.
- Increased dependence on approved operational procedures.

**Continuity Considerations**

- Prioritise personnel and process safety.
- Follow approved operating and contingency procedures.
- Engage OT Operations and engineering.
- Verify system integrity before resuming affected activities.

### 6.3 MP-03: Steel Making

**Process Description**

Steel making involves processing and refining molten iron and other permitted inputs to produce steel meeting defined production requirements.

**Representative Dependencies**

- Industrial controllers.
- SCADA and HMI.
- Engineering workstations.
- Industrial networks.
- Production data systems.
- Operational engineering support.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-OT-002 | Industrial historian | Production information |
| SWM-OT-003 | SCADA system | Supervisory control |
| SWM-OT-004 | HMI infrastructure | Operator interaction |
| SWM-OT-005 | Engineering workstation | Engineering activities |
| SWM-OT-006 | PLC infrastructure | Process control |
| SWM-NET-004 | OT network infrastructure | Communication |

**Potential Disruption Consequences**

- Reduced process monitoring.
- Loss of access to production information.
- Engineering or supervisory disruption.
- Potential production interruption.

**Continuity Considerations**

- Coordinate all recovery activities with authorised operational personnel.
- Verify engineering configuration integrity.
- Preserve available process and security evidence.
- Validate restored services before operational acceptance.

### 6.4 MP-04: Continuous Casting

**Process Description**

Continuous casting represents the conversion of molten steel into semi-finished products.

**Representative Dependencies**

- Industrial controllers.
- Supervisory systems.
- Operator interfaces.
- Engineering support.
- Industrial network connectivity.
- Process information and monitoring.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-OT-002 | Industrial historian | Process information |
| SWM-OT-003 | SCADA system | Supervisory visibility |
| SWM-OT-004 | HMI infrastructure | Operator interaction |
| SWM-OT-005 | Engineering workstation | Engineering support |
| SWM-OT-006 | PLC infrastructure | Industrial control |
| SWM-NET-004 | OT network infrastructure | Industrial communication |

**Potential Disruption Consequences**

- Loss of process visibility.
- Reduced access to operational information.
- Potential interruption to casting activities.
- Increased operational and safety concerns.

**Continuity Considerations**

- Personnel and process safety take priority.
- Follow approved process-specific emergency procedures.
- Involve OT Operations and engineering.
- Validate industrial system integrity before returning to service.

### 6.5 MP-05: Rolling and Finishing

**Process Description**

Rolling and finishing processes transform semi-finished steel products into specified finished products.

**Representative Dependencies**

- Industrial control systems.
- Operator interfaces.
- Production monitoring.
- Quality information.
- Engineering support.
- Network connectivity.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-OT-002 | Industrial historian | Production information |
| SWM-OT-003 | SCADA system | Process supervision |
| SWM-OT-004 | HMI infrastructure | Operator interaction |
| SWM-OT-005 | Engineering workstation | Engineering support |
| SWM-OT-006 | PLC infrastructure | Process control |
| SWM-IT-003 | Enterprise server infrastructure | Supporting business applications |

**Potential Disruption Consequences**

- Production delays.
- Reduced process visibility.
- Inconsistent production information.
- Delayed completion of customer orders.

**Continuity Considerations**

- Maintain approved operational contingency arrangements.
- Verify production information integrity.
- Coordinate recovery with operations and engineering.
- Validate relevant systems before resuming affected activities.

### 6.6 MP-06: Quality Control

**Process Description**

Quality control supports the inspection, verification and documentation of product characteristics.

**Representative Dependencies**

- Quality management applications.
- Production information.
- Historian data.
- Enterprise servers.
- Identity services.
- Network connectivity.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-IT-001 | ERP system | Business and product information |
| SWM-IT-002 | Identity infrastructure | User authentication |
| SWM-IT-003 | Enterprise servers | Application services |
| SWM-OT-002 | Industrial historian | Production information |
| SWM-NET-001 | Enterprise network | Business connectivity |

**Potential Disruption Consequences**

- Reduced access to quality records.
- Delayed product verification.
- Data integrity concerns.
- Delayed product release.

**Continuity Considerations**

- Protect quality and production records.
- Verify data integrity after recovery.
- Maintain approved alternative documentation procedures where available.
- Confirm required information before product release.

### 6.7 MP-07: Warehouse and Dispatch

**Process Description**

Warehouse and dispatch activities support the storage, identification, allocation and shipment of finished products.

**Representative Dependencies**

- ERP.
- Inventory management.
- Warehouse applications.
- Enterprise network.
- Identity infrastructure.
- Logistics information.

**Potential Supporting Assets**

| Asset ID | Asset | Dependency |
|---|---|---|
| SWM-IT-001 | ERP system | Inventory and order management |
| SWM-IT-002 | Identity infrastructure | Authentication |
| SWM-IT-003 | Enterprise servers | Business applications |
| SWM-NET-001 | Enterprise network | Business connectivity |
| SWM-INF-001 | Virtualisation infrastructure | Hosted application support |

**Potential Disruption Consequences**

- Inventory visibility loss.
- Shipment coordination delays.
- Order processing disruption.
- Potential customer delivery delays.

**Continuity Considerations**

- Preserve order and inventory information.
- Verify business application recovery.
- Validate restored records before normal dispatch processing.
- Coordinate alternative logistics arrangements when authorised.

## 7. Supporting Technology Dependency Register

The following table identifies important shared technology dependencies.

| Technology ID | Supporting Technology | Related Assets | Supported Functions |
|---|---|---|---|
| DEP-TECH-01 | Enterprise identity services | SWM-IT-002 | Enterprise management, business applications |
| DEP-TECH-02 | ERP and business applications | SWM-IT-001 | Quality, inventory, warehouse and dispatch |
| DEP-TECH-03 | Enterprise server infrastructure | SWM-IT-003 | Business applications and supporting services |
| DEP-TECH-04 | Industrial historian | SWM-OT-002 | Production information and quality |
| DEP-TECH-05 | SCADA infrastructure | SWM-OT-003 | Manufacturing supervision |
| DEP-TECH-06 | HMI infrastructure | SWM-OT-004 | Operator interaction |
| DEP-TECH-07 | Engineering workstation | SWM-OT-005 | Engineering and configuration activities |
| DEP-TECH-08 | PLC infrastructure | SWM-OT-006 | Industrial process control |
| DEP-TECH-09 | Industrial network | SWM-NET-004 | OT communications |
| DEP-TECH-10 | Security monitoring | SWM-SEC-001, SWM-SEC-003 | Security visibility and detection |
| DEP-TECH-11 | Backup infrastructure | SWM-IT-008, SWM-INF-004 | Data and system recovery |
| DEP-TECH-12 | Virtualisation infrastructure | SWM-INF-001 | Hosted enterprise and supporting services |

The asset references are based on the project's representative asset inventory.

## 8. Shared Service Dependencies

Some technology services may support multiple manufacturing and business functions.

Examples include:

### 8.1 Identity Services

Enterprise identity services may support authentication and authorisation across multiple applications.

Their disruption can affect access to several business systems simultaneously.

Industrial control systems may have separate authentication mechanisms and operational dependencies; these must be assessed independently.

### 8.2 Network Infrastructure

Network infrastructure supports communication between enterprise systems, industrial systems and monitoring platforms.

A disruption affecting a shared network component may have consequences beyond one manufacturing process.

### 8.3 Virtualisation Infrastructure

A virtualisation platform may host multiple business and supporting services.

A failure can therefore affect several dependent applications.

### 8.4 Backup Infrastructure

Backup services support the recovery of essential systems and information.

A backup infrastructure compromise may affect multiple recovery activities.

### 8.5 Security Monitoring

Security monitoring provides visibility into potential cybersecurity incidents.

Monitoring failure may reduce the organisation's ability to detect, investigate and respond to disruptions.

## 9. Dependency and Cascading Failure Scenarios

The following scenarios illustrate how a disruption can affect multiple functions.

| Scenario ID | Initial Disruption | Potential Downstream Consequences | Related Risks |
|---|---|---|---|
| CD-01 | Enterprise identity failure | Reduced access to multiple business applications | R-01 |
| CD-02 | Enterprise server disruption | ERP, business information and supporting services affected | R-02, R-15 |
| CD-03 | Industrial network disruption | Communication and visibility across affected OT systems reduced | R-04, R-12 |
| CD-04 | SCADA/HMI disruption | Supervisory visibility and operator interaction affected | R-05, R-06 |
| CD-05 | Engineering workstation compromise | Engineering activity and configuration integrity affected | R-07, R-08 |
| CD-06 | Backup infrastructure compromise | Recovery of dependent systems becomes more difficult | R-03 |
| CD-07 | Monitoring infrastructure failure | Reduced visibility across supported IT/OT environments | R-10 |
| CD-08 | Historian disruption | Production history and supporting quality information affected | R-11 |

These scenarios describe potential dependencies, not confirmed failure propagation in an actual plant.

## 10. Single Points of Failure Considerations

A single point of failure is a component whose failure may disrupt a dependent service when no adequate alternative is available.

The following are potential areas requiring further assessment.

| Area | Potential Dependency Concern | Assessment Requirement |
|---|---|---|
| Identity Services | Multiple business services may rely on a shared identity platform | Review resilience and approved emergency access |
| Enterprise Network | Shared connectivity may affect several business applications | Review network resilience |
| OT Network | Shared industrial communication infrastructure may affect multiple systems | Review segmentation and redundancy |
| Virtualisation | Multiple hosted services may depend on one platform | Review infrastructure resilience |
| Backup Infrastructure | Shared backup services may affect several recovery activities | Review isolation and recovery alternatives |
| Security Monitoring | Centralised monitoring may create visibility dependencies | Review monitoring resilience and alternative telemetry |

These are potential dependency concerns, not confirmed single points of failure.

## 11. Dependency Mapping Matrix

The following matrix provides a simplified overview of process dependencies.

| Manufacturing Function | OT Control | SCADA/HMI | Historian | ERP / IT | Network | Security Monitoring |
|---|---|---|---|---|---|---|
| Raw Material Handling | High | High | Medium | High | High | Medium |
| Iron Making | High | High | High | Medium | High | Medium |
| Steel Making | High | High | High | Medium | High | Medium |
| Continuous Casting | High | High | High | Medium | High | Medium |
| Rolling and Finishing | High | High | High | Medium | High | Medium |
| Quality Control | Low | Medium | High | High | High | Medium |
| Warehouse and Dispatch | Low | Low | Medium | High | High | Medium |

Dependency ratings are qualitative planning assumptions. They do not represent measured technical dependencies.

## 12. Recovery Planning Implications

Dependency mapping should influence recovery planning.

The organisation should consider:

- Identifying shared technology services.
- Prioritising dependencies that support multiple critical functions.
- Protecting essential configuration and operational information.
- Establishing recovery procedures for shared infrastructure.
- Validating upstream services before dependent applications.
- Coordinating IT and OT recovery.
- Confirming operational acceptance before manufacturing resumes.
- Identifying alternative approved arrangements where available.

Recovery sequences must be determined by actual architecture, safety requirements, system dependencies and operational authority.

## 13. Relationship with Other Project Documents

| Project Document | Relationship |
|---|---|
| Asset Register | Provides the representative asset identifiers |
| Asset Dependency Matrix | Provides supporting asset relationship analysis |
| Business Impact Analysis | Defines critical business functions and disruption impacts |
| Risk Register | Identifies cybersecurity risks affecting dependencies |
| Industrial Network Architecture | Defines conceptual IT/OT communication boundaries |
| Incident Response Plan | Defines response to incidents affecting dependent systems |
| Disaster Recovery Plan | Defines technology restoration procedures |
| Backup and Restoration Strategy | Defines backup and restoration requirements |

## 14. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- Manufacturing processes are simplified and representative.
- Actual process routes vary by facility.
- Asset relationships are conceptual.
- No real industrial network has been inspected.
- No production dependency testing has been performed.
- No single point of failure has been confirmed.
- All recovery implications require operational and engineering review.

## 15. References

1. ISO 22301:2019 — Business Continuity Management Systems.
2. ISO/IEC 27001:2022 — Information Security Management Systems.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security.
4. NIST Cybersecurity Framework 2.0.
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

## 16. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial critical manufacturing process and dependency mapping | Durvank Shashank Mhatre |

---

**End of Document**
