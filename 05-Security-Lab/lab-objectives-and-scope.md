# Security Lab Objectives and Scope

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Security Lab Objectives and Scope |
| Document ID | LAB-DOC-01 |
| Author | Durvank Shashank Mhatre |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the objectives, scope, boundaries and expected outcomes of the security laboratory developed for the Industrial Cybersecurity for Steel Manufacturing project.

The laboratory provides a controlled virtual environment for demonstrating cybersecurity monitoring, network traffic analysis, intrusion detection, endpoint security and simulated industrial control system activities.

The environment is designed to demonstrate how selected cybersecurity technologies can support the protection and monitoring of enterprise IT and industrial OT environments.

All activities are educational and must remain within the isolated laboratory.

## 3. Laboratory Objectives

The primary objectives are:

1. Establish an isolated virtual laboratory using VMware Workstation Pro.
2. Deploy and evaluate Wazuh for endpoint security monitoring and log analysis.
3. Deploy and evaluate Suricata for network intrusion detection.
4. Use Wireshark to inspect and analyse authorised laboratory network traffic.
5. Configure an OpenPLC simulation environment to represent basic industrial control system concepts.
6. Generate controlled security events within laboratory virtual machines.
7. Investigate alerts and identify potentially suspicious activity.
8. Document detection results, investigation findings and supporting evidence.
9. Demonstrate the relationship between enterprise IT monitoring and industrial OT security.
10. Identify laboratory limitations and opportunities for improvement.

## 4. Laboratory Scope

### 4.1 In-Scope Activities

| Area | Activities |
|---|---|
| Virtualisation | Configure isolated virtual machines and laboratory networks |
| Endpoint Monitoring | Collect and analyse Windows and Linux endpoint logs |
| SIEM | Configure Wazuh monitoring, alerts and investigations |
| Network IDS | Evaluate Suricata detection capabilities using authorised test traffic |
| Packet Analysis | Inspect laboratory traffic using Wireshark |
| Industrial Simulation | Explore OpenPLC in a simulated environment |
| Threat Detection | Generate and investigate controlled security events |
| Evidence Collection | Capture configuration details, alerts and investigation records |
| Documentation | Record procedures, findings, limitations and recommendations |

### 4.2 Out-of-Scope Activities

The following activities are explicitly excluded:

- Testing or scanning real industrial networks.
- Connecting laboratory systems to production PLCs or SCADA infrastructure.
- Performing penetration tests against real manufacturing organisations.
- Sending unauthorised traffic to external systems.
- Testing malware against real systems.
- Disrupting industrial processes or safety systems.
- Changing production control logic or industrial configurations.
- Claiming that simulated results represent verified production security performance.

## 5. Laboratory Technology Scope

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtualisation platform |
| Windows VM | Enterprise endpoint simulation |
| Ubuntu VM | Linux endpoint and security tooling |
| Wazuh | Security monitoring and event analysis |
| Suricata | Network intrusion detection |
| Wireshark | Network packet analysis |
| OpenPLC | Simulated industrial control environment |
| GitHub | Project documentation and evidence management |
| draw.io | Architecture and workflow diagrams |

The availability and final configuration of each component depend on the laboratory environment.

## 6. Security Monitoring Objectives

The laboratory will explore the following monitoring scenarios:

| ID | Monitoring Scenario | Expected Observation |
|---|---|---|
| LAB-01 | Failed login attempts | Authentication failure events |
| LAB-02 | Successful user authentication | Login event records |
| LAB-03 | Account or privilege changes | Relevant system audit events |
| LAB-04 | Suspicious process activity | Endpoint security events |
| LAB-05 | Network traffic analysis | Observable network communications |
| LAB-06 | IDS alert generation | Suricata detection alerts |
| LAB-07 | Log collection and correlation | Events available for investigation |
| LAB-08 | Industrial simulation monitoring | Observable simulated system activity |
| LAB-09 | Security alert investigation | Documented investigation findings |
| LAB-10 | Monitoring and detection validation | Evidence of expected monitoring behaviour |

These are planned laboratory use cases, not claims that the activities have already been completed successfully.

## 7. Laboratory Safety Requirements

The laboratory must follow these requirements:

- Use isolated virtual networks wherever practical.
- Prefer VMware host-only networking for internal laboratory communications.
- Restrict or disable external connectivity when it is not required.
- Do not bridge simulated OT systems to production or corporate networks.
- Use synthetic accounts, sample data and non-production configurations.
- Keep administrative credentials secure.
- Avoid disruptive testing against systems that are not explicitly authorised.
- Back up important virtual machine configurations before making significant changes.
- Document configuration changes and testing activities.
- Verify that network monitoring tools can actually observe the traffic being analysed.

## 8. Expected Deliverables

The laboratory is expected to produce:

1. Laboratory architecture documentation.
2. Virtual machine inventory.
3. Network configuration documentation.
4. Wazuh deployment and configuration documentation.
5. Suricata deployment and configuration documentation.
6. Wireshark network analysis records.
7. OpenPLC simulation documentation.
8. Security use case documentation.
9. Laboratory validation records.
10. Screenshots, logs and other supporting evidence.

## 9. Success Criteria

The laboratory will be considered technically successful when:

- The virtual environment is documented.
- Network isolation requirements are verified.
- Configured endpoint agents can communicate with the intended Wazuh components.
- Relevant endpoint events are collected and visible.
- Suricata can observe the intended test traffic and produce expected alerts.
- Wireshark can capture and inspect authorised laboratory traffic.
- OpenPLC operates as a simulation without connection to production equipment.
- Selected security use cases are tested and documented.
- Evidence supports the results reported.
- Limitations and unsuccessful tests are transparently recorded.

A planned objective must not be reported as achieved until it has been tested and supported by evidence.

## 10. Limitations

This laboratory is a virtual educational environment. It cannot fully reproduce:

- The complexity of a real steel manufacturing plant.
- Production PLC and SCADA behaviour.
- Industrial network scale and availability requirements.
- Real-world operational technology protocols and vendor configurations.
- Safety instrumented systems.
- Production-grade network segmentation and monitoring infrastructure.
- The operational consequences of industrial cybersecurity incidents.

Laboratory findings should therefore be interpreted as educational observations rather than production assurance.

## 11. Relationship with Other Project Sections

| Project Section | Relationship |
|---|---|
| 02 - Industrial Network Architecture | Provides the conceptual IT/OT architecture |
| 03 - Asset Inventory | Identifies representative systems and assets |
| 04 - Risk Assessment | Identifies risks that inform laboratory use cases |
| 06 - Threat Detection | Documents detection rules, alerts and investigations |
| 07 - Incident Response | Uses laboratory scenarios to support response playbooks |
| 08 - ISO 27001 / IEC 62443 | Connects technical activities with security governance |
| 09 - Business Continuity | Supports backup and recovery-related exercises |

## 12. Conclusion

The security laboratory provides a controlled environment for exploring cybersecurity monitoring, network intrusion detection, endpoint security and industrial control system simulation.

Its purpose is to demonstrate practical understanding of IT/OT security concepts while maintaining strict separation from real industrial infrastructure.

All findings must be supported by actual laboratory evidence and clearly distinguished from proposed or simulated outcomes.

---

## 13. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
