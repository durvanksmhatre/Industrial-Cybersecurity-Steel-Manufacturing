# Security Lab Validation and Evidence

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Security Lab Validation and Evidence |
| Document ID | LAB-DOC-10 |
| Author | Durvank Shashank Mhatre |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the validation methodology, testing requirements and evidence management procedures for the Industrial Cybersecurity Security Lab.

The objective is to verify that the laboratory components are configured correctly and that their intended security monitoring and analysis capabilities function as expected.

The document also establishes a consistent approach to collecting, organising, reviewing and presenting evidence.

All validation activities must take place within the authorised and isolated virtual laboratory.

## 3. Validation Objectives

The validation process aims to:

1. Verify virtual machine availability and basic functionality.
2. Confirm laboratory network isolation.
3. Validate communication between approved laboratory components.
4. Verify Wazuh server and agent connectivity.
5. Confirm endpoint security event collection.
6. Validate Suricata execution and alert generation.
7. Confirm Wireshark packet capture functionality.
8. Verify OpenPLC simulation functionality.
9. Assess available monitoring visibility.
10. Maintain evidence supporting completed activities.

## 4. Laboratory Components to Validate

| Component | Validation Focus | Expected Evidence |
|---|---|---|
| VMware Workstation Pro | VM availability and virtual network configuration | VM and network screenshots |
| Windows Endpoint | Endpoint availability and event generation | System and event logs |
| Ubuntu Endpoint | Endpoint availability and event generation | System and authentication logs |
| Wazuh Server | Service availability and dashboard access | Service status and dashboard |
| Wazuh Agents | Agent connectivity and event collection | Agent status and alerts |
| Suricata | Execution, interface and rule validation | Logs and EVE JSON |
| Wireshark | Packet capture and protocol analysis | PCAP files and screenshots |
| OpenPLC | Runtime and simulated process behaviour | Runtime and simulation screenshots |

The components listed above are proposed validation targets. Their successful deployment must be demonstrated through actual evidence.

## 5. Validation Methodology

The laboratory validation process follows these stages:

### Stage 1: Configuration Review

Review the configured virtual machines, network interfaces, security tools and laboratory settings.

Check that the configuration is consistent with the documented architecture.

### Stage 2: Component Availability

Confirm that each required virtual machine and security tool is available.

Record any unavailable or incorrectly configured component.

### Stage 3: Functional Testing

Perform controlled tests to verify the expected behaviour of each component.

### Stage 4: Monitoring Verification

Confirm that generated events, alerts or packet captures are visible to the appropriate monitoring tools.

### Stage 5: Evidence Collection

Collect screenshots, logs, configuration records and test results.

### Stage 6: Result Review

Compare actual observations with the expected results and assign a validation status.

### Stage 7: Documentation

Record findings, limitations, corrective actions and outstanding issues.

## 6. Virtualisation Validation

**Objective:** Confirm that the virtual laboratory infrastructure is functioning correctly.

Validation activities:

- Confirm that the required virtual machines are registered in VMware.
- Verify that virtual machines can start successfully.
- Review allocated CPU, memory and storage.
- Check the configured virtual network adapters.
- Confirm that the OT-LAB environment is isolated.
- Verify that no unintended bridged connection exposes the simulated OT environment to an external network.

Expected evidence:

- VMware virtual machine inventory screenshot.
- Virtual machine configuration screenshots.
- Virtual network configuration screenshots.
- Relevant system information.

Validation result: To be recorded after testing.

## 7. Network Isolation and Connectivity Validation

**Objective:** Verify that laboratory network communication follows the documented security boundaries.

Validation activities:

- Review the configured IT-LAB, SEC-MON, OT-LAB and MGMT-LAB networks.
- Verify IP configuration on each applicable virtual machine.
- Confirm permitted communication between approved systems.
- Check that unintended communication paths do not exist.
- Verify that OT-LAB is not connected through an unrestricted bridged network.
- Confirm Suricata has access to the traffic it is expected to monitor.

Important considerations:

A virtual machine does not automatically receive visibility into all traffic on a VMware virtual network.

Monitoring visibility must be established through an appropriate interface, virtual network configuration, traffic mirroring or another supported capture method.

Expected evidence:

- IP configuration output.
- VMware network settings.
- Connectivity test results.
- Network isolation observations.
- Suricata interface configuration.

Validation result: To be recorded after testing.

## 8. Wazuh Validation

**Objective:** Verify that Wazuh can collect and display security telemetry from configured laboratory endpoints.

### 8.1 Wazuh Server Validation

Validation activities:

- Confirm Wazuh services are running.
- Verify dashboard availability.
- Review server health.
- Check that the expected components are operational.

Expected evidence:

- Wazuh dashboard screenshot.
- Relevant service status output.
- Server health information.

### 8.2 Wazuh Agent Validation

Validation activities:

- Confirm the Windows agent is installed and connected, if deployed.
- Confirm the Ubuntu agent is installed and connected, if deployed.
- Review agent status.
- Verify that supported endpoint events are being collected.

Expected evidence:

- Agent inventory screenshot.
- Agent connection status.
- Relevant endpoint event records.

### 8.3 Security Event Validation

Validation activities:

- Generate a controlled authentication event.
- Review the collected event.
- Perform an authorised file integrity monitoring test, if configured.
- Examine the corresponding Wazuh alert or event record.

Expected evidence:

- Authentication event.
- File integrity event, if applicable.
- Relevant alert details.
- Investigation notes.

Validation result: To be recorded after testing.

## 9. Suricata Validation

**Objective:** Verify that Suricata can monitor accessible laboratory traffic and generate alerts for configured detection rules.

Validation activities:

- Confirm Suricata is installed.
- Verify that the service or process is running.
- Review the configured monitoring interface.
- Validate the Suricata configuration.
- Confirm that the intended rules are loaded.
- Generate authorised test traffic.
- Review alert output.
- Verify EVE JSON logging, if configured.

Expected evidence:

- Suricata service status.
- Configuration validation output.
- Loaded rule information.
- Alert records.
- EVE JSON log entries.

Important:

A running Suricata service does not prove that it can see the intended network traffic. Traffic visibility must be independently verified.

Validation result: To be recorded after testing.

## 10. Wireshark Validation

**Objective:** Confirm that Wireshark can capture and analyse authorised laboratory network traffic.

Validation activities:

- Identify the correct capture interface.
- Start an authorised packet capture.
- Generate permitted ICMP traffic.
- Review DNS or TCP traffic where available.
- Apply relevant display filters.
- Save a representative packet capture.
- Verify that the capture contains the expected traffic.

Example display filters:

| Protocol or Activity | Display Filter |
|---|---|
| ICMP | `icmp` |
| DNS | `dns` |
| TCP | `tcp` |
| HTTP | `http` |
| TLS | `tls` |
| TCP SYN | `tcp.flags.syn == 1` |

Expected evidence:

- Capture interface screenshot.
- Packet capture screenshot.
- Relevant packet details.
- Sanitised PCAP file, where appropriate.

Validation result: To be recorded after testing.

## 11. OpenPLC Validation

**Objective:** Verify that OpenPLC can execute the intended educational industrial control simulation.

Validation activities:

- Confirm OpenPLC runtime availability.
- Review the loaded simulation program.
- Verify the configured process variables.
- Change an authorised simulated input.
- Observe the controller response.
- Record relevant output state changes.
- Confirm that the simulated process behaves according to the configured logic.

Expected evidence:

- OpenPLC runtime screenshot.
- Program configuration.
- Process variable information.
- Input and output observations.
- Simulation notes.

Safety limitation:

OpenPLC is used only as an educational simulator. Its simulated logic and emergency-stop state representation are not substitutes for certified industrial safety systems.

Validation result: To be recorded after testing.

## 12. Validation Test Register

The following register defines the planned validation tests.

| Test ID | Component | Validation Activity | Expected Result |
|---|---|---|---|
| VAL-01 | VMware | Verify VM availability | Required VMs start successfully |
| VAL-02 | VMware | Review virtual network settings | Network configuration matches documented design |
| VAL-03 | Network | Verify permitted connectivity | Approved communication works |
| VAL-04 | Network | Review OT isolation | No unintended external exposure |
| VAL-05 | Wazuh | Verify server availability | Required services are operational |
| VAL-06 | Wazuh | Verify agent connectivity | Configured agents appear connected |
| VAL-07 | Wazuh | Generate endpoint event | Expected event is collected |
| VAL-08 | Wazuh | Test file integrity monitoring | Configured file change is detected |
| VAL-09 | Suricata | Verify service and configuration | Service and configuration are valid |
| VAL-10 | Suricata | Generate matching test traffic | Expected detection alert is generated |
| VAL-11 | Wireshark | Capture laboratory traffic | Expected packets are visible |
| VAL-12 | OpenPLC | Verify runtime | Runtime is available |
| VAL-13 | OpenPLC | Test simulated process input | Expected simulated output is observed |
| VAL-14 | Monitoring | Review traffic visibility | Monitoring coverage is documented |
| VAL-15 | Evidence | Review collected evidence | Evidence is organised and traceable |

These are planned tests. Their status must be updated only after the corresponding activity has been performed.

## 13. Validation Status Classification

Use the following status values.

| Status | Definition |
|---|---|
| Pass | Expected result achieved and supported by evidence |
| Fail | Expected result not achieved |
| In Progress | Validation activity has started but is incomplete |
| Not Tested | Validation activity has not been performed |
| Not Applicable | Validation activity is not relevant to the deployed configuration |

A test must not be marked as Pass without supporting evidence.

## 14. Evidence Collection Methodology

Evidence must be collected from actual laboratory activities.

Acceptable evidence includes:

- Screenshots of security dashboards.
- Endpoint event records.
- Wazuh agent status.
- Suricata alerts.
- EVE JSON records.
- Wireshark packet captures.
- OpenPLC runtime screenshots.
- Virtual machine configuration screenshots.
- Network configuration records.
- Validation test results.

### Evidence Naming Convention

Use the following naming format:

`[TEST-ID]_[COMPONENT]_[DESCRIPTION]_[VERSION].[EXTENSION]`

Examples:

```text
VAL-06_WAZUH_AGENT-STATUS_v1.png
VAL-07_WAZUH_AUTHENTICATION-EVENT_v1.png
VAL-10_SURICATA_ICMP-ALERT_v1.json
VAL-11_WIRESHARK_ICMP-CAPTURE_v1.pcapng
VAL-13_OPENPLC_PROCESS-OUTPUT_v1.png
```

The examples represent suggested filenames, not evidence that these tests have already been completed.

## 15. Evidence Directory Structure

Suggested evidence directory:

```text
05-Security-Lab/
└── evidence/
    ├── virtualization/
    │   ├── vm-inventory/
    │   └── network-configuration/
    ├── wazuh/
    │   ├── server-status/
    │   ├── agent-status/
    │   └── security-events/
    ├── suricata/
    │   ├── configuration/
    │   ├── alerts/
    │   └── eve-json/
    ├── wireshark/
    │   ├── screenshots/
    │   └── packet-captures/
    ├── openplc/
    │   ├── runtime/
    │   └── process-simulation/
    └── validation/
        ├── test-results/
        └── investigation-notes/
```

Do not upload sensitive information, credentials, private keys, authentication tokens or unredacted data to the public repository.

Review packet captures before publishing them.

## 16. Validation Results Template

Use this template when documenting each completed test.

### Test Record

| Field | Details |
|---|---|
| Test ID | To be recorded |
| Test Name | To be recorded |
| Component | To be recorded |
| Test Objective | To be recorded |
| Test Environment | To be recorded |
| Test Procedure | To be recorded |
| Expected Result | To be recorded |
| Actual Result | To be recorded |
| Validation Status | Not Tested |
| Evidence Reference | To be recorded |
| Issues Identified | To be recorded |
| Corrective Action | To be recorded |
| Tested By | Durvank Shashank Mhatre |

### Test Conclusion

Record:

- Whether the expected behaviour was observed.
- Whether the collected evidence supports the result.
- Any configuration or monitoring limitations.
- Any corrective actions required.
- Whether retesting is necessary.

## 17. Issues and Corrective Action Register

| Issue ID | Description | Affected Component | Severity | Corrective Action | Status |
|---|---|---|---|---|---|
| ISSUE-001 | To be recorded | To be recorded | To be assessed | To be recorded | Open |
| ISSUE-002 | To be recorded | To be recorded | To be assessed | To be recorded | Open |
| ISSUE-003 | To be recorded | To be recorded | To be assessed | To be recorded | Open |

Only add actual issues discovered during laboratory validation.

Do not populate this register with invented failures.

## 18. Evidence Integrity and Reporting Requirements

To maintain the credibility of this portfolio project:

1. Use genuine screenshots and logs.
2. Do not fabricate security alerts.
3. Do not modify evidence to misrepresent test outcomes.
4. Preserve original evidence where practical.
5. Record the source of each evidence item.
6. Redact sensitive information before publication.
7. Maintain consistent test identifiers.
8. Document unsuccessful tests.
9. Distinguish simulated results from real-world production evidence.
10. Update validation status when new evidence becomes available.

Where appropriate, calculate SHA-256 hashes of evidence files to support integrity verification.

## 19. Limitations

The laboratory is a virtual educational environment.

Validation results cannot establish the security or operational readiness of a real steel manufacturing facility.

The environment does not reproduce every production condition, including:

- Industrial-scale network traffic.
- Real PLC and SCADA deployments.
- Safety instrumented systems.
- Production control processes.
- Enterprise-wide security operations.
- Real-world operational availability requirements.

The absence of an alert does not necessarily prove that an environment is secure. It may indicate missing telemetry, insufficient monitoring visibility or an unavailable detection rule.

## 20. Conclusion

This document establishes the validation and evidence management approach for the Industrial Cybersecurity Security Lab.

It provides a structured method for verifying virtual infrastructure, endpoint monitoring, network intrusion detection, packet analysis and industrial control simulation.

The resulting evidence will support the technical credibility of the project and provide a foundation for subsequent threat detection, incident response and final reporting activities.

Only tests that have actually been completed and supported by evidence should be presented as validated.

---

## 21. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Suricata Documentation — https://docs.suricata.io/
3. Wireshark Documentation — https://www.wireshark.org/docs/
4. OpenPLC Project — https://openplcproject.com/
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
6. NIST Cybersecurity Framework — https://www.nist.gov/cyberframework

---

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
