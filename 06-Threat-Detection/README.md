# Threat Detection and Security Monitoring

## 1. Overview

This section documents the threat detection and security monitoring approach for the fictional SteelWorks Manufacturing Ltd. environment.

The objective is to demonstrate how cybersecurity monitoring capabilities can identify suspicious activities, generate security alerts, support investigations and improve visibility across enterprise IT and industrial OT environments.

The detection approach combines endpoint monitoring, network intrusion detection, log analysis and industrial cybersecurity monitoring concepts.

The project uses Wazuh, Suricata and Wireshark within an isolated virtual laboratory to demonstrate selected detection scenarios.

All activities are educational and do not represent monitoring of an actual steel manufacturing organisation.

## 2. Objectives

The primary objectives of this section are:

- Establish a structured threat detection strategy for an industrial environment.
- Identify relevant cybersecurity threats affecting IT and OT assets.
- Develop representative detection use cases.
- Document Wazuh detection rules and monitoring capabilities.
- Develop Suricata network detection rules.
- Identify relevant security log sources.
- Establish an alert triage and investigation methodology.
- Validate detection logic through controlled laboratory testing.
- Assess detection coverage across critical assets and risks.
- Maintain evidence supporting completed detection activities.

## 3. Scope

The threat detection framework considers the following environments.

### 3.1 Enterprise IT

Representative monitoring areas:

- Authentication activity.
- Privileged account activity.
- Endpoint security events.
- File integrity changes.
- Suspicious network connections.
- Server security events.
- Backup infrastructure activity.

### 3.2 Industrial OT

Representative monitoring areas:

- SCADA and HMI security events.
- Engineering workstation activity.
- PLC configuration changes.
- Industrial network communications.
- Unauthorised remote access.
- Industrial system availability.
- Unexpected communication patterns.

OT monitoring must consider operational safety and availability. Passive monitoring is preferred where active testing could disrupt industrial operations.

### 3.3 Security Infrastructure

Monitoring areas:

- Wazuh server and agent health.
- Suricata alerts.
- Security monitoring availability.
- Log collection failures.
- Detection rule performance.
- Monitoring visibility gaps.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Wazuh | Endpoint monitoring, security event collection and alert analysis |
| Suricata | Network intrusion detection |
| Wireshark | Network packet analysis |
| OpenPLC | Simulated industrial control environment |
| VMware Workstation Pro | Isolated security laboratory |
| Windows | Endpoint security monitoring |
| Ubuntu Linux | Linux endpoint and security services |

The capabilities documented here depend on the actual configuration and deployment of each tool.

## 5. Threat Detection Methodology

The project follows this conceptual detection workflow:

**Asset Identification → Threat Identification → Detection Engineering → Event Collection → Alert Generation → Investigation → Validation → Improvement**

### Step 1: Asset Identification

Identify relevant assets using the asset inventory in Folder 03.

### Step 2: Threat Identification

Identify potential threats and attack scenarios using the threat assessment in Folder 04.

### Step 3: Detection Engineering

Develop detection logic and monitoring requirements for relevant threat scenarios.

### Step 4: Event Collection

Collect available security events from configured endpoints and monitoring systems.

### Step 5: Alert Generation

Use configured detection rules to identify activity matching defined conditions.

### Step 6: Investigation

Review alert details, supporting logs and available network evidence.

### Step 7: Validation

Test detection logic using authorised and controlled laboratory activities.

### Step 8: Continuous Improvement

Identify detection gaps, improve rule quality and maintain detection coverage.

## 6. Planned Detection Use Cases

The following scenarios are proposed for the project.

| Detection ID | Use Case | Environment |
|---|---|---|
| DET-01 | Repeated Failed Authentication Attempts | IT |
| DET-02 | Suspicious Privileged Account Activity | IT |
| DET-03 | Unauthorised Account Creation | IT |
| DET-04 | Unexpected File Integrity Changes | IT |
| DET-05 | Suspicious Network Connections | IT |
| DET-06 | Potential Endpoint Compromise | IT |
| DET-07 | Unauthorised Remote Access | IT/OT |
| DET-08 | Suspicious DNS Activity | IT |
| DET-09 | Unusual Industrial Network Communication | OT |
| DET-10 | Potential PLC Configuration Change | OT |
| DET-11 | Industrial Monitoring Visibility Loss | OT |
| DET-12 | Security Monitoring Service Disruption | IT/OT |

These are planned detection scenarios, not confirmed incidents or findings.

## 7. Detection Engineering Tools

### 7.1 Wazuh

Wazuh will be used to demonstrate endpoint-based security monitoring.

Relevant capabilities include:

- Authentication event monitoring.
- File Integrity Monitoring.
- Security Configuration Assessment.
- Endpoint log collection.
- Alert investigation.
- Agent health monitoring.

### 7.2 Suricata

Suricata will be used to demonstrate network-based intrusion detection.

Relevant capabilities include:

- Network traffic inspection.
- Rule-based detection.
- Protocol analysis.
- Alert generation.
- EVE JSON logging.
- Network event investigation.

### 7.3 Wireshark

Wireshark will support packet-level investigation.

Relevant activities include:

- Identifying communicating systems.
- Examining network protocols.
- Reviewing suspicious traffic.
- Investigating Suricata alerts.
- Correlating packet information with available security events.

### 7.4 OpenPLC

OpenPLC will provide an educational industrial control simulation environment.

It will help demonstrate:

- Simulated PLC activity.
- Industrial process variables.
- Controller configuration concepts.
- Potential consequences of unauthorised configuration changes.

OpenPLC is a simulator and does not represent a production industrial controller.

## 8. Detection Rule Development

Detection rules will be documented with the following information:

| Field | Description |
|---|---|
| Rule ID | Unique detection identifier |
| Detection Name | Name of the detection |
| Objective | What the rule is intended to identify |
| Threat Reference | Related threat from Folder 04 |
| Risk Reference | Related risk from Folder 04 |
| Affected Asset | Relevant asset identifier |
| Data Source | Required logs or network telemetry |
| Detection Logic | Rule conditions |
| Severity | Proposed alert severity |
| False Positive Considerations | Legitimate activity that may trigger the rule |
| Validation Method | How the rule will be tested |
| Evidence | Supporting test results |

Detection rules must be tested and reviewed before being described as operational.

## 9. Alert Investigation Methodology

The proposed investigation workflow is:

1. Receive or identify a security alert.
2. Review the alert description and severity.
3. Identify the affected asset.
4. Examine the event timestamp.
5. Review relevant endpoint or network evidence.
6. Identify related activities.
7. Determine whether the activity is expected or suspicious.
8. Document investigation findings.
9. Recommend appropriate response actions.
10. Record the investigation outcome.

Investigation outcomes should distinguish between confirmed laboratory test events, suspicious activity, expected activity and inconclusive findings.

## 10. Detection Coverage and Performance

Detection coverage will be assessed against:

- Identified assets.
- Threat scenarios.
- Security risks.
- Available log sources.
- Configured detection rules.
- Validation evidence.
- Known monitoring limitations.

Potential performance considerations include:

- Detection accuracy.
- False positive observations.
- Missing telemetry.
- Detection visibility.
- Alert quality.
- Investigation completeness.

A detection rule matching a test event does not independently prove that a production environment is adequately protected.

## 11. Evidence Collection

Evidence will be collected from actual laboratory activities.

Examples include:

- Wazuh alert screenshots.
- Wazuh agent status.
- Suricata alert records.
- Suricata EVE JSON logs.
- Wireshark packet captures.
- Detection rule configurations.
- Test results.
- Investigation reports.

Suggested evidence directory:

```text
06-Threat-Detection/
└── evidence/
    ├── wazuh/
    ├── suricata/
    ├── wireshark/
    ├── detection-tests/
    └── investigation-reports/
```

Sensitive information must be redacted before publishing evidence.

Do not fabricate alerts, investigation findings or validation results.

## 12. Relationship with Other Project Sections

| Project Section | Relationship |
|---|---|
| 02 - Industrial Network Architecture | Defines network zones and communication boundaries |
| 03 - Asset Inventory | Identifies assets requiring monitoring |
| 04 - Risk Assessment | Provides threat scenarios and risk references |
| 05 - Security Lab | Provides the environment for detection testing |
| 07 - Incident Response | Defines how confirmed incidents are handled |
| 08 - ISO 27001 / IEC 62443 | Provides relevant security governance and control references |

## 13. Safety and Limitations

- All detection testing must take place within the authorised laboratory.
- No testing against real industrial networks is permitted.
- No production PLC or SCADA equipment will be targeted.
- OT monitoring must prioritise availability and operational safety.
- Passive monitoring should be considered where appropriate.
- Wazuh endpoint telemetry must not be confused with network-wide visibility.
- Suricata can only inspect traffic accessible to its monitoring interface.
- Detection results must be supported by actual evidence.
- The project does not claim production security effectiveness or formal compliance.

## 14. Conclusion

This section establishes the threat detection and security monitoring framework for the Industrial Cybersecurity for Steel Manufacturing project.

It connects asset identification, risk assessment, security monitoring, detection engineering and investigation practices.

By combining Wazuh, Suricata, Wireshark and OpenPLC, the project aims to demonstrate an integrated understanding of enterprise IT security monitoring and industrial OT threat detection.

The final detection capabilities and findings will be reported according to the activities actually completed and the evidence collected.

## 15. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Wireshark Documentation — https://www.wireshark.org/docs/
4. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
5. NIST Cybersecurity Framework — https://www.nist.gov/cyberframework
6. MITRE ATT&CK — https://attack.mitre.org/

---

## 16. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |