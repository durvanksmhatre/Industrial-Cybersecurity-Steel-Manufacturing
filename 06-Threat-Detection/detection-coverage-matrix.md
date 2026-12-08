# Industrial Cybersecurity Detection Coverage Matrix

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Detection Coverage Matrix |
| Document ID | DET-DOC-09 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Monitoring Tools | Wazuh, Suricata, Wireshark, OpenPLC |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document establishes the proposed detection coverage matrix for the Industrial Cybersecurity for Steel Manufacturing project.

It connects identified cybersecurity risks with detection use cases, affected assets, relevant telemetry sources, monitoring technologies and validation requirements.

The objectives are to:

- Map identified risks to security detection capabilities.
- Identify monitoring coverage across IT and OT environments.
- Connect assets with relevant detection requirements.
- Identify available and missing telemetry.
- Highlight monitoring limitations.
- Establish detection validation requirements.
- Support management-level security monitoring reviews.

This document represents a proposed detection coverage model. It does not claim that all listed detections have been implemented or validated.

## 3. Detection Coverage Methodology

Detection coverage is assessed by examining the relationship between six elements:

1. **Risk:** What cybersecurity risk needs to be monitored?
2. **Asset:** Which system or infrastructure component is affected?
3. **Detection Use Case:** What activity should be detected?
4. **Telemetry:** What event or network information is required?
5. **Monitoring Tool:** Which technology can collect or analyse the information?
6. **Validation:** How will the detection capability be tested?

### 3.1 Detection Coverage Workflow

**Risk Identification → Asset Mapping → Detection Requirement → Log Source Identification → Monitoring Technology → Rule Development → Validation → Coverage Assessment**

### 3.2 Coverage Status Definitions

| Status | Meaning |
|---|---|
| Proposed | Detection requirement identified but not implemented |
| Configured | Required monitoring or detection configuration has been added |
| Tested | Detection has been tested using representative activity |
| Validated | Expected detection behaviour has been confirmed with evidence |
| Partial | Some relevant telemetry or detection capability exists, but coverage is incomplete |
| Gap | Required detection capability is not currently available |
| Not Applicable | Detection requirement does not apply to the assessed asset or environment |

The initial status for the proposed detection use cases is **Proposed** until actual implementation and validation evidence is available.

## 4. Risk-to-Detection Coverage Matrix

The following matrix maps the 15 risks from the project's risk register to their relevant detection use cases.

| Risk ID | Risk Scenario | Related Detection IDs | Primary Monitoring Tool |
|---|---|---|---|
| R-01 | Enterprise Identity Compromise | DET-01, DET-02, DET-03 | Wazuh |
| R-02 | Enterprise Server Ransomware | DET-04, DET-05, DET-06, DET-08 | Wazuh, Suricata |
| R-03 | Backup Infrastructure Compromise | DET-02, DET-04, DET-12 | Wazuh / Native Logging |
| R-04 | Inadequate IT/OT Network Segmentation | DET-05, DET-09 | Suricata, Wireshark |
| R-05 | Unauthorised SCADA Access | DET-07, DET-09 | Gateway Logs, Suricata |
| R-06 | HMI Service Disruption | DET-06, DET-09, DET-12 | Wazuh / Network Monitoring |
| R-07 | Engineering Workstation Compromise | DET-02, DET-04, DET-06, DET-10 | Wazuh / Native Logging |
| R-08 | Unauthorised PLC Configuration Changes | DET-10 | PLC Diagnostics / Engineering Logs |
| R-09 | Third-Party Remote Access Compromise | DET-07, DET-08 | Gateway Logs / Network Monitoring |
| R-10 | Security Monitoring Visibility Loss | DET-11, DET-12 | Wazuh, Suricata |
| R-11 | Industrial Historian Data Compromise | DET-04, DET-09 | Native Logging / Network Monitoring |
| R-12 | Industrial Network Availability Disruption | DET-05, DET-09, DET-11 | Suricata, Wireshark |
| R-13 | Exploitation of Legacy OT Technology | DET-06, DET-09, DET-10 | Wazuh / Network Monitoring |
| R-14 | Unauthorised Disclosure of Engineering Information | DET-04, DET-07, DET-09 | Wazuh / Network Monitoring |
| R-15 | Virtualisation Infrastructure Compromise | DET-05, DET-06, DET-12 | Wazuh / Native Logging |

A detection use case may contribute to monitoring more than one risk scenario. Its effectiveness depends on the availability and quality of the required telemetry.

## 5. Detection Use Case Coverage Matrix

| Detection ID | Detection Scenario | Environment | Primary Tool | Severity |
|---|---|---|---|---|
| DET-01 | Repeated Failed Authentication | IT | Wazuh | Medium |
| DET-02 | Suspicious Privileged Activity | IT | Wazuh | High |
| DET-03 | Unauthorised Account Creation | IT | Wazuh | High |
| DET-04 | Unexpected File Integrity Change | IT | Wazuh | Medium |
| DET-05 | Suspicious Network Connections | IT / Network | Suricata / Wireshark | Medium |
| DET-06 | Potential Endpoint Compromise | IT | Wazuh | High |
| DET-07 | Unauthorised Remote Access | IT / OT Boundary | Gateway Logs / Network Monitoring | High |
| DET-08 | Suspicious DNS Activity | IT / Network | Suricata / Wireshark | Medium |
| DET-09 | Unusual Industrial Network Communication | OT / Network | Suricata / Wireshark | High |
| DET-10 | Potential PLC Configuration Change | OT | Native Diagnostics / Engineering Logs | High |
| DET-11 | Industrial Monitoring Visibility Loss | OT / Security | Wazuh / Native Monitoring | High |
| DET-12 | Security Monitoring Service Disruption | IT / Security | Wazuh / Native Monitoring | High |

## 6. Asset-to-Detection Coverage Matrix

This section identifies which registered assets require monitoring and which detection scenarios are relevant to them.

### 6.1 Enterprise IT Assets

| Asset ID | Asset | Relevant Detection IDs | Primary Telemetry |
|---|---|---|---|
| SWM-IT-001 | ERP System | DET-02, DET-04 | Application Audit Logs |
| SWM-IT-002 | Active Directory | DET-01, DET-02, DET-03 | Windows Security Logs |
| SWM-IT-003 | Enterprise Server | DET-02, DET-04, DET-05, DET-06 | System and Security Logs |
| SWM-IT-004 | Email System | DET-01, DET-02, DET-06 | Authentication and Mail Logs |
| SWM-IT-005 | Employee Workstations | DET-01, DET-04, DET-06 | Endpoint Security Logs |
| SWM-IT-006 | Database Server | DET-02, DET-06 | Database Audit Logs |
| SWM-IT-007 | Business Application Server | DET-04, DET-06 | Application and System Logs |
| SWM-IT-008 | Backup Management Server | DET-02, DET-04, DET-12 | Backup and System Logs |

### 6.2 Industrial OT Assets

| Asset ID | Asset | Relevant Detection IDs | Primary Telemetry |
|---|---|---|---|
| SWM-OT-001 | Manufacturing Operations Management System | DET-04, DET-09 | Application and Network Logs |
| SWM-OT-002 | Industrial Historian | DET-04, DET-09 | Historian Audit and Network Events |
| SWM-OT-003 | SCADA Server | DET-07, DET-09, DET-11 | SCADA and Network Logs |
| SWM-OT-004 | HMI Workstation | DET-06, DET-09, DET-11 | HMI and System Logs |
| SWM-OT-005 | Engineering Workstation | DET-02, DET-04, DET-06, DET-10 | Endpoint and Engineering Logs |
| SWM-OT-006 | PLC / Controller | DET-09, DET-10, DET-11 | PLC Diagnostics and Network Telemetry |
| SWM-OT-007 | Industrial Sensors | DET-09, DET-11 | Device and Gateway Telemetry |
| SWM-OT-008 | Actuators and Drives | DET-09, DET-11 | Device Diagnostics and Controller Events |

### 6.3 Network Infrastructure Assets

| Asset ID | Asset | Relevant Detection IDs | Primary Telemetry |
|---|---|---|---|
| SWM-NET-001 | Enterprise Firewall | DET-05, DET-07, DET-08 | Firewall Logs |
| SWM-NET-002 | Industrial Network Switch | DET-05, DET-09, DET-11 | Network Management Logs |
| SWM-NET-003 | Industrial DMZ Security Gateway | DET-07, DET-09 | Gateway and Access Logs |
| SWM-NET-004 | OT Security Gateway | DET-05, DET-07, DET-09 | Gateway and Firewall Logs |
| SWM-NET-005 | Remote Access Gateway | DET-01, DET-02, DET-07 | Authentication and Session Logs |
| SWM-NET-006 | Network Management System | DET-05, DET-11, DET-12 | Network Management Logs |

### 6.4 Cybersecurity Assets

| Asset ID | Asset | Relevant Detection IDs | Primary Telemetry |
|---|---|---|---|
| SWM-SEC-001 | SIEM Platform | DET-11, DET-12 | SIEM Application and Health Logs |
| SWM-SEC-002 | Endpoint Detection and Response Platform | DET-06, DET-12 | EDR Alerts and Audit Logs |
| SWM-SEC-003 | Network Intrusion Detection System | DET-05, DET-09, DET-11 | Suricata Alerts and Health Logs |
| SWM-SEC-004 | Vulnerability Management Platform | DET-06, DET-12 | Scanner and Management Logs |
| SWM-SEC-005 | Privileged Access Management Platform | DET-02, DET-07 | Privileged Session and Audit Logs |

### 6.5 Supporting Infrastructure Assets

| Asset ID | Asset | Relevant Detection IDs | Primary Telemetry |
|---|---|---|---|
| SWM-INF-001 | Virtualisation Infrastructure | DET-05, DET-06, DET-12 | Hypervisor and System Logs |
| SWM-INF-002 | Network Time Infrastructure | DET-11, DET-12 | Time Service Logs |
| SWM-INF-003 | Physical Security Infrastructure | DET-07, DET-09 | Access Control Logs |
| SWM-INF-004 | Backup Storage Infrastructure | DET-02, DET-04, DET-12 | Storage and Backup Logs |

The mappings represent proposed monitoring relationships. They do not mean that every listed asset has a directly implemented detection rule.

## 7. Detection Tool Coverage

| Tool | Primary Monitoring Responsibility | Relevant Detection Use Cases |
|---|---|---|
| Wazuh | Endpoint monitoring, authentication, file integrity and system events | DET-01, DET-02, DET-03, DET-04, DET-06, DET-11, DET-12 |
| Suricata | Network intrusion detection and protocol visibility | DET-05, DET-08, DET-09 |
| Wireshark | Packet-level investigation and network analysis | DET-05, DET-08, DET-09 |
| OpenPLC | Simulated industrial control activity | DET-10 |
| Native System Logs | Application, gateway, controller and infrastructure events | DET-02, DET-07, DET-10, DET-11, DET-12 |

### 7.1 Wazuh Coverage

Wazuh supports endpoint-focused monitoring through configured agents and log collection.

Its proposed responsibilities include:

- Authentication monitoring.
- Account activity.
- Privileged activity.
- File integrity monitoring.
- Endpoint security events.
- Agent availability monitoring.

Wazuh agents should not be assumed to run on PLCs or embedded industrial devices.

### 7.2 Suricata Coverage

Suricata supports network-based monitoring for traffic visible to its configured sensor interfaces.

Its proposed responsibilities include:

- ICMP traffic monitoring.
- DNS event monitoring.
- TCP connection monitoring.
- Network boundary traffic observation.
- Selected industrial protocol visibility.

Suricata must be positioned where relevant traffic is actually visible.

### 7.3 Wireshark Coverage

Wireshark provides supporting packet-level investigation.

Its responsibilities include:

- Protocol inspection.
- DNS investigation.
- TCP connection analysis.
- Packet-level verification.
- Correlation with Suricata alerts.

### 7.4 OpenPLC Coverage

OpenPLC provides a simulated industrial control environment for educational testing.

It can support demonstrations involving simulated PLC activity and engineering configuration changes.

It does not represent a production controller or provide certified industrial safety functionality.

## 8. Detection Coverage Gaps

The following potential gaps should be considered during implementation and validation.

| Gap ID | Potential Coverage Gap | Security Impact | Recommended Action |
|---|---|---|---|
| GAP-01 | Limited PLC audit logging | Reduced visibility into controller changes | Review supported controller diagnostics and approved monitoring options |
| GAP-02 | Missing OT network visibility | Industrial communication may not be observed | Review sensor placement and traffic visibility |
| GAP-03 | Incomplete remote access logging | Suspicious remote sessions may go undetected | Review gateway authentication and session logging |
| GAP-04 | Missing application audit logs | Application misuse may be difficult to investigate | Enable supported application audit logging |
| GAP-05 | Incomplete endpoint telemetry | Endpoint events may be missed | Verify agent health and collection configuration |
| GAP-06 | Incorrect system timestamps | Event correlation may be unreliable | Review time synchronisation |
| GAP-07 | Missing monitoring health alerts | Monitoring failures may remain unnoticed | Establish service and sensor health monitoring |
| GAP-08 | Incomplete vendor activity records | Third-party access may be difficult to trace | Review vendor access approval and audit requirements |
| GAP-09 | Limited industrial protocol visibility | OT communication may be insufficiently understood | Review passive monitoring capabilities |
| GAP-10 | Incomplete backup monitoring | Backup tampering or failures may be missed | Review backup and storage audit records |

These are potential design gaps, not confirmed weaknesses in any real manufacturing environment.

## 9. Detection Coverage Assessment Matrix

Use this matrix to track the actual implementation status of the 12 detection use cases.

| Detection ID | Detection Scenario | Telemetry Requirement | Initial Status |
|---|---|---|---|
| DET-01 | Repeated Failed Authentication | Authentication Logs | Proposed |
| DET-02 | Suspicious Privileged Activity | Privileged and Security Logs | Proposed |
| DET-03 | Unauthorised Account Creation | Identity Audit Logs | Proposed |
| DET-04 | Unexpected File Integrity Change | FIM Events | Proposed |
| DET-05 | Suspicious Network Connections | Network Traffic and Firewall Logs | Proposed |
| DET-06 | Potential Endpoint Compromise | Endpoint Security Logs | Proposed |
| DET-07 | Unauthorised Remote Access | Remote Access Gateway Logs | Proposed |
| DET-08 | Suspicious DNS Activity | DNS Events and Network Traffic | Proposed |
| DET-09 | Unusual Industrial Network Communication | OT Network Traffic | Proposed |
| DET-10 | Potential PLC Configuration Change | PLC Diagnostics and Engineering Logs | Proposed |
| DET-11 | Industrial Monitoring Visibility Loss | Sensor and Gateway Health Events | Proposed |
| DET-12 | Security Monitoring Service Disruption | SIEM and System Health Logs | Proposed |

Update these statuses only after the relevant configurations, tests and evidence exist.

## 10. Risk-Based Detection Prioritisation

The following priorities identify which detection requirements should receive greater attention during implementation.

| Priority | Detection IDs | Reason |
|---|---|---|
| P1 | DET-01, DET-02, DET-03, DET-06, DET-07, DET-09, DET-10, DET-11, DET-12 | Identity compromise, privileged activity, remote access, OT communication and monitoring availability |
| P2 | DET-04, DET-05, DET-08 | File integrity, network connection and DNS monitoring |

These priorities are proposed operational implementation priorities. They are not replacements for the risk ratings or incident severity classifications used elsewhere in the project.

## 11. Detection Coverage Metrics

The following metrics may be used when implementation and validation evidence becomes available.

| Metric | Description |
|---|---|
| Risk Detection Coverage | Proportion of identified risks linked to relevant detection requirements |
| Use Case Implementation Rate | Proportion of detection use cases configured |
| Validation Completion Rate | Proportion of applicable detection use cases successfully validated |
| Telemetry Availability | Availability of required log and event sources |
| Asset Monitoring Coverage | Proportion of relevant assets with required monitoring |
| Detection Gap Count | Number of identified monitoring gaps |
| False Positive Rate | Proportion of investigated alerts classified as false positives |
| Evidence Completeness | Proportion of validated detections supported by evidence |

Metrics must be calculated from actual records, not assumed from the existence of this document.

## 12. Evidence Requirements

Evidence should demonstrate that the documented monitoring capabilities are actually functioning.

Suggested directory structure:

```text
06-Threat-Detection/
└── evidence/
    └── coverage/
        ├── risk-mapping/
        ├── asset-mapping/
        ├── tool-coverage/
        ├── detection-status/
        ├── coverage-gaps/
        └── assessment-reports/
```

Potential evidence includes:

- Detection rule configurations.
- Wazuh alert records.
- Suricata EVE JSON events.
- Wireshark packet captures.
- Wazuh agent status.
- Monitoring interface configuration.
- Validation test reports.
- Detection gap assessments.
- Updated coverage matrix.

All evidence must be genuine, appropriately sanitised and traceable to the corresponding test or assessment.

## 13. Review and Maintenance

The detection coverage matrix should be reviewed when:

- New assets are added to the asset register.
- New cybersecurity risks are identified.
- Network architecture changes.
- New detection use cases are introduced.
- Monitoring technologies change.
- Detection rules are modified.
- Validation results identify coverage gaps.
- Security incidents reveal previously unidentified monitoring requirements.

Changes should be documented so that the matrix remains consistent with the project's asset inventory, risk register and detection documentation.

## 14. Limitations

- The matrix represents a proposed monitoring design.
- Detection coverage does not prove threat prevention.
- Not every industrial asset supports centralised logging.
- Network visibility depends on sensor placement.
- Detection rules require configuration and validation.
- Some events require vendor-specific monitoring.
- Simulated environments cannot reproduce every production condition.
- No real manufacturing infrastructure is represented.

## 15. Conclusion

This document consolidates the proposed detection engineering and monitoring framework for the fictional steel manufacturing environment.

It connects identified cybersecurity risks with assets, detection use cases, telemetry sources, monitoring tools, validation requirements and potential monitoring gaps.

Together with the threat detection strategy, detection use cases, Wazuh rules, Suricata rules, event mapping, investigation procedures and validation framework, it establishes a structured approach to IT/OT security monitoring.

Actual detection coverage must be demonstrated through configuration, testing and supporting evidence.

---

## 16. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Wireshark Documentation — https://www.wireshark.org/docs/
4. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
5. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
6. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

---

## 17. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
