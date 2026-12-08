# Standards and Framework Overview

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Standards and Framework Overview |
| Document ID | GRC-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

This document introduces the cybersecurity standards and frameworks referenced throughout the Industrial Cybersecurity for Steel Manufacturing project.

The objective is to understand how different standards and frameworks contribute to information security governance, enterprise cybersecurity risk management and industrial control system security.

The project considers the following references:

1. ISO/IEC 27001:2022
2. ISO/IEC 27002:2022
3. IEC 62443 Series
4. NIST Cybersecurity Framework (CSF) 2.0
5. NIST SP 800-82 Rev. 3

These references are considered together because the fictional organisation operates both enterprise IT systems and industrial OT environments.

## 3. Why Multiple Standards and Frameworks Are Relevant

A steel manufacturing organisation faces cybersecurity risks that extend beyond conventional office IT infrastructure.

Examples include:

- Compromised employee and administrator accounts.
- Enterprise ransomware.
- Unauthorised remote access.
- Inadequate IT/OT network segmentation.
- Industrial network communication disruption.
- Unauthorised engineering workstation activity.
- PLC configuration manipulation.
- SCADA and HMI service disruption.
- Loss of industrial security monitoring.
- Backup infrastructure compromise.

A single framework may not provide every requirement and technical consideration needed to address these risks.

This project therefore uses complementary references:

| Reference | Main Contribution |
|---|---|
| ISO/IEC 27001 | Information security management system requirements and governance |
| ISO/IEC 27002 | Guidance for selecting and implementing information security controls |
| IEC 62443 | Industrial automation and control systems cybersecurity |
| NIST CSF 2.0 | Organisation-wide cybersecurity risk management outcomes |
| NIST SP 800-82 Rev. 3 | Technical and operational technology security guidance |

The references are complementary, not interchangeable. A mapping between them does not automatically demonstrate compliance with any of them.

## 4. ISO/IEC 27001:2022

### 4.1 Overview

ISO/IEC 27001:2022 is an international standard that specifies requirements for establishing, implementing, maintaining and continually improving an Information Security Management System (ISMS).

An ISMS provides an organised approach to managing information security risks through governance, policies, risk assessment, security controls, monitoring and continual improvement.

### 4.2 Main Areas

The standard includes requirements relating to:

- Organisational context.
- Leadership and management commitment.
- Information security planning.
- Support and resources.
- Operational security management.
- Performance evaluation.
- Continual improvement.

Its Annex A provides a reference set of information security controls.

The 2022 edition organises 93 Annex A controls into four themes:

| Theme | General Focus |
|---|---|
| Organisational Controls | Governance, policies, responsibilities, supplier relationships and security management |
| People Controls | Personnel responsibilities, awareness and employment-related security |
| Physical Controls | Physical access, equipment and environmental protection |
| Technological Controls | Access management, authentication, logging, monitoring, network and system security |

### 4.3 Application to SteelWorks Manufacturing Ltd.

The project uses ISO/IEC 27001:2022 as the principal information security governance reference.

Example applications include:

- Defining information security responsibilities.
- Maintaining an IT/OT asset inventory.
- Conducting cybersecurity risk assessments.
- Managing privileged access.
- Establishing incident response procedures.
- Protecting backups.
- Monitoring security events.
- Managing third-party access.
- Maintaining security documentation.
- Reviewing security control effectiveness.

### 4.4 Project Mapping

The project will map relevant ISO/IEC 27001:2022 requirements and Annex A controls to:

- Registered IT and OT assets.
- Identified cybersecurity risks.
- Proposed network security architecture.
- Security monitoring capabilities.
- Incident response procedures.
- Business continuity arrangements.

**Important:** A control appearing in project documentation does not mean it has been implemented or that the organisation conforms to ISO/IEC 27001.

## 5. ISO/IEC 27002:2022

### 5.1 Overview

ISO/IEC 27002:2022 provides guidance on information security controls and their implementation.

It supports organisations in understanding and applying security controls within their information security management activities.

ISO/IEC 27001 specifies ISMS requirements, whereas ISO/IEC 27002 provides control guidance.

ISO/IEC 27002 is not a standalone certification standard.

### 5.2 Main Control Themes

ISO/IEC 27002:2022 uses the same four broad control themes:

1. Organisational Controls.
2. People Controls.
3. Physical Controls.
4. Technological Controls.

### 5.3 Application to SteelWorks Manufacturing Ltd.

Examples of areas where ISO/IEC 27002 guidance is relevant include:

| Security Area | Example Application |
|---|---|
| Asset Management | Maintaining an accurate IT/OT asset register |
| Access Control | Restricting access according to job responsibilities |
| Identity Management | Managing employee and administrator identities |
| Authentication | Protecting privileged and remote access |
| Logging | Collecting and retaining relevant security events |
| Monitoring | Reviewing suspicious system and network activity |
| Incident Management | Establishing documented incident response procedures |
| Backup | Protecting backup information and recovery capabilities |
| Supplier Security | Managing third-party and vendor access |
| Change Management | Controlling changes to systems and configurations |
| Network Security | Protecting enterprise and industrial network boundaries |

### 5.4 Project Mapping

ISO/IEC 27002 guidance will help explain why proposed controls are necessary and how they may be implemented.

The project will use this guidance to strengthen the control recommendations documented in the risk treatment plan and security architecture.

## 6. IEC 62443 Series

### 6.1 Overview

The IEC 62443 series addresses cybersecurity for Industrial Automation and Control Systems (IACS).

It is particularly relevant to manufacturing environments where industrial equipment, control systems, engineering workstations and operational networks must be protected.

Unlike a general enterprise information security reference, IEC 62443 addresses industrial cybersecurity considerations across asset owners, service providers, system integrators and product suppliers.

### 6.2 Important IEC 62443 Publications

The project will focus on the following parts as relevant to its educational scope.

| Standard | General Subject | Project Relevance |
|---|---|---|
| IEC 62443-2-1 | Establishing an IACS cybersecurity management system | OT security governance and programme management |
| IEC 62443-2-4 | Security programme requirements for IACS service providers | Vendor and service provider security |
| IEC 62443-3-2 | Security risk assessment and system design for IACS | Industrial risk assessment and zones and conduits |
| IEC 62443-3-3 | System security requirements and security levels | Technical security requirements for industrial systems |
| IEC 62443-4-1 | Secure product development lifecycle requirements | Secure development practices for industrial products |
| IEC 62443-4-2 | Technical security requirements for IACS components | Security capabilities of industrial components |

The listed publications address different responsibilities and system layers. They should not be treated as one interchangeable checklist.

### 6.3 Important Industrial Security Concepts

The project considers the following concepts.

**Zones**

A zone is a logical or physical grouping of industrial assets that share common security requirements.

Example project zones:

- Enterprise IT Zone.
- Industrial DMZ Zone.
- OT Operations Zone.
- Supervisory Control Zone.
- Basic Control Zone.

**Conduits**

Conduits represent controlled communication paths between zones.

Examples include:

- Corporate IT to Industrial DMZ communication.
- Industrial DMZ to OT operations communication.
- Approved supervisory-to-control communication.

**Security Levels**

IEC 62443 uses security levels to express the degree of protection required against defined threat capabilities.

Security levels must be determined through an appropriate risk assessment and system-specific evaluation.

This project will not assign official IEC 62443 security levels to real industrial systems.

**Defence in Depth**

Industrial cybersecurity should use multiple layers of protection rather than depending on a single security device or control.

Examples include:

- Network segmentation.
- Access control.
- Authentication.
- Monitoring.
- Secure remote access.
- Change management.
- Backup and recovery.

### 6.4 Application to SteelWorks Manufacturing Ltd.

IEC 62443 concepts will be used to examine:

- Industrial network segmentation.
- OT Security Gateway responsibilities.
- Industrial DMZ design.
- Remote engineering access.
- Vendor access governance.
- Industrial asset security.
- Control system protection.
- OT risk assessment.
- Security monitoring.
- Industrial incident response.

The project will use a Purdue-inspired architecture as a reference design. It will not assume that every real industrial environment must follow an identical architecture.

## 7. NIST Cybersecurity Framework 2.0

### 7.1 Overview

The NIST Cybersecurity Framework (CSF) 2.0 provides a structured approach for understanding, assessing, prioritising and communicating cybersecurity risk.

It can be applied across different industries and organisation sizes.

The framework organises cybersecurity outcomes into six core functions.

### 7.2 Six Core Functions

| Function | Purpose | SteelWorks Example |
|---|---|---|
| Govern | Establish cybersecurity strategy, oversight and responsibilities | Security policies, risk ownership and vendor governance |
| Identify | Understand assets, business context and cybersecurity risks | IT/OT asset inventory and risk register |
| Protect | Implement safeguards to reduce cybersecurity risk | Access control, segmentation and backup protection |
| Detect | Identify potential cybersecurity incidents | Wazuh alerts and Suricata monitoring |
| Respond | Take action when cybersecurity incidents occur | Incident response procedures and playbooks |
| Recover | Restore affected services and improve resilience | Backup restoration and business continuity |

### 7.3 Application to SteelWorks Manufacturing Ltd.

The project will use NIST CSF 2.0 to organise cybersecurity activities across enterprise IT and industrial OT.

Examples include:

- Govern: Define accountability and security responsibilities.
- Identify: Maintain asset and risk registers.
- Protect: Recommend network segmentation and privileged access controls.
- Detect: Design monitoring and detection use cases.
- Respond: Develop incident handling procedures.
- Recover: Document recovery and business continuity requirements.

### 7.4 Project Mapping

The project will map its existing architecture, risk assessment, detection and incident response documentation to the six NIST CSF 2.0 functions.

The mapping is intended to show how the project's security activities support the framework's outcomes. It is not a formal CSF assessment.

## 8. NIST SP 800-82 Rev. 3

### 8.1 Overview

NIST Special Publication 800-82 Rev. 3 provides guidance for securing operational technology environments.

It addresses the unique security requirements of OT systems, including their performance, reliability, availability and safety considerations.

### 8.2 Important Areas

The project uses this publication as a technical reference for:

- OT system architecture.
- Industrial network segmentation.
- OT security risk management.
- Access control.
- Remote access security.
- Industrial monitoring.
- Vulnerability management.
- Incident response.
- OT system recovery.
- Safety and operational considerations.

### 8.3 Application to SteelWorks Manufacturing Ltd.

Examples include:

- Protecting SCADA and HMI environments.
- Restricting access to engineering workstations.
- Controlling communication between IT and OT.
- Monitoring industrial network activity.
- Avoiding disruptive vulnerability scanning.
- Coordinating incident response with OT Operations.
- Validating recovery before returning systems to operation.

NIST SP 800-82 Rev. 3 is used as technical guidance, not as a certification standard.

## 9. Comparison of Standards and Frameworks

| Reference | Primary Focus | Main Project Use |
|---|---|---|
| ISO/IEC 27001:2022 | ISMS requirements | Security governance and management |
| ISO/IEC 27002:2022 | Security control guidance | Control selection and implementation guidance |
| IEC 62443 | Industrial control system security | OT security architecture and technical requirements |
| NIST CSF 2.0 | Cybersecurity risk management | Organising security outcomes |
| NIST SP 800-82 Rev. 3 | OT security guidance | Technical OT protection and operational considerations |

### 9.1 Practical Example

Consider the risk of unauthorised remote access to an industrial engineering workstation.

Different references contribute different perspectives:

| Reference | Contribution |
|---|---|
| ISO/IEC 27001 | Establishes the management and risk governance context |
| ISO/IEC 27002 | Provides relevant access control and remote access guidance |
| IEC 62443 | Provides industrial cybersecurity requirements and considerations |
| NIST CSF 2.0 | Organises the related Govern, Identify, Protect, Detect and Respond outcomes |
| NIST SP 800-82 Rev. 3 | Provides OT-specific technical and operational guidance |

Together, these references help develop a more complete security approach.

## 10. Standards Application Strategy

The project will use the references according to the following approach:

| Activity | Primary Reference | Supporting Reference |
|---|---|---|
| Information security governance | ISO/IEC 27001 | NIST CSF 2.0 |
| Enterprise security controls | ISO/IEC 27002 | ISO/IEC 27001 |
| Industrial security architecture | IEC 62443 | NIST SP 800-82 |
| Industrial risk assessment | IEC 62443-3-2 | NIST SP 800-82 |
| Industrial system security requirements | IEC 62443-3-3 | NIST SP 800-82 |
| Security monitoring | ISO/IEC 27002 | NIST CSF 2.0 |
| Incident response | ISO/IEC 27001 and ISO/IEC 27002 | NIST CSF 2.0 and NIST SP 800-82 |
| Business continuity | ISO/IEC 27001 and relevant control guidance | NIST CSF 2.0 |

This table identifies the project's preferred reference points. It does not imply that each listed publication independently establishes every requirement for the activity.

## 11. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- This document is an educational standards overview.
- No formal certification or conformity assessment has been performed.
- No real manufacturing environment has been assessed.
- Control mappings are based on the project's proposed architecture and documentation.
- Actual applicability must be determined through an organisation-specific assessment.
- Exact requirements and implementation guidance must be obtained from the official standards.
- No copyrighted standards text is reproduced in this document.

## 12. References

1. ISO/IEC 27001:2022 – Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 – Information Security Controls: https://www.iso.org/standard/75652.html
3. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
5. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final

## 13. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial standards and framework overview | Durvank Shashank Mhatre |

---

**End of Document**
