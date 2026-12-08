# Business Impact Analysis (BIA)

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Business Impact Analysis |
| Document ID | BCDR-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this Business Impact Analysis (BIA) is to identify critical business and manufacturing functions within the fictional SteelWorks Manufacturing Ltd. environment and evaluate the potential consequences of their disruption.

The assessment considers the relationship between manufacturing operations, enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting services.

The BIA provides a foundation for:

- Identifying critical business functions.
- Understanding operational dependencies.
- Evaluating disruption impacts.
- Establishing recovery priorities.
- Defining proposed RTO and RPO requirements.
- Supporting business continuity planning.
- Supporting disaster recovery planning.
- Identifying critical IT and OT assets.
- Improving organisational resilience.

This is a preliminary educational assessment based on a fictional organisation. The results are illustrative and must not be treated as actual manufacturing requirements.

## 3. Scope

The BIA covers the following business and technology environments:

| Environment | Included Areas |
|---|---|
| Manufacturing | Raw materials, iron making, steel making, casting, rolling and finishing |
| Enterprise IT | ERP, identity services, business applications and servers |
| Industrial OT | SCADA, HMI, PLCs, engineering workstations and historian |
| Network Infrastructure | Enterprise network, industrial network and security gateways |
| Cybersecurity | Security monitoring, endpoint protection and incident response |
| Data Infrastructure | Backup systems, business information and industrial configurations |
| Supporting Operations | Quality management, warehouse, logistics and dispatch |

## 4. Business Impact Analysis Methodology

The assessment follows these stages:

1. Identify business and manufacturing functions.
2. Identify supporting systems and assets.
3. Identify dependencies between functions.
4. Identify representative disruption scenarios.
5. Evaluate potential disruption impacts.
6. Assess business criticality.
7. Establish proposed recovery priorities.
8. Define illustrative recovery objectives.
9. Identify continuity and recovery requirements.
10. Document assumptions and assessment limitations.

## 5. Impact Categories

The following categories are used to evaluate potential disruption consequences.

| Impact Category | Description |
|---|---|
| Safety | Potential consequences for personnel and process safety |
| Operational | Disruption to manufacturing and essential operations |
| Financial | Potential production losses, recovery expenses and business costs |
| Regulatory and Legal | Potential failure to meet applicable legal or contractual obligations |
| Reputational | Loss of confidence among customers, suppliers and stakeholders |
| Data Integrity | Loss, corruption or unauthorised modification of information |
| Confidentiality | Unauthorised disclosure of business or engineering information |
| Supply Chain | Disruption to materials, suppliers, logistics and customer deliveries |

Safety and operational availability receive particular attention because industrial environments support physical manufacturing processes.

## 6. Impact Rating Methodology

The following qualitative scale is used.

| Rating | Classification | Description |
|---|---|---|
| 1 | Negligible | Limited disruption with minimal business consequences |
| 2 | Minor | Manageable disruption affecting a limited function |
| 3 | Moderate | Noticeable disruption requiring coordinated response |
| 4 | Major | Significant disruption affecting critical operations |
| 5 | Severe | Extensive disruption with potentially unacceptable consequences |

Ratings are illustrative and must be reviewed against actual organisational conditions.

## 7. Business and Manufacturing Function Register

The following functions represent the major activities of the fictional steel manufacturing organisation.

| Function ID | Business or Manufacturing Function | Description | Proposed Criticality |
|---|---|---|---|
| BIA-01 | Raw Material Handling | Management of incoming materials and material movement | High |
| BIA-02 | Iron Making | Coordination of iron production operations | Critical |
| BIA-03 | Steel Making | Coordination of steel production operations | Critical |
| BIA-04 | Continuous Casting | Management of casting operations | Critical |
| BIA-05 | Rolling and Finishing | Coordination of rolling and finishing activities | Critical |
| BIA-06 | Quality Management | Management of production quality information | High |
| BIA-07 | Warehouse and Dispatch | Finished goods storage and logistics | High |
| BIA-08 | Enterprise Management | Business administration and enterprise applications | High |
| BIA-09 | Cybersecurity Monitoring | Security event detection and investigation | High |
| BIA-10 | Backup and Recovery | Protection and restoration of essential information and systems | Critical |

Criticality classifications are preliminary portfolio assumptions, not formally approved business classifications.

## 8. Business Impact Assessment Matrix

The following matrix provides illustrative impact ratings for each function.

| Function ID | Safety | Operational | Financial | Data Integrity | Supply Chain | Overall Impact |
|---|---:|---:|---:|---:|---:|---|
| BIA-01 | 3 | 4 | 4 | 2 | 4 | Major |
| BIA-02 | 5 | 5 | 5 | 4 | 4 | Severe |
| BIA-03 | 5 | 5 | 5 | 4 | 4 | Severe |
| BIA-04 | 5 | 5 | 5 | 4 | 4 | Severe |
| BIA-05 | 4 | 5 | 5 | 4 | 5 | Severe |
| BIA-06 | 2 | 3 | 3 | 5 | 3 | Major |
| BIA-07 | 2 | 3 | 4 | 4 | 5 | Major |
| BIA-08 | 2 | 4 | 4 | 4 | 3 | Major |
| BIA-09 | 2 | 3 | 3 | 4 | 3 | Major |
| BIA-10 | 3 | 5 | 5 | 5 | 4 | Severe |

The ratings represent potential impact if the relevant function is disrupted. Actual impact will depend on the incident, operating conditions, available alternatives and duration of disruption.

## 9. Business and Technology Dependencies

Critical manufacturing functions depend on multiple supporting systems.

| Function ID | Representative Supporting Assets | Dependency |
|---|---|---|
| BIA-01 | SWM-OT-001, SWM-OT-003, SWM-NET-004 | Industrial monitoring and communication |
| BIA-02 | SWM-OT-003, SWM-OT-004, SWM-OT-006 | Supervisory and control infrastructure |
| BIA-03 | SWM-OT-003, SWM-OT-004, SWM-OT-006 | Supervisory and control infrastructure |
| BIA-04 | SWM-OT-003, SWM-OT-004, SWM-OT-006 | Industrial control and process visibility |
| BIA-05 | SWM-OT-003, SWM-OT-004, SWM-OT-006 | Industrial control and production coordination |
| BIA-06 | SWM-IT-003, SWM-OT-002 | Business applications and production information |
| BIA-07 | SWM-IT-001, SWM-IT-003, SWM-NET-001 | ERP and enterprise connectivity |
| BIA-08 | SWM-IT-001, SWM-IT-002, SWM-IT-003 | Enterprise applications and identity services |
| BIA-09 | SWM-SEC-001, SWM-SEC-002, SWM-SEC-003 | Security monitoring and detection |
| BIA-10 | SWM-IT-008, SWM-INF-004, SWM-NET-003 | Backup and supporting infrastructure |

These are conceptual relationships based on the project's asset register. Actual system dependencies require verification.

## 10. Disruption Scenario Assessment

The following scenarios illustrate potential business impacts.

### BIA-SC-01: Enterprise Ransomware Incident

**Scenario:** Enterprise servers and business applications become unavailable following a ransomware incident.

Potential impacts:

- ERP access disruption.
- Loss of access to business information.
- Disruption to warehouse and dispatch coordination.
- Reduced business visibility.
- Potential production coordination difficulties.

Required considerations:

- Isolate affected enterprise systems through authorised IT procedures.
- Preserve investigation evidence.
- Assess backup integrity.
- Restore services from trusted recovery sources.
- Verify system security before returning services to operation.

Related risks: R-02, R-03, R-15.

### BIA-SC-02: Industrial Network Disruption

**Scenario:** Communication across an industrial network segment becomes unavailable.

Potential impacts:

- Reduced visibility of industrial operations.
- Loss of communication between supported systems.
- Potential disruption to manufacturing activities.
- Increased operational uncertainty.

Required considerations:

- Coordinate with OT Operations.
- Determine the affected network boundaries.
- Assess the safety and operational implications.
- Restore communication through approved engineering procedures.

Related risks: R-04, R-12.

### BIA-SC-03: SCADA or HMI Service Disruption

**Scenario:** Supervisory control or operator interface services become unavailable.

Potential impacts:

- Reduced process visibility.
- Disruption to operator interaction.
- Increased dependence on approved local operational procedures.
- Potential production interruption.

Required considerations:

- Engage authorised OT Operations and engineering personnel.
- Follow approved process safety procedures.
- Verify the integrity of restored systems.
- Obtain operational acceptance before resuming affected activities.

Related risks: R-05, R-06, R-13.

### BIA-SC-04: PLC Configuration Integrity Incident

**Scenario:** An unauthorised or unexplained modification to an industrial controller configuration is identified.

Potential impacts:

- Reduced confidence in process control integrity.
- Potential process instability.
- Risk to manufacturing availability and safety.
- Need for engineering verification.

Required considerations:

- Preserve available configuration and change records.
- Escalate to OT Engineering and Operations.
- Compare against an authorised baseline.
- Restore only through approved engineering procedures.

Related risks: R-08, R-13.

### BIA-SC-05: Backup Infrastructure Compromise

**Scenario:** Backup infrastructure becomes unavailable or its integrity is questioned.

Potential impacts:

- Reduced recovery capability.
- Potential loss of critical business information.
- Delayed restoration of essential systems.
- Increased operational and financial exposure.

Required considerations:

- Protect remaining trusted recovery copies.
- Assess backup integrity.
- Identify alternative recovery sources.
- Validate restored systems before use.

Related risks: R-03, R-15.

### BIA-SC-06: Security Monitoring Failure

**Scenario:** Security monitoring systems become unavailable.

Potential impacts:

- Reduced security visibility.
- Delayed detection and investigation.
- Increased uncertainty during active incidents.
- Reduced ability to verify security events.

Required considerations:

- Notify the security operations function.
- Identify alternative approved monitoring sources.
- Restore monitoring infrastructure.
- Review events generated during the visibility gap.

Related risks: R-10.

### BIA-SC-07: Identity Infrastructure Failure

**Scenario:** Enterprise identity services become unavailable.

Potential impacts:

- Users may be unable to authenticate to business systems.
- Administrative access may be affected.
- Enterprise operations may be disrupted.
- Recovery activities may be delayed.

Required considerations:

- Follow approved identity recovery procedures.
- Protect emergency administrative access.
- Verify account integrity.
- Confirm access authorisation before resuming normal operations.

Related risks: R-01.

### BIA-SC-08: Facility or Infrastructure Disruption

**Scenario:** A major facility or supporting infrastructure disruption affects essential manufacturing or technology services.

Potential impacts:

- Manufacturing interruption.
- Loss of access to essential facilities.
- Disruption to supporting IT and OT infrastructure.
- Supply chain and delivery consequences.

Required considerations:

- Follow emergency and personnel safety procedures.
- Activate appropriate continuity arrangements.
- Assess alternative operational capabilities.
- Coordinate recovery with management and operational authorities.

Related risks: R-12, R-15.

## 11. Recovery Time Objective and Recovery Point Objective

RTO and RPO are important inputs to recovery planning.

The following values are illustrative planning targets only.

They are not measured recovery capabilities or approved business requirements.

| Function ID | Function | Illustrative RTO | Illustrative RPO |
|---|---|---|---|
| BIA-01 | Raw Material Handling | 8 hours | 4 hours |
| BIA-02 | Iron Making | 4 hours | 1 hour |
| BIA-03 | Steel Making | 4 hours | 1 hour |
| BIA-04 | Continuous Casting | 4 hours | 1 hour |
| BIA-05 | Rolling and Finishing | 8 hours | 2 hours |
| BIA-06 | Quality Management | 12 hours | 4 hours |
| BIA-07 | Warehouse and Dispatch | 12 hours | 4 hours |
| BIA-08 | Enterprise Management | 12 hours | 4 hours |
| BIA-09 | Cybersecurity Monitoring | 4 hours | 1 hour |
| BIA-10 | Backup and Recovery | 4 hours | 1 hour |

**Important:** These example values must not be interpreted as technically achievable recovery targets or safe production restart requirements. Actual RTO and RPO values require process-specific impact analysis, technical feasibility assessment, engineering review and management approval.

For some industrial processes, immediate shutdown or restart may itself create significant safety or equipment risks. Recovery decisions must follow approved operational procedures.

## 12. Maximum Tolerable Period of Disruption

Maximum Tolerable Period of Disruption (MTPD) represents the maximum period a disruption can continue before its consequences become unacceptable.

The following are proposed qualitative classifications.

| Function ID | Function | Proposed Disruption Tolerance |
|---|---|---|
| BIA-01 | Raw Material Handling | Low tolerance |
| BIA-02 | Iron Making | Very low tolerance |
| BIA-03 | Steel Making | Very low tolerance |
| BIA-04 | Continuous Casting | Very low tolerance |
| BIA-05 | Rolling and Finishing | Low tolerance |
| BIA-06 | Quality Management | Moderate tolerance |
| BIA-07 | Warehouse and Dispatch | Moderate tolerance |
| BIA-08 | Enterprise Management | Moderate tolerance |
| BIA-09 | Cybersecurity Monitoring | Low tolerance |
| BIA-10 | Backup and Recovery | Very low tolerance |

These categories are preliminary and do not replace formally established MTPD values.

## 13. Business Continuity Requirements

Based on the illustrative assessment, the organisation should consider the following requirements:

### Manufacturing Operations

- Maintain approved operational contingency procedures.
- Establish clear escalation responsibilities.
- Protect process safety during disruptions.
- Document essential operational dependencies.
- Maintain authorised engineering recovery procedures.

### Enterprise IT

- Maintain recoverable business applications.
- Protect identity and access infrastructure.
- Establish system restoration procedures.
- Protect critical business data.

### Industrial OT

- Maintain approved configuration baselines.
- Protect engineering workstations.
- Maintain appropriate network segmentation.
- Validate control system integrity before restoration.
- Coordinate recovery with OT Operations.

### Cybersecurity

- Maintain incident response procedures.
- Preserve essential security evidence.
- Establish alternative monitoring arrangements.
- Validate monitoring restoration.

### Backup and Recovery

- Maintain protected backup copies.
- Verify backup integrity.
- Conduct controlled restoration exercises.
- Document restoration outcomes.

## 14. BIA Review and Approval Requirements

The BIA should be reviewed by relevant organisational stakeholders.

| Stakeholder | Review Responsibility |
|---|---|
| Senior Management | Approve business continuity priorities |
| Manufacturing Management | Confirm critical manufacturing functions |
| OT Operations Manager | Review industrial operational dependencies |
| OT Engineering Lead | Review control system recovery requirements |
| IT Infrastructure Manager | Review enterprise IT dependencies |
| Information Security Manager | Review cybersecurity-related disruption scenarios |
| Business Continuity Manager | Coordinate the BIA process |
| Finance Representative | Review financial impact considerations |
| Supply Chain Representative | Review supplier and logistics dependencies |

The BIA should not be treated as approved until relevant organisational authorities have reviewed and accepted its contents.

## 15. Assessment Output

The expected outputs of the BIA are:

- Business and manufacturing function register.
- Impact assessment matrix.
- Critical asset dependency mapping.
- Disruption scenario register.
- Proposed recovery priorities.
- Illustrative RTO and RPO values.
- Disruption tolerance considerations.
- Business continuity requirements.
- Disaster recovery planning inputs.
- Documented assumptions and limitations.

## 16. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All business functions are representative.
- Impact ratings are illustrative.
- RTO and RPO values are proposed planning examples.
- No real manufacturing business impact assessment has been performed.
- No production recovery capability has been measured.
- Actual operational dependencies require verification.
- No safety or production restart decision should be based on this document alone.

## 17. References

1. ISO 22301:2019 — Business Continuity Management Systems.
2. ISO/IEC 27001:2022 — Information Security Management Systems.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security.
4. NIST Cybersecurity Framework 2.0.
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

## 18. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial business impact analysis for the fictional steel manufacturing environment | Durvank Shashank Mhatre |

---

**End of Document**
