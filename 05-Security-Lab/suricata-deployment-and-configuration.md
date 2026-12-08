# Suricata Deployment and Configuration

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Suricata Deployment and Configuration |
| Document ID | LAB-DOC-06 |
| Author | Durvank Shashank Mhatre |
| Platform | VMware Workstation Pro |
| Security Tool | Suricata IDS |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document describes the proposed deployment, configuration and validation of Suricata within the Industrial Cybersecurity Security Lab.

Suricata is an open-source network threat detection engine that supports intrusion detection, network security monitoring and other network security capabilities.

Within this project, Suricata will be evaluated primarily as a Network Intrusion Detection System (NIDS).

The objective is to demonstrate how network monitoring can complement endpoint security monitoring and support the identification of suspicious network activity.

All testing must remain within the isolated laboratory.

## 3. Suricata Overview

Suricata is designed to inspect network traffic and identify activity matching configured detection rules.

Its capabilities include:

- Network intrusion detection.
- Protocol analysis.
- Signature-based detection.
- Network security monitoring.
- Alert generation.
- Event logging.
- File and protocol metadata collection, where supported and configured.

Suricata complements Wazuh by providing network-level observations.

It does not automatically inspect traffic that its monitoring interface cannot observe.

## 4. Deployment Objectives

The primary deployment objectives are:

1. Install and configure Suricata in the laboratory environment.
2. Identify the appropriate network monitoring interface.
3. Establish visibility into authorised laboratory traffic.
4. Configure and evaluate detection rules.
5. Generate controlled network test traffic.
6. Review Suricata alerts and event records.
7. Document detection results.
8. Preserve supporting evidence.
9. Evaluate the limitations of virtual network monitoring.
10. Demonstrate the role of network intrusion detection in an IT/OT security monitoring strategy.

## 5. Proposed Deployment Architecture

Suricata will operate as a dedicated monitoring component or as a monitoring service on an existing Linux virtual machine.

The final deployment depends on available resources and the network visibility required.

### 5.1 Conceptual Architecture

```text
       IT LAB NETWORK
              |
              |
      Authorised Test Traffic
              |
              v
     Visible Monitoring Path
              |
              v
      SURICATA IDS SENSOR
              |
              v
       Packet Inspection
              |
              v
       Detection Rules
              |
              v
        IDS Alerts
              |
              v
      Alert Investigation
              |
              v
       Evidence Collection
```

The monitoring path must be explicitly configured.

A Suricata VM connected to a virtual network will not necessarily see traffic exchanged between other virtual machines on that network.

## 6. Laboratory Deployment Environment

| Component | Description |
|---|---|
| Virtualisation | VMware Workstation Pro |
| Operating System | Ubuntu Linux |
| Security Tool | Suricata |
| Network Interface | Verified monitoring interface |
| Network Environment | Isolated laboratory |
| Log Output | Suricata EVE JSON and relevant log files |
| Analysis Tool | Wireshark |
| Central Monitoring | Wazuh, where integration is configured |

The actual operating system version, Suricata version, interface name and deployment location must be recorded after verification.

## 7. Pre-Deployment Requirements

Before installation, verify:

- The intended Linux virtual machine is operational.
- The operating system is supported.
- Administrative access is available.
- The laboratory network is isolated.
- The intended traffic source is identified.
- The monitoring interface can access the required traffic.
- Sufficient storage is available for logs.
- Existing configurations are backed up before major changes.

If Suricata is already installed, document and validate the existing installation instead of reinstalling it.

## 8. Installation and Deployment

### 8.1 Official Documentation

Use the official Suricata documentation:

https://docs.suricata.io/

Installation guidance:

https://docs.suricata.io/en/latest/install.html

Select installation instructions appropriate for the installed Linux distribution and Suricata version.

Do not mix commands or configuration options from incompatible releases.

### 8.2 Installation Verification

After installation, verify:

- Suricata is installed.
- The installed version is documented.
- Configuration files are available.
- The service or execution mode is understood.
- Required network permissions are available.
- Log output is being generated.

Record the actual installation results.

## 9. Network Interface Configuration

Network interface selection is a critical part of Suricata deployment.

The selected interface must be capable of observing the traffic being investigated.

### 9.1 Interface Identification

Document:

| Field | Recorded Value |
|---|---|
| Virtual Machine | To be recorded |
| Network Interface | To be recorded |
| Interface IP Address | To be recorded |
| Connected VMware Network | To be recorded |
| Monitoring Purpose | To be recorded |
| Traffic Visibility Verified | Not yet validated |

### 9.2 Traffic Visibility Considerations

Potential monitoring arrangements include:

- Monitoring traffic generated directly by the Suricata VM.
- Monitoring traffic on a shared laboratory segment where the virtual network design makes it visible.
- Using a supported traffic-mirroring arrangement.
- Using a dedicated sensor interface.

A normal virtual switch does not necessarily deliver every virtual machine's unicast traffic to every connected VM.

Before claiming that Suricata monitors IT-LAB or OT-LAB, verify its visibility with authorised test traffic.

### 9.3 Monitoring Safety

- Do not connect the sensor to production industrial networks.
- Do not use bridged networking for OT simulation.
- Avoid disruptive network experiments.
- Monitor only authorised laboratory traffic.
- Document the interface and capture configuration.

## 10. Suricata Configuration

Suricata uses a configuration file commonly named:

`suricata.yaml`

The configuration should be reviewed for:

- Network interface settings.
- Home network definitions.
- External network definitions.
- Rule file locations.
- Logging configuration.
- EVE JSON output.
- Detection settings.
- Performance considerations.

Actual configuration options vary by Suricata version.

Do not publish sensitive network information or host-specific configuration details unnecessarily.

## 11. Detection Rules

Suricata uses detection rules to identify traffic patterns and events of interest.

Rules may be obtained from supported rule sources or created for authorised laboratory testing.

### 11.1 Rule Management

The laboratory should document:

- Rule source.
- Rule version.
- Rule update status.
- Enabled rule categories.
- Custom rules.
- Rule validation results.

### 11.2 Example Custom Laboratory Rule

The following is a harmless illustrative rule for identifying ICMP echo request traffic in an authorised laboratory.

```text
alert icmp any any -> any any (msg:"LAB ICMP Echo Request Observed"; itype:8; sid:1000001; rev:1;)
```

**Purpose:** Demonstrate basic signature-based detection of an ICMP echo request.

This rule is for laboratory demonstration, not a complete threat detection capability.

Before enabling a custom rule, validate its syntax using the documentation for the installed Suricata version.

## 12. Logging and Alert Generation

Suricata supports several logging formats.

### 12.1 EVE JSON

EVE JSON provides structured event output.

Depending on configuration, it can contain:

- Alert information.
- Flow records.
- DNS information.
- HTTP metadata.
- TLS metadata.
- Protocol-related events.

The exact fields depend on enabled event types and observed traffic.

### 12.2 Fast Log

Fast log provides a simpler alert-oriented record.

It can be useful for reviewing detection events without examining the full structured event.

### 12.3 Evidence Requirements

For relevant events, preserve:

- Event timestamp.
- Alert signature.
- Source and destination addresses.
- Protocol information.
- Alert category and severity, where available.
- Relevant event identifiers.
- Associated packet capture, where appropriate and safely retained.

Avoid publishing sensitive packet contents or personal information.

## 13. Planned Network Detection Use Cases

| Use Case ID | Scenario | Expected Observation |
|---|---|---|
| SUR-01 | ICMP echo request | Matching ICMP detection event |
| SUR-02 | DNS query | DNS protocol metadata, where visible and configured |
| SUR-03 | HTTP traffic | HTTP metadata, where visible and configured |
| SUR-04 | Repeated connection attempts | Relevant flow or matching rule events |
| SUR-05 | Unusual traffic pattern | Alert if an applicable rule matches |
| SUR-06 | Rule-based test traffic | Expected custom rule alert |
| SUR-07 | Network flow analysis | Flow records, where enabled |
| SUR-08 | Monitoring visibility validation | Confirmation that intended traffic reaches the sensor |

These are planned use cases. An alert is not guaranteed unless the relevant traffic is visible and the applicable detection capability is enabled.

## 14. Wazuh Integration Considerations

Suricata and Wazuh provide complementary security monitoring capabilities.

Suricata can generate structured event logs, including EVE JSON.

Wazuh can be configured to collect supported Suricata log data through an appropriate log collection configuration.

A conceptual integration workflow is:

```text
Authorised Network Traffic
          |
          v
       Suricata
          |
          v
      EVE JSON
          |
          v
   Wazuh Log Collection
          |
          v
   Wazuh Event Analysis
          |
          v
    Security Dashboard
          |
          v
   Alert Investigation
```

Integration must be configured and validated before reporting Suricata events as visible in Wazuh.

Suricata does not automatically forward its logs to Wazuh merely because both tools are installed.

## 15. Deployment Validation

| ID | Validation Activity | Expected Result |
|---|---|---|
| SV-01 | Verify Suricata installation | Installed version is identifiable |
| SV-02 | Verify configuration | Configuration validation succeeds |
| SV-03 | Verify monitoring interface | Intended interface is available |
| SV-04 | Verify traffic visibility | Authorised test traffic is observable |
| SV-05 | Validate detection rules | Rule syntax is accepted |
| SV-06 | Generate controlled ICMP traffic | Expected rule alert is produced |
| SV-07 | Review EVE JSON | Relevant event is recorded |
| SV-08 | Review alert output | Alert information is available |
| SV-09 | Review Wazuh integration | Events are collected if integration is configured |
| SV-10 | Preserve evidence | Relevant records are documented |

Record each validation result as:

- Pass
- Fail
- Not Tested
- Not Applicable

A test should only be marked as passed when its expected result has been observed.

## 16. Evidence Collection

Recommended evidence includes:

1. Suricata installation and version information.
2. Service status or execution output.
3. Configuration validation result.
4. Monitoring interface details.
5. Rule configuration.
6. Controlled test traffic.
7. Suricata alert output.
8. EVE JSON event.
9. Wireshark packet capture.
10. Wazuh integration evidence, if configured.

Remove sensitive host information, credentials and private details before publishing screenshots.

## 17. Troubleshooting Considerations

| Issue | Potential Investigation Area |
|---|---|
| No alerts generated | Detection rules and observed traffic |
| No traffic visible | Interface selection and VMware network configuration |
| Configuration validation fails | YAML syntax and version compatibility |
| EVE JSON not generated | Logging configuration and file permissions |
| Excessive alerts | Rule selection and tuning |
| Wazuh receives no events | Log collection and integration configuration |
| Sensor performance issues | VM resources and traffic volume |

Troubleshooting should begin with verification of the monitoring interface and actual traffic visibility.

## 18. Security Requirements

| ID | Requirement | Purpose |
|---|---|---|
| SUR-SEC-01 | Isolated Deployment | Prevent unauthorised external monitoring |
| SUR-SEC-02 | Restricted Access | Protect sensor administration |
| SUR-SEC-03 | Controlled Rule Management | Maintain reliable detection configuration |
| SUR-SEC-04 | Log Protection | Preserve event integrity |
| SUR-SEC-05 | Network Visibility Validation | Avoid false claims of monitoring coverage |
| SUR-SEC-06 | Change Documentation | Track configuration modifications |
| SUR-SEC-07 | OT Safety | Prevent testing against production equipment |
| SUR-SEC-08 | Evidence Protection | Avoid disclosure of sensitive packet data |

## 19. Limitations

Suricata provides network-based detection for traffic visible to its monitoring interfaces.

Its effectiveness depends on:

- Network visibility.
- Rule quality.
- Protocol support.
- Configuration.
- Traffic characteristics.
- Available system resources.

It does not automatically identify every malicious activity.

It also does not replace endpoint monitoring, industrial asset management or specialised OT security monitoring.

A virtual laboratory cannot reproduce every aspect of production industrial network traffic.

## 20. Conclusion

Suricata provides the network intrusion detection capability within the educational security laboratory.

Combined with Wazuh, it supports a broader monitoring approach covering endpoint telemetry and observable network activity.

The documented deployment and validation procedures provide a foundation for analysing network security events and developing industrial cybersecurity detection use cases.

Only successfully deployed and validated configurations should be reported as completed achievements.

---

## 21. References

1. Suricata Official Documentation — https://docs.suricata.io/
2. Suricata Installation Guide — https://docs.suricata.io/en/latest/install.html
3. Suricata Rule Management — https://docs.suricata.io/en/latest/rule-management/index.html
4. Wazuh Documentation — https://documentation.wazuh.com/
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final

---

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
