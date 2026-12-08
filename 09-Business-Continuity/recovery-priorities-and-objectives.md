# Recovery Priorities and Objectives

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Recovery Priorities and Objectives |
| Document ID | BCDR-07 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to establish a proposed framework for prioritising the recovery of critical business functions, manufacturing processes, IT infrastructure and industrial OT systems following a disruptive event.

It defines recovery prioritisation principles and explains how the following metrics should be considered:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Maximum Tolerable Period of Disruption (MTPD).

The document supports coordinated recovery planning across business operations, enterprise IT, industrial OT and cybersecurity functions.

All recovery priorities and example values in this document are illustrative planning assumptions, not approved organisational targets or measured recovery achievements.

## 3. Scope

This document covers:

| Area | Recovery Considerations |
|---|---|
| Manufacturing | Production process dependencies and operational readiness |
| Enterprise IT | ERP, identity services, servers and applications |
| Industrial OT | PLC, SCADA, HMI, historian and engineering support |
| Network Infrastructure | Enterprise connectivity, Industrial DMZ and OT network boundaries |
| Cybersecurity | Wazuh, Suricata, monitoring and incident response capabilities |
| Backup Infrastructure | Backup repositories and trusted recovery sources |
| Business Operations | Quality, warehouse, logistics and dispatch |
| External Dependencies | Suppliers, vendors and essential service providers |

## 4. Recovery Prioritisation Principles

Recovery prioritisation should consider:

1. Personnel and process safety.
2. Business Impact Analysis results.
3. Manufacturing process dependencies.
4. Asset criticality.
5. Availability of trusted recovery sources.
6. IT and OT infrastructure dependencies.
7. Cybersecurity risks.
8. Data integrity requirements.
9. Operational readiness.
10. Management and technical authorisation.

A system classified as critical does not automatically become the first system to restore.

Recovery order must consider the dependencies and safety requirements of the complete environment.

## 5. Recovery Objective Definitions

### 5.1 Recovery Time Objective (RTO)

RTO is the target time within which a business function or service should be restored following a disruption.

Example:

If an application has an illustrative RTO of 8 hours, the recovery planning target is to restore that service within the defined 8-hour period.

This does not mean the service has actually been restored within that period.

### 5.2 Recovery Point Objective (RPO)

RPO is the target maximum period of data loss measured in time.

Example:

If a business database has an illustrative RPO of 2 hours, recovery planning aims to limit data loss to information created within the preceding 2-hour period.

### 5.3 Maximum Tolerable Period of Disruption (MTPD)

MTPD is the maximum period a business function can be disrupted before the resulting consequences become unacceptable to the organisation.

MTPD should be determined through business impact assessment and management review.

### 5.4 Actual Recovery Time

Actual recovery time is the time required to restore a service during a real recovery activity or controlled exercise.

### 5.5 Actual Recovery Point

Actual recovery point identifies the point in time to which data was successfully restored.

Actual recovery results must be supported by evidence.

## 6. Relationship Between RTO, RPO and MTPD

These metrics serve different purposes.

| Metric | Primary Question |
|---|---|
| RTO | How quickly should the service be restored? |
| RPO | How much data loss is acceptable? |
| MTPD | How long can the business function tolerate disruption? |
| Actual Recovery Time | How long did restoration actually take? |
| Actual Recovery Point | How much data was actually recovered? |

Recovery objectives should be established so that planned recovery arrangements support the organisation's business impact requirements.

An RTO should generally be shorter than the corresponding MTPD, with an appropriate operational margin.

## 7. Recovery Priority Classification

The following classification is proposed for this project.

| Priority | Classification | Description |
|---|---|---|
| P1 | Critical | Essential functions where disruption can create severe business or manufacturing consequences |
| P2 | High | Important functions requiring prioritised restoration |
| P3 | Medium | Supporting functions that can tolerate a greater degree of disruption |
| P4 | Low | Non-essential functions with limited immediate operational impact |

These are recovery planning priorities, not the same as cybersecurity alert priorities or risk severity ratings.

## 8. Business Function Recovery Priorities

The following table is based on the preliminary Business Impact Analysis.

| BIA ID | Business Function | Proposed Priority | Recovery Consideration |
|---|---|---|---|
| BIA-01 | Raw Material Handling | P2 – High | Availability of material handling systems and supporting infrastructure |
| BIA-02 | Iron Making | P1 – Critical | Operational safety and controlled restoration of supporting systems |
| BIA-03 | Steel Making | P1 – Critical | Process dependencies and operational readiness |
| BIA-04 | Continuous Casting | P1 – Critical | Coordination with upstream and downstream manufacturing processes |
| BIA-05 | Rolling and Finishing | P1 – Critical | Production dependencies and validated operational readiness |
| BIA-06 | Quality Management | P2 – High | Availability of quality data and supporting applications |
| BIA-07 | Warehouse and Dispatch | P2 – High | Inventory, logistics and dispatch coordination |
| BIA-08 | Enterprise Management | P2 – High | Availability of business applications and identity services |
| BIA-09 | Cybersecurity Monitoring | P2 – High | Security visibility and incident investigation capability |
| BIA-10 | Backup and Recovery | P1 – Critical | Availability and integrity of trusted recovery sources |

The priorities are illustrative. Actual recovery decisions must be approved by appropriate business and operational owners.

## 9. Illustrative Recovery Objectives

The following values are proposed examples for demonstrating recovery planning.

They have not been approved by a real organisation, measured through recovery exercises or demonstrated through production recovery.

| BIA ID | Business Function | Illustrative RTO | Illustrative RPO |
|---|---|---:|---:|
| BIA-01 | Raw Material Handling | 8 hours | 4 hours |
| BIA-02 | Iron Making | 4 hours | 1 hour |
| BIA-03 | Steel Making | 4 hours | 1 hour |
| BIA-04 | Continuous Casting | 4 hours | 1 hour |
| BIA-05 | Rolling and Finishing | 8 hours | 2 hours |
| BIA-06 | Quality Management | 8 hours | 4 hours |
| BIA-07 | Warehouse and Dispatch | 12 hours | 4 hours |
| BIA-08 | Enterprise Management | 8 hours | 4 hours |
| BIA-09 | Cybersecurity Monitoring | 4 hours | 1 hour |
| BIA-10 | Backup and Recovery | 4 hours | 1 hour |

These values are illustrative planning assumptions. They should not be interpreted as technically achievable or operationally approved targets.

In particular, manufacturing recovery objectives must be assessed against process safety, equipment conditions and approved operating procedures.

## 10. Illustrative MTPD Considerations

The following table provides qualitative MTPD planning categories.

| Business Function | Illustrative MTPD Category | Reason |
|---|---|---|
| Raw Material Handling | Short | Material availability affects manufacturing continuity |
| Iron Making | Very Short | Significant manufacturing and operational dependencies |
| Steel Making | Very Short | Critical process dependencies |
| Continuous Casting | Very Short | Strong dependency on upstream and downstream processes |
| Rolling and Finishing | Short | Production and delivery impact |
| Quality Management | Short | Product quality and release decisions |
| Warehouse and Dispatch | Moderate | Inventory and logistics disruption |
| Enterprise Management | Moderate | Business coordination and administrative impact |
| Cybersecurity Monitoring | Short | Reduced visibility can increase security exposure |
| Backup and Recovery | Very Short | Recovery capability depends on trusted backup availability |

These categories are qualitative and illustrative. Actual MTPD values require business-owner assessment.

## 11. Technology Asset Recovery Priorities

The asset identifiers below correspond to the project's representative asset register.

| Asset ID | Representative Asset | Recovery Priority | Recovery Consideration |
|---|---|---|---|
| SWM-IT-001 | ERP System | High | Business application and data recovery |
| SWM-IT-002 | Active Directory | Critical | Identity and authentication dependencies |
| SWM-IT-003 | File Server | High | Business information availability |
| SWM-IT-004 | Database Server | Critical | Application and data dependencies |
| SWM-IT-005 | Email and Collaboration | Medium | Business communication |
| SWM-IT-006 | Virtualisation Infrastructure | Critical | Hosting dependencies |
| SWM-OT-001 | SCADA Server | Critical | Industrial supervisory operations |
| SWM-OT-002 | HMI Systems | Critical | Operator visibility and interaction |
| SWM-OT-003 | PLC Controllers | Critical | Industrial control functionality |
| SWM-OT-004 | Engineering Workstation | High | Authorised engineering support |
| SWM-OT-005 | Industrial Historian | High | Process data availability |
| SWM-OT-006 | Manufacturing Execution System | High | Production coordination |
| SWM-SEC-001 | Wazuh SIEM | High | Security monitoring and investigation |
| SWM-SEC-002 | Suricata IDS | High | Network threat visibility |
| SWM-INF-001 | Backup Server | Critical | Recovery source availability |

This table is a representative subset, not a replacement for the complete 31-asset register.

Asset recovery priority should be reviewed against actual dependencies and the incident context.

## 12. Manufacturing Process Dependencies

Manufacturing recovery should account for the following conceptual process chain:

**Raw Material Handling → Iron Making → Steel Making → Continuous Casting → Rolling and Finishing → Quality Control → Warehouse and Dispatch**

Recovery considerations include:

- Upstream process availability.
- Downstream process readiness.
- Material availability.
- Industrial control system integrity.
- Equipment condition.
- Quality requirements.
- Operator readiness.
- Approved process safety conditions.

A downstream function should not be restarted simply because its supporting IT system is available.

## 13. Shared Technology Dependencies

Several business and manufacturing functions depend on shared technology services.

| Shared Dependency | Dependent Functions | Recovery Importance |
|---|---|---|
| Identity Services | Enterprise IT and authorised supporting systems | Critical |
| Network Infrastructure | IT, Industrial DMZ and OT communication | Critical |
| Virtualisation Infrastructure | Hosted business and supporting services | Critical |
| Backup Infrastructure | Enterprise and industrial recovery | Critical |
| Cybersecurity Monitoring | Incident detection and recovery assurance | High |
| Time Synchronisation | Logging and event correlation | High |
| Database Services | Business applications and reporting | High |
| Power and Environmental Support | IT and OT infrastructure | Critical |

These dependencies must be considered before finalising recovery order.

## 14. Recovery Dependency Matrix

| Recovery Component | Required Dependency | Validation Requirement |
|---|---|---|
| ERP | Identity, database, network and hosting | Application and data validation |
| Wazuh | Hosting, network, storage and log sources | Alert and log ingestion validation |
| Suricata | Sensor connectivity and traffic visibility | Sensor health and traffic visibility validation |
| SCADA | Approved OT infrastructure and engineering support | Operational and engineering validation |
| HMI | Approved control-system communication | Operator and engineering validation |
| Historian | Data sources, storage and network communication | Data integrity and availability validation |
| Engineering Workstation | Approved software, configurations and access | Engineering validation |
| Backup Repository | Storage, access controls and integrity mechanisms | Backup verification and recovery validation |

## 15. Recovery Decision-Making

Recovery decisions should consider the following sequence:

1. Confirm personnel and process safety.
2. Assess the disruption and affected functions.
3. Identify critical assets and dependencies.
4. Determine whether systems are trustworthy.
5. Identify available recovery sources.
6. Confirm recovery objectives and priorities.
7. Obtain required technical and operational approvals.
8. Perform authorised restoration.
9. Validate system integrity and functionality.
10. Obtain business or operational acceptance.

A recovery priority must never be used as justification for bypassing safety or security controls.

## 16. Recovery Objective Ownership

| Objective Area | Responsible Function |
|---|---|
| Manufacturing RTO/RPO | Manufacturing Management |
| Enterprise IT RTO/RPO | IT Infrastructure Management |
| Industrial OT recovery requirements | OT Operations and Engineering |
| Backup and restoration requirements | Backup Administration |
| Cybersecurity monitoring recovery | Information Security Management |
| Business application recovery | Relevant Application Owners |
| Overall business continuity priorities | Business Continuity Manager |
| Management approval | Authorised Senior Management |

Objective owners should validate assumptions and maintain supporting evidence.

## 17. Recovery Objective Validation

Proposed validation activities include:

| Test ID | Validation Activity | Expected Evidence |
|---|---|---|
| ROV-01 | Review business function priorities | Approved priority assessment |
| ROV-02 | Review RTO assumptions | Business-owner validation |
| ROV-03 | Review RPO assumptions | Data recovery requirements |
| ROV-04 | Review MTPD considerations | Business impact assessment |
| ROV-05 | Review technology dependencies | Dependency validation record |
| ROV-06 | Review backup recovery capability | Restoration evidence |
| ROV-07 | Conduct controlled IT recovery exercise | Actual recovery measurement |
| ROV-08 | Conduct OT recovery tabletop exercise | Operational decision and validation records |
| ROV-09 | Review recovery objective ownership | Responsibility confirmation |
| ROV-10 | Review outstanding recovery gaps | Corrective action register |

Actual RTO and RPO performance must only be reported after a suitable recovery exercise or real recovery event supported by evidence.

## 18. Recovery Objective Review and Maintenance

Recovery objectives should be reviewed when:

- Manufacturing processes change.
- Critical assets are added or removed.
- Business priorities change.
- IT or OT architecture changes.
- Significant supplier dependencies change.
- Backup capabilities change.
- Recovery exercises identify weaknesses.
- Major incidents reveal new recovery requirements.

Changes should be documented and reviewed by the relevant business and technical owners.

## 19. Limitations and Disclaimer

- SteelWorks Manufacturing Ltd. is fictional.
- Recovery priorities are proposed educational assessments.
- RTO and RPO values are illustrative, not approved targets.
- MTPD categories are qualitative planning assumptions.
- No actual recovery performance has been measured.
- No production recovery has been performed.
- Actual objectives require management and business-owner approval.
- Industrial recovery must follow approved operational and safety procedures.
- No certification or compliance claim is made.

## 20. References

1. Business Impact Analysis — BCDR-02.
2. Critical Process and Dependency Mapping — BCDR-03.
3. Business Continuity Policy — BCDR-03.
4. Business Continuity Plan — BCDR-04.
5. Disaster Recovery Plan — BCDR-05.
6. Backup and Restoration Strategy — BCDR-06.
7. Industrial Cybersecurity Asset Register — Project Folder 03.
8. Industrial Cybersecurity Risk Register — Project Folder 04.
9. ISO 22301:2019 — Business Continuity Management Systems.
10. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

## 21. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial proposed recovery priorities and objectives | Durvank Shashank Mhatre |

---

**End of Document**
