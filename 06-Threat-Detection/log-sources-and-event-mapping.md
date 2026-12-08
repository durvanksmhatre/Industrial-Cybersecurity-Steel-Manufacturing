# Log Sources and Event Mapping

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Log Sources and Event Mapping |
| Document ID | DET-DOC-06 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Monitoring Tools | Wazuh, Suricata, Wireshark |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the proposed security log collection and event mapping framework for the fictional SteelWorks Manufacturing Ltd. environment.

It identifies relevant log sources across enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting infrastructure.

The objectives are to:

- Identify important security log sources.
- Map assets to relevant telemetry.
- Define event categories and monitoring requirements.
- Establish relationships between logs and detection use cases.
- Support security alert investigation.
- Identify logging limitations within industrial environments.
- Establish requirements for event collection, retention and protection.

The log sources and events described in this document are representative examples. Their actual availability depends on system configuration, product capabilities and operational requirements.

## 3. Log Collection Architecture

The proposed monitoring architecture combines endpoint telemetry, network monitoring and available industrial system events.

### 3.1 High-Level Workflow

**IT/OT Assets → Log and Telemetry Generation → Collection and Monitoring → Event Analysis → Detection Alert → Investigation → Response**

### 3.2 Monitoring Components

| Component | Responsibility |
|---|---|
| Windows Endpoints | Generate Windows security and system events |
| Linux Endpoints | Generate authentication and system logs |
| Active Directory | Generate identity and authentication events |
| Enterprise Servers | Generate operating system and application logs |
| Industrial Systems | Generate available control and operational events |
| Network Infrastructure | Generate firewall, gateway and network events |
| Wazuh Agents | Collect configured endpoint telemetry |
| Wazuh Server | Analyse and process collected security events |
| Suricata | Inspect visible network traffic |
| Wireshark | Support packet-level investigation |
| Security Analyst | Review alerts and investigate suspicious activity |

### 3.3 Collection Principles

The proposed collection approach follows these principles:

1. Collect logs relevant to security monitoring.
2. Prioritise critical IT and OT assets.
3. Protect log integrity and availability.
4. Synchronise system clocks where operationally appropriate.
5. Apply least privilege to log collection.
6. Avoid unnecessary collection of sensitive information.
7. Use passive monitoring where active interaction could affect OT availability.
8. Validate that expected events are actually generated and received.

## 4. Enterprise IT Log Sources

Enterprise IT systems provide important identity, endpoint, server and application security information.

| Asset ID | Asset | Log Source | Relevant Events | Monitoring Tool |
|---|---|---|---|---|
| SWM-IT-001 | ERP System | Application logs | User activity, access failures, configuration changes | Application logging / Wazuh where supported |
| SWM-IT-002 | Active Directory | Windows Security logs | Authentication failures, account creation, privilege changes | Wazuh |
| SWM-IT-003 | Enterprise Server | Windows/Linux system logs | Authentication, service changes, process and system events | Wazuh |
| SWM-IT-004 | Email System | Mail and authentication logs | Suspicious sign-ins, mailbox changes, delivery events | Native logging / SIEM integration |
| SWM-IT-005 | Employee Workstations | Endpoint security and system logs | Login activity, file changes, security events | Wazuh |
| SWM-IT-006 | Database Server | Database audit logs | Authentication, privileged operations, configuration changes | Native logging / SIEM integration |
| SWM-IT-007 | Business Application Server | Application logs | Application errors, access attempts, administrative changes | Application logging |
| SWM-IT-008 | Backup Management Server | Backup and system logs | Backup failures, deletion attempts, configuration changes | Wazuh / native logging |

### 4.1 Important Enterprise Events

Representative events include:

- Repeated failed authentication.
- Successful privileged authentication.
- New user account creation.
- Changes to group membership.
- Changes to security policies.
- Unusual service activity.
- File integrity changes.
- Backup failures.
- Suspicious application access.

These events support the investigation of identity compromise, ransomware, privilege abuse and unauthorised access.

## 5. Industrial OT Log Sources

Industrial OT systems require special consideration because availability, safety and production continuity are essential.

Log collection must be designed according to equipment capabilities and operational constraints.

| Asset ID | Asset | Potential Log Source | Relevant Events | Monitoring Approach |
|---|---|---|---|---|
| SWM-OT-001 | Manufacturing Operations Management System | Application and operating system logs | User access, operational changes, service failures | Native logging |
| SWM-OT-002 | Industrial Historian | Historian audit and application logs | Data access, configuration changes, service status | Native logging / approved forwarding |
| SWM-OT-003 | SCADA Server | SCADA application and system logs | Operator login, alarm activity, configuration changes | Native logging |
| SWM-OT-004 | HMI Workstation | Operating system and HMI logs | User sessions, application errors, configuration changes | Native logging |
| SWM-OT-005 | Engineering Workstation | System and engineering application logs | Engineering access, project file changes, software activity | Endpoint logging where supported |
| SWM-OT-006 | PLC / Controller | Controller diagnostics and available audit records | Program changes, mode changes, faults | Native diagnostics / approved monitoring |
| SWM-OT-007 | Industrial Sensors | Device or gateway telemetry | Device status, measurement anomalies, communication failures | Approved monitoring |
| SWM-OT-008 | Actuators and Drives | Device diagnostics and controller events | Faults, operating status, command-related events | Approved monitoring |

### 5.1 OT Logging Limitations

Industrial devices may have different logging capabilities.

Some PLCs and embedded devices may not provide the same detailed audit information as enterprise operating systems.

Potential limitations include:

- Limited event storage.
- Restricted audit capabilities.
- Proprietary log formats.
- Limited remote log forwarding.
- Performance constraints.
- Vendor-specific diagnostic interfaces.
- Operational restrictions on configuration changes.

Where direct log collection is not appropriate, approved network monitoring and existing operational logs may provide supplementary visibility.

Wazuh agents should not be assumed to run on PLCs or other embedded industrial controllers.

## 6. Network Infrastructure Log Sources

Network infrastructure provides visibility into communication between enterprise IT, the Industrial DMZ and OT environments.

| Asset ID | Asset | Log Source | Relevant Events | Monitoring Approach |
|---|---|---|---|---|
| SWM-NET-001 | Enterprise Firewall | Firewall logs | Allowed and denied connections, policy changes | SIEM integration |
| SWM-NET-002 | Industrial Network Switch | Network management logs | Port status, configuration changes, link failures | Native logging / network monitoring |
| SWM-NET-003 | Industrial DMZ Security Gateway | Gateway and firewall logs | Boundary traffic, access decisions, administrative changes | SIEM integration |
| SWM-NET-004 | OT Security Gateway | Gateway and firewall logs | IT/OT boundary communication, policy violations | SIEM integration |
| SWM-NET-005 | Remote Access Gateway | Authentication and session logs | Remote logins, failed access, session activity | SIEM integration |
| SWM-NET-006 | Network Management System | System and network monitoring logs | Device availability, configuration changes, network faults | Native logging / SIEM integration |

### 6.1 Network Monitoring Events

Important network events include:

- Unexpected connections.
- Denied communication attempts.
- Unusual source and destination combinations.
- Changes to network security policies.
- Remote access activity.
- Unexpected communication across security zones.
- Network device availability changes.

Suricata can provide additional visibility into network traffic that reaches its monitoring interface.

It does not automatically receive firewall, switch or gateway administrative logs.

## 7. Cybersecurity System Log Sources

Security infrastructure produces telemetry that helps determine whether monitoring and protection capabilities are functioning correctly.

| Asset ID | Asset | Log Source | Relevant Events | Monitoring Tool |
|---|---|---|---|---|
| SWM-SEC-001 | SIEM Platform | SIEM application logs | Alert processing, service health, configuration changes | Native SIEM monitoring |
| SWM-SEC-002 | Endpoint Detection and Response Platform | EDR alerts and audit logs | Malware detections, endpoint incidents, policy changes | EDR platform |
| SWM-SEC-003 | Network Intrusion Detection System | Suricata logs | Network alerts, protocol events, sensor health | Suricata / Wazuh integration |
| SWM-SEC-004 | Vulnerability Management Platform | Scanner and management logs | Assessment results, scan failures, findings | Native platform logging |
| SWM-SEC-005 | Privileged Access Management Platform | PAM audit logs | Privileged sessions, approvals, credential access | Native platform logging |

### 7.1 Security Monitoring Health

Security systems must also be monitored for their own availability and integrity.

Examples include:

- SIEM service failures.
- Missing endpoint telemetry.
- Suricata sensor interruptions.
- Unexpected changes to detection rules.
- EDR agent disconnection.
- Unauthorised security configuration changes.

A monitoring platform that is unavailable or receiving incomplete telemetry can create detection blind spots.

## 8. Supporting Infrastructure Log Sources

| Asset ID | Asset | Log Source | Relevant Events | Monitoring Approach |
|---|---|---|---|---|
| SWM-INF-001 | Virtualisation Infrastructure | Hypervisor logs | VM creation, deletion, administrative activity | Native logging |
| SWM-INF-002 | Network Time Infrastructure | Time service logs | Synchronisation failures, configuration changes | Native logging |
| SWM-INF-003 | Physical Security Infrastructure | Access control logs | Restricted-area access, access denials | Native logging |
| SWM-INF-004 | Backup Storage Infrastructure | Storage and backup logs | Backup deletion, access changes, storage failures | Native logging |

Supporting infrastructure can affect the security and availability of multiple dependent systems.

## 9. Detection Use Case to Log Source Mapping

The following table connects the 12 proposed detection use cases with their primary telemetry sources.

| Detection ID | Detection Scenario | Primary Log Source | Supporting Source | Tool |
|---|---|---|---|---|
| DET-01 | Repeated Failed Authentication | Windows Security / Linux authentication logs | Identity logs | Wazuh |
| DET-02 | Suspicious Privileged Activity | Security and audit logs | PAM logs | Wazuh / PAM |
| DET-03 | Unauthorised Account Creation | Active Directory Security logs | Identity audit logs | Wazuh |
| DET-04 | Unexpected File Integrity Change | File Integrity Monitoring events | Endpoint system logs | Wazuh |
| DET-05 | Suspicious Network Connections | Network traffic | Firewall logs | Suricata / Wireshark |
| DET-06 | Potential Endpoint Compromise | Endpoint security logs | System and application logs | Wazuh |
| DET-07 | Unauthorised Remote Access | Remote access gateway logs | Authentication logs | SIEM / Wazuh where integrated |
| DET-08 | Suspicious DNS Activity | DNS traffic and resolver logs | Network packet capture | Suricata / Wireshark |
| DET-09 | Unusual Industrial Network Communication | Network traffic | OT gateway logs | Suricata / Wireshark |
| DET-10 | Potential PLC Configuration Change | PLC diagnostics and engineering logs | Engineering workstation logs | Native logging / approved monitoring |
| DET-11 | Industrial Monitoring Visibility Loss | Sensor and gateway health logs | SIEM monitoring events | Wazuh / native monitoring |
| DET-12 | Security Monitoring Service Disruption | SIEM and endpoint service logs | Suricata and infrastructure health logs | Wazuh / native monitoring |

The actual availability of each source must be confirmed before the corresponding detection use case is considered operational.

## 10. Event Mapping and Normalisation

Event normalisation helps analysts interpret information generated by different systems.

The proposed common event fields are:

| Field | Description |
|---|---|
| timestamp | Date and time of the event |
| hostname | System generating the event |
| source_ip | Originating IP address, where available |
| destination_ip | Destination IP address, where available |
| username | Associated account, where available |
| event_id | Original event identifier |
| event_category | General event classification |
| event_action | Activity performed |
| severity | Event or alert severity |
| log_source | Originating application or system |
| asset_id | Associated asset register identifier |
| detection_id | Related detection use case |
| outcome | Success, failure or other recorded result |

These are conceptual common fields. Different tools may use different field names and data structures.

Original event data should be retained where appropriate to support investigation and traceability.

## 11. Example Event Mapping

### 11.1 Failed Windows Authentication

| Field | Example |
|---|---|
| Asset ID | SWM-IT-002 |
| Log Source | Windows Security Log |
| Event ID | 4625 |
| Event Category | Authentication |
| Event Action | Failed Login |
| Detection ID | DET-01 |
| Monitoring Tool | Wazuh |
| Priority | Medium |

**Security Relevance:**

Repeated failed authentication events may indicate password guessing, credential misuse or legitimate user error.

The event should be investigated in context rather than treated as confirmation of an attack.

### 11.2 New User Account Creation

| Field | Example |
|---|---|
| Asset ID | SWM-IT-002 |
| Log Source | Windows Security Log |
| Event ID | 4720 |
| Event Category | Identity Management |
| Event Action | User Account Created |
| Detection ID | DET-03 |
| Monitoring Tool | Wazuh |
| Priority | High |

**Security Relevance:**

Unexpected account creation may indicate unauthorised identity changes or administrative misuse.

The analyst should verify the initiating account, approval record and business justification.

### 11.3 File Integrity Modification

| Field | Example |
|---|---|
| Asset ID | SWM-IT-003 |
| Log Source | File Integrity Monitoring |
| Event Category | File Integrity |
| Event Action | File Modified |
| Detection ID | DET-04 |
| Monitoring Tool | Wazuh |
| Priority | Medium |

**Security Relevance:**

Unexpected modifications to important files may indicate unauthorised changes, malware activity or legitimate administrative maintenance.

The affected file, user context and change approval should be reviewed.

### 11.4 Network Boundary Communication

| Field | Example |
|---|---|
| Asset ID | SWM-NET-004 |
| Log Source | Network Traffic |
| Event Category | Network Communication |
| Event Action | IT/OT Boundary Traffic Observed |
| Detection ID | DET-09 |
| Monitoring Tool | Suricata |
| Priority | High |

**Security Relevance:**

Unexpected communication between enterprise IT and industrial OT networks may indicate segmentation weaknesses or unauthorised connectivity.

The analyst should compare the traffic with the approved network communication matrix.

### 11.5 PLC Configuration Change

| Field | Example |
|---|---|
| Asset ID | SWM-OT-006 |
| Log Source | PLC Diagnostics / Engineering Application |
| Event Category | Industrial Configuration |
| Event Action | Program or Configuration Change |
| Detection ID | DET-10 |
| Monitoring Tool | Native PLC Monitoring / Approved Monitoring |
| Priority | High |

**Security Relevance:**

Unexpected controller configuration changes may affect industrial process integrity and availability.

The activity must be compared with approved engineering change records.

This example does not imply that all PLCs generate or export equivalent audit records.

## 12. Log Collection and Integration Requirements

### 12.1 Wazuh Integration

Wazuh can collect supported endpoint and application logs through configured agents and log collection mechanisms.

Proposed sources include:

- Windows Security logs.
- Windows System logs.
- Linux authentication logs.
- Linux system logs.
- File Integrity Monitoring events.
- Selected application logs.
- Suricata EVE JSON, when explicitly configured.

Integration requirements:

1. Identify the log source.
2. Confirm that the source generates the required events.
3. Configure appropriate collection.
4. Verify event ingestion.
5. Review decoded event fields.
6. Create or tune detection rules.
7. Validate alert generation.
8. Preserve investigation evidence.

### 12.2 Suricata Integration

Suricata provides network-based monitoring and structured event output.

Proposed sources include:

- Network alerts.
- DNS events.
- Flow events.
- Protocol metadata.
- Available anomaly events.

Suricata visibility depends on sensor placement and the traffic accessible to its monitoring interface.

### 12.3 Wireshark Integration

Wireshark supports manual packet-level investigation.

It can help analysts:

- Review packet conversations.
- Inspect network protocols.
- Examine DNS requests.
- Investigate TCP connections.
- Correlate packet activity with Suricata alerts.

Wireshark is an analysis tool in this project, not a centralised log collection platform.

## 13. Log Protection and Governance

Security logs can contain sensitive operational and business information.

The following requirements are proposed:

| Control Area | Requirement |
|---|---|
| Access Control | Restrict log access to authorised personnel |
| Integrity | Protect logs against unauthorised modification |
| Availability | Maintain access to important security records |
| Time Synchronisation | Use reliable time sources where supported |
| Retention | Establish retention according to business and legal requirements |
| Encryption | Protect log transfer and storage where supported |
| Monitoring | Monitor failures in log collection |
| Privacy | Avoid unnecessary collection of personal or confidential information |
| Evidence | Preserve relevant records for investigations |

Specific retention periods must be determined by the organisation's applicable requirements and must not be assumed in this conceptual project.

## 14. Logging Gaps and Monitoring Limitations

Potential monitoring gaps include:

- PLCs with limited audit capabilities.
- Industrial systems without centralised log forwarding.
- Network segments not visible to monitoring sensors.
- Missing endpoint agents.
- Incomplete application logging.
- Incorrect system timestamps.
- Unmonitored remote access sessions.
- Security monitoring service interruptions.
- Unsupported legacy systems.

Each gap should be recorded and assessed according to its business and security impact.

Where direct collection is unsuitable, approved alternative monitoring approaches should be considered.

## 15. Validation Requirements

The proposed log collection framework should be validated using the following checks.

| Validation ID | Validation Activity | Expected Result |
|---|---|---|
| LOG-VAL-01 | Generate a Windows failed login event | Event appears in the configured collection platform |
| LOG-VAL-02 | Generate an authorised account creation event | Relevant identity event is recorded |
| LOG-VAL-03 | Modify a monitored test file | FIM records the modification |
| LOG-VAL-04 | Generate authorised network traffic | Monitoring sensor observes the traffic |
| LOG-VAL-05 | Generate a DNS query | DNS event is available where supported |
| LOG-VAL-06 | Review Suricata EVE JSON | Structured events are available |
| LOG-VAL-07 | Review endpoint agent health | Agent reporting status is visible |
| LOG-VAL-08 | Review monitoring service health | Relevant service status can be assessed |
| LOG-VAL-09 | Compare event timestamps | Event timing is consistent with the test environment |
| LOG-VAL-10 | Review collected event fields | Required fields are available or gaps are documented |

All validation activities must use authorised laboratory systems.

No validation result should be marked successful without supporting evidence.

## 16. Evidence Management

Suggested evidence directory:

```text
06-Threat-Detection/
└── evidence/
    └── log-sources/
        ├── windows-security-logs/
        ├── linux-system-logs/
        ├── wazuh-events/
        ├── suricata-eve/
        ├── wireshark-captures/
        ├── application-logs/
        └── validation-reports/
```

Potential evidence includes:

- Example log records.
- Wazuh event screenshots.
- Suricata EVE JSON records.
- Wireshark captures.
- Log source configuration.
- Event mapping records.
- Validation reports.
- Documented monitoring gaps.

Evidence must be genuine, relevant and appropriately sanitised before publication.

## 17. Conclusion

This document establishes the proposed log source and event mapping framework for the fictional industrial environment.

It connects enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting infrastructure with relevant monitoring and detection requirements.

The framework supports the wider threat detection process by identifying where security events originate, how they may be collected and how analysts can use them during investigations.

Actual monitoring coverage must be established through deployment, configuration and documented validation.

---

## 18. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Microsoft Windows Security Auditing — https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/
4. Wireshark Documentation — https://www.wireshark.org/docs/
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
6. NIST Cybersecurity Framework — https://www.nist.gov/cyberframework

---

## 19. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
