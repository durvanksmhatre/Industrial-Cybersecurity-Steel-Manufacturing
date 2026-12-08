# Executive Summary — Industrial Cybersecurity for Steel Manufacturing

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Executive Summary |
| Document ID | FR-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Project Summary |

---

## 2. Executive Overview

Industrial manufacturing environments increasingly depend on interconnected Information Technology (IT) and Operational Technology (OT) systems to support production, process monitoring, engineering, business operations and organisational decision-making.

This connectivity creates important cybersecurity challenges. A disruption affecting enterprise infrastructure, industrial networks, control systems or supporting services may affect manufacturing availability, operational visibility, business continuity and organisational resilience.

The **Industrial Cybersecurity for Steel Manufacturing** project presents a structured cybersecurity assessment and security design exercise for a fictional integrated steel manufacturing organisation, SteelWorks Manufacturing Ltd.

The project explores how an industrial organisation can approach cybersecurity across enterprise IT, industrial OT, security monitoring, incident response, governance, risk management and business continuity.

It combines industrial network architecture, representative asset management, cybersecurity risk assessment, an isolated security laboratory design, threat detection engineering, incident response planning, security framework mapping and recovery planning.

The project is independently developed as an educational and professional portfolio initiative. It does not represent an assessment of JSW Steel or any other real manufacturing organisation.

## 3. Project Purpose

The primary purpose is to demonstrate an understanding of cybersecurity challenges in industrial manufacturing and develop a structured approach to managing risks across interconnected IT and OT environments.

The project focuses on five major objectives:

1. **Protect industrial environments:** Develop a Purdue-inspired IT/OT architecture with controlled communication boundaries and network segmentation.
2. **Identify and manage risks:** Establish an asset inventory, identify representative threats and vulnerabilities, and develop a risk treatment approach.
3. **Improve threat detection:** Design security monitoring and detection use cases using Wazuh, Suricata and supporting analysis tools.
4. **Strengthen incident response:** Develop procedures for handling enterprise and industrial cybersecurity incidents while prioritising operational safety.
5. **Improve organisational resilience:** Establish business continuity, disaster recovery, backup protection and recovery validation arrangements.

## 4. Organisation and Environment

The project uses a fictional integrated steel manufacturing organisation.

Its representative manufacturing process includes:

1. Raw Material Handling
2. Iron Making
3. Steel Making
4. Continuous Casting
5. Rolling and Finishing
6. Quality Control
7. Warehouse and Dispatch

The supporting technology environment includes:

- Enterprise resource planning systems.
- Identity and access management infrastructure.
- Business and application servers.
- Industrial network infrastructure.
- Programmable Logic Controllers (PLCs).
- Supervisory Control and Data Acquisition (SCADA) systems.
- Human-Machine Interfaces (HMIs).
- Industrial historians.
- Security monitoring infrastructure.
- Backup and recovery systems.

The architecture is conceptual and does not represent an actual steel plant design.

## 5. Industrial Network Security Approach

The project develops a Purdue-inspired reference architecture to organise the relationship between enterprise IT and industrial OT environments.

The proposed architecture considers:

- Enterprise IT separation.
- Controlled IT/OT communication.
- Industrial DMZ.
- OT Security Gateway.
- Industrial operations networks.
- SCADA and HMI environments.
- PLC and controller environments.
- Physical process and field-device considerations.

Key security principles include:

- Network segmentation.
- Defence in depth.
- Least privilege.
- Controlled remote access.
- Multi-factor authentication where supported.
- Restricted vendor connectivity.
- Network monitoring.
- Secure configuration management.
- Controlled change management.
- Availability and operational safety.

The architecture is a conceptual security design, not a validated production network configuration.

## 6. Asset Management and Risk Assessment

The project establishes a representative inventory of **31 IT, OT, network, security and infrastructure assets**.

Assets are documented according to their categories, ownership functions, business importance, dependencies and confidentiality, integrity and availability requirements.

A qualitative 5×5 risk assessment methodology is used to evaluate representative cybersecurity scenarios.

The methodology considers:

- Threat identification.
- Vulnerability identification.
- Likelihood.
- Business and operational impact.
- Inherent risk.
- Risk treatment.
- Target residual risk.
- Risk ownership and acceptance.

The risk register contains 15 illustrative cybersecurity risk scenarios.

These scenarios explore concerns such as:

- Ransomware affecting enterprise services.
- Compromised privileged accounts.
- Unauthorised remote access.
- Weak IT/OT segmentation.
- Industrial network disruption.
- Insecure engineering access.
- Backup compromise.
- Insufficient security monitoring.

All risk ratings are illustrative assessments for the fictional organisation, not measured risks from a real manufacturing facility.

## 7. Security Laboratory and Technical Approach

The project proposes an isolated virtual security laboratory to demonstrate relevant cybersecurity monitoring and industrial security concepts.

The proposed technology stack includes:

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtualisation platform |
| Wazuh | Security monitoring and event analysis |
| Suricata | Network intrusion detection |
| Wireshark | Network traffic analysis |
| OpenPLC | Simulated industrial control environment |
| Windows VM | Representative enterprise endpoint |
| Ubuntu VM | Linux-based security infrastructure |
| draw.io | Architecture and network diagrams |
| GitHub | Documentation and project version control |

The proposed laboratory uses controlled virtual networking to separate enterprise, monitoring, OT and management environments.

The design prioritises isolation and avoids testing against real production industrial equipment.

Deployment, configuration and validation must be supported by actual laboratory evidence before being described as completed.

## 8. Threat Detection and Security Monitoring

The project develops a proposed detection engineering approach for representative enterprise and industrial security scenarios.

It includes:

- Threat detection strategy.
- Twelve representative detection use cases.
- Proposed Wazuh detection rules.
- Proposed Suricata detection rules.
- Log source identification.
- Event mapping.
- Alert triage procedures.
- Investigation methodology.
- Detection validation scenarios.
- Detection coverage mapping.

The detection approach considers suspicious authentication activity, privileged account misuse, network communication anomalies, monitoring failures and other relevant security events.

Detection rules require validation against the actual installed software versions, available telemetry and laboratory environment.

A written detection rule does not by itself demonstrate successful detection.

## 9. Incident Response Framework

The project establishes a proposed incident response framework covering preparation, identification, analysis, containment, eradication, recovery and post-incident improvement.

Eight representative incident response playbooks address:

1. Ransomware incident.
2. Compromised user or privileged account.
3. Unauthorised remote access.
4. Suspicious industrial network communication.
5. Suspected PLC configuration manipulation.
6. SCADA/HMI service disruption.
7. Backup infrastructure compromise.
8. Security monitoring failure.

The framework emphasises coordination between cybersecurity, IT infrastructure, OT operations, engineering, management and business functions.

A critical principle is that containment decisions involving industrial systems must consider operational safety and be approved by authorised personnel.

## 10. Security Standards and Framework Mapping

The project maps proposed security practices to recognised standards and frameworks.

| Standard / Framework | Project Application |
|---|---|
| ISO/IEC 27001:2022 | Information security management and control mapping |
| ISO/IEC 27002:2022 | Security control guidance |
| ISA/IEC 62443 | Industrial automation and control systems security |
| NIST Cybersecurity Framework 2.0 | Govern, Identify, Protect, Detect, Respond and Recover |
| NIST SP 800-82 Rev. 3 | Operational Technology security guidance |

The mapping supports structured security analysis and identifies areas for potential improvement.

It does not establish certification, formal compliance or successful implementation of every mapped control.

## 11. Business Continuity and Disaster Recovery

The project recognises that industrial cybersecurity must support organisational resilience and manufacturing continuity.

The business continuity section includes:

- Business Impact Analysis.
- Critical manufacturing process mapping.
- Business continuity policy.
- Business continuity plan.
- Disaster recovery plan.
- Backup and restoration strategy.
- Recovery priorities and objectives.
- Business continuity exercise scenarios.
- Recovery validation and evidence framework.

The recovery approach considers the dependencies between manufacturing processes, enterprise applications, industrial systems, network infrastructure, backup services and security monitoring.

Recovery objectives included in the supporting documents are illustrative planning assumptions and are not approved or measured recovery commitments.

## 12. Key Security Observations and Improvement Priorities

The project identifies several important areas that a fictional steel manufacturing organisation should consider when developing its cybersecurity programme.

### 12.1 IT/OT Network Segmentation

Enterprise and industrial environments should have clearly defined security boundaries, approved communication pathways and appropriate monitoring.

### 12.2 Privileged Access Management

Administrative and engineering access should be controlled through least privilege, authentication safeguards, approval processes and accountability.

### 12.3 Industrial Remote Access

Vendor and employee remote access should use controlled access paths, appropriate authentication, session monitoring and documented authorisation.

### 12.4 OT Asset Visibility

Maintaining an accurate inventory of industrial assets, ownership and dependencies supports risk assessment, vulnerability management and incident response.

### 12.5 Threat Detection

Security monitoring should account for enterprise and industrial environments while considering the limitations of OT telemetry and network visibility.

### 12.6 Backup and Recovery Protection

Recovery sources should be protected from unauthorised modification and verified before being used to restore critical systems.

### 12.7 Incident Response Coordination

Incident response procedures should clearly define responsibilities across IT, OT, cybersecurity, engineering, manufacturing and management.

### 12.8 Governance and Control Validation

Security policies and mapped controls should be supported by implementation evidence, testing and appropriate management oversight.

These are proposed improvement priorities derived from the project's fictional design and illustrative assessments. They are not confirmed findings from a real organisation.

## 13. Consolidated Recommendations

The following recommendations represent the proposed security improvement priorities for the fictional organisation.

| Priority | Recommendation | Expected Benefit |
|---|---|---|
| Critical | Establish controlled IT/OT network boundaries | Reduce unnecessary connectivity and limit attack paths |
| Critical | Protect essential industrial operations and safety processes | Support safe and resilient manufacturing |
| High | Strengthen privileged and remote access management | Reduce unauthorised access risks |
| High | Improve OT asset inventory and ownership | Improve asset visibility and risk management |
| High | Establish centralised security monitoring | Improve threat visibility and investigation |
| High | Develop IT/OT incident response procedures | Improve cross-functional incident coordination |
| High | Protect and validate critical backups | Improve recovery resilience |
| Medium | Improve security awareness and engineering access practices | Reduce avoidable security weaknesses |
| Medium | Conduct authorised recovery and continuity exercises | Evaluate preparedness and identify gaps |
| Medium | Maintain security control evidence and validation records | Improve governance and accountability |

Priorities are proposed planning recommendations, not approved organisational commitments.

## 14. Project Deliverables

The project produces a consolidated portfolio of documentation and proposed technical artefacts covering:

- Project charter and scope.
- Industrial network architecture.
- Editable architecture diagram.
- Asset register and classification.
- Risk assessment and treatment documentation.
- Security laboratory architecture and configuration guidance.
- Threat detection strategy and proposed rules.
- Incident response policy, procedures and playbooks.
- Security standards and framework mapping.
- Business continuity and disaster recovery documentation.
- Recovery validation and evidence templates.
- Management-oriented final reporting.

Technical artefacts should be accompanied by genuine laboratory results and supporting evidence when implementation is completed.

## 15. Project Limitations

This project has been developed using a fictional manufacturing environment and illustrative assumptions.

The following limitations apply:

- No real JSW Steel infrastructure has been accessed or assessed.
- No confidential production information has been used.
- No real industrial network has been scanned or tested.
- No production PLC, SCADA or HMI systems have been modified.
- Proposed detection rules have not been represented as operationally validated unless evidence is separately provided.
- Illustrative risk ratings do not represent actual organisational risk.
- Framework mapping does not constitute formal certification or compliance.
- Proposed recovery objectives do not represent measured recovery performance.
- Actual implementation requires technical validation, management approval and qualified operational oversight.

## 16. Conclusion

The Industrial Cybersecurity for Steel Manufacturing project demonstrates a structured approach to understanding and addressing cybersecurity challenges in interconnected industrial environments.

It brings together industrial architecture, IT/OT segmentation, asset management, risk assessment, security monitoring, detection engineering, incident response, governance and business continuity.

A central theme throughout the project is that industrial cybersecurity must balance confidentiality, integrity and availability while giving particular attention to manufacturing continuity and operational safety.

The project provides a foundation for further practical development through isolated laboratory implementation, evidence collection, detection validation and continued research into Industrial Cybersecurity and IT/OT security.

---

## 17. Author

**Durvank Shashank Mhatre**

Industrial Cybersecurity | IT/OT Security | SOC | GRC

---

**End of Document**
