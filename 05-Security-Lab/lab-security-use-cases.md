# Security Laboratory Use Cases

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Security Laboratory Use Cases |
| Document ID | LAB-DOC-09 |
| Author | Durvank Shashank Mhatre |
| Environment | Isolated Virtual Security Laboratory |
| Security Tools | Wazuh, Suricata, Wireshark and OpenPLC |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the cybersecurity use cases planned for the Industrial Cybersecurity Security Lab.

The use cases demonstrate how security monitoring, network intrusion detection, packet analysis and industrial control system simulation can support the identification and investigation of cybersecurity events.

The scenarios are designed around the fictional SteelWorks Manufacturing Ltd. environment.

All activities must remain within the isolated virtual laboratory.

These scenarios are educational demonstrations and do not represent actual security incidents or vulnerabilities discovered in any real manufacturing organisation.

## 3. Objectives

The primary objectives are:

1. Demonstrate endpoint security monitoring using Wazuh.
2. Evaluate network intrusion detection using Suricata.
3. Investigate network communications using Wireshark.
4. Explore industrial controller security concepts using OpenPLC.
5. Generate controlled security events.
6. Correlate available endpoint and network observations.
7. Document investigation findings.
8. Identify potential security risks.
9. Develop evidence-based detection practices.
10. Demonstrate the relationship between IT security monitoring and OT cybersecurity.

## 4. Laboratory Tools and Responsibilities

| Tool | Primary Responsibility |
|---|---|
| Wazuh | Endpoint monitoring and security event analysis |
| Suricata | Network intrusion detection |
| Wireshark | Packet capture and network traffic investigation |
| OpenPLC | Simulated industrial control environment |
| VMware Workstation Pro | Isolated virtual laboratory infrastructure |

Each tool provides a different security capability.

Their results should be correlated only when sufficient evidence and matching context are available.

## 5. Use Case Classification

The laboratory use cases are grouped into four categories.

| Category | Focus | Primary Tools |
|---|---|---|
| Endpoint Security | Authentication, account and system activity | Wazuh |
| Network Security | Traffic monitoring and intrusion detection | Suricata, Wireshark |
| Industrial Security | Simulated controller and process activity | OpenPLC |
| Security Investigation | Event analysis and evidence correlation | Wazuh, Suricata, Wireshark |

## 6. Endpoint Security Use Cases

### UC-01: Repeated Failed Login Attempts

**Objective:** Demonstrate monitoring of repeated unsuccessful authentication attempts.

**Environment:** Windows or Ubuntu endpoint.

**Tool:** Wazuh.

**Scenario:**

A laboratory user account experiences multiple unsuccessful login attempts.

**Expected Observations:**

- Authentication failure events are generated.
- Relevant endpoint logs are collected.
- Wazuh displays the available event information.
- The analyst reviews the event context.

**Investigation Activities:**

- Identify the affected endpoint.
- Review event timestamps.
- Identify the affected account where available.
- Examine the number and pattern of failures.
- Determine whether the activity was expected or suspicious.

**Evidence:**

- Wazuh alert or event screenshot.
- Relevant endpoint log records.
- Investigation notes.

### UC-02: Unauthorised Account or Privilege Change

**Objective:** Demonstrate monitoring of changes to user accounts or privileges.

**Environment:** Windows or Ubuntu endpoint.

**Tool:** Wazuh.

**Scenario:**

A controlled laboratory account or permission change is performed.

**Expected Observations:**

- Relevant operating system audit events are generated.
- Configured Wazuh collection captures supported events.
- The analyst identifies the account or permission change.

**Investigation Activities:**

- Identify the changed account.
- Review the event timestamp.
- Examine the available event details.
- Determine whether the change was authorised.

**Evidence:**

- Relevant endpoint event.
- Wazuh event record.
- Investigation summary.

### UC-03: File Integrity Monitoring

**Objective:** Demonstrate detection of changes to monitored files.

**Environment:** Windows or Ubuntu endpoint.

**Tool:** Wazuh FIM.

**Scenario:**

A controlled change is made to a selected laboratory file configured for monitoring.

**Expected Observations:**

- The configured monitoring capability identifies the change.
- Relevant event information becomes available.
- The analyst reviews the change.

**Investigation Activities:**

- Identify the monitored file.
- Review the change timestamp.
- Examine the available file metadata.
- Determine whether the modification was expected.

**Evidence:**

- FIM configuration.
- Generated event.
- Relevant dashboard screenshot.

## 7. Network Security Use Cases

### UC-04: ICMP Traffic Monitoring

**Objective:** Demonstrate basic network traffic detection.

**Environment:** Isolated IT-LAB.

**Tools:** Suricata and Wireshark.

**Scenario:**

Authorised ICMP echo request traffic is generated between laboratory systems.

**Expected Observations:**

- ICMP traffic is visible to the monitoring interface.
- Wireshark displays the relevant packets.
- A configured Suricata rule may generate an alert.

**Investigation Activities:**

- Identify source and destination addresses.
- Examine ICMP packet types.
- Review timestamps.
- Compare the Suricata alert with the captured traffic.

**Evidence:**

- Wireshark packet capture.
- Suricata alert.
- Investigation notes.

### UC-05: DNS Traffic Analysis

**Objective:** Understand DNS communication and identify unexpected domain resolution activity.

**Environment:** Authorised laboratory systems.

**Tools:** Wireshark and Suricata, where relevant rules are enabled.

**Scenario:**

A laboratory endpoint performs a permitted DNS query.

**Expected Observations:**

- DNS query and response packets may be visible.
- Queried domain information can be examined.
- The analyst reviews the communication context.

**Investigation Activities:**

- Identify the querying endpoint.
- Review the requested domain.
- Examine the DNS response.
- Determine whether the query is expected.

**Evidence:**

- DNS packet capture.
- Relevant packet details.
- Investigation notes.

### UC-06: TCP Connection Analysis

**Objective:** Understand connection establishment and termination.

**Environment:** Isolated laboratory network.

**Tool:** Wireshark.

**Scenario:**

A permitted TCP connection is established between laboratory systems.

**Expected Observations:**

- TCP connection establishment packets are visible.
- Relevant source and destination ports can be identified.
- Connection termination may be observed.

**Investigation Activities:**

- Examine SYN, SYN-ACK and ACK packets.
- Identify the communicating systems.
- Review connection behaviour.
- Document relevant observations.

**Evidence:**

- Wireshark capture.
- TCP packet analysis.
- Investigation notes.

### UC-07: Network Intrusion Detection

**Objective:** Evaluate Suricata's ability to identify traffic matching a configured detection rule.

**Environment:** Isolated laboratory network.

**Tool:** Suricata.

**Scenario:**

Controlled test traffic is generated that matches an authorised laboratory detection rule.

**Expected Observations:**

- Traffic reaches the monitoring interface.
- The applicable rule matches the traffic.
- Suricata generates the expected alert.

**Investigation Activities:**

- Identify the matching rule.
- Review the alert details.
- Examine available source and destination information.
- Compare the alert with the actual test conditions.

**Evidence:**

- Suricata alert.
- Relevant EVE JSON record.
- Rule configuration.
- Test notes.

## 8. Industrial OT Security Use Cases

### UC-08: Simulated PLC Process Monitoring

**Objective:** Understand the relationship between controller variables and simulated industrial process conditions.

**Environment:** OpenPLC simulation.

**Tool:** OpenPLC.

**Scenario:**

A simulated process input changes and the controller evaluates the configured logic.

**Expected Observations:**

- Input state changes.
- The simulated controller evaluates its program.
- Relevant output states update according to the program.

**Investigation Activities:**

- Identify the changed process variable.
- Review the controller's simulated response.
- Record the expected and observed states.
- Document any unexpected behaviour.

**Evidence:**

- OpenPLC runtime screenshot.
- Relevant program or variable details.
- Simulation notes.

### UC-09: Unauthorised PLC Configuration Change — Conceptual Scenario

**Objective:** Understand the cybersecurity implications of unauthorised controller configuration changes.

**Environment:** OpenPLC simulation.

**Tools:** OpenPLC and available monitoring tools.

**Scenario:**

A simulated configuration change is introduced within the authorised educational environment.

**Expected Observations:**

- The configuration difference is documented.
- The analyst reviews the change history and available evidence.
- Potential security implications are identified.

**Investigation Activities:**

- Identify the affected simulated controller.
- Compare the previous and updated configuration.
- Determine whether the change was authorised.
- Assess possible effects on the simulated process.
- Document appropriate security controls.

**Evidence:**

- Before-and-after configuration records.
- Simulation screenshots.
- Investigation report.

This exercise must not be performed against a real PLC or production control system.

### UC-10: OT Network Visibility Assessment

**Objective:** Evaluate whether authorised monitoring tools can observe traffic within the simulated OT environment.

**Environment:** Isolated OT-LAB.

**Tools:** Suricata and Wireshark.

**Scenario:**

Controlled communication is generated between approved simulated OT components.

**Expected Observations:**

- Traffic is visible only where the monitoring architecture provides access.
- The analyst identifies the limitations of the selected capture interface.
- Available network metadata is documented.

**Investigation Activities:**

- Identify the monitoring interface.
- Generate authorised test traffic.
- Examine whether packets are captured.
- Review relevant protocol information.
- Record visibility limitations.

**Evidence:**

- Network configuration.
- Packet capture.
- Monitoring interface details.
- Visibility assessment.

## 9. Integrated Security Investigation Use Cases

### UC-11: Correlation of Endpoint and Network Events

**Objective:** Demonstrate how endpoint and network observations can contribute to a broader investigation.

**Environment:** Isolated IT-LAB.

**Tools:** Wazuh, Suricata and Wireshark.

**Scenario:**

A controlled laboratory event produces relevant endpoint and network observations.

**Expected Observations:**

- Wazuh provides available endpoint event information.
- Suricata provides network detection information where applicable.
- Wireshark provides packet-level context where a capture exists.

**Investigation Activities:**

1. Identify the initial event.
2. Review the Wazuh record.
3. Examine relevant Suricata alerts.
4. Review available packet captures.
5. Compare timestamps and endpoint information.
6. Determine whether the observations are related.
7. Document the investigation conclusion.

**Evidence:**

- Wazuh event.
- Suricata alert.
- Wireshark capture.
- Investigation record.

Do not assume that events are related simply because they occur around the same time. Correlation requires supporting evidence.

### UC-12: Monitoring Availability and Visibility

**Objective:** Evaluate the availability of the laboratory monitoring capabilities.

**Environment:** Security monitoring infrastructure.

**Tools:** Wazuh and Suricata.

**Scenario:**

A controlled monitoring availability check is performed.

**Expected Observations:**

- Wazuh component and agent health can be reviewed.
- Suricata execution and log generation can be checked.
- Missing telemetry or monitoring gaps are documented.

**Investigation Activities:**

- Review component status.
- Identify disconnected agents or unavailable services.
- Review monitoring logs.
- Document the impact of any visibility gaps.

**Evidence:**

- Service status records.
- Agent status.
- Suricata log records.
- Monitoring assessment.

## 10. Use Case Summary

| Use Case ID | Scenario | Primary Tool |
|---|---|---|
| UC-01 | Repeated Failed Login Attempts | Wazuh |
| UC-02 | Account or Privilege Change | Wazuh |
| UC-03 | File Integrity Monitoring | Wazuh |
| UC-04 | ICMP Traffic Monitoring | Suricata, Wireshark |
| UC-05 | DNS Traffic Analysis | Wireshark, Suricata |
| UC-06 | TCP Connection Analysis | Wireshark |
| UC-07 | Network Intrusion Detection | Suricata |
| UC-08 | Simulated PLC Process Monitoring | OpenPLC |
| UC-09 | Simulated PLC Configuration Change | OpenPLC |
| UC-10 | OT Network Visibility Assessment | Suricata, Wireshark |
| UC-11 | Endpoint and Network Event Correlation | Wazuh, Suricata, Wireshark |
| UC-12 | Monitoring Availability and Visibility | Wazuh, Suricata |

## 11. Security Investigation Documentation

Each completed use case should have an associated investigation record.

### Investigation Record Template

| Field | Details |
|---|---|
| Use Case ID | To be assigned |
| Investigation ID | To be assigned |
| Date | To be recorded |
| Analyst | Durvank Shashank Mhatre |
| Affected System | To be recorded |
| Security Tool | To be recorded |
| Event Description | To be recorded |
| Observed Behaviour | To be recorded |
| Investigation Findings | To be recorded |
| Security Significance | To be assessed |
| Evidence Reference | To be recorded |
| Investigation Status | To be recorded |

### Investigation Conclusion

Select an appropriate result:

- Expected Activity
- Unexpected Activity
- Suspicious Activity
- Confirmed Laboratory Test Event
- Inconclusive
- Not Tested

A simulated test event is not automatically a real security incident.

## 12. Evidence Management

Evidence should be organised consistently.

Suggested directory structure:

```text
05-Security-Lab/
└── evidence/
    ├── wazuh/
    │   ├── authentication-events/
    │   ├── file-integrity-monitoring/
    │   └── agent-status/
    ├── suricata/
    │   ├── alerts/
    │   └── eve-json/
    ├── wireshark/
    │   ├── packet-captures/
    │   └── analysis/
    └── openplc/
        ├── runtime/
        ├── process-simulation/
        └── configuration/
```

Use genuine evidence from completed laboratory activities.

Do not upload credentials, private keys, authentication tokens or unredacted sensitive packet captures to a public repository.

## 13. Use Case Validation

Each use case must be evaluated against its expected outcome.

| Validation Status | Meaning |
|---|---|
| Pass | Expected result observed and supported by evidence |
| Fail | Expected result not achieved |
| Not Tested | Activity has not been performed |
| Not Applicable | Activity does not apply to the deployed environment |

An unsuccessful test should be documented rather than hidden.

Record the reason for failure and any corrective action required.

## 14. Safety and Ethical Requirements

- Perform testing only within authorised laboratory systems.
- Do not scan or test real industrial networks.
- Do not connect OpenPLC to production equipment.
- Do not introduce malware into the laboratory.
- Avoid disruptive testing.
- Use synthetic users, data and process variables.
- Keep OT simulation isolated.
- Preserve relevant configuration backups.
- Record testing activities and outcomes.
- Respect the confidentiality of any captured information.

## 15. Limitations

These use cases are designed for an educational virtual environment.

They cannot reproduce every aspect of:

- Real industrial control system operations.
- Production network traffic.
- Industrial safety systems.
- Enterprise-scale SOC operations.
- Production incident response.
- Real manufacturing availability requirements.

The presence of a detection alert does not prove that a production security control is effective.

All results must be interpreted within the scope of the simulation.

## 16. Conclusion

The security laboratory use cases provide a structured approach to demonstrating endpoint monitoring, network intrusion detection, packet analysis and industrial control system simulation.

By combining Wazuh, Suricata, Wireshark and OpenPLC, the project demonstrates how different security capabilities can contribute to an integrated IT/OT security monitoring approach.

The use cases also establish a foundation for the project's threat detection and incident response documentation.

Only completed activities supported by genuine evidence should be reported as successfully implemented.

---

## 17. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Wireshark Documentation — https://www.wireshark.org/docs/
4. OpenPLC Project — https://openplcproject.com/
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
6. NIST Cybersecurity Framework — https://www.nist.gov/cyberframework

---

## 18. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
