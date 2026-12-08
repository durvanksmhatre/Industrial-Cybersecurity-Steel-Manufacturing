# Final Conclusion and Future Improvements

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Final Conclusion and Future Improvements |
| Document ID | FR-05 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Project Conclusion Framework |

---

## 2. Purpose

This document presents the overall conclusion of the Industrial Cybersecurity for Steel Manufacturing project.

It consolidates the project's objectives, cybersecurity focus areas, technical learning outcomes, documented security recommendations, project limitations and opportunities for future development.

The project demonstrates an educational approach to understanding cybersecurity challenges in integrated steel manufacturing environments, particularly the relationship between enterprise IT, industrial OT, security operations and governance.

## 3. Overall Project Overview

The project uses a fictional integrated steel manufacturing organisation, SteelWorks Manufacturing Ltd., to examine how cybersecurity principles can be applied to a representative industrial environment.

The conceptual manufacturing process includes:

1. Raw Material Handling
2. Iron Making
3. Steel Making
4. Continuous Casting
5. Rolling and Finishing
6. Quality Control
7. Warehouse and Dispatch

The project explores the technology and security dependencies associated with these processes.

It considers how disruptions affecting enterprise systems, industrial networks, monitoring infrastructure and supporting services could influence manufacturing operations and business continuity.

## 4. Project Objectives Review

The project was structured around the following objectives:

| Objective | Project Contribution |
|---|---|
| Understand industrial cybersecurity | Documented industrial security concepts and risks |
| Understand IT/OT architecture | Developed a Purdue-inspired architecture |
| Identify important assets | Created a representative inventory of 31 assets |
| Evaluate cybersecurity risks | Developed 15 illustrative risk scenarios |
| Explore security monitoring | Documented Wazuh and Suricata approaches |
| Understand network analysis | Included Wireshark analysis methodology |
| Explore industrial simulation | Documented an OpenPLC laboratory approach |
| Develop incident response | Created policies, plans and playbooks |
| Understand security standards | Mapped relevant security frameworks |
| Address business continuity | Developed continuity and recovery documentation |

These contributions describe the project's documentation and design deliverables. Practical implementation objectives should be considered complete only when supported by actual implementation and validation evidence.

## 5. Key Project Contributions

### 5.1 Industrial Network Architecture

The project developed a conceptual industrial network architecture based on Purdue-inspired levels and security zones.

Key architectural principles include:

- Separation of enterprise IT and industrial OT.
- Controlled communication across trust boundaries.
- An Industrial DMZ for intermediary services.
- OT Security Gateway protection.
- Restricted remote access.
- Least-privilege access.
- Monitoring of relevant industrial communications.

### 5.2 Asset Management

A representative inventory of 31 IT, OT, network, security and infrastructure assets was documented.

The inventory provides a foundation for:

- Asset identification.
- Classification and criticality assessment.
- Ownership assignment.
- Dependency mapping.
- Risk assessment.
- Security control planning.

### 5.3 Risk Management

The project developed an illustrative risk assessment methodology using a qualitative 5×5 likelihood and impact model.

Fifteen representative industrial cybersecurity risk scenarios were documented.

The risk management approach includes:

- Threat and vulnerability identification.
- Inherent risk assessment.
- Risk treatment planning.
- Risk ownership.
- Risk acceptance considerations.
- Target residual risk assessment.
- Ongoing monitoring.

The risk values and proposed treatment outcomes are illustrative. They do not represent measured or verified risk reduction in a real organisation.

### 5.4 Security Monitoring and Threat Detection

The project explored security monitoring concepts using:

- Wazuh for endpoint and security event monitoring.
- Suricata for network intrusion detection.
- Wireshark for network traffic analysis.

Twelve detection use cases and supporting detection documentation were developed.

The detection approach considers endpoint events, suspicious network communication, industrial protocol monitoring and security monitoring availability.

Detection rules and use cases must be validated against actual laboratory telemetry before being described as operational.

### 5.5 Incident Response

The project established an incident response documentation framework covering:

- Incident identification.
- Classification and severity.
- Escalation and communication.
- Incident investigation.
- Containment considerations.
- Recovery coordination.
- Lessons learned.

Eight proposed incident response playbooks address representative IT and OT scenarios.

A central principle is that industrial response decisions must consider personnel safety, process stability and operational availability.

### 5.6 Governance, Risk and Compliance

The project examined relationships between:

- ISO/IEC 27001:2022.
- ISO/IEC 27002:2022.
- ISA/IEC 62443.
- NIST Cybersecurity Framework 2.0.

The framework mappings support structured security control planning and assessment.

They do not establish certification, formal compliance or the successful completion of an independent audit.

### 5.7 Business Continuity and Disaster Recovery

The project documented a proposed continuity and recovery framework covering:

- Business Impact Analysis.
- Manufacturing process dependencies.
- Business continuity governance.
- Disaster recovery.
- Backup and restoration.
- Recovery priorities and objectives.
- Continuity exercises.
- Recovery validation and evidence.

The proposed recovery objectives are illustrative planning assumptions, not approved operational targets or demonstrated recovery performance.

## 6. Key Cybersecurity Lessons

The project highlights several important industrial cybersecurity principles.

### 6.1 Availability Is Critical

Industrial systems support physical manufacturing processes.

Cybersecurity decisions must consider operational availability and safety, not only confidentiality and integrity.

### 6.2 IT and OT Require Different Security Considerations

Enterprise IT controls cannot always be applied directly to industrial environments.

OT systems may have specialised communication protocols, availability requirements, legacy components and operational constraints.

### 6.3 Segmentation Is a Security Foundation

Separating enterprise and industrial environments helps limit unnecessary communication and reduce the potential impact of compromise.

### 6.4 Asset Visibility Supports Risk Management

Security teams need an understanding of the systems, devices, applications and dependencies they are responsible for protecting.

### 6.5 Monitoring Must Be Context-Aware

Industrial monitoring requires knowledge of expected network behaviour, operational processes and communication patterns.

### 6.6 Incident Response Requires IT/OT Coordination

Cybersecurity teams, engineering teams, plant operations and management must coordinate their decisions during industrial security incidents.

### 6.7 Recovery Requires Trusted Systems and Data

Restoring a system is not sufficient if its configuration, software or backup data cannot be trusted.

### 6.8 Security Governance Requires Evidence

A documented control does not automatically mean that the control has been implemented or is operating effectively.

Evidence and validation are necessary to support meaningful security assessments.

## 7. Project Limitations

The following limitations apply:

1. SteelWorks Manufacturing Ltd. is fictional.
2. The project is not affiliated with JSW Steel or any other real manufacturing organisation.
3. The architecture is conceptual and does not represent a verified production network.
4. The asset inventory contains representative assets.
5. Risk assessments are illustrative.
6. Laboratory simulations cannot reproduce every physical industrial condition.
7. Framework mapping does not establish certification or compliance.
8. Proposed detection rules require technical validation.
9. Proposed recovery objectives have not been approved by a real organisation.
10. No production industrial equipment or real industrial network has been tested.

The project should be presented as an independent educational and portfolio exercise.

## 8. Future Improvement Opportunities

The following improvements could extend the project's technical depth.

### 8.1 Advanced OT Network Monitoring

Potential improvements:

- Expand industrial protocol visibility.
- Study Modbus/TCP traffic characteristics.
- Examine industrial network baselines.
- Evaluate passive OT monitoring approaches.
- Develop additional protocol-aware detection scenarios.

### 8.2 Advanced Detection Engineering

Potential improvements:

- Develop additional Wazuh detection rules.
- Improve Suricata signatures.
- Reduce false-positive alerts.
- Develop detection coverage analysis.
- Correlate endpoint and network events.
- Create repeatable detection validation evidence.

### 8.3 Industrial Threat Modelling

Potential improvements:

- Study MITRE ATT&CK for ICS.
- Map representative threats to industrial processes.
- Develop attack-path analysis.
- Evaluate potential process and business impacts.
- Improve threat-informed defensive recommendations.

### 8.4 Identity and Access Management

Potential improvements:

- Develop privileged access management scenarios.
- Examine role-based access control.
- Study multi-factor authentication for remote access.
- Document vendor access governance.
- Evaluate access review procedures.

### 8.5 Vulnerability and Configuration Management

Potential improvements:

- Develop an OT vulnerability management methodology.
- Document asset-specific patch considerations.
- Introduce configuration baselines.
- Develop secure change management procedures.
- Evaluate compensating controls for systems that cannot be patched.

### 8.6 Advanced Incident Response

Potential improvements:

- Develop more detailed investigation procedures.
- Improve evidence collection workflows.
- Build IT/OT incident correlation scenarios.
- Conduct controlled tabletop exercises.
- Develop incident metrics and lessons-learned tracking.

### 8.7 Business Continuity and Recovery

Potential improvements:

- Perform authorised laboratory restoration exercises.
- Validate backup integrity.
- Test recovery dependencies.
- Document actual restoration results.
- Refine illustrative recovery objectives using measured evidence.

### 8.8 Security Governance

Potential improvements:

- Expand ISO/IEC 27001 control assessment.
- Improve IEC 62443 zone and conduit analysis.
- Develop supplier security assessments.
- Improve evidence management.
- Introduce management-level security metrics.

## 9. Professional Skills Demonstrated

This project provides an opportunity to demonstrate and develop knowledge across several cybersecurity domains.

| Domain | Relevant Skills |
|---|---|
| Industrial Cybersecurity | IT/OT security principles and industrial architecture |
| Network Security | Segmentation and communication analysis |
| SOC Operations | Security monitoring and alert investigation |
| Detection Engineering | SIEM and IDS detection logic |
| Incident Response | Incident classification and response planning |
| Governance and Risk | Risk assessment and treatment planning |
| Security Standards | ISO 27001 and IEC 62443 mapping |
| Business Continuity | BIA, disaster recovery and backup planning |
| Technical Documentation | Architecture, procedures and reporting |
| Evidence Management | Validation records and traceability |

These are areas addressed by the project, not claims of professional experience or proficiency beyond the work actually completed.

## 10. Overall Project Assessment

The project brings together industrial network architecture, asset management, risk assessment, laboratory security technologies, threat detection, incident response, security governance and business continuity.

Its main contribution is the integration of these areas into one coherent industrial cybersecurity portfolio.

The quality of the completed project should ultimately be evaluated using:

- Technical correctness.
- Documentation quality.
- Architecture consistency.
- Practical implementation.
- Detection effectiveness.
- Validation evidence.
- Accuracy of security recommendations.
- Transparency about limitations.

A strong portfolio should demonstrate both an understanding of cybersecurity concepts and the ability to apply them through practical, evidence-based work.

## 11. Final Conclusion

Industrial cybersecurity is an important part of protecting modern manufacturing environments.

The integration of enterprise IT, industrial control systems, operational technology and business services creates security challenges that require a coordinated approach.

This project demonstrates an educational approach to understanding those challenges through industrial architecture design, asset management, risk assessment, security monitoring, incident response, governance and business continuity planning.

It also highlights an important principle: industrial cybersecurity must protect the organisation without compromising personnel safety, process integrity or operational availability.

The project provides a foundation for further practical learning in Industrial Cybersecurity, OT Security, Security Operations and Governance, Risk and Compliance.

The next stage of development should focus on implementing selected laboratory components, validating detection scenarios, collecting genuine technical evidence and refining the project based on observed results.

## 12. Author

**Durvank Shashank Mhatre**

Industrial Cybersecurity | IT/OT Security | SOC | GRC

---

**End of Document**
