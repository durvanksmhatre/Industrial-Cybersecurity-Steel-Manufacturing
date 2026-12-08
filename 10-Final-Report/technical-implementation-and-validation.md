# Technical Implementation and Validation Report

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Technical Implementation and Validation Report |
| Document ID | FR-04 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Implementation and Validation Framework |

---

## 2. Purpose

The purpose of this document is to describe the technical implementation approach, laboratory architecture, security technologies, validation requirements and evidence collection methodology for the Industrial Cybersecurity for Steel Manufacturing project.

It connects the project's conceptual security design with practical laboratory activities.

The document establishes how proposed security configurations and technical capabilities should be implemented, tested and documented before being represented as completed project achievements.

## 3. Technical Implementation Objectives

The technical implementation approach aims to:

1. Establish an isolated virtual cybersecurity laboratory.
2. Demonstrate enterprise and industrial network separation.
3. Deploy and configure security monitoring components.
4. Evaluate network traffic using appropriate analysis tools.
5. Simulate industrial control system concepts.
6. Develop and validate security detection logic.
7. Demonstrate incident investigation workflows.
8. Evaluate backup and recovery procedures.
9. Collect genuine technical evidence.
10. Document implementation limitations and validation results.

## 4. Technical Environment

The proposed laboratory environment uses virtual machines and simulated industrial systems.

### 4.1 Virtualisation Platform

**VMware Workstation Pro**

Purpose:

- Host isolated virtual machines.
- Create virtual networks.
- Support laboratory snapshots.
- Separate laboratory environments.
- Simulate interconnected enterprise and industrial systems.

### 4.2 Security Monitoring

**Wazuh**

Purpose:

- Security event collection.
- Endpoint monitoring.
- Log analysis.
- Security alert generation.
- Detection rule evaluation.
- Investigation support.

### 4.3 Network Intrusion Detection

**Suricata**

Purpose:

- Network traffic inspection.
- Signature-based detection.
- Suspicious communication identification.
- Network security event generation.
- Alert investigation.

### 4.4 Network Analysis

**Wireshark**

Purpose:

- Packet-level traffic inspection.
- Protocol analysis.
- Communication troubleshooting.
- Investigation of simulated network activity.
- Verification of network monitoring assumptions.

### 4.5 Industrial Simulation

**OpenPLC**

Purpose:

- Simulate industrial control system concepts.
- Demonstrate PLC-related communication in an isolated environment.
- Support educational OT security scenarios.
- Evaluate monitoring concepts without connecting to production equipment.

### 4.6 Supporting Technologies

| Technology | Purpose |
|---|---|
| Windows Virtual Machine | Representative enterprise endpoint |
| Ubuntu Virtual Machine | Security infrastructure and Linux services |
| draw.io | Network architecture diagrams |
| Git and GitHub | Documentation and version control |
| VMware Virtual Networks | Laboratory network isolation |

Actual software versions and configurations should be recorded when implementation is performed.

## 5. Proposed Laboratory Architecture

The laboratory is organised into four conceptual network segments.

| Network | Proposed Subnet | Purpose |
|---|---|---|
| IT-LAB | 192.168.110.0/24 | Enterprise endpoint simulation |
| SEC-MON | 192.168.120.0/24 | Security monitoring infrastructure |
| OT-LAB | 192.168.130.0/24 | Simulated industrial environment |
| MGMT-LAB | 192.168.140.0/24 | Controlled laboratory administration |

These are proposed private laboratory subnets, not real plant network addresses.

### 5.1 Network Isolation Principles

- Use host-only networking wherever practical.
- Avoid bridged connectivity for simulated OT systems.
- Restrict NAT connectivity to controlled software updates where necessary.
- Do not expose simulated industrial services to public networks.
- Do not permit unrestricted routing between laboratory segments.
- Verify actual virtual switch and routing behaviour.
- Ensure monitoring traffic is visible to the relevant sensors.

### 5.2 Monitoring Visibility

Network monitoring depends on the traffic visible to the sensor.

A Suricata sensor does not automatically receive all unicast traffic merely because it is connected to a virtual network.

Appropriate virtual switch configuration, traffic mirroring or controlled test traffic is required to validate monitoring visibility.

## 6. Technical Implementation Areas

### 6.1 Virtual Machine Preparation

Proposed activities:

1. Review available host resources.
2. Prepare the virtualisation environment.
3. Create or identify required virtual machines.
4. Configure network adapters.
5. Apply operating system updates where appropriate.
6. Configure administrative access.
7. Verify network isolation.
8. Document machine specifications.

Expected evidence:

- Virtual machine inventory.
- Virtual network configuration.
- Operating system information.
- Network connectivity verification.
- Laboratory architecture diagram.

### 6.2 Wazuh Deployment

Proposed activities:

1. Prepare the Wazuh server environment.
2. Deploy the required Wazuh components.
3. Access the management dashboard.
4. Configure authorised endpoint agents.
5. Verify agent connectivity.
6. Review collected security events.
7. Configure appropriate detection rules.
8. Validate alerts using authorised simulated events.

Expected evidence:

- Deployment configuration.
- Dashboard screenshots.
- Agent status.
- Sample collected events.
- Detection rule configuration.
- Alert validation results.

### 6.3 Suricata Deployment

Proposed activities:

1. Prepare a suitable Linux environment.
2. Install Suricata.
3. Identify the correct monitoring interface.
4. Configure the network interface.
5. Verify traffic visibility.
6. Configure appropriate detection rules.
7. Generate controlled test traffic.
8. Review generated alerts.
9. Document false positives and tuning requirements.

Expected evidence:

- Suricata version information.
- Configuration records.
- Interface information.
- Test traffic capture.
- Alert logs.
- Rule validation results.

### 6.4 Wireshark Network Analysis

Proposed activities:

1. Select the appropriate laboratory interface.
2. Capture authorised laboratory traffic.
3. Identify relevant protocols.
4. Review source and destination information.
5. Examine communication patterns.
6. Investigate suspicious simulated activity.
7. Save sanitised capture evidence where appropriate.

Expected evidence:

- Packet capture screenshots.
- Protocol analysis notes.
- Relevant display filters.
- Sanitised PCAP files where suitable.
- Investigation observations.

### 6.5 OpenPLC Simulation

Proposed activities:

1. Prepare the isolated OpenPLC environment.
2. Review the simulator configuration.
3. Establish controlled laboratory connectivity.
4. Review simulated controller communication.
5. Generate safe simulated activity.
6. Observe relevant network traffic.
7. Evaluate monitoring visibility.
8. Document results.

Expected evidence:

- Simulator configuration.
- Laboratory topology.
- Relevant traffic observations.
- Monitoring alerts where generated.
- Validation records.

OpenPLC is a simulation environment. It does not provide a certified industrial safety system, and its emergency stop functionality must not be treated as a real functional safety mechanism.

## 7. Technical Validation Strategy

Technical validation should establish whether a configuration or security capability behaves as expected.

The validation approach distinguishes between:

- Configuration review.
- Functional testing.
- Security detection testing.
- Network visibility testing.
- Integration testing.
- Recovery validation.
- Evidence review.

A configuration file existing in the repository does not prove that it has been successfully deployed.

Similarly, a successful installation does not prove that the system is correctly configured or that its security capabilities work as intended.

## 8. Proposed Technical Validation Register

The following tests are proposed.

| Test ID | Validation Activity | Expected Outcome | Status |
|---|---|---|---|
| TV-01 | Verify virtual machine inventory | Required machines documented | Proposed |
| TV-02 | Verify laboratory network isolation | Unauthorised connectivity restricted | Proposed |
| TV-03 | Verify Wazuh deployment | Required components operational | Proposed |
| TV-04 | Verify Wazuh agent communication | Endpoint events received | Proposed |
| TV-05 | Validate Wazuh detection rule | Expected simulated alert generated | Proposed |
| TV-06 | Verify Suricata installation | Service and configuration validated | Proposed |
| TV-07 | Verify Suricata traffic visibility | Intended traffic reaches sensor | Proposed |
| TV-08 | Validate Suricata detection rule | Expected test alert generated | Proposed |
| TV-09 | Analyse laboratory traffic in Wireshark | Relevant communication identified | Proposed |
| TV-10 | Verify OpenPLC simulation | Simulated environment operational | Proposed |
| TV-11 | Validate security monitoring integration | Relevant events available for investigation | Proposed |
| TV-12 | Validate incident investigation workflow | Investigation documented | Proposed |
| TV-13 | Review backup restoration process | Restoration evidence recorded | Proposed |
| TV-14 | Review recovery validation checklist | Required checks documented | Proposed |
| TV-15 | Review evidence integrity | Evidence traceability established | Proposed |

No test should be marked successful until it has actually been performed and the result recorded.

## 9. Implementation and Validation Status Model

The following status model should be used throughout the project.

| Status | Meaning |
|---|---|
| Planned | Implementation or validation has not started |
| In Progress | Work is currently being performed |
| Configured | Configuration has been created |
| Deployed | Software or service has been installed and deployed |
| Tested | A relevant test has been performed |
| Validated | Expected behaviour has been demonstrated using evidence |
| Failed | Validation did not meet its acceptance criteria |
| Blocked | Work cannot proceed because of a documented dependency |
| Not Applicable | The requirement does not apply, with justification |

Status descriptions should reflect actual project progress.

Do not label a tool as deployed, tested or validated simply because its documentation has been written.

## 10. Technical Evidence Collection

Evidence should demonstrate what was actually configured, executed or observed.

Recommended evidence includes:

| Evidence ID | Evidence Description |
|---|---|
| TE-01 | Virtual machine inventory screenshot |
| TE-02 | Virtual network configuration |
| TE-03 | Network isolation verification |
| TE-04 | Wazuh dashboard screenshot |
| TE-05 | Wazuh agent status |
| TE-06 | Wazuh security alert |
| TE-07 | Wazuh custom rule configuration |
| TE-08 | Suricata service status |
| TE-09 | Suricata configuration |
| TE-10 | Suricata alert log |
| TE-11 | Wireshark packet analysis |
| TE-12 | OpenPLC simulator interface |
| TE-13 | Simulated industrial traffic observation |
| TE-14 | Detection validation results |
| TE-15 | Recovery validation record |

Screenshots should be genuine and should not expose credentials, personal information, private keys or sensitive system details.

## 11. Technical Evidence Register Template

| Field | Description |
|---|---|
| Evidence ID | Unique evidence identifier |
| Test ID | Related validation test |
| Tool | Technology used |
| Description | What the evidence demonstrates |
| Collection Date | Actual collection date |
| Collected By | Responsible person |
| Result | Pass, Fail, Pending or Not Applicable |
| File Location | Repository evidence path |
| Integrity Reference | Hash or other verification reference where appropriate |
| Remarks | Additional observations |

Recommended repository location:

`05-Security-Lab/evidence/`

For detection-specific evidence, use:

`06-Threat-Detection/evidence/`

For incident response evidence, use:

`07-Incident-Response/evidence/`

For recovery evidence, use:

`09-Business-Continuity/evidence/`

Only add evidence directories and files when genuine evidence is available.

## 12. Technical Limitations

The following limitations should be considered:

- Virtualised environments do not reproduce every characteristic of physical industrial networks.
- Simulated PLCs do not represent all production controller behaviours.
- Suricata detection depends on traffic visibility and appropriate rule configuration.
- Wazuh detection depends on available telemetry and correct event processing.
- Detection rules may require adjustment for installed software versions.
- Laboratory results cannot automatically be generalised to production environments.
- Active security testing may introduce operational risks in real OT environments.
- Network segmentation must be validated rather than assumed.
- Recovery procedures require system-owner and operational approval.

## 13. Implementation Security Requirements

The laboratory should follow these security requirements:

1. Maintain isolated virtual networking.
2. Restrict unnecessary external connectivity.
3. Use strong authentication.
4. Avoid hardcoded credentials in repository files.
5. Protect configuration files containing sensitive information.
6. Keep virtual machine software appropriately updated.
7. Maintain clean snapshots or recovery points where appropriate.
8. Use synthetic or sanitised data.
9. Avoid testing real industrial equipment.
10. Record technical changes and validation results.

## 14. Relationship With Other Project Documents

| Related Document | Relationship |
|---|---|
| Lab Architecture | Defines the laboratory topology |
| Network Configuration | Defines proposed laboratory networking |
| Wazuh Deployment and Configuration | Supports endpoint monitoring |
| Suricata Deployment and Configuration | Supports network detection |
| Wireshark Network Analysis | Supports traffic investigation |
| OpenPLC Lab Environment | Supports industrial simulation |
| Threat Detection Strategy | Defines detection objectives |
| Detection Validation and Testing | Defines detection test scenarios |
| Incident Response Plan | Defines response procedures |
| Recovery Validation and Evidence | Defines recovery verification |

## 15. Conclusion

The technical implementation and validation approach establishes how the project's conceptual industrial cybersecurity architecture can be supported through practical laboratory work.

The proposed use of VMware Workstation Pro, Wazuh, Suricata, Wireshark and OpenPLC provides a controlled environment for exploring security monitoring, network analysis, industrial simulation and detection engineering.

A key principle of this project is that technical claims must be supported by genuine implementation records and validation evidence.

The distinction between proposed design, completed configuration, successful testing and verified results is essential for producing a credible cybersecurity portfolio.

## 16. Author

**Durvank Shashank Mhatre**

Industrial Cybersecurity | IT/OT Security | SOC | GRC

---

**End of Document**
