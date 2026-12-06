# Project Assumptions, Limitations and Disclaimer

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Project Assumptions, Limitations and Disclaimer |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Author | Durvank Shashank Mhatre |
| Version | 1.0 |
| Status | Initial Draft |
| Classification | Public Portfolio Documentation |

---

## 2. Purpose

This document defines the assumptions, limitations, ethical considerations and disclaimers applicable to the Industrial Cybersecurity for Steel Manufacturing project.

It establishes the boundaries within which the project is designed, documented, implemented and evaluated.

The purpose is to ensure that the project is presented accurately as an independent educational cybersecurity portfolio and that its findings are not misrepresented as results from a real industrial facility.

---

## 3. Fictional Organisation Disclaimer

**SteelWorks Manufacturing Ltd.** is an entirely fictional organisation created exclusively for this educational project.

The organisation, its departments, manufacturing operations, IT infrastructure, OT infrastructure, assets, network architecture, security controls and operational scenarios are illustrative.

They do not represent the actual infrastructure, internal operations, security arrangements or confidential information of any real manufacturing organisation.

Any resemblance to an existing company, organisation or facility is coincidental.

---

## 4. Project Independence and Affiliation

This project is independently developed by **Durvank Shashank Mhatre** for educational, research and professional portfolio purposes.

It is not:

- An official project of JSW Steel or any other manufacturing company.
- Commissioned, sponsored or endorsed by any real organisation.
- An official security assessment of an industrial facility.
- Based on confidential company information.
- An authorised representation of any organisation's internal cybersecurity programme.

References to real companies, technologies, standards or industrial practices, where present, are intended for educational discussion only.

---

## 5. Project Assumptions

The project uses the following assumptions to establish a consistent simulated environment.

### 5.1 Organisational Assumptions

- SteelWorks Manufacturing Ltd. operates as a fictional integrated steel manufacturing organisation.
- The organisation has representative corporate IT and industrial OT environments.
- Manufacturing operations depend on industrial control systems and supporting infrastructure.
- Different departments have different information and system access requirements.
- The organisation has business continuity and cybersecurity responsibilities.

### 5.2 Manufacturing Assumptions

- The manufacturing process is based on a simplified integrated steel production model.
- The process includes raw material handling, iron making, steel making, continuous casting, rolling and finishing, quality control, and dispatch.
- Actual manufacturing processes and equipment may differ between industrial facilities.
- The process model is used to explain cybersecurity dependencies and operational risks.

### 5.3 Technology Assumptions

- IT and OT assets are representative educational examples.
- PLCs, SCADA systems, HMIs, historians and engineering workstations are considered as part of the simulated OT environment.
- Wazuh, Suricata and Wireshark are used for relevant security monitoring and analysis activities.
- OpenPLC or another suitable simulator may be used to demonstrate industrial control concepts.
- Virtual machines and simulated environments do not fully reproduce the behaviour of a production industrial control system.

### 5.4 Security Assumptions

- Cybersecurity risks are evaluated using a documented project methodology.
- Risk ratings are estimates based on stated assumptions and available information.
- Security controls are evaluated according to their documented purpose and available evidence.
- Proposed controls are not automatically considered implemented.
- Technical validation is limited to the capabilities of the educational laboratory.

---

## 6. Technical and Environmental Limitations

The project is developed in a virtual laboratory environment.

The following limitations apply:

### 6.1 Simulation Limitations

Virtualised systems and industrial simulators cannot fully reproduce:

- Physical manufacturing equipment.
- Real industrial network traffic at production scale.
- Physical process behaviour.
- Industrial safety instrumented systems.
- Real-time control constraints.
- Complex industrial equipment dependencies.
- Actual production availability requirements.

Laboratory results should therefore be interpreted within the context of the simulated environment.

### 6.2 Network Architecture Limitations

The proposed network architecture is a conceptual security design.

It does not represent an actual deployed manufacturing network.

Actual industrial architecture depends on operational requirements, engineering design, equipment capabilities, safety requirements and organisational risk assessments.

### 6.3 Monitoring and Detection Limitations

Detection capabilities depend on:

- Available telemetry.
- Log quality and completeness.
- Network visibility.
- Detection rule accuracy.
- Tool configuration.
- Test scenario design.

A successful laboratory detection test does not establish that the same detection capability would identify every equivalent incident in a real production environment.

### 6.4 Risk Assessment Limitations

The risk assessment is based on a fictional organisation and representative assets.

Risk ratings and treatment recommendations are educational estimates. They are not based on a real organisation's verified threat intelligence, vulnerabilities, operational data or business impact analysis.

---

## 7. Ethical and Safety Boundaries

Industrial cybersecurity activities can affect physical processes, equipment availability and human safety.

For this reason, the project follows strict ethical and technical boundaries.

The following restrictions apply:

1. No unauthorised access to real industrial systems.
2. No scanning of real manufacturing networks.
3. No penetration testing against production infrastructure.
4. No modification of real PLC logic or industrial configurations.
5. No disruption of live manufacturing processes.
6. No collection or publication of confidential industrial information.
7. No use of real company credentials, network addresses or sensitive configurations.
8. No connection of the educational laboratory to live industrial control networks.

All technical experiments must remain within an isolated and controlled laboratory environment.

Any activity involving systems outside the laboratory requires explicit authorisation from the relevant system owner and must comply with applicable laws, safety requirements and organisational procedures.

---

## 8. Standards and Framework Disclaimer

The project references recognised cybersecurity standards and frameworks, including:

- ISO/IEC 27001:2022.
- ISO/IEC 27002:2022.
- ISA/IEC 62443 series.
- NIST Cybersecurity Framework 2.0.
- NIST SP 800-82 Rev. 3.

These references are used to guide educational research, security design and control mapping.

Their inclusion does not mean that:

- SteelWorks Manufacturing Ltd. is certified against any standard.
- A formal certification audit has been performed.
- Every requirement of a referenced standard has been implemented.
- An independent compliance assessment has been completed.
- The project guarantees compliance with any regulatory requirement.

Any control mapping or gap analysis produced as part of this project is an independent educational exercise.

---

## 9. Evidence and Reporting Integrity

The project will maintain a clear distinction between proposed designs, documented activities, implemented configurations and validated results.

The following principles apply:

| Classification | Meaning |
|---|---|
| Proposed | A design or control recommendation has been developed. |
| Documented | The relevant process, configuration or design has been recorded. |
| Implemented | The configuration or control has been deployed in the laboratory. |
| Tested | The implementation has undergone a defined test. |
| Validated | The test results have been reviewed against documented acceptance criteria. |

Project reports, screenshots, diagrams and technical findings must accurately represent the work performed.

No unverified claims of implementation, detection capability, security effectiveness or compliance will be presented as established results.

Evidence must not expose passwords, authentication tokens, private keys, personal information or confidential data.

---

## 10. Intellectual Property and Third-Party Technologies

The project may refer to or use third-party technologies, tools, documentation, standards and software.

Examples include:

- VMware Workstation Pro.
- Wazuh.
- Suricata.
- Wireshark.
- OpenPLC.
- Microsoft Windows.
- Ubuntu.
- Git and GitHub.

All third-party products, trademarks, documentation and associated intellectual property remain the property of their respective owners.

Their inclusion does not imply sponsorship, partnership or endorsement.

Third-party software must be used in accordance with its applicable licence terms.

The project's own documentation, diagrams and original configurations are subject to the repository's applicable licence, where stated.

---

## 11. Legal and Regulatory Considerations

This project is intended for lawful educational and portfolio purposes.

All activities must comply with applicable laws, regulations, software licensing requirements and authorised-use restrictions.

The project author does not claim that the documentation constitutes legal advice, a formal security certification, an independent audit or a guarantee of security.

Organisations implementing industrial cybersecurity measures should conduct appropriate engineering, operational, safety, legal and security reviews before deploying changes in production environments.

---

## 12. Limitation of Responsibility

The project is provided for educational and informational purposes.

The architecture designs, risk assessments, security recommendations, detection examples and recovery suggestions are illustrative and must not be treated as production-ready instructions without appropriate professional review and validation.

No guarantee is made that the project documentation or laboratory configurations will prevent, detect or resolve every cybersecurity threat.

Any use of the project materials in a real operational environment requires independent assessment and authorisation.

---

## 13. Final Disclaimer

**Industrial Cybersecurity for Steel Manufacturing** is an independent educational portfolio project developed by Durvank Shashank Mhatre using a fictional organisation named SteelWorks Manufacturing Ltd.

The project is not affiliated with, endorsed by or based on confidential information from JSW Steel or any other real manufacturing organisation.

All organisational information, manufacturing scenarios, architecture designs, asset inventories, risk assessments and security exercises are illustrative unless explicitly identified and supported by independent evidence.

All laboratory testing is intended to be conducted in an isolated and authorised environment.

The project demonstrates educational research, technical experimentation and cybersecurity documentation. It does not constitute a formal industrial security audit, certification assessment or production security implementation.

---

## 14. References

1. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001 — Information Security Management Systems: https://www.iso.org/standard/27001

---

## 15. Document Review and Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 06 December 2026 | Initial document creation. | Durvank Shashank Mhatre |

---

**End of Document**
