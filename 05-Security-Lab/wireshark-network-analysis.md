# Wireshark Network Analysis

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Wireshark Network Analysis |
| Document ID | LAB-DOC-07 |
| Author | Durvank Shashank Mhatre |
| Platform | VMware Workstation Pro |
| Security Tool | Wireshark |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document describes the use of Wireshark for network packet capture, protocol inspection and security traffic analysis within the Industrial Cybersecurity Security Lab.

Wireshark is a network protocol analyser that allows analysts to inspect packet-level communications and understand how systems communicate over a network.

Within this project, Wireshark will be used to examine authorised laboratory traffic and investigate selected network behaviours.

The objective is to develop practical network analysis skills and understand how packet-level observations can support cybersecurity monitoring and incident investigation.

## 3. Wireshark Overview

Wireshark provides capabilities including:

- Live packet capture.
- Offline packet analysis.
- Protocol identification.
- Network conversation analysis.
- Packet filtering.
- Stream inspection.
- Traffic troubleshooting.
- Investigation of suspicious communications.

Wireshark complements Suricata and Wazuh.

| Tool | Primary Function |
|---|---|
| Wazuh | Endpoint security monitoring and event analysis |
| Suricata | Network intrusion detection |
| Wireshark | Manual packet-level traffic analysis |

## 4. Analysis Objectives

The primary objectives are:

1. Identify active laboratory network interfaces.
2. Capture authorised virtual network traffic.
3. Identify communicating systems.
4. Understand common network protocols.
5. Analyse DNS, ICMP, TCP and HTTP traffic where present.
6. Examine connection behaviour.
7. Identify unusual or unexpected network activity.
8. Investigate Suricata alerts using packet-level evidence where available.
9. Document observations and findings.
10. Preserve relevant packet capture evidence safely.

## 5. Laboratory Environment

| Component | Description |
|---|---|
| Virtualisation | VMware Workstation Pro |
| Analysis Tool | Wireshark |
| Operating Environment | Windows or Ubuntu |
| Traffic Sources | Authorised laboratory virtual machines |
| Network | Isolated IT-LAB, SEC-MON or OT-LAB |
| IDS Integration | Suricata |
| SIEM Integration | Wazuh, where configured |

The actual operating system, Wireshark version and selected network interface must be recorded after verification.

## 6. Network Packet Capture

Packet capture involves collecting network packets from an available network interface for later inspection.

### 6.1 Capture Preparation

Before starting a capture:

- Identify the correct network interface.
- Confirm that the intended laboratory traffic is visible.
- Verify that the capture is authorised.
- Avoid capturing unrelated personal or external network traffic.
- Determine the purpose of the capture.
- Record relevant test conditions.

### 6.2 Capture Interfaces

Potential interfaces include:

- VMware virtual network adapters.
- Host-only network interfaces.
- Dedicated monitoring interfaces.
- Loopback interfaces for local testing, where appropriate.

The selected interface must correspond to the traffic being investigated.

A capture on the wrong interface may produce no relevant packets even when communication is occurring elsewhere.

## 7. Network Protocol Analysis

The laboratory will explore selected network protocols.

### 7.1 Internet Control Message Protocol (ICMP)

ICMP is commonly used for network diagnostics and error reporting.

Potential analysis activities:

- Identify ICMP packets.
- Examine echo requests and replies.
- Review source and destination addresses.
- Observe request and response relationships.

### 7.2 Domain Name System (DNS)

DNS supports the resolution of domain names into network addresses.

Potential analysis activities:

- Identify DNS queries and responses.
- Examine queried domain names.
- Review response codes.
- Identify unexpected DNS activity.

Only inspect DNS traffic generated within the authorised laboratory.

### 7.3 Transmission Control Protocol (TCP)

TCP provides reliable, connection-oriented communication.

Potential analysis activities:

- Identify TCP connection establishment.
- Examine SYN, SYN-ACK and ACK packets.
- Review connection termination.
- Inspect retransmissions and connection resets.
- Understand source and destination ports.

### 7.4 Hypertext Transfer Protocol (HTTP)

HTTP is an application-layer protocol used for web communication.

Potential analysis activities:

- Identify HTTP requests and responses.
- Examine request methods.
- Review response codes.
- Inspect visible metadata in authorised test traffic.

Do not assume encrypted HTTPS application content can be read directly from an ordinary packet capture.

### 7.5 Secure Communication Protocols

Where TLS traffic is present, Wireshark may expose certain connection and handshake metadata.

Encrypted application content is generally not readable without appropriate authorised decryption material and configuration.

Never attempt to access private communications or credentials belonging to other users.

## 8. Wireshark Display Filters

Display filters help narrow down captured packets during analysis.

| Filter | Purpose |
|---|---|
| `icmp` | Display ICMP traffic |
| `dns` | Display DNS traffic |
| `tcp` | Display TCP traffic |
| `udp` | Display UDP traffic |
| `http` | Display HTTP traffic where dissected |
| `tls` | Display TLS protocol traffic |
| `arp` | Display ARP traffic |
| `ip.addr == 192.168.110.10` | Display packets involving a selected IP |
| `tcp.flags.syn == 1` | Display packets with the SYN flag set |
| `tcp.flags.reset == 1` | Display TCP reset packets |
| `dns.flags.response == 0` | Display DNS queries |

These are display filters, not capture filters.

Use actual laboratory IP addresses when conducting investigations.

## 9. Network Analysis Use Cases

| Use Case ID | Scenario | Analysis Objective |
|---|---|---|
| WS-01 | ICMP communication | Examine echo requests and replies |
| WS-02 | DNS resolution | Inspect DNS queries and responses |
| WS-03 | TCP connection establishment | Examine TCP handshake behaviour |
| WS-04 | HTTP communication | Inspect authorised HTTP metadata |
| WS-05 | TCP connection termination | Review connection closure |
| WS-06 | Unexpected network communication | Identify unusual endpoints or ports |
| WS-07 | Suricata alert investigation | Review related packets where available |
| WS-08 | Network segmentation validation | Examine authorised communication between laboratory segments |

These are planned exercises. Their results must be recorded only after the corresponding traffic has been captured and analysed.

## 10. Packet Analysis Methodology

The proposed analysis methodology follows these stages:

### Stage 1 — Define the Objective

Identify the reason for conducting the analysis.

Examples:

- Investigate an IDS alert.
- Verify expected network communication.
- Examine an authentication-related network event.
- Investigate unexpected traffic.

### Stage 2 — Identify the Interface

Select the interface connected to the intended laboratory traffic.

### Stage 3 — Capture Traffic

Start a capture and generate the authorised test activity.

### Stage 4 — Apply Display Filters

Use relevant display filters to isolate packets of interest.

### Stage 5 — Inspect Packet Details

Review:

- Source address.
- Destination address.
- Source port.
- Destination port.
- Protocol.
- Packet flags.
- Packet timestamps.
- Relevant protocol fields.

### Stage 6 — Interpret Findings

Determine whether the observed communication is:

- Expected.
- Unexpected.
- Suspicious.
- Inconclusive.

Do not classify traffic as malicious based on a single packet without sufficient context.

### Stage 7 — Preserve Evidence

Save relevant packet captures and document the investigation findings.

## 11. Suricata and Wireshark Investigation Workflow

Wireshark can support the investigation of Suricata alerts.

```text
Authorised Laboratory Traffic
             |
             v
       Suricata Sensor
             |
             v
        IDS Alert
             |
             v
      Alert Investigation
             |
             v
     Relevant Packet Capture
             |
             v
       Wireshark Analysis
             |
             v
      Investigation Findings
             |
             v
        Evidence Record
```

A related packet capture may not always exist.

Where no packet capture is available, document the available alert information and explain the evidence limitation.

## 12. Evidence Collection

Recommended evidence includes:

1. Wireshark application screenshot.
2. Selected capture interface.
3. Packet capture overview.
4. ICMP packet analysis.
5. DNS query and response analysis.
6. TCP handshake analysis.
7. HTTP traffic analysis, where available.
8. Relevant Suricata alert correlation.
9. Packet capture file, where appropriate.
10. Written investigation notes.

Capture files may contain sensitive information, including IP addresses, usernames, tokens or application data.

Review and sanitise evidence before publishing it.

Do not upload unfiltered captures of personal or external network activity to a public repository.

## 13. Investigation Record Template

Use the following template for each network investigation.

### Network Investigation Record

| Field | Details |
|---|---|
| Investigation ID | To be assigned |
| Date | To be recorded |
| Analyst | Durvank Shashank Mhatre |
| Capture Interface | To be recorded |
| Source Address | To be recorded |
| Destination Address | To be recorded |
| Protocol | To be recorded |
| Display Filter | To be recorded |
| Observation | To be recorded |
| Security Significance | To be assessed |
| Investigation Result | To be recorded |
| Evidence Reference | To be recorded |

### Investigation Findings

**Objective:**

Describe the purpose of the investigation.

**Observations:**

Record the actual packet-level observations.

**Analysis:**

Explain what the observations indicate.

**Conclusion:**

State whether the activity was expected, unexpected, suspicious or inconclusive.

**Recommendations:**

Document any appropriate follow-up actions.

## 14. Validation Requirements

| ID | Validation Activity | Expected Result |
|---|---|---|
| WV-01 | Identify available interfaces | Intended laboratory interface is identified |
| WV-02 | Capture authorised traffic | Relevant packets are captured |
| WV-03 | Apply ICMP filter | ICMP packets are displayed where present |
| WV-04 | Apply DNS filter | DNS packets are displayed where present |
| WV-05 | Analyse TCP communication | Relevant TCP connection details are visible |
| WV-06 | Inspect packet details | Protocol fields can be examined |
| WV-07 | Review Suricata-related traffic | Related packets are identifiable where captured |
| WV-08 | Preserve evidence | Relevant capture and notes are retained |

Record each result as Pass, Fail, Not Tested or Not Applicable.

## 15. Security and Privacy Requirements

- Capture only authorised laboratory traffic.
- Avoid monitoring unrelated user activity.
- Do not capture production network traffic.
- Protect packet capture files.
- Remove sensitive data before publication.
- Do not expose credentials or authentication tokens.
- Use synthetic test data.
- Maintain evidence integrity.
- Document the purpose and scope of each capture.

## 16. Limitations

Wireshark provides packet-level visibility only for traffic accessible to its capture interface.

Its analysis is limited by:

- Network interface visibility.
- Encrypted communications.
- Packet capture completeness.
- Available protocol dissectors.
- Traffic volume.
- Capture configuration.

Wireshark is not an automated intrusion prevention system and does not independently block malicious network activity.

A virtual laboratory cannot reproduce all network conditions found in a production steel manufacturing facility.

## 17. Conclusion

Wireshark provides practical packet-level network analysis capabilities within the Industrial Cybersecurity Security Lab.

Combined with Suricata and Wazuh, it supports a layered monitoring approach involving endpoint telemetry, network intrusion detection and manual traffic investigation.

The documented methodology provides a foundation for investigating network events and preserving supporting evidence.

Only actual captured and analysed traffic should be presented as completed laboratory findings.

---

## 18. References

1. Wireshark Official Website — https://www.wireshark.org/
2. Wireshark User's Guide — https://www.wireshark.org/docs/wsug_html_chunked/
3. Wireshark Display Filter Reference — https://www.wireshark.org/docs/dfref/
4. Suricata Documentation — https://docs.suricata.io/
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final

---

## 19. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
