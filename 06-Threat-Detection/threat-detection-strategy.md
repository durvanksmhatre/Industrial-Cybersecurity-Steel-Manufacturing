# Industrial Cybersecurity Threat Detection Strategy

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Threat Detection Strategy |
| Document ID | DET-DOC-02 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the proposed cybersecurity threat detection strategy for SteelWorks Manufacturing Ltd.

The strategy establishes how suspicious activities across enterprise IT, industrial OT and supporting infrastructure should be identified, monitored, investigated and evaluated.

It focuses on building layered detection capabilities that support security visibility while protecting industrial availability, reliability and safety.

The strategy is designed around the fictional organisation and its representative assets, network architecture and risk assessment.

It does not describe an implemented security monitoring programme at any real manufacturing facility.

## 3. Strategic Objectives

The threat detection strategy has the following objectives:

1. Improve visibility across enterprise IT and industrial OT environments.
2. Identify suspicious authentication and privileged account activity.
3. Detect potential endpoint compromise and unauthorised system changes.
4. Monitor network communications between IT and OT security zones.
5. Identify unusual or unauthorised remote access activity.
6. Detect suspicious industrial network communication patterns.
7. Monitor security infrastructure health and telemetry availability.
8. Support timely alert investigation and escalation.
9. Reduce monitoring gaps affecting critical assets.
10. Maintain evidence supporting detection effectiveness.

## 4. Detection Strategy Principles

### 4.1 Risk-Based Monitoring

Monitoring priorities should be determined by asset criticality, business impact, threat exposure and identified risks.

Assets associated with critical manufacturing operations require appropriate monitoring consideration.

### 4.2 Defence in Depth

Detection should operate across multiple layers rather than relying on a single security product.

The proposed layers include:

- Endpoint monitoring.
- Identity and authentication monitoring.
- Network intrusion detection.
- Industrial network visibility.
- Security infrastructure monitoring.
- Centralised alert investigation.

### 4.3 Least Privilege and Identity Monitoring

Privileged access should receive particular attention.

Monitoring should identify suspicious authentication activity, unexpected account changes and potentially unauthorised privilege assignments.

### 4.4 IT/OT Segmentation Awareness

Detection must account for the security boundaries between corporate IT, the Industrial DMZ and OT environments.

Unexpected communication across these boundaries should be reviewed.

### 4.5 Passive OT Monitoring

Industrial monitoring must consider operational availability and safety.

Passive network monitoring is preferred where active scanning or testing could affect production systems.

### 4.6 Evidence-Based Detection

Every detection result must be supported by relevant logs, alerts, packet captures or other appropriate evidence.

A detection capability must not be described as effective solely because a rule has been written.

## 5. Monitoring Scope

### 5.1 Enterprise IT Monitoring

| Monitoring Area | Activities to Monitor | Security Objective |
|---|---|---|
| Identity | Successful and failed authentication | Identify suspicious account activity |
| Privileged Access | Administrative actions and privilege changes | Identify potential privilege misuse |
| Endpoints | Security events and system changes | Identify possible endpoint compromise |
| File Integrity | Changes to monitored files | Identify unexpected modifications |
| Servers | Security and service events | Identify suspicious system activity |
| Backup Infrastructure | Access and configuration changes | Protect recovery capabilities |
| Network | Communication patterns and alerts | Identify suspicious connections |

### 5.2 Industrial OT Monitoring

| Monitoring Area | Activities to Monitor | Security Objective |
|---|---|---|
| SCADA | Relevant application and system events | Identify suspicious supervisory activity |
| HMI | Operator and system activity | Identify unusual access or changes |
| Engineering Workstations | Configuration and administrative activity | Identify potential engineering system compromise |
| PLCs | Supported configuration and operational events | Identify unauthorised controller changes |
| Industrial Network | Protocol and communication patterns | Identify unexpected communications |
| Historian | Access and data integrity events | Identify potential data manipulation |
| Remote Access | Vendor and engineering access activity | Identify unauthorised access |

OT monitoring capabilities depend on available telemetry and the supported logging features of individual systems.

Do not assume that every PLC or industrial protocol provides endpoint-style security logs.

### 5.3 Security Infrastructure Monitoring

| Component | Monitoring Requirement |
|---|---|
| Wazuh Server | Service availability and monitoring health |
| Wazuh Agents | Agent connectivity and event collection |
| Suricata | Service status, interface health and alert generation |
| Network Security Gateways | Relevant access and connection events |
| Backup Systems | Backup job status and access activity |
| Monitoring Infrastructure | Logging failures and telemetry gaps |

## 6. Detection Architecture

The proposed detection architecture follows this conceptual model:

**Enterprise IT and OT Assets → Security Telemetry Sources → Monitoring and Detection Tools → Alert Analysis → Investigation → Incident Response**

### 6.1 Enterprise IT Detection

Enterprise endpoints and servers provide relevant security events to the monitoring platform.

Wazuh is used in the laboratory to demonstrate endpoint monitoring and alert analysis.

### 6.2 Network Detection

Suricata provides network intrusion detection for traffic accessible to its configured monitoring interfaces.

Wireshark supports packet-level analysis during investigations.

### 6.3 Industrial OT Detection

Industrial network monitoring should be designed around approved monitoring points and available telemetry.

Monitoring should avoid disrupting controller communications or production processes.

### 6.4 Centralised Investigation

Available endpoint and network observations should be reviewed together when supporting evidence indicates that they may be related.

The analyst should preserve the distinction between independently generated alerts and confirmed correlated activity.

## 7. Detection Prioritisation

Detection priorities are determined by:

- Business criticality of the affected asset.
- Potential impact on manufacturing operations.
- Likelihood of the threat scenario.
- Exposure of the affected system.
- Availability of relevant security telemetry.
- Potential safety and availability consequences.
- Existing monitoring and security controls.

### Priority Classification

| Priority | Description |
|---|---|
| P1 - Critical | Potentially severe impact on critical industrial operations or essential security infrastructure |
| P2 - High | Significant threat to important enterprise or OT assets |
| P3 - Medium | Suspicious activity requiring investigation but with comparatively limited immediate impact |
| P4 - Low | Informational activity or lower-impact security observations |

These are proposed operational priorities. They are not identical to the inherent risk classifications in the risk register.

An alert's priority should be assigned using its context, not simply copied from the associated risk rating.

## 8. Risk-Based Detection Mapping

The following table connects the existing risk register to proposed monitoring priorities.

| Risk ID | Risk Scenario | Detection Focus | Priority |
|---|---|---|---|
| R-01 | Enterprise Identity Compromise | Authentication and privileged account activity | P1 |
| R-02 | Enterprise Server Ransomware | Endpoint security events and suspicious file activity | P1 |
| R-03 | Backup Infrastructure Compromise | Backup access, configuration and integrity events | P1 |
| R-04 | Inadequate IT/OT Network Segmentation | Unexpected cross-zone communication | P1 |
| R-05 | Unauthorised SCADA Access | SCADA access and authentication activity | P1 |
| R-06 | HMI Service Disruption | HMI availability and system events | P2 |
| R-07 | Engineering Workstation Compromise | Endpoint and engineering workstation activity | P1 |
| R-08 | Unauthorised PLC Configuration Changes | Controller configuration and engineering activity | P1 |
| R-09 | Third-Party Remote Access Compromise | Vendor authentication and remote access activity | P1 |
| R-10 | Security Monitoring Visibility Loss | Monitoring service and telemetry health | P1 |
| R-11 | Industrial Historian Data Compromise | Historian access and data integrity | P2 |
| R-12 | Industrial Network Availability Disruption | Network availability and communication anomalies | P2 |
| R-13 | Exploitation of Legacy OT Technology | Vulnerability exposure and unusual system activity | P1 |
| R-14 | Unauthorised Disclosure of Engineering Information | Engineering file access and transfer activity | P2 |
| R-15 | Virtualisation Infrastructure Compromise | Hypervisor and virtual machine security events | P2 |

The priorities are proposed monitoring priorities and should be reviewed against actual operational requirements and available telemetry.

## 9. Detection Technology Strategy

### 9.1 Wazuh Strategy

Wazuh will support endpoint and security event monitoring.

Proposed monitoring capabilities:

- Authentication monitoring.
- Privileged account activity.
- File Integrity Monitoring.
- Endpoint security event collection.
- Security Configuration Assessment.
- Agent health monitoring.
- Alert investigation.

### 9.2 Suricata Strategy

Suricata will support network-based detection.

Proposed capabilities:

- Network traffic inspection.
- Rule-based detection.
- Protocol-aware monitoring.
- Suspicious traffic identification.
- EVE JSON event logging.
- Network alert investigation.

### 9.3 Wireshark Strategy

Wireshark will support detailed network investigations.

Proposed activities:

- Packet inspection.
- Protocol analysis.
- Source and destination identification.
- Connection analysis.
- Alert verification.
- Investigation evidence collection.

### 9.4 Industrial Monitoring Strategy

Industrial monitoring will focus on available network and system telemetry.

Potential monitoring sources include:

- Industrial network sensors.
- SCADA and HMI logs.
- Engineering workstation events.
- Historian logs.
- Network gateway records.
- Approved remote access logs.

The portfolio lab uses OpenPLC for simulated control-system activities and does not claim production PLC monitoring.

## 10. Detection Lifecycle

The proposed detection lifecycle consists of the following stages:

### Stage 1: Identify

Identify assets, threats, risks and relevant security events.

### Stage 2: Collect

Determine which systems can provide useful security telemetry.

### Stage 3: Analyse

Examine available events, network traffic and system behaviour.

### Stage 4: Detect

Develop and configure detection logic for relevant suspicious activities.

### Stage 5: Alert

Generate alerts when configured detection conditions are satisfied.

### Stage 6: Investigate

Review alert details and supporting evidence.

### Stage 7: Escalate

Refer confirmed or potentially significant security incidents to the appropriate response function.

### Stage 8: Improve

Review detection performance, address gaps and refine detection logic.

## 11. False Positive Management

Detection rules may identify legitimate activities as suspicious.

False positives should be reviewed systematically.

Potential causes include:

- Legitimate administrative activity.
- Approved engineering operations.
- Scheduled system maintenance.
- Software updates.
- Expected network communications.
- Incorrect detection thresholds.
- Incomplete asset or service context.

Recommended practices:

1. Review the alert's supporting evidence.
2. Identify the affected asset and user.
3. Compare the activity with approved operations.
4. Review related events.
5. Document the investigation outcome.
6. Adjust detection logic only when justified.
7. Retain records of relevant rule changes.

Detection rules must not be weakened simply to reduce alert volume.

## 12. Detection Coverage Assessment

Detection coverage should be evaluated across:

- Critical and high-priority assets.
- Identified risk scenarios.
- Available event sources.
- Network monitoring points.
- Detection rule availability.
- Validation evidence.
- Known blind spots.

A coverage gap should be documented when a relevant risk has no suitable telemetry or detection capability.

The absence of an alert must not automatically be interpreted as the absence of malicious activity.

## 13. Detection Performance Metrics

The following metrics are proposed for evaluating detection capabilities.

| Metric | Purpose |
|---|---|
| Detection Coverage | Understand which identified scenarios have detection capabilities |
| Alert Volume | Review the number of generated alerts |
| False Positive Rate | Assess the proportion of reviewed alerts determined to be false positives |
| Detection Validation Rate | Track detection tests with verified outcomes |
| Telemetry Availability | Assess whether required security data is available |
| Alert Investigation Completeness | Evaluate whether investigations contain required evidence and findings |
| Monitoring Health | Assess the availability of monitoring components |

Metrics should be calculated only when sufficient actual data is available.

Do not report invented percentages or operational performance figures.

## 14. Monitoring Governance

The proposed responsibilities are:

| Role | Responsibility |
|---|---|
| SOC Analyst | Review and investigate security alerts |
| Security Engineer | Develop and maintain detection rules |
| IT Administrator | Support enterprise endpoint and server monitoring |
| OT Engineer | Provide authorised industrial system context |
| OT Security Specialist | Review industrial monitoring requirements |
| Security Manager | Oversee detection priorities and escalation |
| Risk Owner | Review associated security risks |

Industrial monitoring changes must be coordinated with relevant operational stakeholders.

## 15. Standards and Framework Alignment

The strategy uses the following references:

- NIST Cybersecurity Framework 2.0 — Govern, Identify, Protect, Detect, Respond and Recover.
- NIST SP 800-82 Rev. 3 — Industrial Control Systems security guidance.
- ISA/IEC 62443 — Industrial automation and control systems cybersecurity.
- ISO/IEC 27001:2022 — Information security management system requirements.
- MITRE ATT&CK — Adversary tactics and techniques.

These references inform the proposed strategy. This document does not establish formal compliance or certification.

## 16. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All threat scenarios are representative educational scenarios.
- Detection capabilities depend on actual deployment and available telemetry.
- No real manufacturing network is monitored.
- No production PLC or SCADA system is tested.
- The laboratory cannot reproduce every industrial network condition.
- Detection priorities are proposed and require operational review.
- Actual detection performance must be supported by genuine test results.

## 17. Conclusion

The threat detection strategy establishes a risk-based approach to cybersecurity monitoring across the fictional steel manufacturing environment.

It combines endpoint monitoring, network intrusion detection, industrial monitoring concepts and structured alert investigation.

The strategy connects the project's asset inventory and risk assessment with the practical security laboratory and provides a foundation for developing and validating individual detection use cases.

Only detection capabilities that have been configured and tested with supporting evidence should be reported as operational.

---

## 18. References

1. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. ISA/IEC 62443 — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. ISO/IEC 27001 — https://www.iso.org/standard/27001
5. MITRE ATT&CK — https://attack.mitre.org/
6. Wazuh Documentation — https://documentation.wazuh.com/
7. Suricata Documentation — https://docs.suricata.io/

---

## 19. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
