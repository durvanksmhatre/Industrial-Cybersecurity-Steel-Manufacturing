# Security Lab — Industrial Cybersecurity for Steel Manufacturing

## 1. Overview

This section documents the virtual cybersecurity laboratory developed to demonstrate security monitoring, endpoint protection, network intrusion detection and industrial control system security concepts.

The laboratory provides a controlled environment for exploring cybersecurity scenarios relevant to a fictional integrated steel manufacturing organisation.

The environment combines enterprise IT security tools with simulated industrial control components to demonstrate how cybersecurity monitoring and defensive security practices can support industrial environments.

The laboratory is designed for educational and portfolio purposes. It does not connect to or interact with any real manufacturing production network.

## 2. Lab Objectives

The primary objectives are to:

- Establish an isolated virtual cybersecurity laboratory.
- Deploy and configure a centralised security monitoring platform.
- Monitor Windows and Linux endpoints.
- Explore network intrusion detection using Suricata.
- Analyse network traffic using Wireshark.
- Simulate industrial control system components using OpenPLC.
- Understand security monitoring across IT and OT environments.
- Generate controlled security events for investigation.
- Document laboratory configurations and validation evidence.
- Demonstrate practical understanding of industrial cybersecurity principles.

## 3. Laboratory Scope

The laboratory covers the following technical areas.

### 3.1 Endpoint Security

Endpoint monitoring will be explored through Windows and Ubuntu virtual machines.

Activities may include:

- Endpoint agent deployment.
- Security event collection.
- Authentication event monitoring.
- System activity monitoring.
- Suspicious activity investigation.
- Endpoint security configuration review.

### 3.2 Security Information and Event Management

Wazuh will serve as the central security monitoring platform.

Planned activities include:

- Wazuh server deployment.
- Endpoint agent integration.
- Security event collection.
- Alert investigation.
- File integrity monitoring.
- Security configuration assessment.
- Dashboard-based monitoring.

### 3.3 Network Intrusion Detection

Suricata will be used to explore network intrusion detection and traffic monitoring.

Planned activities include:

- Network interface configuration.
- Intrusion detection rule management.
- Controlled traffic analysis.
- Alert generation.
- Network event investigation.
- Detection evidence collection.

### 3.4 Network Traffic Analysis

Wireshark will support packet-level network analysis.

Planned activities include:

- Packet capture in the isolated lab.
- Protocol identification.
- Network communication analysis.
- Investigation of simulated traffic.
- Identification of unusual communication patterns.

### 3.5 Industrial Control System Simulation

OpenPLC will provide a simulated industrial control environment.

Planned activities include:

- Understanding PLC concepts.
- Exploring simulated industrial control logic.
- Observing communications within the lab.
- Understanding the relationship between controllers and supervisory systems.
- Exploring OT security monitoring concepts.

All industrial control activities will remain within the isolated laboratory.

## 4. Technology Stack

| Technology | Purpose | Environment |
|---|---|---|
| VMware Workstation Pro | Virtualisation platform | Host system |
| Wazuh | SIEM and security monitoring | Virtual machine |
| Suricata | Network intrusion detection | Virtual machine or suitable lab host |
| Wireshark | Network traffic analysis | Host or lab VM |
| OpenPLC | PLC simulation | Isolated lab VM |
| Windows | Endpoint monitoring | Virtual machine |
| Ubuntu | Linux endpoint and server monitoring | Virtual machine |
| GitHub | Documentation and evidence management | Project repository |
| draw.io | Laboratory architecture diagrams | Documentation environment |

Tool versions and deployment configurations will be recorded in the relevant technical documentation.

## 5. Proposed Laboratory Architecture

The laboratory will use a controlled virtual network architecture.

Conceptual architecture:

```text
                    HOST COMPUTER
                          |
                  VMware Workstation
                          |
                 Isolated Lab Network
                          |
        +-----------------+------------------+
        |                 |                  |
        v                 v                  v
   Ubuntu VM          Windows VM         OpenPLC VM
        |                 |                  |
        +-----------------+------------------+
                          |
                   Security Monitoring
                          |
                    Wazuh Platform
                          |
                   Security Dashboard

        Suricata and Wireshark provide
        network monitoring and traffic analysis.
```

The final architecture will be refined based on the actual virtual machines, network interfaces and deployment configuration.

The diagram represents a conceptual arrangement, not a completed deployment.

## 6. Network Isolation and Safety

Laboratory isolation is a fundamental requirement.

The following principles will be followed:

- Use VMware host-only or otherwise isolated virtual networking for laboratory communications.
- Do not connect simulated PLCs to real industrial equipment.
- Do not scan or test real production networks.
- Do not expose OpenPLC or industrial simulation interfaces to the public Internet.
- Restrict management access to authorised laboratory systems.
- Use synthetic or controlled traffic for detection exercises.
- Avoid experiments that could affect real systems or third-party networks.
- Document laboratory network configurations and security boundaries.

Any temporary connectivity changes must be carefully reviewed to prevent unintended access between the lab and external networks.

## 7. Planned Laboratory Activities

The laboratory will support the following educational activities:

| Lab ID | Activity | Primary Technology |
|---|---|---|
| LAB-01 | Virtual machine environment setup | VMware Workstation Pro |
| LAB-02 | Isolated virtual network configuration | VMware Networking |
| LAB-03 | Centralised security monitoring deployment | Wazuh |
| LAB-04 | Windows endpoint integration | Wazuh Agent |
| LAB-05 | Ubuntu endpoint integration | Wazuh Agent |
| LAB-06 | Network intrusion detection setup | Suricata |
| LAB-07 | Network packet analysis | Wireshark |
| LAB-08 | Industrial control system simulation | OpenPLC |
| LAB-09 | Security event generation and investigation | Wazuh and Suricata |
| LAB-10 | Laboratory validation and evidence collection | All relevant tools |

These activities describe the intended laboratory scope. Their completion will be documented separately with actual configuration and validation evidence.

## 8. Security Monitoring Approach

The laboratory will demonstrate the following general security monitoring workflow:

```text
System and Network Activity
           |
           v
    Event Collection
           |
           v
   Security Monitoring
           |
           v
    Alert Generation
           |
           v
     Investigation
           |
           v
  Evidence Documentation
           |
           v
  Recommended Response
```

The workflow illustrates how security events can be collected, analysed and investigated.

The project will distinguish between generated test events, actual detection results and recommended incident response actions.

## 9. Evidence Collection

Evidence will be maintained to demonstrate actual laboratory configuration and results.

Examples include:

- VMware virtual machine configuration screenshots.
- Virtual network configuration.
- Wazuh deployment and dashboard screenshots.
- Endpoint agent registration status.
- Security alert records.
- Suricata alert logs.
- Wireshark packet analysis screenshots.
- OpenPLC simulation screenshots.
- Laboratory validation notes.
- Configuration files and test results.

All evidence must be genuine and must correspond to activities actually performed in the laboratory.

Sensitive information such as credentials, access tokens, private keys and personal data must not be published.

## 10. Relationship with Other Project Sections

| Project Section | Relationship |
|---|---|
| Project Overview | Defines the purpose and boundaries of the project. |
| Industrial Network Architecture | Provides the conceptual IT/OT architecture. |
| Asset Inventory | Identifies representative systems and assets. |
| Risk Assessment | Identifies risks that laboratory activities can help explore. |
| Security Lab | Provides the virtual technical environment. |
| Threat Detection | Documents detection logic and investigation results. |
| Incident Response | Defines response procedures for identified scenarios. |
| ISO 27001 and IEC 62443 | Supports security control mapping and assessment. |
| Business Continuity | Documents recovery and resilience considerations. |
| Final Report | Consolidates findings and project outcomes. |

## 11. Limitations

- The laboratory is virtual and educational.
- OpenPLC is a simulation component, not a real production PLC deployment.
- Simulated results cannot establish the security of an actual manufacturing facility.
- Tool capabilities depend on their versions and configurations.
- Laboratory observations must not be presented as production security evidence.
- No real industrial network access or testing is performed.
- Actual industrial deployments require appropriate engineering, operational and safety approval.

## 12. References

- VMware Workstation: https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
- Wazuh Documentation: https://documentation.wazuh.com/
- Suricata Documentation: https://docs.suricata.io/
- Wireshark Documentation: https://www.wireshark.org/docs/
- OpenPLC Project: https://autonomylogic.com/

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Security Lab Overview  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This is an independent educational cybersecurity project. The laboratory is isolated and simulated. It is not connected to, affiliated with or representative of the actual infrastructure of JSW Steel or any other real manufacturing organisation.