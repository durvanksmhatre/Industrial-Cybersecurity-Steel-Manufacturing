# Industrial Cybersecurity Incident Response Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Response Plan |
| Document ID | IR-PLAN-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This document defines the proposed operational process for responding to cybersecurity incidents affecting the fictional SteelWorks Manufacturing Ltd. environment.

It establishes the activities, decision points, responsibilities, communication requirements and evidence handling procedures required to manage incidents across enterprise IT, industrial OT and supporting infrastructure.

The plan is designed to:

- Provide a structured incident response process.
- Reduce the impact of cybersecurity incidents.
- Support coordinated IT and OT incident handling.
- Protect personnel and industrial process safety.
- Establish clear investigation and escalation procedures.
- Support controlled containment and eradication.
- Enable secure system and operational recovery.
- Preserve evidence and support post-incident improvements.

## 3. Scope

The plan applies to incidents affecting the following environments:

### 3.1 Enterprise IT

- Active Directory and identity services.
- Enterprise servers.
- ERP systems.
- Email infrastructure.
- Employee workstations.
- Database servers.
- Backup infrastructure.

### 3.2 Industrial OT

- SCADA systems.
- HMI workstations.
- Engineering workstations.
- PLCs and industrial controllers.
- Industrial historians.
- Industrial network infrastructure.
- Manufacturing operations systems.

### 3.3 Supporting Infrastructure

- Firewalls and network gateways.
- Remote access systems.
- Security monitoring platforms.
- Virtualisation infrastructure.
- Network management systems.
- Backup storage infrastructure.

## 4. Incident Response Objectives

The incident response team should aim to:

1. Identify and report cybersecurity incidents promptly.
2. Establish the scope and severity of incidents.
3. Identify affected assets and business functions.
4. Determine whether an incident affects IT, OT or both.
5. Coordinate response activities with responsible stakeholders.
6. Contain threats without creating unacceptable operational or safety risks.
7. Remove or neutralise the identified threat.
8. Restore affected systems through approved recovery procedures.
9. Preserve evidence and maintain investigation records.
10. Identify lessons learned and improve security controls.

## 5. Incident Response Lifecycle

The response process consists of seven main phases.

| Phase | Primary Activities | Expected Output |
|---|---|---|
| 1. Preparation | Policies, tools, roles, training and response readiness | Prepared response capability |
| 2. Detection and Reporting | Alert review, incident reporting and initial assessment | Incident report |
| 3. Analysis and Classification | Scope, severity, affected assets and potential impact | Classified incident |
| 4. Containment | Approved actions to limit incident impact | Containment record |
| 5. Eradication | Removal of malicious activity and correction of underlying weaknesses | Eradication record |
| 6. Recovery | Controlled restoration and operational verification | Recovery approval |
| 7. Post-Incident Review | Lessons learned, root cause analysis and corrective actions | Incident review report |

## 6. Incident Response Workflow

### Phase 1: Preparation

The organisation should establish the resources and procedures necessary to support incident response.

Preparation activities include:

- Maintaining an approved incident response policy.
- Maintaining an incident response contact structure.
- Identifying critical IT and OT assets.
- Maintaining relevant network architecture documentation.
- Establishing security monitoring capabilities.
- Defining incident classification criteria.
- Establishing evidence preservation procedures.
- Maintaining secure backup and recovery arrangements.
- Conducting authorised incident response exercises.
- Ensuring appropriate OT operations and engineering participation.

**Expected output:** Documented response procedures, assigned responsibilities and available response resources.

### Phase 2: Detection and Reporting

Incidents may be identified through:

- Wazuh security alerts.
- Suricata network alerts.
- Endpoint security notifications.
- Firewall and gateway logs.
- Authentication records.
- Application monitoring.
- Employee reports.
- OT operator observations.
- Vendor or third-party notifications.

Initial activities:

1. Receive the security alert or incident report.
2. Record the reported activity.
3. Identify the reporting source.
4. Record the observed date and time.
5. Identify potentially affected assets.
6. Preserve the original alert or report.
7. Notify the appropriate security response personnel.

The initial report should not be treated as proof that an incident is confirmed.

**Expected output:** Recorded security event or suspected incident.

### Phase 3: Analysis and Classification

The response team must determine whether the reported event represents a cybersecurity incident.

Analysis activities:

- Review relevant security alerts.
- Examine authentication and system logs.
- Review network traffic where available.
- Identify affected user accounts and systems.
- Check related assets and dependencies.
- Determine the likely incident category.
- Assess business and operational impact.
- Identify possible lateral movement or wider exposure.
- Determine whether the incident affects IT, OT or both.
- Assign an initial severity classification.

For OT incidents, the assessment must involve responsible operations and engineering personnel.

**Expected output:** Incident classification, initial severity, affected asset list and investigation findings.

### Phase 4: Containment

Containment aims to limit the impact and spread of an incident while preserving essential services and operational safety.

Possible enterprise IT actions include:

- Restricting compromised user accounts.
- Revoking unauthorised sessions.
- Isolating affected endpoints through approved procedures.
- Blocking confirmed malicious communication.
- Restricting unauthorised remote access.
- Protecting unaffected systems.

Possible OT actions require additional operational assessment and approval.

They may include:

- Reviewing affected industrial network boundaries.
- Restricting an unauthorised access pathway through an approved gateway.
- Suspending an affected remote access session.
- Coordinating operational safeguards with OT personnel.
- Applying an approved network containment measure where safe.

**Important:** Do not automatically disconnect PLCs, SCADA servers, HMIs or industrial network connections. Containment decisions must consider process dependencies, personnel safety and operational continuity.

**Expected output:** Approved containment actions and documented operational impact assessment.

### Phase 5: Eradication

Eradication focuses on removing the identified threat and addressing the underlying cause.

Activities may include:

- Removing confirmed malicious files.
- Disabling compromised accounts.
- Resetting affected credentials through approved procedures.
- Removing unauthorised persistence mechanisms.
- Correcting insecure configurations.
- Patching affected systems where operationally approved.
- Removing unauthorised remote access.
- Reviewing privileged access.
- Validating endpoint security configurations.
- Reviewing relevant security controls.

For industrial systems, any configuration modification must follow appropriate engineering change management and operational approval.

**Expected output:** Documented eradication activities and technical verification.

### Phase 6: Recovery

Recovery restores affected systems and business functions to an approved operational state.

Recovery activities include:

1. Confirming that the immediate threat has been addressed.
2. Reviewing system integrity.
3. Verifying security configurations.
4. Restoring data or systems from trusted backups where required.
5. Validating identity and access controls.
6. Checking relevant network communication pathways.
7. Confirming security monitoring availability.
8. Obtaining appropriate system-owner approval.
9. Obtaining OT operational verification where industrial systems are involved.
10. Monitoring restored systems for suspicious activity.

Industrial systems must undergo appropriate operational and engineering verification before being considered recovered.

**Expected output:** Documented recovery validation and approval.

### Phase 7: Post-Incident Review

After the incident has been resolved, the response team should conduct a structured review.

The review should examine:

- What happened?
- How was the incident detected?
- Which assets were affected?
- What was the root cause, if established?
- Which controls worked effectively?
- Which controls failed or were insufficient?
- Were communication and escalation procedures effective?
- Did containment affect manufacturing operations?
- Was evidence collected appropriately?
- What improvements are required?

Corrective actions should be assigned to responsible owners and tracked until their status is established.

**Expected output:** Post-incident review report and corrective action register.

## 7. Incident Response Decision Points

The following decision points guide incident handling.

| Decision ID | Decision | Required Consideration |
|---|---|---|
| DP-01 | Is the reported activity suspicious? | Available evidence and initial assessment |
| DP-02 | Is the activity a confirmed incident? | Investigation findings and confidence |
| DP-03 | Does the incident affect OT? | Asset identification and operational dependencies |
| DP-04 | Is immediate escalation required? | Severity, safety and business impact |
| DP-05 | Is containment appropriate? | Technical feasibility and operational approval |
| DP-06 | Has the threat been eradicated? | Investigation and technical verification |
| DP-07 | Is the system safe to recover? | System integrity and operational validation |
| DP-08 | Can the incident be closed? | Evidence, approvals and outstanding actions |

## 8. IT and OT Response Coordination

IT and OT incidents require different technical considerations.

| Activity | Enterprise IT | Industrial OT |
|---|---|---|
| Detection | Endpoint, identity and application alerts | OT monitoring, gateway logs and operator observations |
| Investigation | System logs, endpoint telemetry and network analysis | Passive network analysis, engineering records and operational assessment |
| Containment | Approved account, endpoint and network restrictions | Operationally approved containment with OT coordination |
| Eradication | Malware removal, account remediation and configuration correction | Controlled engineering and configuration remediation |
| Recovery | System restoration and security validation | Engineering verification and operational validation |
| Closure | System owner and security approval | Security and relevant OT operational approval |

The response team must coordinate across both environments when an incident crosses the IT/OT boundary.

## 9. Incident Escalation Requirements

Incidents must be escalated according to their severity, operational impact and affected assets.

| Severity | Escalation |
|---|---|
| Critical | Incident Response Manager, Information Security Manager, senior management and relevant OT operational authorities |
| High | Incident Response Manager, Information Security Manager and relevant system owners |
| Medium | SOC Lead or designated security manager and affected system owner |
| Low | Assigned security analyst or responsible support team |

Incidents affecting personnel safety or industrial process safety must be escalated through the applicable operational emergency procedures.

## 10. Incident Evidence Management

Evidence must be collected and maintained in a controlled manner.

Each evidence item should include:

| Field | Description |
|---|---|
| Evidence ID | Unique evidence reference |
| Incident ID | Associated incident reference |
| Evidence Description | Description of the collected item |
| Source | System, device or individual providing the evidence |
| Collection Date and Time | Date and time collected, including time zone |
| Collected By | Authorised collector |
| Integrity Reference | Cryptographic hash where applicable |
| Storage Location | Approved evidence storage location |
| Access Restrictions | Authorised access requirements |

Evidence must be protected from unauthorised access, modification and deletion.

For sensitive industrial systems, evidence collection must be coordinated with responsible operational personnel.

## 11. Incident Documentation Requirements

Every confirmed incident should have a corresponding incident record.

The record should include:

- Incident identifier.
- Incident title and category.
- Initial report details.
- Detection source.
- Incident severity.
- Affected assets.
- Business and operational impact.
- Investigation findings.
- Containment actions.
- Eradication actions.
- Recovery activities.
- Evidence references.
- Stakeholder communications.
- Approvals.
- Closure decision.
- Lessons learned.
- Corrective actions.

The standard incident report format is defined in `incident-report-template.md`.

## 12. Incident Closure Criteria

An incident may be considered ready for closure when:

- The incident scope has been documented.
- Affected assets have been identified to the extent reasonably possible.
- Required containment actions have been completed or formally accepted.
- The identified threat has been addressed or remaining exposure documented.
- Recovery activities have been verified.
- Required stakeholders have been informed.
- Evidence has been preserved appropriately.
- Outstanding risks and corrective actions have been recorded.
- Required closure approvals have been obtained.

An incident should not be closed solely because alerts have stopped appearing.

## 13. Incident Response Performance Metrics

The following metrics may be used to evaluate incident response effectiveness.

| Metric | Description |
|---|---|
| Mean Time to Detect (MTTD) | Average time taken to identify an incident |
| Mean Time to Acknowledge (MTTA) | Average time taken to acknowledge an alert or incident |
| Mean Time to Respond | Average time taken to begin an appropriate response |
| Mean Time to Contain (MTTC) | Average time taken to establish effective containment |
| Mean Time to Recover (MTTR) | Average time taken to restore affected services |
| Incident Recurrence Rate | Frequency of recurring incidents |
| Evidence Completeness | Proportion of incidents with required evidence records |
| Corrective Action Completion | Status of assigned post-incident improvements |

Metrics should be calculated from actual incident records. No performance results are assumed in this proposed framework.

## 14. Plan Review and Maintenance

This plan should be reviewed when:

- The IT/OT architecture changes.
- New critical assets are introduced.
- New incident categories are identified.
- Security monitoring capabilities change.
- An incident exposes weaknesses in existing procedures.
- Business continuity or recovery arrangements change.
- Relevant regulatory or organisational requirements change.

All updates should be documented in the change history.

## 15. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- All incident scenarios are illustrative.
- No real industrial incidents are represented.
- The plan has not been formally approved by an organisation.
- Actual response actions require authorised personnel.
- OT containment requires operational and safety assessment.
- Recovery requirements depend on the affected system and manufacturing process.
- Regulatory and legal notification obligations require appropriate organisational assessment.

## 16. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 17. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident response plan | Durvank Shashank Mhatre |
