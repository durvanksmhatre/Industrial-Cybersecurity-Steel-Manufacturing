# NIST Cybersecurity Framework 2.0 Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | NIST Cybersecurity Framework 2.0 Mapping |
| Document ID | GRC-05 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to map the NIST Cybersecurity Framework (CSF) 2.0 to the fictional SteelWorks Manufacturing Ltd. industrial environment.

NIST CSF 2.0 provides an outcome-based framework for managing cybersecurity risks across organisations.

This mapping demonstrates how the framework can support:

- Cybersecurity governance.
- Enterprise IT security.
- Industrial OT security.
- Asset identification and risk management.
- Security control planning.
- Threat detection and monitoring.
- Incident response.
- Business continuity and recovery.
- Cybersecurity performance assessment.

The mapping connects the six NIST CSF 2.0 Functions with the project's existing technical and governance documentation.

This is an educational framework mapping. It does not represent a formal NIST assessment, verified implementation or certification.

## 3. Assessment Scope

The assessment considers the following areas of the fictional organisation.

### 3.1 Enterprise IT

- Identity and access management.
- Enterprise servers.
- Business applications.
- Endpoint security.
- Backup infrastructure.
- Network infrastructure.

### 3.2 Industrial OT

- Industrial Historian.
- SCADA systems.
- HMI systems.
- Engineering workstations.
- PLC systems.
- Industrial network infrastructure.

### 3.3 Cybersecurity Operations

- Security monitoring.
- Endpoint telemetry.
- Network intrusion detection.
- Alert investigation.
- Incident response.
- Risk management.
- Security governance.

### 3.4 Business and Operational Resilience

- Manufacturing availability.
- Backup and recovery.
- Incident coordination.
- Business continuity.
- Operational recovery validation.

## 4. Overview of NIST CSF 2.0

NIST CSF 2.0 contains six core Functions.

| Function | Primary Focus | Project Application |
|---|---|---|
| Govern (GV) | Cybersecurity strategy, oversight and risk governance | Policies, responsibilities, risk ownership and supplier security |
| Identify (ID) | Understanding assets, risks and organisational context | Asset inventory, architecture and risk assessment |
| Protect (PR) | Implementing safeguards | Access control, segmentation, system protection and awareness |
| Detect (DE) | Identifying cybersecurity events | Wazuh, Suricata and security monitoring |
| Respond (RS) | Managing detected cybersecurity incidents | Incident response procedures and playbooks |
| Recover (RC) | Restoring affected services and operations | Backup, disaster recovery and business continuity |

The Functions provide a high-level structure. Their Categories and Subcategories describe more specific cybersecurity outcomes.

## 5. GOVERN (GV) — Cybersecurity Governance

### 5.1 Objective

Govern establishes how cybersecurity risk is understood, prioritised, managed and overseen by an organisation.

It includes cybersecurity strategy, responsibilities, policies, oversight and supply-chain risk management.

### 5.2 Project Application

The fictional organisation should establish:

- Cybersecurity policies and governance requirements.
- Defined security responsibilities.
- Risk ownership and accountability.
- Management oversight.
- Security requirements for third-party service providers.
- Cybersecurity reporting and escalation.
- Documented risk acceptance procedures.
- Review of security policies and control effectiveness.

### 5.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| GV.OC | Organisational Context | Define manufacturing operations, stakeholders and dependencies |
| GV.RM | Risk Management Strategy | Establish cybersecurity risk evaluation and treatment principles |
| GV.RR | Roles, Responsibilities and Authorities | Define IT, OT, SOC and management responsibilities |
| GV.PO | Policy | Establish cybersecurity policies and supporting procedures |
| GV.OV | Oversight | Review cybersecurity performance and risk management |
| GV.SC | Cybersecurity Supply Chain Risk Management | Establish vendor and third-party security requirements |

### 5.4 Related Project Documents

- `project-charter.md`
- `organization-and-scope.md`
- `risk-ownership-and-acceptance.md`
- `incident-response-policy.md`
- `incident-response-roles-and-responsibilities.md`
- `remote-access-and-security-boundaries.md`

### 5.5 Potential Evidence

- Approved cybersecurity policies.
- Management review records.
- Risk ownership register.
- Risk acceptance approvals.
- Vendor security assessments.
- Responsibility matrices.
- Security governance meeting records.

## 6. IDENTIFY (ID) — Understanding Cybersecurity Risk

### 6.1 Objective

Identify focuses on understanding the organisation's assets, systems, dependencies, threats, vulnerabilities and cybersecurity risks.

### 6.2 Project Application

The fictional organisation should:

- Maintain an accurate IT/OT asset inventory.
- Identify critical manufacturing systems.
- Document network architecture.
- Identify system dependencies.
- Classify assets according to business criticality.
- Identify cybersecurity threats and vulnerabilities.
- Assess cybersecurity risks.
- Understand third-party and supply-chain dependencies.

### 6.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| ID.AM | Asset Management | Maintain an inventory of enterprise IT, OT and supporting infrastructure |
| ID.RA | Risk Assessment | Evaluate cybersecurity threats, vulnerabilities and consequences |
| ID.IM | Improvement | Identify opportunities to improve cybersecurity processes and controls |

### 6.4 Related Project Documents

- `asset-register.md`
- `asset-classification-and-criticality.md`
- `asset-dependency-matrix.md`
- `asset-ownership-and-responsibility.md`
- `industrial-it-ot-network-architecture.drawio`
- `threat-and-vulnerability-assessment.md`
- `industrial-cybersecurity-risk-register.md`
- `risk-assessment-methodology.md`

### 6.5 Potential Evidence

- Asset inventory.
- Network architecture diagrams.
- Asset ownership records.
- Risk assessment register.
- Threat and vulnerability assessment.
- Dependency documentation.
- Risk review records.

## 7. PROTECT (PR) — Implementing Safeguards

### 7.1 Objective

Protect focuses on implementing safeguards to manage cybersecurity risks and reduce the likelihood or impact of cybersecurity incidents.

### 7.2 Project Application

The fictional organisation should consider:

- Identity and access management.
- Least-privilege access.
- Privileged account protection.
- Secure remote access.
- IT/OT network segmentation.
- Industrial DMZ protection.
- Endpoint security.
- Configuration and change management.
- Data protection.
- Security awareness.
- Backup protection.

### 7.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| PR.AA | Identity Management, Authentication and Access Control | Control user, administrator and vendor access |
| PR.AT | Awareness and Training | Provide cybersecurity awareness and role-based training |
| PR.DS | Data Security | Protect sensitive business and industrial information |
| PR.PS | Platform Security | Protect endpoints, servers and industrial platforms |
| PR.IR | Technology Infrastructure Resilience | Support infrastructure protection and resilience |

### 7.4 Related Project Documents

- `architecture-design-principles.md`
- `purdue-model-and-network-zones.md`
- `network-communication-flows.md`
- `remote-access-and-security-boundaries.md`
- `risk-treatment-plan.md`
- `wazuh-deployment-and-configuration.md`
- `suricata-deployment-and-configuration.md`
- `business-continuity` documentation.

### 7.5 Potential Evidence

- User access review records.
- Privileged access configurations.
- Network segmentation diagrams.
- Approved communication flow records.
- Endpoint security configuration.
- Backup protection records.
- Security awareness records.
- Change approval records.

## 8. DETECT (DE) — Identifying Cybersecurity Events

### 8.1 Objective

Detect focuses on identifying and analysing potential cybersecurity attacks, suspicious activities and other events that may indicate a security incident.

### 8.2 Project Application

The fictional organisation should establish monitoring capabilities across enterprise IT and industrial OT.

Proposed monitoring activities include:

- Authentication monitoring.
- Privileged activity monitoring.
- File integrity monitoring.
- Endpoint security monitoring.
- Network intrusion detection.
- Industrial network traffic monitoring.
- Remote access monitoring.
- Monitoring infrastructure health.
- Alert triage and investigation.

### 8.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| DE.CM | Continuous Monitoring | Monitor relevant IT, OT and network security events |
| DE.AE | Adverse Event Analysis | Analyse alerts, correlate events and identify potential incidents |

### 8.4 Related Project Documents

- `threat-detection-strategy.md`
- `detection-use-cases.md`
- `wazuh-detection-rules.md`
- `suricata-detection-rules.md`
- `log-sources-and-event-mapping.md`
- `alert-triage-and-investigation.md`
- `detection-validation-and-testing.md`
- `detection-coverage-matrix.md`

### 8.5 Potential Evidence

- Wazuh alerts.
- Suricata alerts.
- Endpoint security logs.
- Network analysis records.
- Investigation reports.
- Detection rule validation records.
- Monitoring availability records.

## 9. RESPOND (RS) — Managing Cybersecurity Incidents

### 9.1 Objective

Respond focuses on activities undertaken after a cybersecurity incident has been detected and analysed.

The objective is to manage the incident, coordinate the response and reduce its impact.

### 9.2 Project Application

The fictional organisation should establish:

- Incident classification and severity assessment.
- Defined incident response responsibilities.
- Incident response playbooks.
- Investigation procedures.
- Evidence preservation.
- Controlled containment.
- Incident communication.
- Management escalation.
- Coordination between IT and OT teams.
- Post-incident analysis.

### 9.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| RS.MA | Incident Management | Coordinate and manage cybersecurity incidents |
| RS.AN | Incident Analysis | Investigate incidents and establish relevant findings |
| RS.CO | Incident Response Reporting and Communication | Coordinate internal and external communications |
| RS.MI | Incident Mitigation | Contain and mitigate incident impact |

### 9.4 Related Project Documents

- `incident-response-policy.md`
- `incident-response-plan.md`
- `incident-classification-and-severity.md`
- `incident-response-roles-and-responsibilities.md`
- `incident-response-playbooks.md`
- `it-ot-incident-handling-procedures.md`
- `incident-communication-and-escalation.md`
- `incident-report-template.md`
- `incident-lessons-learned.md`

### 9.5 Potential Evidence

- Incident records.
- Investigation reports.
- Incident response playbooks.
- Escalation records.
- Evidence registers.
- Communication records.
- Containment approvals.
- Post-incident review reports.

## 10. RECOVER (RC) — Restoring Operations

### 10.1 Objective

Recover focuses on restoring affected systems, services and operations after a cybersecurity incident.

In manufacturing environments, recovery must consider operational safety, production requirements and system integrity.

### 10.2 Project Application

The fictional organisation should establish:

- Backup and restoration procedures.
- Disaster recovery planning.
- Recovery priorities.
- System restoration validation.
- Operational acceptance requirements.
- Communication of recovery status.
- Lessons learned from recovery activities.
- Continuous improvement of recovery capabilities.

### 10.3 Relevant NIST CSF 2.0 Categories

| Category | Focus | Proposed Project Application |
|---|---|---|
| RC.RP | Incident Recovery Plan Execution | Restore affected systems according to approved recovery procedures |
| RC.CO | Incident Recovery Communication | Communicate recovery status and operational restoration information |

### 10.4 Related Project Documents

- Business continuity documentation.
- Backup and recovery procedures.
- Disaster recovery documentation.
- Incident response plan.
- Incident lessons-learned framework.
- Final project report.

### 10.5 Potential Evidence

- Backup records.
- Restoration test reports.
- Recovery validation records.
- System integrity checks.
- Operational acceptance approvals.
- Recovery communication records.
- Lessons-learned reports.

## 11. Consolidated NIST CSF 2.0 Mapping

| NIST Function | Main Security Objective | Project Coverage |
|---|---|---|
| Govern | Establish cybersecurity oversight and accountability | Policies, risk ownership, governance and vendor security |
| Identify | Understand assets and cybersecurity risks | Asset inventory, architecture and risk assessment |
| Protect | Implement appropriate safeguards | Access control, segmentation, endpoint security and backup protection |
| Detect | Identify potential security incidents | Wazuh, Suricata, monitoring and investigation |
| Respond | Manage cybersecurity incidents | Incident response plans, playbooks and escalation |
| Recover | Restore affected systems and operations | Backup, disaster recovery and business continuity |

## 12. Mapping to Identified Project Risks

The following table demonstrates how the project's risk scenarios relate to the six NIST CSF Functions.

| Risk ID | Risk Scenario | Relevant NIST Functions |
|---|---|---|
| R-01 | Enterprise Identity Compromise | Govern, Protect, Detect, Respond |
| R-02 | Enterprise Server Ransomware | Identify, Protect, Detect, Respond, Recover |
| R-03 | Backup Infrastructure Compromise | Govern, Protect, Detect, Respond, Recover |
| R-04 | Inadequate IT/OT Network Segmentation | Identify, Protect, Detect |
| R-05 | Unauthorised SCADA Access | Protect, Detect, Respond |
| R-06 | HMI Service Disruption | Protect, Detect, Respond, Recover |
| R-07 | Engineering Workstation Compromise | Identify, Protect, Detect, Respond |
| R-08 | Unauthorised PLC Configuration Changes | Protect, Detect, Respond, Recover |
| R-09 | Third-Party Remote Access Compromise | Govern, Protect, Detect, Respond |
| R-10 | Security Monitoring Visibility Loss | Govern, Protect, Detect, Respond |
| R-11 | Industrial Historian Data Compromise | Identify, Protect, Detect, Respond |
| R-12 | Industrial Network Availability Disruption | Identify, Protect, Detect, Respond, Recover |
| R-13 | Exploitation of Legacy OT Technology | Identify, Protect, Detect, Respond |
| R-14 | Unauthorised Disclosure of Engineering Information | Identify, Protect, Detect, Respond |
| R-15 | Virtualisation Infrastructure Compromise | Identify, Protect, Detect, Respond, Recover |

These relationships are illustrative mappings. A complete organisational assessment would require reviewing the applicable CSF Categories and Subcategories against the organisation's actual systems, risks and controls.

## 13. Cybersecurity Profile Considerations

NIST CSF 2.0 supports the use of organisational profiles to describe cybersecurity outcomes.

### 13.1 Current Profile

A Current Profile describes the cybersecurity outcomes currently being achieved by an organisation.

For this project, no verified Current Profile is available because the fictional organisation has no actual operating environment or independently validated control implementation.

### 13.2 Target Profile

A Target Profile describes the cybersecurity outcomes an organisation intends to achieve.

The proposed SteelWorks Target Profile should prioritise:

- Clear cybersecurity governance.
- Accurate IT/OT asset inventory.
- Risk-based industrial security controls.
- Controlled remote access.
- Network segmentation.
- Security event monitoring.
- Documented incident response.
- Validated backup and recovery capabilities.

### 13.3 Profile Comparison

A future profile comparison should identify:

- Current cybersecurity outcomes.
- Desired cybersecurity outcomes.
- Identified gaps.
- Improvement priorities.
- Responsible owners.
- Required evidence.
- Validation criteria.

This project does not claim that the fictional organisation has achieved its proposed Target Profile.

## 14. Cybersecurity Improvement Priorities

The following priorities are proposed for the fictional environment.

| Priority | Improvement Area | Relevant NIST Functions |
|---|---|---|
| 1 | Establish cybersecurity governance and risk ownership | Govern |
| 2 | Maintain an accurate industrial asset inventory | Identify |
| 3 | Strengthen IT/OT network segmentation | Protect |
| 4 | Secure privileged and third-party remote access | Govern, Protect |
| 5 | Improve endpoint and industrial network monitoring | Detect |
| 6 | Establish coordinated IT/OT incident response | Respond |
| 7 | Validate backup and recovery procedures | Recover |

These priorities are planning recommendations and do not represent completed security improvements.

## 15. Assessment and Validation Requirements

Future assessment activities should evaluate whether the proposed cybersecurity outcomes are supported by appropriate implementation evidence.

| Assessment Area | Validation Approach | Expected Evidence |
|---|---|---|
| Governance | Review policies and assigned responsibilities | Approved policy and responsibility records |
| Asset Management | Review asset inventory completeness | Asset register and review records |
| Risk Assessment | Review risk methodology and risk ownership | Risk register and treatment plan |
| Access Control | Review permissions and authentication configurations | Access review and configuration evidence |
| Network Security | Review segmentation and approved communication flows | Network diagrams and validation records |
| Detection | Validate monitoring sources and detection logic | Alerts and detection test records |
| Incident Response | Review procedures and conduct authorised tabletop exercises | Exercise records and incident reports |
| Recovery | Conduct controlled restoration exercises | Recovery test and validation reports |

Assessment results should be recorded accurately, including limitations and outstanding gaps.

## 16. Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- This document provides an educational NIST CSF 2.0 mapping.
- No formal NIST assessment has been performed.
- No verified Current Profile has been established.
- The proposed Target Profile is not evidence of implementation.
- No certification or compliance status is claimed.
- Control effectiveness must be established through actual implementation and validation evidence.
- NIST CSF 2.0 is an outcome-based framework and does not prescribe one universal technical implementation.
- Industrial cybersecurity measures must consider operational safety and availability.

## 17. References

1. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
2. NIST CSF 2.0 Official Publication: https://doi.org/10.6028/NIST.CSWP.29
3. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
4. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 18. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial NIST CSF 2.0 mapping | Durvank Shashank Mhatre |

---

**End of Document**
