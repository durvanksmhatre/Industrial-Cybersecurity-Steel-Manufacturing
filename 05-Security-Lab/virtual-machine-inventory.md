# Virtual Machine Inventory

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Virtual Machine Inventory |
| Document ID | LAB-DOC-03 |
| Author | Durvank Shashank Mhatre |
| Platform | VMware Workstation Pro |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document maintains an inventory of the virtual machines used or planned for the Industrial Cybersecurity Security Lab.

The inventory identifies each virtual machine, its purpose, operating system, network role, security responsibilities and dependencies.

It also provides a reference for laboratory configuration, monitoring, troubleshooting and evidence collection.

## 3. Virtualisation Environment

| Component | Description |
|---|---|
| Virtualisation Platform | VMware Workstation Pro |
| Physical Host | Personal laboratory computer |
| Host Memory | 64 GB RAM |
| Virtualisation Type | Hosted virtualisation |
| Network Environment | Isolated virtual networks |
| Primary Purpose | IT/OT cybersecurity experimentation |

The host memory capacity is recorded as the available physical host resource, not as a specification for every virtual machine.

## 4. Virtual Machine Inventory

The following inventory represents the proposed laboratory configuration. Actual operating system versions, resource allocations, network adapters and deployment status must be updated after verification.

| VM ID | Virtual Machine | Operating System | Primary Purpose | Environment |
|---|---|---|---|---|
| VM-01 | Wazuh Server | Ubuntu Linux | Security event processing | Security |
| VM-02 | Windows Endpoint | Windows 10/11 | Enterprise endpoint simulation | IT |
| VM-03 | Ubuntu Endpoint | Ubuntu Linux | Linux endpoint monitoring | IT |
| VM-04 | Suricata Sensor | Ubuntu Linux | Network intrusion detection | Security |
| VM-05 | OpenPLC Simulator | Linux-compatible environment | Industrial control simulation | OT |
| VM-06 | Analysis Workstation | Windows or Linux | Packet and alert analysis | Security |

**Important:** Wazuh Server, Indexer and Dashboard may be installed together or distributed across multiple virtual machines. This inventory treats them as one logical Wazuh platform; record the actual deployment arrangement rather than creating duplicate VM entries.

Suricata may also be installed on an existing Linux VM if that arrangement provides the required network visibility. VM-04 is therefore a proposed logical role, not a requirement to create another VM.

## 5. Virtual Machine Specifications

Record the actual specifications of each deployed virtual machine.

| VM ID | vCPU | RAM | Storage | Network Adapter |
|---|---|---|---|---|
| VM-01 | To be recorded | To be recorded | To be recorded | To be recorded |
| VM-02 | To be recorded | To be recorded | To be recorded | To be recorded |
| VM-03 | To be recorded | To be recorded | To be recorded | To be recorded |
| VM-04 | To be recorded | To be recorded | To be recorded | To be recorded |
| VM-05 | To be recorded | To be recorded | To be recorded | To be recorded |
| VM-06 | To be recorded | To be recorded | To be recorded | To be recorded |

Do not guess resource allocations. Enter values from the actual VMware virtual machine settings.

## 6. Virtual Machine Responsibilities

### 6.1 VM-01 — Wazuh Server

**Primary role:** Centralised security monitoring.

Responsibilities:

- Receive telemetry from configured endpoint agents.
- Process security events.
- Support security alert generation.
- Store and index monitoring data through the configured Wazuh components.
- Provide access to security monitoring dashboards.

### 6.2 VM-02 — Windows Endpoint

**Primary role:** Simulated corporate Windows workstation.

Responsibilities:

- Generate Windows security events.
- Support authentication monitoring.
- Provide endpoint telemetry through the Wazuh agent.
- Support controlled security testing.

### 6.3 VM-03 — Ubuntu Endpoint

**Primary role:** Simulated Linux enterprise system.

Responsibilities:

- Generate Linux authentication and system logs.
- Support Wazuh agent monitoring.
- Provide Linux endpoint telemetry.
- Support controlled security investigations.

### 6.4 VM-04 — Suricata Sensor

**Primary role:** Network intrusion detection.

Responsibilities:

- Monitor traffic visible to its configured interface.
- Analyse network packets.
- Apply configured detection rules.
- Generate IDS alerts.
- Preserve relevant alert evidence.

### 6.5 VM-05 — OpenPLC Simulator

**Primary role:** Simulated industrial controller environment.

Responsibilities:

- Demonstrate basic PLC concepts.
- Support simulated industrial automation activities.
- Represent a simplified OT component.
- Provide a controlled environment for learning about industrial cybersecurity.

### 6.6 VM-06 — Analysis Workstation

**Primary role:** Security investigation and packet analysis.

Responsibilities:

- Analyse Wazuh alerts.
- Review Suricata detection events.
- Inspect network traffic using Wireshark.
- Maintain investigation notes.
- Organise laboratory evidence.

This role may be performed from the physical host or an existing VM if a separate analysis workstation is unnecessary.

## 7. Virtual Machine Network Assignments

| VM ID | Proposed Network | Communication Purpose |
|---|---|---|
| VM-01 | Security Monitoring Network | Receive authorised endpoint telemetry |
| VM-02 | IT Lab Network | Communicate with approved monitoring services |
| VM-03 | IT Lab Network | Communicate with approved monitoring services |
| VM-04 | Monitoring Interface / Sensor Network | Observe intended laboratory traffic |
| VM-05 | OT Lab Network | Support isolated industrial simulation |
| VM-06 | Management / Analysis Network | Access approved investigation resources |

These are logical assignments. The actual VMware network names and adapter modes must be recorded in the network configuration document.

Do not assume that Suricata can inspect traffic on every network merely because it is connected to one virtual network. Its visibility must be verified.

## 8. Virtual Machine Security Requirements

| ID | Security Requirement | Description |
|---|---|---|
| VM-SEC-01 | Access Control | Restrict access to authorised users |
| VM-SEC-02 | Network Isolation | Keep the OT simulation isolated |
| VM-SEC-03 | Secure Credentials | Do not store credentials in public repositories |
| VM-SEC-04 | System Updates | Maintain supported and appropriately updated operating systems |
| VM-SEC-05 | Monitoring | Enable relevant endpoint monitoring |
| VM-SEC-06 | Backup | Preserve important VM configurations |
| VM-SEC-07 | Documentation | Record configuration changes |
| VM-SEC-08 | Evidence Integrity | Preserve genuine and relevant laboratory evidence |

## 9. Virtual Machine Dependencies

| Source VM | Dependency | Purpose |
|---|---|---|
| VM-02 | VM-01 | Windows endpoint telemetry |
| VM-03 | VM-01 | Linux endpoint telemetry |
| VM-04 | Visible laboratory traffic | Network intrusion detection |
| VM-06 | VM-01 | Security alert investigation |
| VM-06 | VM-04 | IDS alert analysis |
| VM-06 | VM-05 | Review of industrial simulation activities |

These dependencies describe intended functions. They must be verified against the actual deployed architecture.

## 10. Virtual Machine Status Register

Use this table to track the actual deployment state.

| VM ID | Deployment Status | Configuration Status | Validation Status |
|---|---|---|---|
| VM-01 | To be verified | To be verified | Not yet validated |
| VM-02 | To be verified | To be verified | Not yet validated |
| VM-03 | To be verified | To be verified | Not yet validated |
| VM-04 | To be verified | To be verified | Not yet validated |
| VM-05 | To be verified | To be verified | Not yet validated |
| VM-06 | To be verified | To be verified | Not yet validated |

Update these values only when supported by actual laboratory observations.

Suggested status values:

- Planned
- Installed
- Configured
- Operational
- Validated
- Not Required

## 11. Inventory Maintenance

The virtual machine inventory should be reviewed whenever:

- A new VM is introduced.
- An existing VM is removed.
- An operating system is changed.
- A virtual machine is migrated.
- Network adapter assignments change.
- Security tools are installed or removed.
- Resource allocations change.
- A significant configuration change occurs.

## 12. Limitations

This inventory describes a proposed educational virtual environment.

It does not represent the actual infrastructure, assets or configuration of JSW Steel or any other real manufacturing organisation.

Virtual machine roles may be combined or distributed according to available host resources and laboratory requirements.

## 13. Conclusion

The virtual machine inventory provides a structured record of the systems supporting the security laboratory.

It establishes a reference for system ownership, configuration, network assignment, dependencies and security monitoring.

All deployment details must be verified against the actual VMware environment before being reported as implemented.

---

## 14. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
