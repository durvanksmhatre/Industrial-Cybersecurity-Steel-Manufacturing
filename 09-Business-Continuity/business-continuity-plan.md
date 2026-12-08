# Business Continuity Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Business Continuity Plan |
| Document ID | BCDR-04 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

This Business Continuity Plan (BCP) establishes a proposed framework for coordinating organisational activities during disruptions affecting essential business functions and steel manufacturing operations.

The plan defines:

- Disruption identification and escalation.
- Business continuity activation.
- Management and operational responsibilities.
- Critical function prioritisation.
- IT and OT continuity coordination.
- Internal and external communication.
- Alternative operational arrangements.
- Recovery coordination.
- Return-to-normal operations.
- Post-incident review.

The plan is designed for the fictional SteelWorks Manufacturing Ltd. environment and is intended for educational and portfolio demonstration purposes.

## 3. Scope

This plan covers the following organisational environments:

| Environment | Included Functions |
|---|---|
| Manufacturing | Raw material handling, iron making, steel making, casting, rolling and finishing |
| Enterprise IT | ERP, identity services, business servers and applications |
| Industrial OT | SCADA, HMI, PLCs, engineering workstations and historian |
| Network Infrastructure | Corporate network, Industrial DMZ and OT network |
| Cybersecurity | Security monitoring, threat detection and incident response |
| Backup Infrastructure | Backup systems, recovery data and configuration records |
| Business Operations | Quality management, warehouse, logistics and dispatch |
| External Dependencies | Suppliers, vendors and essential service providers |

The plan does not replace approved plant operating procedures, emergency response procedures, engineering instructions or functional safety requirements.

## 4. Business Continuity Objectives

The objectives are to:

1. Protect employees, contractors and visitors.
2. Maintain or restore essential business functions where safe.
3. Reduce the operational and financial impact of disruptions.
4. Coordinate business, IT, OT and cybersecurity response activities.
5. Protect critical information and industrial configurations.
6. Establish clear escalation and decision-making responsibilities.
7. Support controlled recovery of affected systems.
8. Maintain communication with relevant stakeholders.
9. Validate recovery before resuming normal operations.
10. Capture lessons and improve continuity arrangements.

## 5. Relationship with Other Security Documents

This plan works alongside the following project documents:

| Document | Relationship |
|---|---|
| Business Continuity Policy | Establishes continuity governance and principles |
| Business Impact Analysis | Identifies critical functions and disruption impacts |
| Critical Process and Dependency Mapping | Identifies manufacturing and technology dependencies |
| Incident Response Plan | Coordinates cybersecurity incident handling |
| Disaster Recovery Plan | Defines technology restoration arrangements |
| Backup and Restoration Strategy | Supports recovery of data and configurations |
| Recovery Priorities and Objectives | Defines proposed recovery priorities and objectives |
| Business Continuity Exercise | Provides exercise scenarios |
| Recovery Validation and Evidence | Defines recovery verification requirements |

## 6. Business Continuity Activation

### 6.1 Activation Criteria

The plan may be considered for activation when a disruption:

- Significantly affects a critical manufacturing function.
- Causes an extended interruption of essential IT services.
- Affects industrial network availability.
- Compromises the integrity of industrial configurations.
- Disrupts essential cybersecurity monitoring.
- Affects critical suppliers or external services.
- Creates a significant risk to business operations.
- Exceeds the capabilities of normal operational response procedures.

### 6.2 Initial Assessment

The initial assessment should identify:

1. What happened?
2. Which business functions are affected?
3. Which IT and OT assets are affected?
4. Is personnel or process safety at risk?
5. Is the disruption related to a cybersecurity incident?
6. Are critical suppliers or external services affected?
7. What immediate decisions are required?
8. Which management functions must be notified?

Information should be gathered from authorised and reliable sources.

### 6.3 Activation Authority

Formal activation authority should be assigned through organisational governance.

The proposed activation structure is:

| Role | Responsibility |
|---|---|
| Senior Management | Authorises major organisational continuity decisions |
| Business Continuity Manager | Coordinates the continuity response |
| Manufacturing Management | Assesses manufacturing impact |
| OT Operations Manager | Coordinates operational continuity decisions |
| IT Infrastructure Manager | Coordinates enterprise IT continuity |
| Information Security Manager | Coordinates cybersecurity considerations |
| Incident Response Manager | Coordinates cybersecurity incident handling |

The person identifying a disruption should escalate it through the approved reporting structure. They should not independently declare a major organisational continuity event unless specifically authorised.

## 7. Business Continuity Response Process

The proposed response process follows these stages:

### Stage 1 — Disruption Identification

Identify the event through:

- Employee reports.
- Manufacturing operational alerts.
- IT service monitoring.
- Wazuh security alerts.
- Suricata network alerts.
- Network infrastructure monitoring.
- Supplier notifications.
- Physical or environmental incident reports.

### Stage 2 — Initial Assessment

Determine:

- Event category.
- Affected business functions.
- Affected assets and services.
- Operational consequences.
- Safety considerations.
- Potential cybersecurity implications.
- Initial recovery priorities.

### Stage 3 — Escalation and Coordination

Notify relevant management and technical teams.

Where a cybersecurity incident is suspected, coordinate with the Incident Response Manager.

Where manufacturing operations are affected, involve manufacturing and OT operations personnel.

### Stage 4 — Continuity Activation

The authorised management function determines whether the Business Continuity Plan should be activated.

The activation decision should be documented with:

- Date and time.
- Event description.
- Affected functions.
- Decision authority.
- Activation status.
- Initial priorities.

### Stage 5 — Continuity Measures

Implement approved continuity arrangements appropriate to the disruption.

Examples include:

- Using approved alternative business communication methods.
- Coordinating manual business procedures where authorised.
- Prioritising essential business functions.
- Engaging approved alternative suppliers.
- Using verified backup information.
- Maintaining controlled operational coordination.

Manual procedures must not bypass industrial safety controls or approved operating requirements.

### Stage 6 — Recovery Coordination

Coordinate restoration activities with IT, OT, manufacturing, cybersecurity and relevant business owners.

### Stage 7 — Return to Normal Operations

Confirm that affected functions and systems are safe, sufficiently validated and authorised for normal operation.

### Stage 8 — Post-Incident Review

Record lessons learned, recovery outcomes, unresolved risks and corrective actions.

## 8. Critical Business Function Priorities

The following priorities are based on the preliminary Business Impact Analysis.

| Function ID | Business Function | Proposed Priority |
|---|---|---|
| BIA-01 | Raw Material Handling | High |
| BIA-02 | Iron Making | Critical |
| BIA-03 | Steel Making | Critical |
| BIA-04 | Continuous Casting | Critical |
| BIA-05 | Rolling and Finishing | Critical |
| BIA-06 | Quality Management | High |
| BIA-07 | Warehouse and Dispatch | High |
| BIA-08 | Enterprise Management | High |
| BIA-09 | Cybersecurity Monitoring | High |
| BIA-10 | Backup and Recovery | Critical |

These are illustrative priorities. Actual restoration order must consider process dependencies, safety conditions, asset integrity and management approval.

A critical manufacturing process must not be restarted simply because its technology is available.

## 9. Roles and Responsibilities During a Disruption

| Role | Primary Responsibilities |
|---|---|
| Senior Management | Strategic decisions, resource allocation and major authorisations |
| Business Continuity Manager | Overall continuity coordination and documentation |
| Manufacturing Management | Manufacturing impact assessment and operational coordination |
| OT Operations Manager | OT continuity coordination and operational safety |
| OT Engineering Lead | Engineering integrity and technical recovery validation |
| IT Infrastructure Manager | Enterprise IT restoration and service availability |
| Information Security Manager | Cybersecurity risk assessment and security validation |
| Incident Response Manager | Cybersecurity incident coordination |
| Business Function Owners | Business impact assessment and service acceptance |
| Supply Chain / Procurement | Supplier coordination and alternative sourcing |
| Human Resources | Personnel communication and workforce coordination |
| Communications Team | Authorised internal and external communications |
| Legal / Compliance | Regulatory, contractual and legal considerations |

Specific individuals and delegated authorities must be assigned by the actual organisation.

## 10. IT Continuity Arrangements

Enterprise IT disruptions may affect business administration, identity services, communications and manufacturing support functions.

Proposed continuity considerations include:

### 10.1 Identity Services

- Assess the availability of identity infrastructure.
- Identify affected authentication services.
- Use only approved contingency access procedures.
- Protect privileged credentials.
- Validate identity services before restoring normal access.

### 10.2 Enterprise Applications

- Identify unavailable business applications.
- Assess their dependencies.
- Prioritise essential services using the BIA.
- Coordinate restoration with application owners.
- Validate data integrity before business acceptance.

### 10.3 Network Infrastructure

- Identify affected network segments.
- Assess whether the issue is isolated or widespread.
- Review network infrastructure health.
- Coordinate approved restoration activities.
- Verify that security boundaries remain effective.

## 11. OT Continuity Arrangements

Industrial OT disruptions require additional caution because actions can affect physical manufacturing processes.

### 11.1 Operational Safety

Personnel and process safety must take priority over technology recovery and production continuity.

### 11.2 OT Disruption Assessment

The OT Operations Manager and relevant engineering personnel should assess:

- Affected production processes.
- Affected PLCs, SCADA and HMI systems.
- Industrial network availability.
- Potential configuration changes.
- Process safety implications.
- Availability of approved operational procedures.

### 11.3 OT Recovery Restrictions

The following actions must not be performed without appropriate operational, engineering and safety authorisation:

- Disconnecting PLCs from networks.
- Isolating SCADA or HMI systems.
- Resetting industrial controllers.
- Changing PLC logic or configurations.
- Changing manufacturing process states.
- Shutting down industrial processes.
- Restarting affected industrial equipment.

Cybersecurity personnel should not independently make operational control decisions.

### 11.4 OT System Integrity

Before operational restoration, relevant personnel should verify:

- System identity and configuration.
- Authorised software and configuration versions.
- Relevant backup integrity.
- Engineering change records.
- Network communication requirements.
- Operational readiness.
- Required safety and engineering approvals.

### 11.5 Controlled Resumption

Production resumption must follow approved plant procedures and receive the required operational authorisation.

## 12. Cybersecurity Incident Coordination

When disruption results from a cybersecurity incident, continuity and incident response activities must operate together.

| Cybersecurity Scenario | Business Continuity Response |
|---|---|
| Ransomware | Protect essential services and coordinate trusted recovery |
| Compromised administrator account | Restrict affected access through approved procedures |
| Unauthorised vendor access | Coordinate access review and operational impact assessment |
| Suspicious OT communication | Investigate without disrupting essential industrial operations |
| PLC configuration manipulation | Verify configuration integrity with authorised OT engineering personnel |
| SCADA/HMI disruption | Follow approved operational contingency procedures |
| Backup compromise | Protect remaining trusted recovery sources |
| Security monitoring failure | Establish approved alternative monitoring arrangements |

Evidence preservation and incident investigation should be coordinated with recovery activities.

## 13. Supplier and Third-Party Continuity

The organisation should identify critical suppliers and service providers.

During a disruption:

1. Identify affected supplier services.
2. Assess the impact on essential business functions.
3. Notify authorised supplier contacts.
4. Review contractual support and recovery arrangements.
5. Consider approved alternative suppliers.
6. Document supplier-related decisions.
7. Review third-party access requirements before restoring connectivity.

No third-party access to the OT environment should be restored without appropriate authorisation and security verification.

## 14. Communication and Escalation

Communication should follow approved organisational channels.

### 14.1 Internal Communication

Relevant updates should be provided to:

- Senior management.
- Manufacturing management.
- OT operations.
- IT infrastructure.
- Cybersecurity teams.
- Business function owners.
- Human resources.
- Business continuity coordination personnel.

### 14.2 External Communication

External communication may involve:

- Critical suppliers.
- Technology service providers.
- Customers.
- Relevant authorities.
- Legal representatives.
- Other approved stakeholders.

Only authorised personnel should issue official external statements.

### 14.3 Communication Records

The following information should be recorded:

- Communication date and time.
- Sender and recipient.
- Communication channel.
- Event reference.
- Information shared.
- Decisions or actions requested.

## 15. Recovery Priorities

Recovery priorities should be determined using:

- Business Impact Analysis.
- Manufacturing process dependencies.
- Asset criticality.
- Safety requirements.
- Recovery objectives.
- Data integrity.
- Technical dependencies.
- Management approval.

The organisation should not assume that all systems can or should be restored simultaneously.

Recovery of shared infrastructure may be necessary before dependent business or manufacturing services can be restored.

## 16. Return to Normal Operations

Before returning to normal operations, responsible teams should confirm:

1. The disruption is sufficiently contained.
2. Relevant personnel and process safety requirements are satisfied.
3. Critical systems have been restored using trusted sources.
4. System integrity has been validated.
5. Required security controls are operating.
6. Network communication is appropriately restricted.
7. Business owners have accepted restored services.
8. OT operations and engineering personnel have authorised operational resumption where applicable.
9. Outstanding risks have been documented.
10. Management has received the recovery status.

The return-to-normal decision should be documented.

## 17. Business Continuity Records

The following records should be maintained where applicable:

- Business continuity activation records.
- Incident reports.
- Business impact assessments.
- Management decisions.
- Communication logs.
- Recovery activity records.
- Backup verification records.
- System restoration evidence.
- Operational acceptance records.
- Exercise reports.
- Corrective action records.
- Lessons learned.

Records should be protected against unauthorised access or modification.

## 18. Business Continuity Exercises

The organisation should conduct appropriate exercises to evaluate the effectiveness of continuity arrangements.

Proposed exercise types include:

| Exercise Type | Purpose |
|---|---|
| Tabletop Exercise | Evaluate management decisions and escalation |
| IT Recovery Exercise | Evaluate enterprise service restoration |
| OT Continuity Tabletop | Evaluate safe coordination of industrial disruptions |
| Backup Restoration Exercise | Verify backup restoration procedures |
| Communication Exercise | Evaluate stakeholder notification arrangements |
| Integrated Exercise | Evaluate coordination between business, IT, OT and cybersecurity |

Exercises should be documented with objectives, participants, observations, findings and corrective actions.

No exercise should involve unauthorised interaction with real industrial equipment or production systems.

## 19. Plan Maintenance

The Business Continuity Plan should be reviewed when significant changes occur, including:

- Changes to manufacturing processes.
- Introduction of new IT or OT assets.
- Changes to critical suppliers.
- Changes to network architecture.
- Changes to organisational responsibilities.
- Significant cybersecurity incidents.
- Exercise findings.
- Changes in applicable requirements.

Updates should be reviewed by relevant stakeholders and approved through organisational governance.

## 20. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- This plan is a proposed educational framework.
- No actual manufacturing continuity arrangements have been implemented.
- No real plant recovery procedures have been validated.
- Recovery priorities are based on illustrative project assessments.
- Actual recovery objectives require management and business-owner approval.
- Actual operational actions must follow approved plant procedures.
- Industrial safety requirements take precedence over production recovery.
- No certification or compliance claim is made.

## 21. References

1. Business Continuity Policy — BCDR-03.
2. Business Impact Analysis — BCDR-02.
3. Critical Process and Dependency Mapping — BCDR-03.
4. Incident Response Plan — Project Folder 07.
5. Disaster Recovery Plan — Project Folder 09.
6. ISO 22301:2019 — Business Continuity Management Systems.
7. ISO/IEC 27001:2022 — Information Security Management Systems.
8. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security.
9. NIST Cybersecurity Framework 2.0.
10. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial proposed Business Continuity Plan | Durvank Shashank Mhatre |

---

**End of Document**
