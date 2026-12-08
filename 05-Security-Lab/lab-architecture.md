# Security Lab Architecture

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Security Lab Architecture |
| Document ID | LAB-DOC-02 |
| Author | Durvank Shashank Mhatre |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document describes the conceptual architecture of the virtual security laboratory developed for the Industrial Cybersecurity for Steel Manufacturing project.

The laboratory uses virtual machines and security monitoring tools to simulate selected enterprise IT and industrial OT security scenarios.

The architecture is designed to demonstrate:

- Endpoint security monitoring.
- Centralised log collection and analysis.
- Network intrusion detection.
- Network traffic inspection.
- Industrial control system simulation.
- Security event investigation.

The laboratory is not connected to any real manufacturing environment.

## 3. Architecture Overview

The laboratory is built around VMware Workstation Pro and uses isolated virtual networks to separate simulated enterprise IT, security monitoring and industrial OT components.

The conceptual architecture contains the following components:

1. Virtualisation Host
2. Wazuh Security Monitoring Platform
3. Windows Endpoint
4. Ubuntu Endpoint
5. Suricata Network Intrusion Detection Sensor
6. Wireshark Network Analysis
7. OpenPLC Simulation Environment

## 4. Conceptual Laboratory Architecture

```text
                 PHYSICAL HOST
             VMware Workstation Pro
                       |
          +------------+-------------+
          |                          |
     IT LAB NETWORK             OT LAB NETWORK
          |                          |
   +------+-------+           +------+-------+
   |              |           |              |
Windows VM    Ubuntu VM    OpenPLC VM    OT Test System
   |              |           |              |
   +-------+------+           +------+-------+
           |                         |
           |                         |
      Wazuh Agent              Simulated PLC
           |                         |
           |                    Simulated
           |                 Industrial Process
           |
    +------+-------------------------------+
    |                                      |
    |        SECURITY MONITORING           |
    |                                      |
    |  Wazuh Server / Indexer / Dashboard  |
    |  Suricata IDS Sensor                 |
    |  Wireshark Analysis                  |
    |                                      |
    +--------------------------------------+
```

**Architecture note:** This is a conceptual component diagram, not a final network topology. The actual placement of the Wazuh components, Suricata sensor and Wireshark capture interface must reflect the network interfaces and traffic paths configured in VMware.

## 5. Virtualisation Host

**Platform:** VMware Workstation Pro

The physical host provides the computing resources required to run the laboratory virtual machines.

Responsibilities:

- Host and manage virtual machines.
- Provide virtual network connectivity.
- Maintain separation between laboratory networks.
- Support snapshots and recovery of virtual machine configurations.
- Provide storage and processing resources.

The host must not be configured to bridge simulated OT systems into production or other unauthorised networks.

## 6. Enterprise IT Simulation

### 6.1 Windows Virtual Machine

**Purpose:** Represent a corporate IT endpoint.

Potential activities:

- Windows authentication event monitoring.
- User account activity analysis.
- Security event collection.
- Endpoint monitoring through Wazuh.
- Controlled generation of security events.

### 6.2 Ubuntu Virtual Machine

**Purpose:** Represent a Linux-based enterprise or infrastructure system.

Potential activities:

- Linux authentication monitoring.
- System log collection.
- User activity monitoring.
- Service monitoring.
- Wazuh agent evaluation.

These virtual machines represent simplified enterprise IT assets.

## 7. Security Monitoring Architecture

### 7.1 Wazuh

Wazuh provides centralised security monitoring and endpoint event analysis.

The platform may include:

| Component | Responsibility |
|---|---|
| Wazuh Agent | Collects endpoint security and system events |
| Wazuh Server | Processes and analyses incoming agent data |
| Wazuh Indexer | Stores and indexes security information |
| Wazuh Dashboard | Provides a user interface for monitoring and investigation |

Windows and Ubuntu endpoints can use Wazuh agents to forward supported telemetry to the monitoring platform.

Wazuh endpoint agents do not automatically provide visibility into all network traffic or PLC communications.

### 7.2 Suricata

Suricata is used as a network intrusion detection system.

Its purpose is to inspect traffic visible to its monitoring interface and identify activity matching configured detection signatures or rules.

Potential activities:

- Generate controlled test traffic.
- Observe network communications.
- Evaluate detection alerts.
- Record relevant network security events.

Suricata must be positioned where the intended traffic is actually visible.

A virtual machine connected to a host-only network does not automatically see all traffic between other virtual machines. Appropriate virtual network configuration or traffic mirroring is required.

### 7.3 Wireshark

Wireshark supports packet-level network analysis.

It can be used to:

- Inspect authorised laboratory traffic.
- Identify communicating hosts.
- Examine network protocols.
- Review connection behaviour.
- Investigate suspicious traffic patterns.

Wireshark and Suricata may use the same monitoring interface where the network configuration permits, but their functions remain different.

## 8. Industrial OT Simulation

### 8.1 OpenPLC

OpenPLC is used to represent a simplified programmable logic controller environment.

It provides an educational platform for exploring industrial automation concepts without using production equipment.

Potential activities:

- Explore PLC concepts.
- Examine simulated control logic.
- Observe simulated industrial process behaviour.
- Understand the relationship between supervisory and control environments.
- Document potential security monitoring considerations.

### 8.2 Simulated Industrial Process

The fictional manufacturing environment represents a simplified steel manufacturing process.

```text
Raw Material Handling
          |
          v
     Iron Making
          |
          v
     Steel Making
          |
          v
 Continuous Casting
          |
          v
 Rolling and Finishing
          |
          v
    Quality Control
          |
          v
 Warehouse and Dispatch
```

The process is conceptual and does not reproduce the actual control logic or configuration of a steel manufacturing plant.

## 9. Laboratory Network Segmentation

The laboratory should use logically separated virtual networks.

| Network | Purpose | Example Components |
|---|---|---|
| Management Network | Administrative access to lab systems | Management interfaces |
| IT Lab Network | Enterprise endpoint simulation | Windows and Ubuntu VMs |
| Security Monitoring Network | Centralised monitoring and analysis | Wazuh components |
| OT Lab Network | Industrial simulation | OpenPLC and simulated OT systems |

These are proposed logical network segments. The final network configuration must document the actual VMware virtual network adapters and connectivity.

### 9.1 Network Security Principles

- Restrict communication between laboratory segments.
- Permit only required laboratory communications.
- Avoid unrestricted IT-to-OT connectivity.
- Keep OT simulation isolated from production environments.
- Restrict administrative access.
- Record network configuration changes.
- Validate the visibility of monitoring interfaces.

## 10. Security Event Monitoring Workflow

```text
Windows / Ubuntu Endpoint
          |
          v
      Wazuh Agent
          |
          v
     Wazuh Server
          |
          v
     Wazuh Indexer
          |
          v
    Wazuh Dashboard
          |
          v
   Security Investigation
          |
          v
    Evidence Collection
```

Network monitoring workflow:

```text
Authorised Lab Traffic
          |
          v
  Suricata Monitoring Interface
          |
          v
    Detection Rules
          |
          v
     IDS Alert
          |
          v
  Alert Review and Analysis
          |
          v
    Evidence Collection
```

These workflows represent two complementary monitoring capabilities: endpoint telemetry and network intrusion detection.

## 11. Architecture Security Requirements

| ID | Requirement | Purpose |
|---|---|---|
| AR-01 | Isolated virtual networks | Prevent unintended external connectivity |
| AR-02 | Restricted network communication | Reduce unnecessary access |
| AR-03 | Controlled administrative access | Protect laboratory systems |
| AR-04 | Centralised security monitoring | Support event investigation |
| AR-05 | Network traffic visibility | Enable IDS and packet analysis |
| AR-06 | Documented configurations | Maintain reproducibility |
| AR-07 | Evidence preservation | Support findings and validation |
| AR-08 | OT simulation isolation | Prevent impact on real equipment |

## 12. Architecture Limitations

The proposed architecture is a simplified educational design.

It does not fully represent:

- Enterprise-scale security operations centres.
- Production industrial DMZ implementations.
- Real PLC and SCADA communications.
- Safety instrumented systems.
- Industrial network redundancy.
- Production-grade high availability.
- Real manufacturing operational dependencies.

Monitoring results depend on actual network visibility, system configuration and available telemetry.

## 13. Validation Requirements

Before reporting the architecture as operational, verify:

- Each planned virtual machine exists and has documented resources.
- Virtual network assignments match the approved lab design.
- Unintended external connectivity is disabled or restricted.
- Wazuh components communicate as intended.
- Endpoint agents report to the correct Wazuh environment.
- Suricata can observe the intended test traffic.
- Wireshark captures the intended laboratory communications.
- OpenPLC operates only in the isolated simulation environment.
- Evidence is collected for each completed validation activity.

Do not mark a component as deployed or validated until supporting evidence is available.

## 14. Conclusion

The laboratory architecture combines virtualisation, endpoint monitoring, network intrusion detection, packet analysis and industrial control system simulation.

It provides a foundation for demonstrating practical IT/OT cybersecurity concepts in a controlled environment.

The architecture will be refined as the actual virtual machines, network interfaces and monitoring components are configured and validated.

---

## 15. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial architecture document | Durvank Shashank Mhatre |
