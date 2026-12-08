# IT/OT Incident Handling Procedures

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | IT/OT Incident Handling Procedures |
| Document ID | IR-07 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to define procedures for identifying, investigating, containing, eradicating and recovering from cybersecurity incidents affecting enterprise IT systems, industrial OT environments and the network boundaries connecting them.

Industrial environments require additional precautions because cybersecurity incidents may affect:

- Manufacturing operations.
- Industrial equipment and control systems.
- Production availability.
- Product quality.
- Operational safety.
- Business continuity.
- Confidential industrial information.

These procedures establish a coordinated response approach between IT security teams, OT operations, engineering, infrastructure teams and management.

All procedures are proposed for the fictional SteelWorks Manufacturing Ltd. environment.

## 3. Scope

These procedures cover three major environments.

### 3.1 Enterprise IT Environment

Representative systems include:

- Enterprise identity and access management.
- Active Directory.
- Enterprise servers.
- Employee workstations.
- ERP applications.
- Backup infrastructure.
- Security monitoring systems.

### 3.2 Industrial OT Environment

Representative systems include:

- SCADA systems.
- Human-Machine Interfaces (HMIs).
- Programmable Logic Controllers (PLCs).
- Engineering workstations.
- Industrial historians.
- Industrial network infrastructure.
- Simulated manufacturing process systems.

### 3.3 IT/OT Boundary Environment

Representative components include:

- Industrial DMZ.
- OT Security Gateway.
- Industrial jump servers.
- Remote access infrastructure.
- Network monitoring systems.
- Controlled data exchange systems.

## 4. IT/OT Incident Handling Principles

Incident response across industrial environments must follow these principles:

1. **Safety First:** Personnel safety and process safety take priority over cybersecurity containment activities.
2. **Controlled Containment:** Containment actions must be approved by the appropriate operational and technical authorities.
3. **Least Privilege:** Access to affected systems must be restricted to authorised personnel.
4. **Evidence Preservation:** Relevant logs, alerts, configurations and investigation records must be preserved.
5. **Cross-Functional Coordination:** IT and OT teams must coordinate before actions affecting interconnected systems.
6. **Operational Continuity:** Response decisions must consider manufacturing availability and recovery requirements.
7. **Controlled Recovery:** Systems must be restored only after appropriate security and operational validation.
8. **Documented Decisions:** Significant response actions, approvals and exceptions must be recorded.

## 5. Roles and Responsibilities

| Role | Primary Responsibility |
|---|---|
| Incident Response Manager | Coordinates incident response activities |
| SOC Lead | Oversees security monitoring and investigation |
| SOC Analyst | Reviews alerts, gathers evidence and documents findings |
| IT Infrastructure Manager | Coordinates enterprise IT containment and recovery |
| OT Operations Manager | Approves operationally significant OT response actions |
| OT Engineering Lead | Provides technical assessment of industrial control systems |
| Network and Infrastructure Lead | Investigates network and boundary security issues |
| Business Continuity Manager | Coordinates continuity and recovery requirements |
| Senior Management | Provides management oversight and major incident decisions |

The Incident Response Manager coordinates the response but does not override OT operational or safety authority.

## 6. IT/OT Incident Handling Workflow

The following workflow provides the proposed incident handling process.

### Phase 1: Detection and Reporting

Potential incidents may be identified through:

- Wazuh security alerts.
- Suricata intrusion detection alerts.
- Windows security event logs.
- Linux authentication logs.
- Network traffic analysis.
- SCADA or HMI system notifications.
- PLC configuration change records, where available.
- Employee or operator reports.
- Third-party security notifications.

**Required actions:**

1. Record the initial alert or report.
2. Identify the potentially affected environment.
3. Record the time of detection.
4. Identify relevant assets using the asset register.
5. Preserve available initial evidence.
6. Notify the appropriate security and operational teams.

### Phase 2: Initial Assessment and Classification

The SOC Analyst and Incident Response Manager perform an initial assessment.

**Assessment requirements:**

- Identify the suspected attack or event.
- Determine whether the affected system belongs to IT, OT or the IT/OT boundary.
- Identify potentially affected assets.
- Review available logs and alerts.
- Assess possible operational and safety implications.
- Assign an initial incident severity.
- Identify the responsible incident owner.

The incident must be classified using the severity framework defined in `incident-classification-and-severity.md`.

### Phase 3: Investigation

The investigation must establish the nature and potential impact of the incident.

**Enterprise IT investigation:**

- Review authentication and access logs.
- Investigate suspicious account activity.
- Examine endpoint security alerts.
- Review file integrity monitoring events.
- Identify suspicious processes and network connections.
- Check for possible lateral movement.
- Review backup and recovery system status.

**Industrial OT investigation:**

- Coordinate with OT Operations before interacting with industrial systems.
- Review available SCADA and HMI logs.
- Examine authorised engineering activity records.
- Review PLC configuration change records, where available.
- Examine relevant industrial network telemetry.
- Identify potential effects on process availability and integrity.
- Determine whether operational safety could be affected.

**IT/OT boundary investigation:**

- Review Industrial DMZ access logs.
- Examine jump server authentication records.
- Review OT Security Gateway events.
- Investigate unexpected communication between IT and OT zones.
- Examine third-party remote access activity.
- Identify possible unauthorised boundary traversal.

### Phase 4: Containment

Containment aims to prevent further compromise while minimising operational disruption.

#### Enterprise IT containment

Subject to appropriate approval, actions may include:

- Disabling compromised user accounts.
- Revoking suspicious authentication sessions.
- Isolating affected IT endpoints.
- Blocking confirmed malicious network indicators.
- Restricting unauthorised administrative access.
- Disabling compromised remote access sessions.
- Protecting unaffected backup infrastructure.

#### Industrial OT containment

OT containment must be coordinated with OT Operations and OT Engineering.

Potential actions may include:

- Restricting unauthorised remote access.
- Disabling compromised vendor access sessions.
- Blocking confirmed unauthorised communication at approved network boundaries.
- Restricting access to affected engineering workstations.
- Applying approved network segmentation controls.
- Increasing monitoring of affected industrial assets.

**Important OT safety restriction:**

Do not automatically disconnect PLCs, SCADA servers, HMIs or industrial network components. Do not reset controllers, modify process states or shut down production equipment without appropriate operational and safety approval.

An action that is appropriate for an IT workstation may create unacceptable consequences in an industrial environment.

#### IT/OT boundary containment

Potential actions include:

- Suspending unauthorised remote access.
- Restricting compromised jump server access.
- Reviewing and tightening approved communication paths.
- Blocking confirmed malicious traffic through authorised boundary controls.
- Preserving access and security gateway logs.

All changes must follow the organisation's proposed change management and approval procedures.

### Phase 5: Eradication

Eradication focuses on removing the cause of the incident.

Potential activities include:

- Removing confirmed malicious files or software.
- Disabling compromised accounts and credentials.
- Correcting insecure access configurations.
- Removing unauthorised scheduled tasks or persistence mechanisms.
- Applying approved security updates.
- Correcting misconfigured network access controls.
- Rebuilding compromised IT systems where appropriate.
- Reviewing engineering workstation integrity.
- Verifying industrial configuration integrity through approved procedures.

OT eradication activities must be reviewed by qualified engineering and operations personnel before implementation.

### Phase 6: Recovery

Recovery restores affected services and systems to an approved operational state.

**Enterprise IT recovery:**

- Restore systems from verified backups.
- Rebuild affected endpoints where necessary.
- Reset compromised credentials.
- Validate identity and access controls.
- Confirm endpoint protection and monitoring functionality.
- Verify business application availability.

**Industrial OT recovery:**

- Obtain OT Operations approval before restoration.
- Verify controller and engineering configuration integrity.
- Confirm SCADA and HMI functionality.
- Validate required industrial communication paths.
- Confirm that process conditions are acceptable.
- Monitor the restored environment for abnormal activity.
- Obtain appropriate operational acceptance.

**IT/OT boundary recovery:**

- Verify Industrial DMZ security controls.
- Validate jump server configurations.
- Confirm approved access permissions.
- Review network communication restrictions.
- Confirm that security monitoring is operational.

Recovery must not be considered complete merely because a system is powered on or reachable.

### Phase 7: Post-Incident Review

Following incident closure, the response team should:

1. Review the incident timeline.
2. Identify the initial entry point, where evidence supports it.
3. Assess the effectiveness of detection and response.
4. Identify control weaknesses.
5. Document operational and business impact.
6. Record lessons learned.
7. Assign corrective and preventive actions.
8. Update relevant risk assessments.
9. Improve detection rules and monitoring coverage.
10. Update incident response documentation where necessary.

## 7. Cross-Environment Incident Scenarios

| Scenario ID | Incident Scenario | Affected Environment | Response Priority |
|---|---|---|---|
| ITOT-01 | Enterprise ransomware affecting IT services | IT | High |
| ITOT-02 | Compromised enterprise administrator account | IT | High |
| ITOT-03 | Unauthorised vendor remote access | IT/OT Boundary | High |
| ITOT-04 | Suspicious communication across IT/OT boundary | IT/OT Boundary | High |
| ITOT-05 | Suspected PLC configuration manipulation | OT | High |
| ITOT-06 | SCADA or HMI service disruption | OT | High |
| ITOT-07 | Backup infrastructure compromise | IT / Infrastructure | High |
| ITOT-08 | Loss of industrial security monitoring visibility | OT / Security | High |

These are representative educational scenarios, not confirmed incidents.

## 8. Actions Requiring Special Approval

The following activities require appropriate technical, operational or safety approval before execution:

| Action | Required Coordination |
|---|---|
| Isolating a PLC from the network | OT Operations and OT Engineering |
| Restarting SCADA or HMI services | OT Operations and OT Engineering |
| Modifying PLC configurations | Authorised OT Engineering personnel |
| Changing industrial network routes | Network Lead and OT Operations |
| Disabling industrial communication paths | OT Operations and Network Lead |
| Restoring industrial control configurations | OT Engineering and OT Operations |
| Shutting down production equipment | Authorised operational and safety authorities |
| Modifying Industrial DMZ access rules | Network Lead and Security Team |

Emergency procedures must follow the organisation's established operational and safety requirements.

## 9. Evidence Preservation

Evidence must be collected and maintained in a controlled manner.

### 9.1 Evidence Sources

Potential evidence sources include:

- Wazuh alerts and event records.
- Suricata EVE JSON logs.
- Windows Event Logs.
- Linux authentication logs.
- Wireshark packet captures.
- Firewall and OT Security Gateway logs.
- Remote access and jump server records.
- SCADA and HMI logs.
- PLC configuration records.
- Backup system logs.
- Relevant system configuration snapshots.

### 9.2 Evidence Handling Requirements

For each evidence item, record:

- Evidence ID.
- Incident ID.
- Evidence description.
- Source system.
- Collection date and time.
- Collector.
- Original file name.
- File integrity hash, where appropriate.
- Storage location.
- Access restrictions.
- Chain-of-custody details, where required.

Evidence must not be altered unnecessarily. Packet captures and logs must be handled with appropriate privacy and confidentiality safeguards.

## 10. Incident Recovery Validation

Before an incident is closed, the response team should verify the following:

| Validation ID | Validation Requirement | Responsible Function |
|---|---|---|
| REC-01 | Affected systems are free from identified malicious activity | Security Team |
| REC-02 | Compromised credentials have been addressed | IT Security / Identity Team |
| REC-03 | Required endpoint protection is operational | IT Security |
| REC-04 | Network security boundaries are functioning | Network Team |
| REC-05 | Industrial configurations have been reviewed and approved | OT Engineering |
| REC-06 | SCADA and HMI functionality has been verified | OT Operations |
| REC-07 | Required backups are available and verified | Infrastructure Team |
| REC-08 | Security monitoring and alerting are operational | SOC |
| REC-09 | Business and operational services have been accepted | Relevant Service Owner |
| REC-10 | Incident records and evidence are complete | Incident Response Manager |

Validation status must be recorded as:

- Not Started
- In Progress
- Passed
- Failed
- Not Applicable

A validation item must not be marked Passed without supporting evidence.

## 11. Incident Documentation Requirements

Each incident must have a documented record containing:

- Incident identification number.
- Incident category and severity.
- Detection source.
- Affected assets.
- Initial assessment.
- Investigation findings.
- Incident chronology.
- Containment activities.
- Eradication activities.
- Recovery activities.
- Evidence register.
- Communication records.
- Operational impact.
- Approval records.
- Corrective actions.
- Lessons learned.
- Closure decision.

The reusable reporting format is maintained in `incident-report-template.md`.

## 12. Integration With Other Project Sections

These procedures are connected to the following project documents:

| Project Section | Relationship |
|---|---|
| 02 - Industrial Network Architecture | Defines network zones and security boundaries |
| 03 - Asset Inventory | Identifies affected assets and ownership |
| 04 - Risk Assessment | Provides associated cybersecurity risk scenarios |
| 05 - Security Lab | Provides the isolated environment for simulated exercises |
| 06 - Threat Detection | Provides alerts, detection logic and investigation sources |
| 07 - Incident Response | Defines the overall incident response framework |
| 09 - Business Continuity | Supports service continuity and recovery planning |
| 10 - Final Report | Consolidates findings and recommendations |

## 13. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is a fictional organisation.
- This document is an educational incident handling design.
- No actual production IT or OT incident has been investigated.
- No real industrial equipment has been accessed or modified.
- All industrial scenarios are representative examples.
- Actual response procedures must be adapted to the organisation's operational, engineering, safety and regulatory requirements.
- Industrial response actions must be approved by authorised personnel.
- The document does not establish formal compliance with ISO/IEC 27001 or IEC 62443.
- No incident response capability is claimed to be deployed or validated solely by producing this document.

## 14. References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology (OT) Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. NIST SP 800-61 Rev. 3 – Incident Response Recommendations and Considerations for Cybersecurity Risk Management: https://csrc.nist.gov/pubs/sp/800/61/r3/final
3. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework

## 15. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial proposed IT/OT incident handling procedures | Durvank Shashank Mhatre |

---

**End of Document**
