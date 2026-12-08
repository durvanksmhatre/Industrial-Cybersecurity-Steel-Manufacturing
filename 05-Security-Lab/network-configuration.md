# Security Lab Network Configuration

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Security Lab Network Configuration |
| Document ID | LAB-DOC-04 |
| Author | Durvank Shashank Mhatre |
| Platform | VMware Workstation Pro |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the proposed virtual network configuration for the Industrial Cybersecurity Security Lab.

The network design separates simulated enterprise IT systems, security monitoring components and industrial OT simulation systems.

The primary objectives are:

- Establish logical separation between IT and OT laboratory environments.
- Restrict unnecessary communication between virtual machines.
- Provide controlled connectivity for security monitoring.
- Support network traffic analysis and intrusion detection.
- Prevent unintended connectivity to real industrial infrastructure.
- Maintain a documented and reproducible virtual network configuration.

All network configurations described in this document are intended for an isolated educational environment.

## 3. Network Design Overview

The laboratory uses VMware Workstation Pro virtual networking.

The proposed design includes four logical network segments:

| Network ID | Network Name | Purpose |
|---|---|---|
| NET-LAB-01 | IT-LAB | Enterprise endpoint simulation |
| NET-LAB-02 | SEC-MON | Security monitoring infrastructure |
| NET-LAB-03 | OT-LAB | Industrial control system simulation |
| NET-LAB-04 | MGMT-LAB | Laboratory administration and analysis |

These are logical network names. Their actual VMware VMnet identifiers must be recorded after configuration.

## 4. Proposed Network Architecture

```text
                  PHYSICAL HOST
              VMware Workstation Pro
                         |
              Virtual Network Layer
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
   IT-LAB             SEC-MON             OT-LAB
       |                 |                  |
  +----+----+       +----+-----+       +----+-----+
  |         |       |          |       |          |
Windows   Ubuntu  Wazuh     Suricata OpenPLC   OT Test
Endpoint Endpoint Platform   Sensor Simulator System
  |         |       |          |       |          |
  +---------+-------+----------+        +----------+
                    |
               MGMT-LAB
                    |
             Analysis Access
```

**Important:** This is a logical design, not a claim that the networks are already configured. Cross-network access must be explicitly designed and verified. The diagram does not imply that all segments are interconnected.

## 5. VMware Virtual Network Configuration

The following VMware network modes are considered.

### 5.1 Host-Only Networking

Host-only networking is the preferred starting point for isolated laboratory segments.

Characteristics:

- Supports communication between the host and connected virtual machines.
- Supports communication between virtual machines on the same virtual network.
- Does not normally provide direct external network connectivity by itself.
- Can support isolated IT and OT simulations.

### 5.2 NAT Networking

NAT allows virtual machines to access external networks through the host's network connection.

For this project, NAT should only be used where a specific requirement exists, such as controlled software updates.

It should not be enabled on the OT simulation network.

### 5.3 Bridged Networking

Bridged networking connects a virtual machine to the physical network through the host's network adapter.

It is not recommended for the OT laboratory environment because it can expose simulated systems to networks outside the laboratory.

**Design decision:** Use host-only networking for IT, security monitoring and OT simulation wherever practical. Keep the OT network isolated.

## 6. IP Addressing Plan

The following private IPv4 subnets are proposed.

| Network ID | Network Name | Proposed Subnet | Subnet Mask |
|---|---|---|---|
| NET-LAB-01 | IT-LAB | 192.168.110.0/24 | 255.255.255.0 |
| NET-LAB-02 | SEC-MON | 192.168.120.0/24 | 255.255.255.0 |
| NET-LAB-03 | OT-LAB | 192.168.130.0/24 | 255.255.255.0 |
| NET-LAB-04 | MGMT-LAB | 192.168.140.0/24 | 255.255.255.0 |

These are illustrative private address ranges. Check for conflicts with your existing home network and VMware networks before assigning them.

### 6.1 Proposed IP Allocation

| System | Proposed IP Address | Network |
|---|---|---|
| Windows Endpoint | 192.168.110.10 | IT-LAB |
| Ubuntu Endpoint | 192.168.110.20 | IT-LAB |
| Wazuh Platform | 192.168.120.10 | SEC-MON |
| Suricata Sensor | 192.168.120.20 | SEC-MON |
| OpenPLC Simulator | 192.168.130.10 | OT-LAB |
| OT Test System | 192.168.130.20 | OT-LAB |
| Analysis Workstation | 192.168.140.10 | MGMT-LAB |

The addresses are proposed documentation values. Update them to match the actual environment before using them in configuration files or testing.

## 7. Network Segmentation Requirements

### 7.1 IT-LAB

Purpose:

- Simulate enterprise endpoints.
- Generate Windows and Linux security events.
- Support endpoint monitoring through Wazuh agents.

Security requirements:

- Restrict access to approved laboratory services.
- Avoid unnecessary inbound connections.
- Enable endpoint security monitoring.
- Prevent direct access to OT-LAB.

### 7.2 SEC-MON

Purpose:

- Host centralised security monitoring services.
- Collect endpoint telemetry.
- Support IDS alert analysis.
- Provide controlled access to investigation tools.

Security requirements:

- Restrict administrative access.
- Protect monitoring interfaces.
- Permit only required telemetry and management traffic.
- Preserve security logs and evidence.

### 7.3 OT-LAB

Purpose:

- Host OpenPLC and simulated industrial systems.
- Represent a simplified industrial control environment.
- Support controlled OT cybersecurity experiments.

Security requirements:

- Use host-only isolation.
- Do not bridge the network to production or corporate infrastructure.
- Restrict unnecessary inbound and outbound connections.
- Avoid exposing simulated industrial services to external networks.
- Use only synthetic process data and test configurations.

### 7.4 MGMT-LAB

Purpose:

- Provide controlled administrative and investigation access.
- Support Wireshark and other analysis activities.
- Organise laboratory evidence.

Security requirements:

- Restrict administrative access.
- Avoid storing credentials in project files.
- Keep management access separate from simulated production functions.

## 8. Controlled Communication Requirements

Communication between network segments must be limited to documented and justified requirements.

| Flow ID | Source | Destination | Purpose | Status |
|---|---|---|---|---|
| NF-01 | IT-LAB | SEC-MON | Endpoint telemetry to Wazuh | Proposed |
| NF-02 | MGMT-LAB | SEC-MON | Administrative and investigation access | Proposed |
| NF-03 | SEC-MON | IT-LAB | Approved management or response activity | Restricted |
| NF-04 | OT-LAB | SEC-MON | Optional controlled monitoring visibility | To be evaluated |
| NF-05 | IT-LAB | OT-LAB | Direct communication | Not permitted by default |
| NF-06 | External Network | OT-LAB | External connectivity | Not permitted |
| NF-07 | MGMT-LAB | OT-LAB | Direct administration | Not permitted by default |

These flows are architectural requirements, not preconfigured firewall rules.

Where cross-segment communication is required, implement only the specific necessary service and direction through an appropriately controlled connection. Do not create unrestricted routing between networks.

## 9. Wazuh Network Connectivity

Wazuh agents require connectivity to the appropriate Wazuh services.

The exact ports and communication requirements depend on the installed Wazuh version and configuration.

The laboratory must verify:

- The Wazuh server's actual IP address.
- Agent-to-server connectivity.
- Required service ports.
- Agent registration and authentication.
- Successful event ingestion.
- Dashboard accessibility through an approved management path.

Do not expose the Wazuh dashboard or management services to untrusted networks.

## 10. Suricata Network Visibility

Suricata must be connected to a network interface that can observe the traffic being analysed.

Possible approaches include:

- Monitoring traffic directly on a suitable virtual network.
- Using a dedicated sensor interface.
- Configuring a supported traffic-mirroring arrangement.
- Generating controlled test traffic on a network visible to the sensor.

A sensor connected to SEC-MON will not automatically see traffic exchanged exclusively within IT-LAB or OT-LAB.

Network visibility must be tested and documented before claiming detection coverage.

## 11. Network Isolation and Safety

The following controls must be maintained:

1. Keep OT-LAB isolated from external and production networks.
2. Avoid bridged networking for OpenPLC and simulated OT systems.
3. Use host-only networks for isolated experiments.
4. Restrict cross-network connectivity to justified requirements.
5. Review virtual network adapter assignments.
6. Verify routing and connectivity before conducting experiments.
7. Do not use real production IP addresses or credentials.
8. Record network configuration changes.
9. Preserve virtual machine snapshots or backups before significant changes.
10. Do not perform testing against systems outside the authorised laboratory.

## 12. Network Validation Checklist

| ID | Validation Activity | Expected Result |
|---|---|---|
| NV-01 | Verify IT-LAB network assignment | IT endpoints use the intended virtual network |
| NV-02 | Verify SEC-MON assignment | Monitoring components use the intended network |
| NV-03 | Verify OT-LAB isolation | OT simulation has no unintended external connection |
| NV-04 | Verify IP configuration | Addresses match the approved lab configuration |
| NV-05 | Verify Wazuh connectivity | Configured agents can reach required Wazuh services |
| NV-06 | Verify Suricata visibility | Intended test traffic is observable |
| NV-07 | Verify Wireshark capture | Authorised test traffic can be inspected |
| NV-08 | Review cross-network paths | Only approved communication is possible |
| NV-09 | Review external connectivity | No unintended OT external access exists |

Record the actual test result and supporting evidence before marking any activity as passed.

## 13. Configuration Record

Use the following template when documenting the actual VMware configuration.

| Field | Recorded Value |
|---|---|
| VMware Virtual Network ID | To be recorded |
| VMware Network Type | To be recorded |
| Network Name | To be recorded |
| Subnet | To be recorded |
| DHCP Enabled | To be recorded |
| Host Adapter Enabled | To be recorded |
| Connected Virtual Machines | To be recorded |
| External Connectivity | To be recorded |
| Validation Evidence | To be recorded |

Do not publish private credentials, sensitive host details or information that could expose your personal network.

## 14. Limitations

This network configuration is a proposed educational design.

Actual VMware network capabilities and configuration options may vary by version and host environment.

The design does not constitute a production industrial network configuration or a verified IEC 62443 compliant architecture.

## 15. Conclusion

The proposed network configuration establishes logical separation between enterprise IT simulation, security monitoring and industrial OT simulation.

It provides a foundation for controlled security experiments while prioritising isolation, limited communication, monitoring visibility and laboratory safety.

All network assignments and connectivity requirements must be validated against the actual VMware environment.

---

## 16. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
