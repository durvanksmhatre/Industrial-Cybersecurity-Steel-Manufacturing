# Detection Validation and Testing

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Detection Validation and Testing |
| Document ID | DET-DOC-08 |
| Author | Durvank Shashank Mhatre |
| Environment | Isolated Virtual Security Laboratory |
| Monitoring Tools | Wazuh, Suricata, Wireshark, OpenPLC |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document establishes the proposed detection validation and testing methodology for the Industrial Cybersecurity for Steel Manufacturing project.

The purpose is to verify that documented detection rules and monitoring use cases behave as expected when presented with authorised test events and simulated network traffic.

The objectives are to:

- Validate Wazuh detection rules.
- Validate Suricata network detection rules.
- Verify log collection and event processing.
- Test alert generation.
- Evaluate detection accuracy.
- Identify false positives and detection gaps.
- Record test results and supporting evidence.
- Establish a repeatable detection validation process.

All testing must take place within the isolated virtual laboratory or another explicitly authorised test environment.

No testing is to be performed against real production networks, industrial equipment or third-party systems.

## 3. Detection Validation Principles

Detection validation should establish whether a detection use case works as intended.

The following principles apply:

1. Test only authorised systems.
2. Use controlled and repeatable test scenarios.
3. Verify telemetry collection before evaluating detection rules.
4. Confirm rule syntax and configuration.
5. Record expected and actual results.
6. Preserve supporting evidence.
7. Document false positives and missed detections.
8. Do not claim successful validation without evidence.
9. Avoid disruptive tests against OT equipment.
10. Revalidate rules after relevant configuration changes.

A rule that passes a syntax check has not necessarily passed functional detection testing.

## 4. Detection Validation Workflow

The proposed workflow is:

**Detection Requirement → Test Scenario → Test Preparation → Telemetry Verification → Rule Validation → Test Execution → Alert Review → Evidence Collection → Result Classification**

### 4.1 Validation Stages

| Stage | Activity | Expected Outcome |
|---|---|---|
| 1. Requirement Review | Identify the detection objective | Clear detection requirement |
| 2. Test Design | Define the test scenario | Documented test procedure |
| 3. Environment Preparation | Confirm the isolated test environment | Safe test conditions |
| 4. Telemetry Verification | Confirm required events or packets are visible | Data available for detection |
| 5. Rule Validation | Check detection rule configuration and syntax | Valid configuration |
| 6. Test Execution | Generate authorised test activity | Representative test event |
| 7. Alert Verification | Review generated alerts | Expected detection behaviour |
| 8. Evidence Collection | Preserve test output | Traceable evidence |
| 9. Result Assessment | Compare expected and actual outcomes | Documented test result |

## 5. Testing Environment

The proposed testing environment consists of the following components.

| Component | Purpose |
|---|---|
| VMware Workstation Pro | Virtual laboratory infrastructure |
| Windows VM | Windows endpoint event generation |
| Ubuntu VM | Linux authentication and system event generation |
| Wazuh Server | Endpoint security monitoring and alert analysis |
| Wazuh Agents | Endpoint telemetry collection |
| Suricata Sensor | Network intrusion detection |
| Wireshark | Packet-level analysis |
| OpenPLC | Simulated industrial control environment |
| Analysis Workstation | Test management and evidence review |

The actual deployment may use fewer virtual machines if multiple services are hosted on the same system.

### 5.1 Network Isolation Requirements

- Use host-only or otherwise isolated virtual networks for laboratory activities.
- Do not bridge the simulated OT environment to a production network.
- Do not expose OpenPLC or simulated industrial services to the public Internet.
- Restrict access between laboratory network segments.
- Use NAT only when required for controlled software updates.
- Verify that Suricata can actually observe the traffic being tested.
- Do not weaken network isolation merely to generate a detection alert.

## 6. Wazuh Detection Validation

Wazuh validation should cover endpoint telemetry, rule processing and alert generation.

### 6.1 Wazuh Configuration Validation

Before testing custom rules:

1. Confirm that the Wazuh server is operational.
2. Confirm that the relevant agent is connected.
3. Confirm that required log sources are configured.
4. Check the custom rules file.
5. Check rule identifiers for conflicts.
6. Validate the configuration.
7. Review the Wazuh alert output.

Example rule validation command:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

This checks the analysis configuration. It does not prove that every rule will match the intended event.

### 6.2 Wazuh Log Testing

Wazuh provides a log testing utility that can help evaluate how events are decoded and matched against rules.

Example:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Enter a representative event in the interactive test interface and review the decoder and rule matching output.

Use representative test events rather than fabricated production logs.

### 6.3 Wazuh Test Scenarios

| Test ID | Detection Scenario | Expected Result |
|---|---|---|
| WAZ-VAL-01 | Windows failed authentication | Relevant authentication event is collected and matched |
| WAZ-VAL-02 | Linux SSH authentication failure | Relevant authentication event is collected and matched |
| WAZ-VAL-03 | Monitored file modification | FIM records the change |
| WAZ-VAL-04 | Agent availability monitoring | Agent status change is observable where configured |
| WAZ-VAL-05 | Account creation event | Relevant identity event is collected |
| WAZ-VAL-06 | Privileged activity | Relevant administrative event is available for investigation |

The actual event fields, decoders and rule conditions must be checked against the installed Wazuh version and the event records generated by the laboratory systems.

## 7. Suricata Detection Validation

Suricata validation should confirm that the sensor receives the intended traffic and that configured rules generate the expected alerts.

### 7.1 Configuration Validation

Example command:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

This tests the selected configuration file.

The configuration path may differ depending on the installation.

### 7.2 Rule Validation

Before testing:

1. Confirm that the local rules file is included.
2. Check for duplicate rule SIDs.
3. Review rule syntax.
4. Confirm required variables and address ranges.
5. Confirm the monitoring interface.
6. Check that the relevant traffic is visible.
7. Review Suricata alert output.

### 7.3 Offline PCAP Testing

Suricata can analyse an authorised packet capture file.

Example:

```bash
sudo suricata -r sample.pcap -c /etc/suricata/suricata.yaml
```

The capture must be suitable for the rules being tested.

Offline testing is useful when the virtual network does not provide the visibility required for a live test.

### 7.4 Suricata Test Scenarios

| Test ID | Detection Scenario | Expected Result |
|---|---|---|
| SUR-VAL-01 | ICMP echo request | Matching ICMP rule generates an alert |
| SUR-VAL-02 | DNS query | DNS detection rule matches visible DNS traffic |
| SUR-VAL-03 | TCP SYN packet | TCP SYN rule generates an alert |
| SUR-VAL-04 | Traffic to monitored TCP port | Destination-port rule matches the test traffic |
| SUR-VAL-05 | IT-to-OT network traffic | Boundary rule matches visible traffic |
| SUR-VAL-06 | OT-to-IT network traffic | Reverse boundary rule matches visible traffic |
| SUR-VAL-07 | Simulated Modbus TCP traffic | Port-based monitoring rule matches relevant traffic |
| SUR-VAL-08 | Repeated ICMP requests | Threshold behaviour matches the configured rule |

These are proposed tests. Their results must be established through actual execution.

## 8. Integrated Detection Validation

The project should also demonstrate how different monitoring sources can support the same investigation.

### 8.1 Wazuh and Suricata Correlation

**Scenario:** A laboratory endpoint generates network activity while endpoint telemetry is available from Wazuh.

Proposed validation workflow:

1. Generate authorised network activity.
2. Confirm that Suricata can observe the traffic.
3. Review the corresponding Suricata event.
4. Confirm that Wazuh receives the configured endpoint telemetry.
5. Compare timestamps and system identifiers.
6. Examine whether both sources provide useful investigation context.
7. Document the correlation findings.

This demonstrates investigative correlation. It does not imply that Wazuh automatically correlates all Suricata and endpoint events.

### 8.2 Evidence Requirements

| Evidence | Purpose |
|---|---|
| Wazuh Alert | Demonstrates endpoint detection output |
| Suricata Alert | Demonstrates network detection output |
| EVE JSON | Provides structured network event information |
| Wireshark Capture | Supports packet-level verification |
| Endpoint Log | Supports source event verification |
| Configuration Output | Demonstrates configuration validation |
| Test Record | Documents expected and actual results |

## 9. Detection Validation Test Register

The following register consolidates the proposed tests.

| Test ID | Tool | Test Objective | Expected Result |
|---|---|---|---|
| VAL-DET-01 | Wazuh | Validate Windows authentication detection | Relevant event is collected and matched |
| VAL-DET-02 | Wazuh | Validate Linux authentication detection | Relevant event is collected and matched |
| VAL-DET-03 | Wazuh | Validate file integrity monitoring | File modification is recorded |
| VAL-DET-04 | Wazuh | Validate account creation monitoring | Identity event is recorded |
| VAL-DET-05 | Wazuh | Validate privileged activity monitoring | Relevant administrative event is available |
| VAL-DET-06 | Wazuh | Validate agent availability monitoring | Configured availability event is observable |
| VAL-DET-07 | Suricata | Validate ICMP monitoring | ICMP alert is generated |
| VAL-DET-08 | Suricata | Validate DNS monitoring | DNS alert is generated |
| VAL-DET-09 | Suricata | Validate TCP SYN monitoring | TCP alert is generated |
| VAL-DET-10 | Suricata | Validate destination-port monitoring | Matching traffic is identified |
| VAL-DET-11 | Suricata | Validate IT/OT boundary monitoring | Matching boundary traffic is identified |
| VAL-DET-12 | Suricata | Validate industrial protocol visibility | Matching simulated traffic is identified |
| VAL-DET-13 | Wireshark | Verify packet-level evidence | Relevant packets are visible |
| VAL-DET-14 | Wazuh / Suricata | Verify event correlation | Supporting events can be compared |
| VAL-DET-15 | Wazuh / Suricata | Verify monitoring health | Relevant monitoring status is observable |

The register is a test plan, not a record of completed tests.

## 10. Test Result Classification

Each test must be assigned a result.

| Result | Meaning |
|---|---|
| Not Started | Test has not been attempted |
| In Progress | Test execution is underway |
| Passed | Expected result was observed and supported by evidence |
| Failed | Expected result was not observed or the test exposed a defect |
| Blocked | Test could not be performed because of a dependency or limitation |
| Not Applicable | Test does not apply to the actual laboratory configuration |

A test should only be marked Passed after the expected behaviour has been verified.

For example, a Suricata rule should not be marked as failed merely because no alert was generated when the monitoring sensor never received the test traffic.

In such a case, investigate the traffic visibility issue first and classify the test appropriately.

## 11. False Positive and False Negative Assessment

### 11.1 False Positive

A false positive occurs when a detection generates an alert for activity that is not actually suspicious under the investigation context.

Potential examples:

- Legitimate administrator activity.
- Approved network communication.
- Routine DNS queries.
- Expected ICMP traffic.
- Approved file modifications.

### 11.2 False Negative

A false negative occurs when relevant suspicious activity is not detected by the configured monitoring process.

Potential causes:

- Missing log sources.
- Incorrect rule conditions.
- Unavailable telemetry.
- Incorrect sensor placement.
- Unsupported event formats.
- Incomplete network visibility.
- Detection thresholds that are too restrictive.

### 11.3 Improvement Process

1. Review the test evidence.
2. Identify the source of the detection issue.
3. Examine rule conditions.
4. Review event decoding and telemetry.
5. Make a controlled configuration change.
6. Repeat the test.
7. Record the new result.
8. Document the change and its impact.

Detection tuning must not simply suppress alerts to improve reported performance.

## 12. Detection Coverage Assessment

Detection coverage should be assessed by examining the relationship between:

- Identified risks.
- Required telemetry.
- Available log sources.
- Detection use cases.
- Configured detection rules.
- Validation evidence.

A detection use case is not fully validated merely because a corresponding rule exists.

The monitoring source, event availability, rule behaviour and investigation requirements must also be considered.

## 13. Evidence Management

Suggested directory structure:

```text
06-Threat-Detection/
└── evidence/
    └── validation/
        ├── wazuh/
        │   ├── VAL-DET-01/
        │   ├── VAL-DET-02/
        │   ├── VAL-DET-03/
        │   └── ...
        ├── suricata/
        │   ├── VAL-DET-07/
        │   ├── VAL-DET-08/
        │   ├── VAL-DET-09/
        │   └── ...
        ├── wireshark/
        ├── integration/
        └── test-reports/
```

### 13.1 Evidence Naming Convention

Use a consistent naming convention:

```text
[TEST-ID]_[EVIDENCE-TYPE]_[DESCRIPTION].[EXTENSION]
```

Examples:

```text
VAL-DET-01_WAZUH_Windows-Failed-Login.png
VAL-DET-03_WAZUH_File-Integrity-Alert.json
VAL-DET-07_SURICATA_ICMP-Alert.json
VAL-DET-13_WIRESHARK_ICMP-Capture.pcapng
```

These are example filenames, not evidence that the tests have already been completed.

### 13.2 Evidence Integrity

For exported evidence files, SHA-256 can be used to record file integrity.

Example:

```bash
sha256sum evidence-file.json
```

Record the resulting hash in the relevant test report.

Do not publish credentials, tokens, private addresses where sensitive, personal information or confidential operational data.

## 14. Detection Test Record Template

Complete the following record for each test.

### Test Information

| Field | Details |
|---|---|
| Test ID | VAL-DET-XX |
| Detection ID | DET-XX |
| Test Name | |
| Tool | |
| Related Risk | |
| Affected Asset | |
| Test Environment | |
| Test Date | |
| Tester | Durvank Shashank Mhatre |
| Test Status | Not Started / In Progress / Passed / Failed / Blocked / Not Applicable |

### Test Procedure

**1. Objective**

Describe what the test is intended to verify.

**2. Preconditions**

Record the required systems, configurations and telemetry sources.

**3. Test Steps**

Document the exact authorised test procedure.

**4. Expected Result**

Describe the expected event or alert.

**5. Actual Result**

Record what happened during execution.

**6. Evidence**

List screenshots, event records, packet captures and configuration outputs.

**7. Result**

Select the appropriate validation status.

**8. Issues Identified**

Document any errors, detection gaps or unexpected behaviour.

**9. Corrective Actions**

Describe proposed changes and responsible functions.

**10. Retest Result**

Record the result of any subsequent test.

## 15. Detection Validation Metrics

The following metrics may be used when sufficient test data is available.

| Metric | Description |
|---|---|
| Test Pass Rate | Percentage of applicable tests that passed |
| Detection Coverage | Proportion of required detection scenarios with implemented and validated monitoring |
| False Positive Rate | Proportion of evaluated alerts classified as false positives |
| False Negative Findings | Number of known test scenarios missed by the detection process |
| Telemetry Availability | Availability of required event sources |
| Rule Validation Status | Current state of each detection rule |
| Evidence Completeness | Proportion of tests with sufficient supporting evidence |

Metrics must be calculated from actual recorded results.

A high test pass rate alone does not prove that the monitoring system detects every relevant threat.

## 16. Safety and Operational Requirements

All validation must remain within the approved laboratory environment.

The following restrictions apply:

- No production network testing.
- No unauthorised vulnerability scanning.
- No interaction with real PLCs or controllers.
- No disruption of real manufacturing processes.
- No unauthorised firewall or network changes.
- No destructive malware testing.
- No public exposure of simulated industrial services.
- No testing that could affect real personnel, equipment or operations.

OpenPLC is used only as a simulation platform and is not a substitute for certified industrial control or safety equipment.

## 17. Limitations

- The tests are proposed until executed.
- Actual results depend on the installed tools and configuration.
- Detection behaviour can vary by software version.
- Network monitoring depends on traffic visibility.
- Some industrial devices may not provide the required telemetry.
- Offline packet testing does not prove live network visibility.
- Configuration validation does not prove detection effectiveness.
- Detection coverage cannot be established from documentation alone.

## 18. Conclusion

This document establishes the proposed validation and testing methodology for the project's Wazuh and Suricata detection capabilities.

It defines a structured process for validating detection requirements, checking telemetry, testing rules, reviewing alerts, assessing detection gaps and preserving supporting evidence.

The framework ensures that detection engineering is supported by measurable testing rather than documentation alone.

Only detection capabilities that have been genuinely configured, tested and supported by evidence should be reported as validated.

---

## 19. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Wazuh Log Testing — https://documentation.wazuh.com/current/user-manual/ruleset/testing.html
3. Suricata Documentation — https://docs.suricata.io/
4. Suricata Rule Management — https://docs.suricata.io/en/latest/rules/
5. Wireshark Documentation — https://www.wireshark.org/docs/
6. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
7. NIST Cybersecurity Framework — https://www.nist.gov/cyberframework

---

## 20. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
