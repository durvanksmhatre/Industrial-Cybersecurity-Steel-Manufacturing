# Suricata Network Detection Rules and Engineering

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Suricata Detection Rules and Engineering |
| Document ID | DET-DOC-05 |
| Author | Durvank Shashank Mhatre |
| Technology | Suricata IDS |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the proposed network intrusion detection rule engineering approach for the Industrial Cybersecurity for Steel Manufacturing project.

It describes how Suricata can inspect accessible network traffic and identify communication patterns matching configured detection rules.

The document covers:

- Suricata detection architecture.
- Rule syntax and identification.
- Custom network detection rules.
- Protocol-based monitoring.
- IT/OT network security monitoring.
- Rule testing and validation.
- False-positive management.
- Evidence collection.

All detection activities are restricted to the authorised virtual laboratory.

The rules documented here are educational examples and do not represent confirmed threats or traffic observed in a real industrial network.

## 3. Suricata Detection Architecture

Suricata is an open-source network threat detection engine that supports intrusion detection, intrusion prevention and network security monitoring.

For this project, Suricata will primarily be used in IDS mode.

### 3.1 Detection Workflow

**Network Traffic → Monitoring Interface → Suricata Engine → Detection Rules → Alert Generation → EVE JSON Logs → Investigation**

### 3.2 Key Components

| Component | Responsibility |
|---|---|
| Network Interface | Provides access to traffic being monitored |
| Suricata Engine | Inspects accessible network traffic |
| Rule Engine | Evaluates traffic against configured detection rules |
| Detection Rules | Define traffic patterns and matching conditions |
| EVE JSON | Records structured network security events |
| Fast Log | Provides a simplified alert log |
| Analyst | Reviews and investigates generated alerts |

### 3.3 Monitoring Considerations

Suricata can only inspect traffic visible to its monitoring interface.

A Suricata virtual machine connected to a virtual network does not automatically see all traffic between other virtual machines.

Appropriate traffic visibility may require:

- A dedicated monitoring interface.
- VMware-supported traffic mirroring.
- A suitable virtual network topology.
- An authorised virtual network sensor configuration.

Traffic visibility must be verified before detection results are interpreted.

## 4. Suricata Rule Syntax

Suricata detection rules use a structured format.

### 4.1 General Rule Structure

```text
action protocol source_ip source_port -> destination_ip destination_port (rule_options;)
```

### 4.2 Rule Components

| Component | Description |
|---|---|
| Action | Defines what Suricata does when the rule matches |
| Protocol | Identifies the network protocol |
| Source Address | Defines the traffic source |
| Source Port | Defines the source port |
| Direction | Defines traffic direction |
| Destination Address | Defines the destination |
| Destination Port | Defines the destination port |
| Options | Define matching conditions and alert metadata |

### 4.3 Common Rule Actions

| Action | Purpose |
|---|---|
| alert | Generates an alert |
| drop | Drops matching traffic in supported IPS operation |
| pass | Excludes matching traffic from further inspection |

This project uses `alert` rules for its educational IDS demonstrations.

No inline blocking or disruptive prevention activity is required.

### 4.4 Common Rule Options

| Option | Purpose |
|---|---|
| msg | Defines the alert message |
| sid | Identifies the rule |
| rev | Identifies the rule revision |
| classtype | Assigns a classification |
| content | Matches specified packet content |
| itype | Matches an ICMP message type |
| flags | Matches TCP flag conditions |
| threshold | Controls alert frequency |
| reference | Provides an external reference |

## 5. Custom Rule Identification

The following SID range is reserved for project-specific examples.

| SID Range | Purpose |
|---|---|
| 1000001–1000099 | Basic protocol monitoring |
| 1000100–1000199 | DNS monitoring |
| 1000200–1000299 | TCP and connection monitoring |
| 1000300–1000399 | Network boundary monitoring |
| 1000400–1000499 | Industrial network monitoring |

These are proposed identifiers. Check for conflicts with existing local rules before deployment.

## 6. Custom Detection Rules

### SUR-DET-01: ICMP Echo Request Monitoring

**Related Detection:** DET-09

**Related Risk:** R-12

**Objective:** Identify ICMP echo request traffic within the monitored laboratory network.

**Rule:**

```text
alert icmp any any -> any any (msg:"LAB ICMP Echo Request Observed"; itype:8; sid:1000001; rev:1;)
```

**Detection Logic:**

The rule generates an alert when an ICMP echo request packet is observed.

**Investigation Requirements:**

- Identify the source IP address.
- Identify the destination IP address.
- Review packet timestamps.
- Examine whether the communication is expected.
- Compare the alert with the corresponding Wireshark capture.

**Validation:**

Generate authorised ICMP echo requests between laboratory systems and verify that Suricata can observe the packets and generate the alert.

**Expected Evidence:**

- Suricata alert.
- EVE JSON event.
- Wireshark packet capture.

### SUR-DET-02: DNS Query Monitoring

**Related Detection:** DET-08

**Related Risk:** R-02

**Objective:** Identify DNS query traffic visible to the monitoring sensor.

**Rule:**

```text
alert dns any any -> any any (msg:"LAB DNS Query Observed"; dns.query; sid:1000100; rev:1;)
```

**Detection Logic:**

The rule identifies DNS query transactions containing the `dns.query` sticky buffer.

**Investigation Requirements:**

- Identify the requesting endpoint.
- Review the requested domain.
- Examine the DNS response where available.
- Determine whether the query is expected.
- Correlate the observation with available endpoint information.

**Validation:**

Generate a permitted DNS query from a laboratory endpoint and confirm that Suricata can inspect the relevant traffic.

**Expected Evidence:**

- Suricata DNS alert.
- EVE JSON record.
- Wireshark DNS capture.

### SUR-DET-03: TCP SYN Connection Monitoring

**Related Detection:** DET-05

**Related Risk:** R-12

**Objective:** Identify TCP packets initiating connection attempts.

**Rule:**

```text
alert tcp any any -> any any (msg:"LAB TCP SYN Packet Observed"; flags:S; flow:stateless; sid:1000200; rev:1;)
```

**Detection Logic:**

The rule identifies TCP packets with the SYN flag set.

It is intended for basic network observation rather than determining whether a connection is malicious.

**Investigation Requirements:**

- Identify source and destination systems.
- Review destination ports.
- Examine connection frequency.
- Determine whether the traffic matches expected communication.

**Validation:**

Generate an authorised TCP connection between laboratory systems and confirm packet visibility.

**Expected Evidence:**

- Suricata alert.
- TCP packet details.
- Wireshark capture.

### SUR-DET-04: Unapproved Destination Port Monitoring

**Related Detection:** DET-05

**Related Risk:** R-04

**Objective:** Demonstrate how network traffic involving a selected destination port can be identified.

**Rule:**

```text
alert tcp any any -> any 4444 (msg:"LAB Traffic to Monitored TCP Port 4444"; flags:S; flow:stateless; sid:1000201; rev:1;)
```

**Detection Logic:**

The rule identifies TCP SYN packets directed to destination port 4444.

Port 4444 is used here only as an illustrative laboratory value.

A port number alone does not establish malicious activity.

**Investigation Requirements:**

- Identify the destination endpoint.
- Review the destination port.
- Determine whether the service is expected.
- Compare the traffic with approved communication requirements.

**Validation:**

Generate controlled test traffic to a permitted laboratory service using the selected port.

**Expected Evidence:**

- Suricata alert.
- Relevant packet capture.
- Investigation notes.

### SUR-DET-05: Unexpected IT/OT Boundary Communication

**Related Detection:** DET-09

**Related Risk:** R-04

**Objective:** Demonstrate detection of traffic crossing a defined laboratory security boundary.

**Rule Template:**

```text
alert ip 192.168.110.0/24 any -> 192.168.130.0/24 any (msg:"LAB IT to OT Network Communication Observed"; sid:1000300; rev:1;)
```

**Detection Logic:**

The rule identifies IP traffic from the proposed IT-LAB subnet to the proposed OT-LAB subnet.

The address ranges must be adjusted to match the actual isolated laboratory configuration.

This is a monitoring rule, not proof that the communication is unauthorised.

**Investigation Requirements:**

- Identify the source endpoint.
- Identify the destination endpoint.
- Review the protocol.
- Compare the communication with approved network flows.
- Determine whether the traffic is expected.

**Validation:**

Only if the laboratory network architecture explicitly permits a controlled test path, generate authorised test traffic and verify that the monitoring sensor can observe it.

Do not weaken OT isolation merely to make the rule trigger.

**Expected Evidence:**

- Suricata alert, if the sensor can observe the traffic.
- Network configuration.
- Wireshark packet capture.
- Investigation notes.

### SUR-DET-06: Unexpected OT-to-IT Communication

**Related Detection:** DET-09

**Related Risk:** R-04

**Objective:** Demonstrate monitoring of communication originating from the simulated OT network toward the IT laboratory network.

**Rule Template:**

```text
alert ip 192.168.130.0/24 any -> 192.168.110.0/24 any (msg:"LAB OT to IT Network Communication Observed"; sid:1000301; rev:1;)
```

**Detection Logic:**

The rule identifies traffic matching the defined OT-LAB source and IT-LAB destination networks.

It supports visibility into network boundary communication.

**Investigation Requirements:**

- Identify source and destination systems.
- Review the communication protocol.
- Compare traffic with approved communication flows.
- Determine whether the communication is expected.

**Validation:**

Use only a controlled, authorised test path within the isolated laboratory. If no permitted route exists, validate the rule with representative offline test traffic instead.

**Expected Evidence:**

- Rule configuration.
- Suricata test result.
- Network communication documentation.

### SUR-DET-07: Industrial Network Protocol Visibility

**Related Detection:** DET-09

**Related Risk:** R-04, R-13

**Objective:** Demonstrate how industrial protocol traffic can be identified and reviewed.

**Rule:**

```text
alert tcp any any -> any 502 (msg:"LAB Modbus TCP Traffic Observed"; flow:to_server; sid:1000400; rev:1;)
```

**Detection Logic:**

The rule identifies TCP traffic directed to destination port 502.

Port 502 is commonly associated with Modbus TCP.

This rule identifies traffic using the selected port; it does not independently verify that the payload is valid Modbus protocol traffic.

**Investigation Requirements:**

- Identify source and destination systems.
- Review the destination port.
- Examine protocol information using an appropriate analyser.
- Determine whether the communication is expected.
- Compare it with documented industrial communication requirements.

**Validation:**

Use authorised simulated traffic in the isolated laboratory, where a suitable test environment is available.

Do not send test traffic to real industrial equipment.

**Expected Evidence:**

- Suricata alert.
- Wireshark packet details.
- Simulation or test records.

### SUR-DET-08: Repeated ICMP Alert Observation

**Related Detection:** DET-09

**Related Risk:** R-12

**Objective:** Demonstrate how repeated matching network events can be grouped or frequency-limited.

**Rule:**

```text
alert icmp any any -> any any (msg:"LAB Repeated ICMP Echo Requests Observed"; itype:8; threshold:type both, track by_src, count 10, seconds 60; sid:1000002; rev:1;)
```

**Detection Logic:**

The rule applies a threshold to ICMP echo request traffic.

It is designed to generate alerts when the configured event count is reached within the specified observation window.

Threshold behaviour should be checked against the installed Suricata version and test traffic.

**Investigation Requirements:**

- Identify the source endpoint.
- Review the number of matching packets.
- Examine the observation window.
- Determine whether the traffic is expected.
- Assess whether further investigation is required.

**Validation:**

Generate controlled ICMP test traffic within the isolated laboratory and verify the threshold behaviour.

**Expected Evidence:**

- Suricata alert output.
- Packet capture.
- Rule configuration.

## 7. Detection Rule Summary

| Rule Reference | Detection Scenario | SID |
|---|---|---|
| SUR-DET-01 | ICMP Echo Request Monitoring | 1000001 |
| SUR-DET-02 | DNS Query Monitoring | 1000100 |
| SUR-DET-03 | TCP SYN Connection Monitoring | 1000200 |
| SUR-DET-04 | Monitored Destination Port | 1000201 |
| SUR-DET-05 | IT-to-OT Communication | 1000300 |
| SUR-DET-06 | OT-to-IT Communication | 1000301 |
| SUR-DET-07 | Industrial Protocol Visibility | 1000400 |
| SUR-DET-08 | Repeated ICMP Observation | 1000002 |

These rules are proposed examples and must be tested against the actual Suricata configuration and network visibility.

## 8. Rule Deployment Considerations

Custom Suricata rules are commonly maintained in a local rules file, such as:

```text
/etc/suricata/rules/local.rules
```

The configured rules file must also be referenced in the active Suricata configuration.

Before deployment:

1. Confirm the Suricata version.
2. Review the active configuration file.
3. Confirm the local rules file is included.
4. Check for duplicate SIDs.
5. Validate rule syntax.
6. Review the selected monitoring interface.
7. Confirm the test environment is isolated.
8. Preserve the original configuration.

Example configuration validation:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

The command and configuration path may need adjustment for the actual installation.

## 9. Rule Testing and Validation

### 9.1 Configuration Testing

Run the Suricata configuration test and review the output.

A successful configuration test indicates that the tested configuration can be parsed; it does not prove that every rule produces the intended detection.

### 9.2 Traffic Visibility Testing

Verify that the selected monitoring interface can observe the intended test traffic.

Review:

- Interface selection.
- Packet capture.
- Source and destination addresses.
- Protocol information.
- Suricata logs.

### 9.3 Detection Testing

For each rule:

1. Identify the expected matching traffic.
2. Generate authorised laboratory traffic.
3. Confirm that Suricata receives the traffic.
4. Check the applicable detection rule.
5. Review EVE JSON or alert output.
6. Compare the alert with the packet capture.
7. Record the outcome.

### 9.4 Validation Status

| Status | Description |
|---|---|
| Proposed | Rule documented but not deployed |
| Configured | Rule added to the local ruleset |
| Tested | Rule tested against representative traffic |
| Validated | Expected behaviour confirmed with evidence |
| Retired | Rule no longer required |

## 10. False Positive Management

Network detection rules can generate alerts for legitimate traffic.

Potential causes include:

- Normal network discovery.
- Approved diagnostic traffic.
- Legitimate DNS queries.
- Routine TCP connections.
- Approved industrial communication.
- Scheduled engineering activities.

Recommended practices:

1. Review the full alert context.
2. Identify the source and destination.
3. Examine protocol information.
4. Compare against approved communication flows.
5. Review packet captures where available.
6. Document legitimate recurring traffic.
7. Tune rules only when justified.
8. Retest modified rules.

Avoid treating a protocol, port or network address as malicious without supporting context.

## 11. EVE JSON Logging

Suricata can record structured security events using EVE JSON.

A commonly used output file is:

```text
/var/log/suricata/eve.json
```

Relevant event types may include:

- Alert.
- DNS.
- HTTP.
- TLS.
- Flow.
- Anomaly.

Available event types depend on the configured logging outputs and traffic visibility.

EVE JSON records can support:

- Alert investigation.
- Network event analysis.
- Event correlation.
- Evidence collection.
- Potential integration with other monitoring platforms.

## 12. Wazuh Integration Considerations

Suricata alert information may be collected by Wazuh through an appropriately configured log collection integration.

A possible workflow is:

**Network Traffic → Suricata → EVE JSON → Wazuh Log Collection → Alert Analysis → Investigation**

Integration requires:

- Correct Suricata log configuration.
- Correct Wazuh log collection settings.
- Suitable JSON decoding.
- Appropriate detection rules.
- Validation using actual generated events.

Do not assume Suricata alerts automatically appear in Wazuh without configuring and verifying the integration.

## 13. Evidence Management

Suggested directory structure:

```text
06-Threat-Detection/
└── evidence/
    └── suricata/
        ├── SUR-DET-01/
        ├── SUR-DET-02/
        ├── SUR-DET-03/
        ├── SUR-DET-04/
        ├── SUR-DET-05/
        ├── SUR-DET-06/
        ├── SUR-DET-07/
        └── SUR-DET-08/
```

Evidence may include:

- Custom rule files.
- Configuration test output.
- Suricata alerts.
- EVE JSON records.
- Wireshark packet captures.
- Network interface information.
- Validation reports.

Review packet captures and log files before making them public. Remove sensitive data and credentials.

## 14. Limitations

- The rules are educational examples.
- Rule behaviour depends on Suricata version and configuration.
- Network visibility depends on sensor placement.
- Port-based rules do not prove application protocol identity.
- Alert generation does not establish malicious intent.
- Simulated industrial traffic does not reproduce every production condition.
- No production industrial network is monitored or tested.
- Detection effectiveness must be demonstrated through actual validation evidence.

## 15. Conclusion

This document establishes the proposed Suricata detection engineering approach for the Industrial Cybersecurity for Steel Manufacturing project.

It demonstrates network-based detection concepts involving ICMP, DNS, TCP, communication boundaries and industrial protocol visibility.

The documented rules provide a foundation for practical network intrusion detection, traffic analysis, alert investigation and integration with Wazuh.

Only rules that have been deployed, tested and supported by genuine evidence should be described as operational.

---

## 16. References

1. Suricata Documentation — https://docs.suricata.io/
2. Suricata Rule Management — https://docs.suricata.io/en/latest/rules/
3. Suricata Rule Options — https://docs.suricata.io/en/latest/rules/intro.html
4. Suricata Configuration — https://docs.suricata.io/en/latest/configuration/suricata-yaml.html
5. Suricata EVE JSON — https://docs.suricata.io/en/latest/output/eve/index.html
6. Wireshark Documentation — https://www.wireshark.org/docs/
7. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final

---

## 17. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
