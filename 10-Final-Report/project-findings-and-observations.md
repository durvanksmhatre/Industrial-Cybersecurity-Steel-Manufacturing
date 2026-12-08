# Project Findings and Observations

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Project Findings and Observations |
| Document ID | FR-02 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Illustrative Assessment |

---

## 2. Purpose

This document consolidates the key cybersecurity observations, potential weaknesses, operational considerations and improvement opportunities identified through the Industrial Cybersecurity for Steel Manufacturing project.

The objective is to translate the project's architecture design, asset inventory, risk assessment, security monitoring approach, incident response framework and governance documentation into a structured set of findings.

The observations are intended to demonstrate how cybersecurity assessment information can support management decisions and security improvement planning.

## 3. Assessment Context

The assessment uses a fictional integrated steel manufacturing organisation, SteelWorks Manufacturing Ltd.

The project considers representative enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting business services.

The observations are derived from:

- Industrial network architecture documentation.
- Representative asset inventory.
- Asset classification and dependency analysis.
- Cybersecurity risk assessment.
- Proposed security laboratory design.
- Threat detection strategy.
- Incident response planning.
- Security framework mapping.
- Business continuity and disaster recovery documentation.

The assessment is conceptual and documentation-based unless separately supported by completed laboratory evidence.

## 4. Summary of Key Observations

The following areas represent the major improvement themes identified through the project.

| ID | Observation Area | Priority | Assessment Status |
|---|---|---|---|
| OBS-01 | IT/OT Network Segmentation | Critical | Design Review |
| OBS-02 | Privileged Access Management | High | Design Review |
| OBS-03 | Industrial Remote Access | High | Design Review |
| OBS-04 | OT Asset Visibility | High | Inventory Review |
| OBS-05 | Industrial Network Monitoring | High | Design Review |
| OBS-06 | Security Detection Coverage | High | Design Review |
| OBS-07 | Incident Response Coordination | High | Documentation Review |
| OBS-08 | Backup and Recovery Protection | High | Documentation Review |
| OBS-09 | Security Control Evidence | Medium | Documentation Review |
| OBS-10 | Business Continuity Readiness | High | Documentation Review |
| OBS-11 | OT Configuration Management | High | Design Review |
| OBS-12 | Supplier and Vendor Security | Medium | Design Review |

**Priority interpretation:** These are proposed improvement priorities for the fictional organisation. They are not confirmed vulnerabilities or verified findings from a real plant.

## 5. Detailed Findings and Observations

### OBS-01 — IT/OT Network Segmentation

**Priority:** Critical

**Observation**

Enterprise IT and industrial OT environments have different operational requirements and risk profiles.

Uncontrolled connectivity between these environments could increase the possibility of unauthorised access, lateral movement and disruption to manufacturing operations.

**Potential Risk**

- Unauthorised movement from enterprise IT into OT.
- Increased exposure of industrial assets.
- Disruption to industrial communication.
- Reduced containment capability during incidents.

**Recommended Improvement**

- Establish clearly defined IT/OT security boundaries.
- Use an appropriately designed Industrial DMZ.
- Implement controlled communication pathways.
- Apply deny-by-default network access principles.
- Monitor approved cross-zone communication.
- Review network access rules periodically.

**Related Project Documents**

- Industrial Network Architecture.
- Purdue Model and Network Zones.
- Network Communication Flows.
- Industrial Cybersecurity Risk Register.

### OBS-02 — Privileged Access Management

**Priority:** High

**Observation**

Administrative accounts and engineering access can provide extensive control over enterprise and industrial infrastructure.

Insufficient restrictions on privileged access may increase the impact of compromised credentials or misuse.

**Potential Risk**

- Unauthorised configuration changes.
- Privilege escalation.
- Misuse of administrative accounts.
- Unauthorised access to critical systems.

**Recommended Improvement**

- Apply least privilege.
- Separate standard and administrative accounts.
- Use MFA where technically supported.
- Monitor privileged activities.
- Review access permissions periodically.
- Establish controlled administrative access procedures.

**Related Project Documents**

- Asset Ownership and Responsibility.
- Remote Access and Security Boundaries.
- Threat Detection Strategy.
- Incident Response Playbooks.

### OBS-03 — Industrial Remote Access

**Priority:** High

**Observation**

Remote access by employees, engineering personnel and external vendors may introduce additional security exposure.

Industrial remote access should be controlled according to business necessity, technical restrictions and operational approval.

**Potential Risk**

- Unauthorised external connectivity.
- Compromised vendor accounts.
- Unmonitored remote sessions.
- Unauthorised engineering changes.

**Recommended Improvement**

- Use approved remote access pathways.
- Require documented authorisation.
- Apply MFA where supported.
- Restrict access to approved systems.
- Maintain session logs.
- Review vendor access regularly.
- Disable access when no longer required.

**Related Project Documents**

- Remote Access and Security Boundaries.
- Risk Treatment Plan.
- Incident Response Plan.

### OBS-04 — OT Asset Visibility

**Priority:** High

**Observation**

Accurate asset information is essential for understanding industrial dependencies, cybersecurity exposure and recovery priorities.

The project establishes a representative inventory of 31 assets, but a real organisation would require continuous asset discovery, ownership verification and inventory maintenance.

**Potential Risk**

- Unknown or undocumented assets.
- Incomplete security coverage.
- Unclear asset ownership.
- Ineffective incident impact assessment.
- Incomplete recovery planning.

**Recommended Improvement**

- Maintain an approved OT asset inventory.
- Identify asset owners.
- Record asset criticality.
- Document dependencies.
- Maintain configuration records.
- Use passive asset discovery where appropriate.
- Establish a controlled inventory review process.

**Related Project Documents**

- Asset Register.
- Asset Classification and Criticality.
- Asset Dependency Matrix.
- Asset Inventory Summary.

### OBS-05 — Industrial Network Monitoring

**Priority:** High

**Observation**

Monitoring industrial network communication is important for identifying suspicious activity and understanding the security status of interconnected systems.

Monitoring design must account for OT network characteristics and the potential operational impact of active security testing.

**Potential Risk**

- Undetected suspicious communication.
- Limited network visibility.
- Delayed incident identification.
- Incomplete investigation evidence.

**Recommended Improvement**

- Introduce appropriately positioned network monitoring sensors.
- Evaluate passive monitoring capabilities.
- Review sensor traffic visibility.
- Monitor relevant industrial communication.
- Integrate security events into investigation workflows.
- Validate monitoring coverage in an isolated environment.

**Related Project Documents**

- Security Lab Architecture.
- Suricata Deployment and Configuration.
- Wireshark Network Analysis.
- Log Sources and Event Mapping.

### OBS-06 — Security Detection Coverage

**Priority:** High

**Observation**

Effective threat detection requires relevant log sources, correctly configured detection logic and sufficient monitoring visibility.

A detection rule alone does not establish that an attack or suspicious event can be reliably detected.

**Potential Risk**

- Missed security events.
- Excessive false positives.
- Incomplete telemetry.
- Delayed alert investigation.
- Inadequate detection coverage.

**Recommended Improvement**

- Establish detection use cases based on risk.
- Validate log collection.
- Test detection logic using authorised simulated events.
- Review alert quality.
- Maintain detection coverage documentation.
- Record test results and tuning changes.

**Related Project Documents**

- Threat Detection Strategy.
- Detection Use Cases.
- Wazuh Detection Rules.
- Suricata Detection Rules.
- Detection Validation and Testing.

### OBS-07 — Incident Response Coordination

**Priority:** High

**Observation**

Industrial cybersecurity incidents may require coordination between IT, OT operations, engineering, cybersecurity and management.

Unclear decision-making authority can delay response or result in unsafe containment actions.

**Potential Risk**

- Delayed escalation.
- Conflicting response decisions.
- Unauthorised operational changes.
- Incomplete evidence preservation.
- Disruption to essential manufacturing functions.

**Recommended Improvement**

- Define incident response responsibilities.
- Establish escalation procedures.
- Maintain IT/OT-specific playbooks.
- Identify operational approval authorities.
- Include safety considerations in containment decisions.
- Conduct authorised tabletop exercises.

**Related Project Documents**

- Incident Response Policy.
- Incident Response Plan.
- Incident Response Roles and Responsibilities.
- IT/OT Incident Handling Procedures.
- Incident Response Playbooks.

### OBS-08 — Backup and Recovery Protection

**Priority:** High

**Observation**

Backup availability alone does not guarantee successful recovery.

Recovery sources must be protected, verified and assessed before restoration.

**Potential Risk**

- Compromised backup copies.
- Incomplete restoration.
- Loss of critical configurations.
- Extended business disruption.
- Unsafe restoration of industrial systems.

**Recommended Improvement**

- Apply appropriate backup access restrictions.
- Maintain protected recovery copies.
- Verify backup integrity.
- Document restoration procedures.
- Validate restored systems.
- Preserve approved industrial configurations.
- Conduct controlled recovery exercises.

**Related Project Documents**

- Backup and Restoration Strategy.
- Disaster Recovery Plan.
- Recovery Priorities and Objectives.
- Recovery Validation and Evidence.

### OBS-09 — Security Control Evidence

**Priority:** Medium

**Observation**

Security framework mapping and documented policies are not sufficient to demonstrate that controls are implemented and operating effectively.

Evidence is necessary to support control assessment and management review.

**Potential Risk**

- Unsupported compliance claims.
- Incomplete control assessments.
- Weak accountability.
- Difficulty demonstrating control effectiveness.

**Recommended Improvement**

- Maintain a security control evidence register.
- Identify control owners.
- Document assessment methods.
- Distinguish proposed controls from implemented controls.
- Retain validation results.
- Track findings and corrective actions.

**Related Project Documents**

- ISO/IEC 27001 Control Mapping.
- IEC 62443 Security Requirements Mapping.
- Security Control Evidence Register.
- Control Assessment and Validation.

### OBS-10 — Business Continuity Readiness

**Priority:** High

**Observation**

Manufacturing continuity depends on interconnected business functions, industrial processes, technology services and external suppliers.

Disruption to a shared dependency may affect several business functions.

**Potential Risk**

- Delayed recovery.
- Incomplete business impact assessment.
- Unclear recovery priorities.
- Uncoordinated IT/OT restoration.
- Supplier-related disruption.

**Recommended Improvement**

- Maintain a Business Impact Analysis.
- Document manufacturing dependencies.
- Establish recovery priorities.
- Define recovery responsibilities.
- Maintain continuity and disaster recovery plans.
- Conduct tabletop exercises.
- Validate recovery evidence.

**Related Project Documents**

- Business Impact Analysis.
- Critical Process and Dependency Mapping.
- Business Continuity Plan.
- Disaster Recovery Plan.
- Business Continuity Exercise Plan.

### OBS-11 — OT Configuration Management

**Priority:** High

**Observation**

Industrial configuration integrity is important for maintaining reliable and predictable operations.

Unauthorised or undocumented changes to engineering configurations may introduce operational and cybersecurity risks.

**Potential Risk**

- Unauthorised PLC configuration changes.
- Inconsistent engineering records.
- Difficult recovery.
- Unexpected industrial behaviour.
- Reduced investigation capability.

**Recommended Improvement**

- Maintain approved configuration baselines.
- Restrict engineering access.
- Apply change approval procedures.
- Preserve authorised configuration backups.
- Record configuration changes.
- Validate configuration integrity after recovery.

**Related Project Documents**

- Asset Register.
- Risk Treatment Plan.
- Incident Response Playbooks.
- Backup and Restoration Strategy.
- Recovery Validation and Evidence.

### OBS-12 — Supplier and Vendor Security

**Priority:** Medium

**Observation**

External service providers may require access to enterprise or industrial support environments.

Supplier relationships introduce dependencies that should be considered in cybersecurity and continuity planning.

**Potential Risk**

- Compromised vendor credentials.
- Excessive external access.
- Unavailable third-party support.
- Unclear supplier recovery responsibilities.

**Recommended Improvement**

- Establish vendor access approval.
- Define access restrictions.
- Review supplier security requirements.
- Maintain supplier dependency records.
- Include suppliers in continuity planning.
- Monitor and review external access.

**Related Project Documents**

- Remote Access and Security Boundaries.
- Risk Assessment.
- Business Continuity Plan.
- Business Continuity Exercise Plan.

## 6. Consolidated Improvement Priorities

The observations can be grouped into four improvement themes.

| Improvement Theme | Relevant Observations | Main Objective |
|---|---|---|
| Industrial Security Architecture | OBS-01, OBS-03, OBS-05 | Protect industrial network boundaries and visibility |
| Identity and Asset Security | OBS-02, OBS-04, OBS-11 | Improve access governance and asset integrity |
| Security Operations | OBS-06, OBS-07 | Improve detection and incident response |
| Governance and Resilience | OBS-08, OBS-09, OBS-10, OBS-12 | Strengthen recovery, control evidence and supplier resilience |

## 7. Recommended Management Actions

The following actions are proposed for management consideration.

| Action ID | Recommended Action | Priority | Responsible Function |
|---|---|---|---|
| MA-01 | Review and approve IT/OT segmentation architecture | Critical | IT and OT Management |
| MA-02 | Establish privileged access governance | High | IT Security |
| MA-03 | Formalise industrial remote access procedures | High | OT Management |
| MA-04 | Maintain an accurate OT asset inventory | High | OT Engineering |
| MA-05 | Improve industrial network monitoring | High | OT Security |
| MA-06 | Establish detection validation procedures | High | Security Operations |
| MA-07 | Approve IT/OT incident response responsibilities | High | Incident Response Management |
| MA-08 | Validate backup integrity and restoration capability | High | IT Infrastructure |
| MA-09 | Improve security control evidence management | Medium | GRC / Information Security |
| MA-10 | Conduct business continuity exercises | High | Business Continuity Management |
| MA-11 | Strengthen OT configuration management | High | OT Engineering |
| MA-12 | Review supplier security and continuity arrangements | Medium | Procurement and Security |

These are proposed management actions for the fictional organisation and do not represent approved actions by a real company.

## 8. Finding Validation Requirements

Before any observation is classified as a confirmed technical or audit finding, appropriate validation must be performed.

Validation should consider:

- Relevant technical evidence.
- Applicable organisational policies.
- Asset ownership confirmation.
- System configuration records.
- Security logs.
- Interviews with responsible personnel.
- Approved testing results.
- Control implementation evidence.
- Business and operational impact.

An observation based only on a conceptual design must remain labelled as an observation or potential improvement opportunity.

## 9. Relationship With Risk Assessment

The observations support the project's risk assessment by connecting potential weaknesses with relevant business and technical consequences.

| Observation | Related Risk Area |
|---|---|
| OBS-01 | IT/OT segmentation weaknesses |
| OBS-02 | Privileged account compromise |
| OBS-03 | Unauthorised remote access |
| OBS-04 | Incomplete asset visibility |
| OBS-05 | Industrial network monitoring gaps |
| OBS-06 | Threat detection limitations |
| OBS-07 | Incident response coordination |
| OBS-08 | Backup compromise and recovery failure |
| OBS-09 | Security control assurance |
| OBS-10 | Manufacturing continuity disruption |
| OBS-11 | Industrial configuration integrity |
| OBS-12 | Third-party and supplier exposure |

The observation register and risk register serve different purposes: observations describe improvement opportunities, while risk records assess scenarios and their potential consequences.

## 10. Limitations and Disclaimer

This document is an illustrative assessment of a fictional industrial manufacturing environment.

- It does not represent an actual security assessment of JSW Steel.
- No real manufacturing infrastructure has been examined.
- No actual vulnerabilities have been confirmed.
- No formal audit has been performed.
- Priority classifications are proposed planning judgments.
- All recommendations require validation and appropriate organisational approval.
- No implementation or control effectiveness is claimed without supporting evidence.

## 11. References

1. Industrial Network Architecture — Project Folder 02.
2. Asset Inventory — Project Folder 03.
3. Risk Assessment — Project Folder 04.
4. Security Lab — Project Folder 05.
5. Threat Detection — Project Folder 06.
6. Incident Response — Project Folder 07.
7. ISO27001-IEC62443 Mapping — Project Folder 08.
8. Business Continuity — Project Folder 09.
9. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
10. NIST Cybersecurity Framework 2.0.
11. ISA/IEC 62443 Series.

## 12. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial project findings and observations register | Durvank Shashank Mhatre |

---

**End of Document**
