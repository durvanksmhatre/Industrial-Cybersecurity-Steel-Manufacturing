# Industrial Cybersecurity Incident Response Playbooks

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Response Playbooks |
| Document ID | IR-PLAYBOOK-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This document defines proposed incident response playbooks for representative cybersecurity incidents affecting the fictional SteelWorks Manufacturing Ltd. environment.

Each playbook provides a structured response approach covering:

- Incident identification.
- Initial assessment.
- Severity classification.
- Investigation.
- Evidence collection.
- Containment.
- Eradication.
- Recovery.
- Communication.
- Post-incident review.

The playbooks are designed to support coordinated incident handling across enterprise IT, industrial OT, network infrastructure and supporting systems.

## 3. Scope

The playbooks cover representative incidents involving:

- Enterprise identity compromise.
- Ransomware and malware.
- Privileged account misuse.
- Unauthorised remote access.
- Suspicious network communication.
- IT/OT network boundary violations.
- PLC configuration manipulation.
- SCADA and HMI disruption.
- Industrial network availability.
- Backup infrastructure compromise.
- Security monitoring failures.
- Data disclosure and exfiltration.

These scenarios are illustrative and do not represent actual incidents at any real manufacturing organisation.

## 4. General Incident Response Procedure

All playbooks follow a common response structure.

| Phase | Required Activity |
|---|---|
| Identification | Identify the suspicious activity or incident |
| Assessment | Determine affected assets, scope and potential impact |
| Classification | Assign incident category and severity |
| Escalation | Notify appropriate response personnel |
| Investigation | Collect and examine relevant evidence |
| Containment | Apply authorised measures to limit impact |
| Eradication | Address the threat and underlying cause |
| Recovery | Restore systems and verify integrity |
| Closure | Record outcomes and obtain required approvals |
| Review | Identify lessons learned and corrective actions |

For OT incidents, operational safety and process continuity must be assessed before containment or recovery actions.

---

# 5. Playbook IR-PB-01: Ransomware Incident

## 5.1 Scenario

Ransomware activity is detected on an enterprise server or workstation.

Possible indicators include:

- Unexpected file modifications.
- Unusual file encryption activity.
- Suspicious process execution.
- Security alerts indicating malware.
- Unusual authentication activity.
- Loss of access to business files.

## 5.2 Potentially Affected Assets

- SWM-IT-003 — Enterprise Server.
- SWM-IT-005 — Employee Workstations.
- SWM-IT-008 — Backup Management Server.
- SWM-INF-004 — Backup Storage Infrastructure.

## 5.3 Detection Sources

- Wazuh security alerts.
- Endpoint security notifications.
- File Integrity Monitoring events.
- System and application logs.
- Network monitoring alerts.

## 5.4 Initial Response

1. Record the original security alert.
2. Identify the affected endpoint or server.
3. Review the alert and related system events.
4. Identify potentially affected accounts.
5. Determine whether additional systems show similar activity.
6. Notify the SOC Lead and Incident Response Manager.
7. Assess potential impact on business operations and backups.

## 5.5 Containment

Subject to appropriate authorisation:

- Isolate affected enterprise endpoints.
- Restrict confirmed compromised accounts.
- Review suspicious remote access sessions.
- Apply approved network restrictions.
- Protect backup infrastructure from further unauthorised access.
- Identify potentially affected connected systems.

Do not automatically disconnect industrial systems merely because ransomware is suspected on an enterprise endpoint. Assess actual connectivity and operational dependencies first.

## 5.6 Eradication

- Identify and remove confirmed malicious components.
- Address compromised credentials.
- Remove unauthorised persistence.
- Correct the exploited weakness where identified.
- Review affected endpoint configurations.
- Validate security monitoring.

## 5.7 Recovery

- Restore affected systems from trusted backups where necessary.
- Verify system integrity.
- Confirm that security controls are functioning.
- Obtain system-owner approval.
- Monitor restored systems for recurring suspicious activity.

## 5.8 Evidence

- Original security alerts.
- Endpoint security records.
- Relevant system logs.
- File integrity events.
- Authentication records.
- Backup status records.
- Containment and recovery approvals.

## 5.9 Escalation

Escalate to the Incident Response Manager, Information Security Manager, IT Infrastructure Manager and Business Continuity Manager according to impact.

## 5.10 Closure Criteria

- Affected systems have been assessed.
- The threat has been addressed or remaining exposure documented.
- Recovery has been verified.
- Relevant evidence has been preserved.
- Outstanding corrective actions have been assigned.

---

# 6. Playbook IR-PB-02: Account Compromise

## 6.1 Scenario

A legitimate user account is suspected of being compromised.

Possible indicators include:

- Repeated failed authentication.
- Unusual successful logins.
- Unexpected account activity.
- Suspicious privilege changes.
- Unrecognised authentication sessions.

## 6.2 Potentially Affected Assets

- SWM-IT-002 — Active Directory.
- SWM-IT-003 — Enterprise Server.
- SWM-NET-005 — Remote Access Gateway.
- SWM-SEC-005 — Privileged Access Management Platform.

## 6.3 Detection Sources

- Wazuh authentication alerts.
- Windows Security Logs.
- Identity audit records.
- Remote access logs.
- Privileged access records.

## 6.4 Initial Response

1. Record the alert or report.
2. Identify the affected account.
3. Review relevant authentication events.
4. Determine whether successful unauthorised access is suspected.
5. Identify potentially accessed systems.
6. Notify the SOC Lead.
7. Assess whether the account has privileged access.

## 6.5 Containment

Subject to authorisation:

- Restrict or disable the affected account where appropriate.
- Revoke suspicious active sessions.
- Restrict associated access tokens where supported.
- Review privileged group membership.
- Restrict suspicious remote access.
- Apply appropriate additional authentication controls.

## 6.6 Eradication

- Determine the likely compromise method.
- Reset credentials through approved procedures.
- Remove unauthorised account changes.
- Review associated accounts and privileges.
- Address the underlying authentication weakness.
- Verify identity security configurations.

## 6.7 Recovery

- Restore legitimate account access through authorised procedures.
- Verify access permissions.
- Review recent account activity.
- Monitor for repeated suspicious authentication.
- Confirm with the relevant system owner.

## 6.8 Evidence

- Authentication logs.
- Account change records.
- Privileged access logs.
- Remote access records.
- Relevant Wazuh alerts.
- Investigation and approval records.

## 6.9 Escalation

Escalate suspected privileged account compromise to the Information Security Manager and Incident Response Manager.

## 6.10 Closure Criteria

- Account compromise has been investigated.
- Unauthorised access has been addressed.
- Credentials and permissions have been reviewed.
- Evidence has been preserved.
- Monitoring is functioning.

---

# 7. Playbook IR-PB-03: Unauthorised Remote Access

## 7.1 Scenario

An unauthorised or suspicious remote access session is detected involving enterprise IT or an industrial network boundary.

Possible indicators include:

- Unrecognised remote access sessions.
- Unapproved vendor connections.
- Suspicious authentication activity.
- Access outside approved authorisation.
- Unexpected activity through a jump server.

## 7.2 Potentially Affected Assets

- SWM-NET-003 — Industrial DMZ Security Gateway.
- SWM-NET-004 — OT Security Gateway.
- SWM-NET-005 — Remote Access Gateway.
- SWM-OT-003 — SCADA Server.
- SWM-OT-005 — Engineering Workstation.

## 7.3 Detection Sources

- Remote access gateway logs.
- Authentication records.
- Jump server logs.
- Firewall and gateway logs.
- Suricata alerts where traffic is visible.
- Wazuh alerts from monitored systems.

## 7.4 Initial Response

1. Record the remote access alert.
2. Identify the source account and session.
3. Determine the intended access destination.
4. Review the applicable approval record.
5. Identify the relevant network zone.
6. Determine whether OT systems were accessed.
7. Notify the Incident Response Manager and relevant OT personnel.

## 7.5 Containment

Subject to appropriate authority:

- Suspend an unauthorised remote session.
- Restrict the affected account.
- Disable unapproved access pathways.
- Review active privileged sessions.
- Apply approved gateway restrictions.
- Preserve session records.

If the session involves an industrial system, coordinate containment with OT operations and engineering personnel.

## 7.6 Eradication

- Remove unauthorised access permissions.
- Review compromised credentials.
- Correct remote access configuration weaknesses.
- Review vendor access arrangements.
- Verify jump server security.
- Review privileged access controls.

## 7.7 Recovery

- Re-establish only approved remote access.
- Verify identity and authorisation controls.
- Confirm that relevant gateway logs are available.
- Obtain the required system-owner approval.

## 7.8 Evidence

- Remote access session records.
- Authentication logs.
- Jump server records.
- Gateway logs.
- Access approval records.
- Relevant network alerts.

## 7.9 Escalation

Escalate suspected access to OT environments to the Incident Response Manager, OT Operations Manager and OT Engineering Lead.

## 7.10 Closure Criteria

- Unauthorised access has been addressed.
- The access scope has been investigated.
- Required permissions have been reviewed.
- Evidence and approvals have been documented.

---

# 8. Playbook IR-PB-04: Suspicious Network Communication

## 8.1 Scenario

Monitoring identifies unusual network communication between enterprise IT systems, industrial network zones or external destinations.

Possible indicators include:

- Unexpected network connections.
- Unusual DNS activity.
- Unauthorised communication across network boundaries.
- Unexpected traffic involving industrial assets.
- Suspicious communication patterns.

## 8.2 Potentially Affected Assets

- SWM-NET-001 — Enterprise Firewall.
- SWM-NET-002 — Industrial Network Switch.
- SWM-NET-003 — Industrial DMZ Security Gateway.
- SWM-NET-004 — OT Security Gateway.
- SWM-OT-003 — SCADA Server.
- SWM-OT-006 — PLC / Controller.

## 8.3 Detection Sources

- Suricata alerts.
- Wireshark packet captures.
- Firewall logs.
- Network gateway logs.
- Network management records.

## 8.4 Initial Response

1. Record the network alert.
2. Identify source and destination systems.
3. Review the observed communication.
4. Identify the relevant network zones.
5. Compare the activity with approved communication requirements.
6. Determine whether industrial assets are involved.
7. Preserve relevant network evidence.

## 8.5 Containment

Subject to authorisation:

- Review the affected communication pathway.
- Restrict confirmed unauthorised traffic through approved controls.
- Review relevant firewall and gateway rules.
- Coordinate any OT boundary changes with operational personnel.
- Monitor related communication activity.

Avoid broad network isolation based only on an unverified alert.

## 8.6 Eradication

- Correct unauthorised network configurations.
- Remove unapproved communication permissions.
- Address compromised source systems where identified.
- Review segmentation controls.
- Validate authorised communication requirements.

## 8.7 Recovery

- Verify approved network pathways.
- Confirm required industrial communication is functioning.
- Review network monitoring visibility.
- Obtain appropriate operational approval.

## 8.8 Evidence

- Suricata EVE JSON events.
- Wireshark packet captures.
- Firewall logs.
- Network configuration records.
- Gateway logs.
- Investigation notes.

## 8.9 Escalation

Escalate incidents involving industrial network boundaries to the Incident Response Manager, Network Lead and OT Operations Manager.

## 8.10 Closure Criteria

- Communication has been investigated.
- Unauthorised activity has been addressed.
- Approved connectivity has been verified.
- Relevant evidence has been retained.

---

# 9. Playbook IR-PB-05: Suspected PLC Configuration Manipulation

## 9.1 Scenario

An unexpected or unauthorised change to a PLC configuration is suspected.

Possible indicators include:

- Unexpected engineering activity.
- Unapproved configuration changes.
- Unusual controller diagnostics.
- Differences between approved and recorded configurations.
- Unexpected engineering workstation activity.

## 9.2 Potentially Affected Assets

- SWM-OT-005 — Engineering Workstation.
- SWM-OT-006 — PLC / Controller.
- SWM-OT-003 — SCADA Server.
- SWM-NET-004 — OT Security Gateway.

## 9.3 Detection Sources

- PLC diagnostics where supported.
- Engineering workstation logs.
- Approved configuration records.
- Engineering change records.
- Network monitoring.
- OpenPLC simulation evidence in the educational lab.

## 9.4 Initial Response

1. Record the reported configuration anomaly.
2. Identify the affected controller and process area.
3. Notify the OT Operations Manager and OT Engineering Lead.
4. Review approved engineering change records.
5. Identify the relevant engineering workstation.
6. Assess possible process and safety implications.
7. Preserve available diagnostic and configuration evidence.

## 9.5 Containment

All containment decisions must be directed or approved by authorised OT operational and engineering personnel.

Possible measures may include:

- Restricting unauthorised engineering access.
- Suspending an unapproved remote engineering session.
- Applying approved access restrictions.
- Preserving relevant configuration records.
- Coordinating process safeguards with operations.

**Do not independently power off, disconnect, reset or modify a production PLC as a cybersecurity response action.**

## 9.6 Eradication

- Identify the source of the unauthorised change.
- Remove unauthorised engineering access.
- Address compromised credentials.
- Review engineering workstation security.
- Verify configuration records against approved references.
- Perform any necessary correction only under authorised engineering change control.

## 9.7 Recovery

- Obtain engineering verification of the controller configuration.
- Confirm operational behaviour through approved procedures.
- Verify required monitoring and access controls.
- Obtain operational approval before considering the affected process recovered.

## 9.8 Evidence

- Controller diagnostic records.
- Configuration comparison records.
- Engineering workstation logs.
- Approved change records.
- Relevant network alerts.
- Investigation and approval records.

## 9.9 Escalation

Immediately involve the OT Operations Manager, OT Engineering Lead and Incident Response Manager when a credible PLC configuration integrity concern is identified.

If personnel safety or process safety may be affected, follow the established operational emergency procedures.

## 9.10 Closure Criteria

- The configuration issue has been investigated.
- Operational and engineering verification is documented.
- Unauthorised access has been addressed.
- Relevant evidence is preserved.
- Recovery approval has been obtained.

---

# 10. Playbook IR-PB-06: SCADA or HMI Service Disruption

## 10.1 Scenario

A SCADA server or HMI becomes unavailable or exhibits abnormal behaviour.

Possible indicators include:

- Loss of supervisory visibility.
- Unexpected application failures.
- HMI communication problems.
- Monitoring service interruption.
- Unusual endpoint or network alerts.

## 10.2 Potentially Affected Assets

- SWM-OT-003 — SCADA Server.
- SWM-OT-004 — HMI Workstation.
- SWM-OT-006 — PLC / Controller.
- SWM-NET-002 — Industrial Network Switch.

## 10.3 Detection Sources

- SCADA application logs.
- HMI system events.
- Wazuh endpoint alerts where supported.
- Network monitoring.
- Operator reports.
- System health records.

## 10.4 Initial Response

1. Record the service disruption.
2. Notify OT operations.
3. Identify the affected SCADA or HMI components.
4. Determine whether controller communication is affected.
5. Assess process visibility and operational impact.
6. Review available system and network logs.
7. Determine whether the disruption may be security-related.

## 10.5 Containment

Containment must be coordinated by authorised OT personnel.

Possible actions include:

- Restricting confirmed unauthorised access.
- Reviewing affected communication pathways.
- Applying approved access controls.
- Preserving system state and relevant evidence.
- Coordinating operational fallback procedures where established.

Do not restart or disconnect industrial systems without appropriate operational assessment and approval.

## 10.6 Eradication

- Identify the cause of the disruption.
- Address confirmed malware or unauthorised changes.
- Correct relevant configuration weaknesses.
- Verify system dependencies.
- Review privileged access and remote sessions.

## 10.7 Recovery

- Restore affected services through approved procedures.
- Verify SCADA/HMI integrity.
- Confirm communication with relevant controllers.
- Obtain operator and engineering verification.
- Monitor system stability.

## 10.8 Evidence

- SCADA application logs.
- HMI system records.
- Network alerts.
- System health information.
- Operator observations.
- Recovery and approval records.

## 10.9 Escalation

Notify the OT Operations Manager, OT Engineering Lead and Incident Response Manager.

## 10.10 Closure Criteria

- Service availability has been verified.
- Operational visibility has been restored or an approved alternative established.
- Relevant system integrity checks are documented.
- Evidence and approvals are recorded.

---

# 11. Playbook IR-PB-07: Backup Infrastructure Compromise

## 11.1 Scenario

Suspicious activity is identified involving backup management systems or backup storage.

Possible indicators include:

- Unauthorised backup administration.
- Unexpected backup deletion or modification.
- Unusual access to backup storage.
- Backup job failures.
- Suspicious privileged activity.

## 11.2 Potentially Affected Assets

- SWM-IT-008 — Backup Management Server.
- SWM-INF-004 — Backup Storage Infrastructure.
- SWM-IT-003 — Enterprise Server.

## 11.3 Detection Sources

- Backup application audit logs.
- Storage system logs.
- Authentication records.
- Wazuh alerts where configured.
- System and infrastructure monitoring.

## 11.4 Initial Response

1. Record the alert or report.
2. Identify affected backup systems.
3. Review recent backup administration activity.
4. Determine whether backup integrity may be affected.
5. Identify relevant administrator accounts.
6. Assess the availability of unaffected recovery copies.
7. Notify the Incident Response Manager and IT Infrastructure Manager.

## 11.5 Containment

Subject to authorisation:

- Restrict compromised administrative accounts.
- Revoke suspicious access sessions.
- Protect unaffected backup copies.
- Restrict unauthorised management access.
- Preserve relevant backup and storage logs.

## 11.6 Eradication

- Address compromised accounts.
- Remove unauthorised access.
- Correct backup management weaknesses.
- Review backup configuration integrity.
- Investigate suspicious changes.

## 11.7 Recovery

- Verify backup integrity.
- Identify trusted recovery copies.
- Perform authorised recovery testing.
- Confirm system restoration requirements.
- Document recovery approval.

## 11.8 Evidence

- Backup application logs.
- Storage audit records.
- Authentication logs.
- Backup job status records.
- Administrative activity records.
- Recovery verification evidence.

## 11.9 Escalation

Notify the IT Infrastructure Manager, Incident Response Manager, Information Security Manager and Business Continuity Manager according to impact.

## 11.10 Closure Criteria

- Backup compromise has been investigated.
- Unauthorised access has been addressed.
- Trusted recovery options have been assessed.
- Relevant evidence has been preserved.
- Recovery readiness has been documented.

---

# 12. Playbook IR-PB-08: Security Monitoring Infrastructure Failure

## 12.1 Scenario

The organisation loses visibility into one or more security monitoring capabilities.

Possible indicators include:

- Wazuh agent disconnection.
- SIEM service interruption.
- Suricata sensor failure.
- Missing security events.
- Monitoring dashboard unavailability.
- Unexpected changes to monitoring configurations.

## 12.2 Potentially Affected Assets

- SWM-SEC-001 — SIEM Platform.
- SWM-SEC-003 — Network Intrusion Detection System.
- SWM-SEC-002 — Endpoint Detection and Response Platform.
- SWM-INF-001 — Virtualisation Infrastructure.

## 12.3 Detection Sources

- Wazuh service and agent status.
- Suricata service logs.
- System monitoring.
- Infrastructure logs.
- Security platform audit records.

## 12.4 Initial Response

1. Record the monitoring failure.
2. Identify the affected monitoring component.
3. Determine the scope of lost visibility.
4. Check whether underlying systems remain operational.
5. Identify missing telemetry sources.
6. Assess whether the failure is technical or potentially malicious.
7. Notify the SOC Lead and Incident Response Manager.

## 12.5 Containment

Subject to authorisation:

- Restrict unauthorised administrative access.
- Preserve available monitoring logs.
- Protect unaffected monitoring systems.
- Apply approved infrastructure restrictions.
- Establish alternative approved monitoring arrangements where available.

## 12.6 Eradication

- Identify the cause of the monitoring failure.
- Address unauthorised configuration changes.
- Correct relevant service or infrastructure issues.
- Review administrator access.
- Verify monitoring configurations.

## 12.7 Recovery

- Restore affected monitoring services.
- Verify agent connectivity.
- Confirm Suricata sensor visibility.
- Verify event ingestion.
- Confirm alert generation through approved tests.
- Document any remaining monitoring gaps.

## 12.8 Evidence

- Wazuh service logs.
- Agent status records.
- Suricata logs.
- System event records.
- Infrastructure monitoring records.
- Recovery validation evidence.

## 12.9 Escalation

Notify the SOC Lead, Information Security Manager, IT Infrastructure Manager and Incident Response Manager.

## 12.10 Closure Criteria

- Monitoring services have been restored or an approved alternative is available.
- Required telemetry sources have been checked.
- Detection functionality has been validated.
- Monitoring gaps have been documented.

---

## 13. Playbook Summary Matrix

| Playbook ID | Incident Scenario | Primary Environment | Main Response Teams |
|---|---|---|---|
| IR-PB-01 | Ransomware Incident | IT | SOC, IT, Security |
| IR-PB-02 | Account Compromise | IT | SOC, IT, Security |
| IR-PB-03 | Unauthorised Remote Access | IT / OT Boundary | SOC, Network, OT |
| IR-PB-04 | Suspicious Network Communication | IT / OT | SOC, Network, OT |
| IR-PB-05 | PLC Configuration Manipulation | OT | OT Operations, OT Engineering, Security |
| IR-PB-06 | SCADA or HMI Service Disruption | OT | OT Operations, OT Engineering, IT |
| IR-PB-07 | Backup Infrastructure Compromise | IT / Infrastructure | IT, SOC, Security, Business Continuity |
| IR-PB-08 | Security Monitoring Infrastructure Failure | Security Infrastructure | SOC, IT, Security |

## 14. Incident Response Playbook Validation

Each playbook should be reviewed and validated through authorised tabletop exercises or isolated laboratory simulations.

Validation should assess:

- Correct incident identification.
- Appropriate incident classification.
- Correct stakeholder notification.
- Evidence collection and documentation.
- Containment decision quality.
- IT/OT coordination.
- Recovery verification.
- Incident closure documentation.

No playbook should be considered operationally validated solely because it has been documented.

## 15. Evidence Management

Suggested evidence structure:

```text
07-Incident-Response/
└── evidence/
    ├── IR-PB-01-ransomware/
    ├── IR-PB-02-account-compromise/
    ├── IR-PB-03-remote-access/
    ├── IR-PB-04-network-communication/
    ├── IR-PB-05-plc-configuration/
    ├── IR-PB-06-scada-hmi-disruption/
    ├── IR-PB-07-backup-compromise/
    └── IR-PB-08-monitoring-failure/
```

Evidence must be genuine, appropriately sanitised and associated with the relevant incident or authorised exercise.

## 16. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- All scenarios are hypothetical.
- No real industrial incidents are represented.
- Playbooks are proposed and have not been formally approved.
- Actual containment requires appropriate authority.
- OT activities require operational and engineering coordination.
- Industrial safety requirements take precedence over ordinary cybersecurity procedures.
- Vendor-specific system behaviour must be considered before applying real-world procedures.
- Laboratory simulation does not establish production readiness.

## 17. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 18. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident response playbooks | Durvank Shashank Mhatre |
