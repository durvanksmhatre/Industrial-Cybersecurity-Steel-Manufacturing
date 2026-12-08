# Industrial Cybersecurity Detection Use Cases

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Detection Use Cases |
| Document ID | DET-DOC-03 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the individual cybersecurity detection use cases proposed for the fictional SteelWorks Manufacturing Ltd. environment.

Each use case describes a representative suspicious activity, the assets potentially affected, relevant threat and risk references, required telemetry, detection approach, investigation requirements and validation method.

The use cases cover enterprise IT, industrial OT, network infrastructure and security monitoring systems.

They are designed to support detection engineering and controlled laboratory demonstrations using Wazuh, Suricata, Wireshark and OpenPLC.

All scenarios are hypothetical and must not be interpreted as confirmed incidents or vulnerabilities in a real manufacturing environment.

## 3. Detection Use Case Methodology

Each detection use case follows a common structure:

1. Detection identification.
2. Threat scenario description.
3. Affected asset identification.
4. Threat and risk mapping.
5. Required log sources.
6. Detection logic.
7. Proposed severity.
8. False-positive considerations.
9. Investigation requirements.
10. Validation approach.
11. Evidence requirements.

Detection logic must be based on available telemetry and must be validated before being described as operational.

## 4. Detection Severity Classification

| Severity | Description |
|---|---|
| Critical | Activity potentially indicating a severe threat to critical systems or industrial operations |
| High | Significant suspicious activity requiring prompt investigation |
| Medium | Suspicious activity requiring investigation and contextual review |
| Low | Informational or lower-impact activity requiring monitoring |

Severity is an initial proposal. The final severity must consider asset criticality, operational impact, confidence and supporting evidence.

## 5. Enterprise IT Detection Use Cases

### DET-01: Repeated Failed Authentication Attempts

| Field | Details |
|---|---|
| Category | Identity Security |
| Environment | Enterprise IT |
| Related Risk | R-01 |
| Related Threat | TH-02 |
| Related Vulnerability | VA-01 |
| Affected Assets | SWM-IT-002, SWM-IT-003 |
| Primary Tool | Wazuh |
| Proposed Severity | Medium |

**Scenario**

An account experiences repeated unsuccessful authentication attempts within a defined observation window.

**Detection Objective**

Identify potentially suspicious authentication activity that could indicate password guessing, credential misuse or an attempted account compromise.

**Required Telemetry**

- Windows security events.
- Linux authentication logs.
- Wazuh-collected endpoint events.
- Account and endpoint information.

**Detection Logic**

Identify multiple failed authentication events associated with the same account, source or endpoint within a configurable observation period.

**False Positive Considerations**

- Users entering incorrect passwords.
- Expired credentials.
- Misconfigured services.
- Automated applications using outdated credentials.

**Investigation Requirements**

- Identify the affected account.
- Review event timestamps.
- Examine available source information.
- Check for successful authentication following repeated failures.
- Determine whether the activity is expected.

**Validation Method**

Generate controlled unsuccessful login attempts on an authorised laboratory endpoint and verify that the relevant events are collected.

**Evidence**

- Wazuh event records.
- Relevant endpoint logs.
- Investigation notes.

### DET-02: Suspicious Privileged Account Activity

| Field | Details |
|---|---|
| Category | Privileged Access Security |
| Environment | Enterprise IT |
| Related Risk | R-01 |
| Related Threat | TH-02, TH-03 |
| Related Vulnerability | VA-02 |
| Affected Assets | SWM-IT-002, SWM-IT-003 |
| Primary Tool | Wazuh |
| Proposed Severity | High |

**Scenario**

A privileged account performs an unexpected administrative action or accesses a system outside its approved responsibilities.

**Detection Objective**

Identify potentially unauthorised privileged activity.

**Required Telemetry**

- Authentication logs.
- Privileged account events.
- Operating system audit records.
- Available administrative activity logs.

**Detection Logic**

Identify configured privileged account events and compare them against expected administrative activity.

Potential indicators include:

- Unexpected privilege assignment.
- Administrative group membership changes.
- Unusual privileged account logins.
- Unexpected administrative activity on endpoints.

**False Positive Considerations**

- Approved maintenance.
- Legitimate administrator activity.
- Planned account management.
- System configuration changes.

**Investigation Requirements**

- Identify the account and affected system.
- Review the administrative action.
- Verify the authorised change request.
- Examine related authentication events.
- Determine whether the activity is legitimate.

**Validation Method**

Perform an authorised account or privilege change in the laboratory and verify event collection.

**Evidence**

- Endpoint audit events.
- Wazuh alert or event.
- Relevant configuration information.

### DET-03: Unauthorised Account Creation

| Field | Details |
|---|---|
| Category | Identity Security |
| Environment | Enterprise IT |
| Related Risk | R-01 |
| Related Threat | TH-02, TH-03 |
| Related Vulnerability | VA-02 |
| Affected Assets | SWM-IT-002, SWM-IT-003 |
| Primary Tool | Wazuh |
| Proposed Severity | High |

**Scenario**

A new account is created without an approved administrative request.

**Detection Objective**

Identify unexpected account creation and potential persistence through unauthorised accounts.

**Required Telemetry**

- Windows account management events.
- Linux account management logs.
- Administrative audit records.
- Wazuh endpoint telemetry.

**Detection Logic**

Monitor supported account creation events and compare them with approved account management activity.

**False Positive Considerations**

- Approved onboarding.
- Service account provisioning.
- Application installation.
- Scheduled identity management activity.

**Investigation Requirements**

- Identify the newly created account.
- Determine the account type.
- Identify the system where it was created.
- Review the creator account where available.
- Verify approval.

**Validation Method**

Create a test account on an authorised laboratory endpoint and verify the corresponding event.

**Evidence**

- Account creation event.
- Wazuh record.
- Investigation summary.

### DET-04: Unexpected File Integrity Changes

| Field | Details |
|---|---|
| Category | Endpoint Security |
| Environment | Enterprise IT |
| Related Risk | R-02, R-14 |
| Related Threat | TH-01, TH-09 |
| Related Vulnerability | VA-06, VA-09 |
| Affected Assets | SWM-IT-003, SWM-IT-005 |
| Primary Tool | Wazuh |
| Proposed Severity | Medium |

**Scenario**

A monitored file is modified, created or deleted unexpectedly.

**Detection Objective**

Identify changes to selected files that may indicate unauthorised modification or suspicious system activity.

**Required Telemetry**

- Wazuh File Integrity Monitoring events.
- Endpoint file metadata.
- Relevant system audit records.

**Detection Logic**

Monitor configured files and directories for unexpected changes.

The investigation should distinguish normal software updates and administrative modifications from suspicious activity.

**False Positive Considerations**

- Software updates.
- Approved configuration changes.
- Log rotation.
- Normal application activity.

**Investigation Requirements**

- Identify the affected file.
- Review the modification time.
- Examine available metadata.
- Determine which account or process performed the change, where supported.
- Verify whether the change was approved.

**Validation Method**

Modify a designated test file and verify that Wazuh reports the configured integrity event.

**Evidence**

- FIM configuration.
- Generated event.
- Wazuh dashboard screenshot.

### DET-05: Suspicious Network Connections

| Field | Details |
|---|---|
| Category | Network Security |
| Environment | Enterprise IT |
| Related Risk | R-02, R-15 |
| Related Threat | TH-05 |
| Related Vulnerability | VA-03, VA-10 |
| Affected Assets | SWM-IT-003, SWM-NET-002 |
| Primary Tool | Suricata, Wireshark |
| Proposed Severity | Medium |

**Scenario**

An endpoint establishes unexpected network connections that may indicate suspicious communication.

**Detection Objective**

Identify network activity that differs from approved communication patterns.

**Required Telemetry**

- Suricata alerts.
- Network packet captures.
- Available endpoint network information.
- Relevant network connection logs.

**Detection Logic**

Identify traffic matching configured detection rules or approved network monitoring criteria.

Potential indicators include:

- Unexpected destination addresses.
- Unusual connection patterns.
- Unexpected protocol usage.
- Communication with unauthorised network segments.

**False Positive Considerations**

- Legitimate software updates.
- Approved external services.
- Monitoring systems.
- Normal application communications.

**Investigation Requirements**

- Identify source and destination.
- Review protocol and port information.
- Examine timestamps and connection behaviour.
- Compare against approved communication requirements.
- Determine whether the activity requires escalation.

**Validation Method**

Generate authorised laboratory network traffic and verify its visibility in the configured monitoring environment.

**Evidence**

- Suricata alert, where applicable.
- Wireshark packet capture.
- Investigation notes.

### DET-06: Potential Endpoint Compromise

| Field | Details |
|---|---|
| Category | Endpoint Security |
| Environment | Enterprise IT |
| Related Risk | R-02, R-15 |
| Related Threat | TH-01, TH-11 |
| Related Vulnerability | VA-05, VA-06 |
| Affected Assets | SWM-IT-003, SWM-INF-001 |
| Primary Tool | Wazuh |
| Proposed Severity | High |

**Scenario**

An endpoint generates unusual security events that may indicate compromise.

**Detection Objective**

Identify combinations of endpoint events that warrant further investigation.

**Required Telemetry**

- Endpoint security logs.
- Authentication records.
- Process and service information, where available.
- Wazuh alerts.
- Relevant system configuration information.

**Detection Logic**

Review combinations of suspicious endpoint events rather than relying on one isolated indicator.

Potential indicators include:

- Unexpected administrative activity.
- Unusual account changes.
- Unexpected service changes.
- Security monitoring disruptions.
- Multiple related security alerts.

**False Positive Considerations**

- Legitimate software installation.
- System administration.
- Approved troubleshooting.
- Operating system maintenance.

**Investigation Requirements**

- Identify the affected endpoint.
- Review the sequence of events.
- Examine related account activity.
- Check monitoring health.
- Document supporting evidence.

**Validation Method**

Use controlled benign laboratory events and verify that the available monitoring tools collect the expected telemetry.

**Evidence**

- Wazuh events.
- Relevant endpoint logs.
- Investigation record.

## 6. IT/OT Boundary and Remote Access Detection

### DET-07: Unauthorised Remote Access

| Field | Details |
|---|---|
| Category | Remote Access Security |
| Environment | IT/OT |
| Related Risk | R-09, R-05 |
| Related Threat | TH-04, TH-08 |
| Related Vulnerability | VA-04, VA-11 |
| Affected Assets | SWM-NET-005, SWM-NET-003, SWM-NET-004 |
| Primary Tool | Available access logs and network monitoring |
| Proposed Severity | High |

**Scenario**

A remote user or third-party account attempts to access an environment without appropriate authorisation.

**Detection Objective**

Identify suspicious remote access activity and potential violations of approved access requirements.

**Required Telemetry**

- Remote access gateway logs.
- Authentication records.
- Jump server logs.
- Network gateway events.
- Available vendor access records.

**Detection Logic**

Identify remote access attempts that do not match approved user, source, destination or access conditions.

**False Positive Considerations**

- Approved maintenance.
- Scheduled vendor support.
- Legitimate emergency access.
- Incorrectly documented access approvals.

**Investigation Requirements**

- Identify the remote user.
- Determine the access destination.
- Review authentication and approval records.
- Examine the session activity where available.
- Verify whether access was authorised.

**Validation Method**

Review controlled laboratory access records and verify that approved and unapproved test conditions can be distinguished.

**Evidence**

- Relevant access logs.
- Authentication records.
- Network monitoring information.
- Investigation notes.

### DET-08: Suspicious DNS Activity

| Field | Details |
|---|---|
| Category | Network Security |
| Environment | Enterprise IT |
| Related Risk | R-02, R-09 |
| Related Threat | TH-05, TH-09 |
| Related Vulnerability | VA-10 |
| Affected Assets | SWM-IT-003, SWM-NET-002 |
| Primary Tool | Wireshark, Suricata |
| Proposed Severity | Medium |

**Scenario**

A laboratory endpoint generates DNS requests that require further investigation.

**Detection Objective**

Identify unexpected DNS communication and understand its relationship with endpoint activity.

**Required Telemetry**

- DNS packet captures.
- Suricata DNS events, where configured.
- Available endpoint logs.
- DNS server logs, where available.

**Detection Logic**

Review DNS activity against known expected communication and available detection rules.

Potential indicators include:

- Unexpected domain requests.
- Unusual query patterns.
- Unexpected DNS destinations.
- Unusual response behaviour.

**False Positive Considerations**

- Legitimate applications.
- Content delivery networks.
- Software updates.
- Internal service discovery.

**Investigation Requirements**

- Identify the requesting endpoint.
- Review the requested domain.
- Examine the DNS response.
- Correlate with related endpoint activity.
- Document the investigation outcome.

**Validation Method**

Generate permitted DNS queries in the laboratory and verify packet visibility.

**Evidence**

- Wireshark DNS capture.
- Relevant Suricata event, if generated.
- Investigation notes.

## 7. Industrial OT Detection Use Cases

### DET-09: Unusual Industrial Network Communication

| Field | Details |
|---|---|
| Category | Industrial Network Security |
| Environment | OT |
| Related Risk | R-04, R-12 |
| Related Threat | TH-05, TH-07 |
| Related Vulnerability | VA-03, VA-10 |
| Affected Assets | SWM-NET-004, SWM-OT-003, SWM-OT-006 |
| Primary Tool | Suricata, Wireshark |
| Proposed Severity | High |

**Scenario**

Industrial network traffic differs from the approved communication requirements.

**Detection Objective**

Identify unexpected communications between industrial systems or across network security boundaries.

**Required Telemetry**

- Industrial network packet captures.
- Suricata network events.
- Network gateway logs.
- Approved communication flow documentation.

**Detection Logic**

Compare observed communications with the documented industrial network communication requirements.

Potential indicators include:

- Unexpected source or destination systems.
- Unapproved protocol usage.
- Unexpected communication between network zones.
- Communication outside approved operational requirements.

**False Positive Considerations**

- Approved engineering operations.
- Planned maintenance.
- Legitimate system discovery.
- Documented configuration changes.

**Investigation Requirements**

- Identify communicating systems.
- Determine their Purdue levels or network zones.
- Compare the traffic with approved communication flows.
- Review available packet and gateway evidence.
- Assess possible operational impact.

**Validation Method**

Generate controlled traffic between authorised simulated laboratory systems and verify monitoring visibility.

**Evidence**

- Packet capture.
- Suricata alert, where applicable.
- Network flow comparison.
- Investigation report.

### DET-10: Potential PLC Configuration Change

| Field | Details |
|---|---|
| Category | Industrial Control Security |
| Environment | OT |
| Related Risk | R-08 |
| Related Threat | TH-06 |
| Related Vulnerability | VA-02, VA-09 |
| Affected Assets | SWM-OT-005, SWM-OT-006 |
| Primary Tool | OpenPLC and available monitoring logs |
| Proposed Severity | High |

**Scenario**

A simulated controller configuration is modified outside an approved change process.

**Detection Objective**

Identify and investigate unexpected changes to industrial controller configurations.

**Required Telemetry**

- Controller configuration records.
- Engineering workstation logs.
- Available application logs.
- Network communication evidence, where relevant.

**Detection Logic**

Compare the documented controller configuration with an approved reference version and investigate unexpected differences.

**False Positive Considerations**

- Approved engineering changes.
- Planned controller updates.
- Routine maintenance.
- Version-controlled configuration changes.

**Investigation Requirements**

- Identify the affected simulated controller.
- Compare configuration versions.
- Review the change record.
- Determine whether the change was authorised.
- Assess potential effects on simulated process behaviour.

**Validation Method**

Modify an authorised OpenPLC simulation configuration and document the before-and-after differences.

**Evidence**

- Configuration comparison.
- OpenPLC screenshots.
- Change records.
- Investigation report.

This scenario is limited to simulation and must not be performed against production PLCs.

### DET-11: Industrial Monitoring Visibility Loss

| Field | Details |
|---|---|
| Category | OT Security Monitoring |
| Environment | OT |
| Related Risk | R-10 |
| Related Threat | TH-12 |
| Related Vulnerability | VA-07, VA-10 |
| Affected Assets | SWM-SEC-001, SWM-SEC-003 |
| Primary Tool | Wazuh and Suricata |
| Proposed Severity | High |

**Scenario**

A monitoring component or telemetry source becomes unavailable.

**Detection Objective**

Identify loss of security visibility that may prevent timely detection of suspicious activity.

**Required Telemetry**

- Wazuh agent status.
- Wazuh server health information.
- Suricata service status.
- Suricata log generation.
- Available system service logs.

**Detection Logic**

Identify unavailable monitoring services, disconnected agents or unexpected gaps in expected security telemetry.

**False Positive Considerations**

- Planned maintenance.
- System restarts.
- Network maintenance.
- Temporary laboratory shutdown.

**Investigation Requirements**

- Identify the affected monitoring component.
- Determine when telemetry stopped.
- Review service and connectivity status.
- Identify the affected monitoring coverage.
- Document recovery actions.

**Validation Method**

Perform an authorised monitoring availability check and verify that the relevant health information reflects the test condition.

**Evidence**

- Wazuh agent status.
- Service status information.
- Suricata logs.
- Monitoring investigation record.

### DET-12: Security Monitoring Service Disruption

| Field | Details |
|---|---|
| Category | Security Infrastructure |
| Environment | IT/OT |
| Related Risk | R-10, R-15 |
| Related Threat | TH-12, TH-05 |
| Related Vulnerability | VA-06, VA-07 |
| Affected Assets | SWM-SEC-001, SWM-SEC-002, SWM-INF-001 |
| Primary Tool | Wazuh and system monitoring |
| Proposed Severity | High |

**Scenario**

A security monitoring service becomes unavailable or stops producing expected telemetry.

**Detection Objective**

Identify disruption affecting security monitoring capabilities.

**Required Telemetry**

- Operating system service logs.
- Wazuh server and agent health.
- Monitoring application status.
- Available system resource information.

**Detection Logic**

Review expected service availability and identify unexpected service failures or telemetry interruptions.

**False Positive Considerations**

- Planned maintenance.
- Approved service restarts.
- Virtual machine shutdown.
- Configuration changes.

**Investigation Requirements**

- Identify the affected service.
- Review system logs.
- Determine the duration and scope of the interruption.
- Assess affected monitoring capabilities.
- Record restoration and validation evidence.

**Validation Method**

Perform a controlled service availability check within the authorised laboratory.

**Evidence**

- Service status output.
- Relevant logs.
- Wazuh monitoring records.
- Investigation report.

## 8. Detection Use Case Summary

| Detection ID | Detection Scenario | Primary Technology | Severity |
|---|---|---|---|
| DET-01 | Repeated Failed Authentication | Wazuh | Medium |
| DET-02 | Suspicious Privileged Activity | Wazuh | High |
| DET-03 | Unauthorised Account Creation | Wazuh | High |
| DET-04 | Unexpected File Integrity Changes | Wazuh | Medium |
| DET-05 | Suspicious Network Connections | Suricata / Wireshark | Medium |
| DET-06 | Potential Endpoint Compromise | Wazuh | High |
| DET-07 | Unauthorised Remote Access | Access Logs / Network Monitoring | High |
| DET-08 | Suspicious DNS Activity | Wireshark / Suricata | Medium |
| DET-09 | Unusual Industrial Network Communication | Suricata / Wireshark | High |
| DET-10 | Potential PLC Configuration Change | OpenPLC / Monitoring Logs | High |
| DET-11 | Industrial Monitoring Visibility Loss | Wazuh / Suricata | High |
| DET-12 | Security Monitoring Service Disruption | Wazuh / System Logs | High |

## 9. Detection Implementation Status

The use cases in this document are proposed detection requirements.

Use the following status values when implementation begins:

| Status | Meaning |
|---|---|
| Proposed | Detection requirement documented but not implemented |
| In Development | Detection logic is being developed |
| Configured | Detection logic has been configured |
| Tested | Detection has undergone a controlled test |
| Validated | Test results and supporting evidence have been reviewed |
| Not Applicable | Detection is not supported or relevant to the current laboratory |

A detection must not be marked as validated without evidence.

## 10. Evidence Requirements

Evidence should be maintained for each completed detection use case.

Suggested structure:

```text
06-Threat-Detection/
└── evidence/
    ├── DET-01/
    ├── DET-02/
    ├── DET-03/
    ├── DET-04/
    ├── DET-05/
    ├── DET-06/
    ├── DET-07/
    ├── DET-08/
    ├── DET-09/
    ├── DET-10/
    ├── DET-11/
    └── DET-12/
```

Possible evidence includes:

- Detection rule configuration.
- Wazuh event records.
- Suricata alerts.
- EVE JSON logs.
- Wireshark packet captures.
- OpenPLC configuration comparisons.
- Investigation reports.
- Validation results.

Sensitive information must be reviewed and redacted before publication.

## 11. Conclusion

These 12 detection use cases provide a structured foundation for identifying suspicious activities across enterprise IT, industrial OT and security infrastructure.

They connect the project's risk assessment with practical detection requirements and establish a basis for implementing detection rules in Wazuh and Suricata.

The use cases also support the development of investigation procedures, validation activities and detection coverage assessments.

Only implemented and evidence-backed detections should be represented as operational security capabilities.

---

## 12. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Wireshark Documentation — https://www.wireshark.org/docs/
4. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
5. MITRE ATT&CK — https://attack.mitre.org/
6. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework

---

## 13. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
