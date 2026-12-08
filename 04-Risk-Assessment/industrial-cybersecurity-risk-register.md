# Industrial Cybersecurity Risk Register

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Industrial Cybersecurity Risk Register |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |
| Total Risk Scenarios | 15 |

## 2. Purpose

This document records and evaluates representative cybersecurity risks affecting the fictional SteelWorks Manufacturing Ltd. environment.

The risk register consolidates information from:

- Industrial IT/OT asset inventory.
- Asset classification and criticality assessment.
- Asset dependency matrix.
- Industrial network architecture.
- Threat and vulnerability assessment.
- Risk assessment methodology.
- Risk rating matrix.

Each risk scenario includes an affected asset, threat, potential vulnerability, risk description, likelihood, impact, inherent risk score, risk classification, proposed treatment and responsible function.

The register provides a structured foundation for cybersecurity risk prioritisation and treatment planning.

All scenarios are hypothetical and intended for educational portfolio demonstration.

## 3. Risk Assessment Scope

The register covers the following environments:

| Environment | Assessment Coverage |
|---|---|
| Enterprise IT | Identity, enterprise servers, business applications and backup systems. |
| Industrial OT | SCADA, HMI, engineering workstations, PLCs and historians. |
| Network Infrastructure | Network segmentation, Industrial DMZ, OT Security Gateway and remote access. |
| Cybersecurity Systems | SIEM, EDR, IDS and security monitoring. |
| Supporting Infrastructure | Virtualisation, storage, power backup and supporting systems. |

The register uses the 31 representative assets documented in the asset inventory.

## 4. Risk Rating Method

The project uses a qualitative 5 × 5 risk assessment model.

**Inherent Risk Score = Likelihood × Impact**

### Likelihood Scale

| Rating | Level |
|---:|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact Scale

| Rating | Level |
|---:|---|
| 1 | Insignificant |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Score | Risk Level |
|---:|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

The detailed definitions are maintained in `risk-rating-matrix.md`.

The likelihood and impact values in this register are preliminary qualitative judgements based on the hypothetical scenarios. They are not statistically derived probabilities or verified measurements.

## 5. Risk Register Summary

The following table provides an overview of the 15 identified risk scenarios.

| Risk ID | Risk Title | Primary Asset | Likelihood | Impact | Score | Risk Level |
|---|---|---|---:|---:|---:|---|
| R-01 | Enterprise Identity Compromise | SWM-IT-002 | 4 | 4 | 16 | High |
| R-02 | Enterprise Server Ransomware | SWM-IT-003 | 4 | 4 | 16 | High |
| R-03 | Backup Infrastructure Compromise | SWM-IT-008 | 3 | 5 | 15 | High |
| R-04 | Inadequate IT/OT Network Segmentation | SWM-NET-004 | 3 | 5 | 15 | High |
| R-05 | Unauthorised SCADA Access | SWM-OT-003 | 3 | 5 | 15 | High |
| R-06 | HMI Service Disruption | SWM-OT-004 | 3 | 4 | 12 | High |
| R-07 | Engineering Workstation Compromise | SWM-OT-005 | 3 | 5 | 15 | High |
| R-08 | Unauthorised PLC Configuration Changes | SWM-OT-006 | 2 | 5 | 10 | High |
| R-09 | Third-Party Remote Access Compromise | SWM-NET-005 | 3 | 5 | 15 | High |
| R-10 | Security Monitoring Visibility Loss | SWM-SEC-001 | 3 | 4 | 12 | High |
| R-11 | Industrial Historian Data Compromise | SWM-OT-002 | 3 | 3 | 9 | Medium |
| R-12 | Industrial Network Availability Disruption | SWM-NET-002 | 2 | 4 | 8 | Medium |
| R-13 | Exploitation of Legacy OT Technology | SWM-OT-003 | 3 | 5 | 15 | High |
| R-14 | Unauthorised Disclosure of Engineering Information | SWM-OT-005 | 3 | 3 | 9 | Medium |
| R-15 | Virtualisation Infrastructure Compromise | SWM-INF-001 | 3 | 4 | 12 | High |

### 5.1 Risk Distribution

| Risk Level | Number of Risks |
|---|---:|
| Critical | 0 |
| High | 12 |
| Medium | 3 |
| Low | 0 |
| **Total** | **15** |

The absence of Critical ratings in this initial register does not mean the environment is secure. It reflects the illustrative assumptions and selected scenarios used in this portfolio assessment.

## 6. Detailed Risk Register

### R-01 — Enterprise Identity Compromise

| Field | Details |
|---|---|
| Risk ID | R-01 |
| Risk Category | Identity and Access Management |
| Affected Asset | SWM-IT-002 — Active Directory |
| Threat Reference | TH-02 — Credential Compromise |
| Vulnerability Reference | VA-01 — Weak Authentication; VA-02 — Excessive Privileges |
| Risk Description | An attacker could obtain or misuse enterprise credentials and gain unauthorised access to sensitive enterprise resources. |
| Potential Impact | Unauthorised access, privilege abuse, data exposure and disruption of enterprise services. |
| Likelihood | 4 — Likely |
| Impact | 4 — Major |
| Inherent Risk Score | 16 |
| Inherent Risk Level | High |
| Risk Owner | IT Infrastructure Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | MFA for privileged access, least privilege, privileged access management, privileged account reviews, strong authentication policies and identity event monitoring. |

### R-02 — Enterprise Server Ransomware

| Field | Details |
|---|---|
| Risk ID | R-02 |
| Risk Category | Malware and Ransomware |
| Affected Asset | SWM-IT-003 — Enterprise Server |
| Threat Reference | TH-01 — Ransomware |
| Vulnerability Reference | VA-05 — Insufficient Patch Management; VA-06 — Inadequate Endpoint Protection |
| Risk Description | Ransomware could affect an enterprise server through an exploitable weakness or compromised access, disrupting business services and potentially affecting connected resources. |
| Potential Impact | Business service disruption, data unavailability, recovery costs and operational delays. |
| Likelihood | 4 — Likely |
| Impact | 4 — Major |
| Inherent Risk Score | 16 |
| Inherent Risk Level | High |
| Risk Owner | IT Infrastructure Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Endpoint detection and response, security patch management, application control where appropriate, network segmentation, centralised logging and tested recovery procedures. |

### R-03 — Backup Infrastructure Compromise

| Field | Details |
|---|---|
| Risk ID | R-03 |
| Risk Category | Backup and Recovery |
| Affected Asset | SWM-IT-008 — Backup Server; SWM-INF-004 — Backup Storage |
| Threat Reference | TH-10 — Backup Compromise; TH-01 — Ransomware |
| Vulnerability Reference | VA-02 — Excessive Privileges; VA-08 — Inadequate Backup Protection; VA-12 — Insufficient Recovery Validation |
| Risk Description | An attacker could compromise backup administration or storage and delete, encrypt or modify recovery data. |
| Potential Impact | Reduced recovery capability, prolonged service disruption and increased business recovery costs. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | IT Infrastructure Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Immutable or offline backup copies where appropriate, restricted backup administration, MFA, separate backup credentials, backup monitoring and regular restoration testing. |

### R-04 — Inadequate IT/OT Network Segmentation

| Field | Details |
|---|---|
| Risk ID | R-04 |
| Risk Category | Industrial Network Security |
| Affected Asset | SWM-NET-004 — OT Security Gateway; SWM-NET-003 — Industrial DMZ Security Gateway |
| Threat Reference | TH-05 — Network Intrusion |
| Vulnerability Reference | VA-03 — Inadequate Network Segmentation |
| Risk Description | Insufficiently restricted communication between enterprise IT, the Industrial DMZ and OT environments could allow unauthorised access to industrial resources. |
| Potential Impact | Unauthorised access to OT systems, loss of operational visibility and potential disruption of manufacturing activities. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | Network Security Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Zone-based segmentation, deny-by-default boundary policies, approved communication flows, controlled Industrial DMZ services, access reviews and network security monitoring. |

### R-05 — Unauthorised SCADA Access

| Field | Details |
|---|---|
| Risk ID | R-05 |
| Risk Category | Industrial Control System Security |
| Affected Asset | SWM-OT-003 — SCADA Server |
| Threat Reference | TH-05 — Network Intrusion; TH-02 — Credential Compromise |
| Vulnerability Reference | VA-01 — Weak Authentication; VA-03 — Inadequate Network Segmentation; VA-07 — Insufficient Logging |
| Risk Description | An unauthorised user could gain access to the SCADA environment through compromised credentials or inadequate access restrictions. |
| Potential Impact | Loss of supervisory visibility, unauthorised operational actions and disruption of manufacturing activities. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | OT Operations Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Role-based access control, strong authentication, controlled network pathways, secure administration, configuration management and appropriate security event monitoring. |

### R-06 — HMI Service Disruption

| Field | Details |
|---|---|
| Risk ID | R-06 |
| Risk Category | Industrial Availability |
| Affected Asset | SWM-OT-004 — Human-Machine Interface |
| Threat Reference | TH-07 — Denial of Service; TH-11 — Vulnerability Exploitation |
| Vulnerability Reference | VA-05 — Insufficient Patch Management; VA-15 — Unsupported or Legacy Technology |
| Risk Description | A system weakness or availability-related cyber incident could interrupt HMI functionality and affect operator access to supervisory information. |
| Potential Impact | Reduced operator visibility, disruption of operational activities and increased dependence on approved alternative operating procedures. |
| Likelihood | 3 — Possible |
| Impact | 4 — Major |
| Inherent Risk Score | 12 |
| Inherent Risk Level | High |
| Risk Owner | OT Operations Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | System hardening, controlled access, vendor-supported lifecycle management, availability monitoring, tested recovery arrangements and approved operational fallback procedures. |

### R-07 — Engineering Workstation Compromise

| Field | Details |
|---|---|
| Risk ID | R-07 |
| Risk Category | Engineering and Privileged Access |
| Affected Asset | SWM-OT-005 — Engineering Workstation |
| Threat Reference | TH-02 — Credential Compromise; TH-06 — Industrial Configuration Manipulation |
| Vulnerability Reference | VA-01 — Weak Authentication; VA-02 — Excessive Privileges; VA-09 — Weak Change Management |
| Risk Description | An attacker or unauthorised user could compromise an engineering workstation and misuse its access to industrial engineering functions. |
| Potential Impact | Unauthorised configuration changes, loss of engineering integrity and potential disruption of manufacturing operations. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | OT Engineering Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Dedicated engineering accounts, least privilege, controlled software installation, endpoint protection compatible with OT requirements, approved engineering access and configuration change approval. |

### R-08 — Unauthorised PLC Configuration Changes

| Field | Details |
|---|---|
| Risk ID | R-08 |
| Risk Category | Industrial Control Integrity |
| Affected Asset | SWM-OT-006 — Programmable Logic Controller |
| Threat Reference | TH-06 — Industrial Configuration Manipulation |
| Vulnerability Reference | VA-02 — Excessive Privileges; VA-09 — Weak Change Management; VA-15 — Unsupported or Legacy Technology |
| Risk Description | Unauthorised access or inadequate engineering change controls could allow modifications to PLC configurations or control logic. |
| Potential Impact | Unintended industrial control behaviour, manufacturing disruption, equipment damage or potential safety consequences. |
| Likelihood | 2 — Unlikely |
| Impact | 5 — Severe |
| Inherent Risk Score | 10 |
| Inherent Risk Level | High |
| Risk Owner | OT Engineering Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Restricted engineering access, approved configuration changes, configuration backups, change logging, authorised validation and appropriate engineering safeguards. |

### R-09 — Third-Party Remote Access Compromise

| Field | Details |
|---|---|
| Risk ID | R-09 |
| Risk Category | Third-Party and Remote Access Security |
| Affected Asset | SWM-NET-005 — Remote Access Infrastructure |
| Threat Reference | TH-04 — Unauthorised Remote Access; TH-08 — Third-Party Compromise |
| Vulnerability Reference | VA-01 — Weak Authentication; VA-04 — Insecure Remote Access; VA-11 — Inadequate Vendor Governance |
| Risk Description | A compromised supplier account or inadequately controlled remote access arrangement could provide an unauthorised party with access to internal or industrial resources. |
| Potential Impact | Unauthorised system access, information exposure and potential disruption of industrial operations. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | Network Security Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | MFA, approved access requests, time-limited access where practical, controlled jump servers, restricted destinations, session logging and periodic supplier access reviews. |

### R-10 — Security Monitoring Visibility Loss

| Field | Details |
|---|---|
| Risk ID | R-10 |
| Risk Category | Security Monitoring and Detection |
| Affected Asset | SWM-SEC-001 — SIEM Platform; SWM-SEC-003 — Intrusion Detection System |
| Threat Reference | TH-12 — Security Monitoring Evasion |
| Vulnerability Reference | VA-07 — Insufficient Logging; VA-10 — Insufficient Network Visibility; VA-14 — Insufficient Security Alert Review |
| Risk Description | Incomplete log collection, monitoring failures or inadequate alert investigation could prevent timely identification of malicious activity. |
| Potential Impact | Delayed incident detection, increased attacker dwell time and greater potential for operational or business disruption. |
| Likelihood | 3 — Possible |
| Impact | 4 — Major |
| Inherent Risk Score | 12 |
| Inherent Risk Level | High |
| Risk Owner | SOC Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Centralised logging, monitoring coverage reviews, alert escalation procedures, IDS health monitoring, log integrity protection and regular detection validation. |

### R-11 — Industrial Historian Data Compromise

| Field | Details |
|---|---|
| Risk ID | R-11 |
| Risk Category | Industrial Data Integrity |
| Affected Asset | SWM-OT-002 — Industrial Historian |
| Threat Reference | TH-09 — Data Exfiltration; TH-06 — Industrial Configuration Manipulation |
| Vulnerability Reference | VA-02 — Excessive Privileges; VA-07 — Insufficient Logging |
| Risk Description | Unauthorised access or modification could affect the confidentiality or integrity of historical industrial process information. |
| Potential Impact | Reduced confidence in historical process data, inaccurate reporting and impaired operational analysis. |
| Likelihood | 3 — Possible |
| Impact | 3 — Moderate |
| Inherent Risk Score | 9 |
| Inherent Risk Level | Medium |
| Risk Owner | OT Operations Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Role-based access control, historian access restrictions, appropriate logging, data integrity protection and controlled data transfer to enterprise systems. |

### R-12 — Industrial Network Availability Disruption

| Field | Details |
|---|---|
| Risk ID | R-12 |
| Risk Category | Network Availability |
| Affected Asset | SWM-NET-002 — OT Network Switch |
| Threat Reference | TH-07 — Denial of Service |
| Vulnerability Reference | VA-03 — Inadequate Network Segmentation; VA-10 — Insufficient Network Visibility |
| Risk Description | A network-related cyber incident or failure of network security controls could disrupt communication between designated industrial systems. |
| Potential Impact | Reduced system connectivity, loss of supervisory visibility and possible disruption of manufacturing operations. |
| Likelihood | 2 — Unlikely |
| Impact | 4 — Major |
| Inherent Risk Score | 8 |
| Inherent Risk Level | Medium |
| Risk Owner | Network Operations Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Network architecture reviews, approved redundancy design where appropriate, controlled network access, monitoring of network health and tested recovery procedures. |

### R-13 — Exploitation of Legacy OT Technology

| Field | Details |
|---|---|
| Risk ID | R-13 |
| Risk Category | Vulnerability and Technology Lifecycle Management |
| Affected Asset | SWM-OT-003 — SCADA Server; SWM-OT-004 — HMI; SWM-OT-006 — PLC |
| Threat Reference | TH-11 — Vulnerability Exploitation |
| Vulnerability Reference | VA-05 — Insufficient Patch Management; VA-15 — Unsupported or Legacy Technology |
| Risk Description | An attacker could exploit a software or firmware weakness affecting an industrial system, particularly where updates are unavailable or cannot be applied without operational assessment. |
| Potential Impact | Unauthorised access, disruption of industrial services, loss of system integrity and potential manufacturing interruption. |
| Likelihood | 3 — Possible |
| Impact | 5 — Severe |
| Inherent Risk Score | 15 |
| Inherent Risk Level | High |
| Risk Owner | OT Engineering Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | OT asset lifecycle management, vendor security advisory monitoring, risk-based vulnerability assessment, compensating controls, controlled patch testing and network isolation where appropriate. |

### R-14 — Unauthorised Disclosure of Engineering Information

| Field | Details |
|---|---|
| Risk ID | R-14 |
| Risk Category | Information Protection |
| Affected Asset | SWM-OT-005 — Engineering Workstation |
| Threat Reference | TH-09 — Data Exfiltration |
| Vulnerability Reference | VA-01 — Weak Authentication; VA-02 — Excessive Privileges; VA-07 — Insufficient Logging |
| Risk Description | Unauthorised access or inappropriate data handling could expose engineering documents, industrial configurations or sensitive technical information. |
| Potential Impact | Loss of confidential information, intellectual property exposure and increased opportunities for future attacks. |
| Likelihood | 3 — Possible |
| Impact | 3 — Moderate |
| Inherent Risk Score | 9 |
| Inherent Risk Level | Medium |
| Risk Owner | OT Engineering Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Least privilege, controlled removable media, secure engineering document storage, access logging and information handling requirements. |

### R-15 — Virtualisation Infrastructure Compromise

| Field | Details |
|---|---|
| Risk ID | R-15 |
| Risk Category | Supporting Infrastructure Security |
| Affected Asset | SWM-INF-001 — Virtualisation Infrastructure |
| Threat Reference | TH-05 — Network Intrusion; TH-02 — Credential Compromise |
| Vulnerability Reference | VA-02 — Excessive Privileges; VA-05 — Insufficient Patch Management; VA-13 — Inadequate Physical Protection |
| Risk Description | Unauthorised access to virtualisation management or supporting infrastructure could affect multiple hosted systems and services. |
| Potential Impact | Compromise of hosted services, widespread service disruption and potential access to sensitive information. |
| Likelihood | 3 — Possible |
| Impact | 4 — Major |
| Inherent Risk Score | 12 |
| Inherent Risk Level | High |
| Risk Owner | IT Infrastructure Manager |
| Treatment Strategy | Mitigate |
| Recommended Controls | Restricted management access, MFA, administrative separation, secure configuration, patch management, management network isolation and appropriate infrastructure monitoring. |

## 7. Risk Treatment Priorities

The following table identifies the main areas requiring attention based on the inherent risk assessments.

| Priority | Risk IDs | Treatment Focus |
|---|---|---|
| High | R-01, R-02, R-03 | Identity protection, ransomware defence and backup resilience. |
| High | R-04, R-05, R-07, R-09 | IT/OT segmentation, SCADA protection, engineering access and third-party remote access. |
| High | R-06, R-08, R-13 | Industrial availability, configuration integrity and technology lifecycle management. |
| High | R-10, R-15 | Security monitoring and infrastructure protection. |
| Medium | R-11, R-12, R-14 | Historian integrity, network availability and engineering information protection. |

These priorities are preliminary and should be reconsidered if new evidence, operational constraints or safety considerations change the assessment.

## 8. Risk Register Governance

Each risk should have an assigned owner responsible for understanding its business implications and coordinating appropriate treatment.

Risk owners should:

- Review the risk description and assessment rationale.
- Confirm the relevance of affected assets.
- Review proposed treatment measures.
- Coordinate treatment activities with technical teams.
- Monitor changes in exposure.
- Escalate risks requiring formal acceptance.
- Support residual risk review.

Detailed ownership and acceptance requirements are documented in `risk-ownership-and-acceptance.md`.

## 9. Risk Assessment Limitations

- The organisation is fictional.
- The 15 risk scenarios are representative educational examples.
- The likelihood and impact ratings are preliminary qualitative judgements.
- The ratings are not derived from real incident statistics or production evidence.
- The presence of a potential vulnerability has not been verified.
- Existing control effectiveness has not been established.
- No real production environment has been scanned, tested or assessed.
- Risk treatment recommendations are not evidence of implementation.
- Safety-related implications require specialist engineering assessment.

## 10. References

The risk assessment is informed by:

1. ISO/IEC 27001:2022 — Information Security Management Systems.
2. ISO/IEC 27002:2022 — Information Security Controls.
3. NIST Cybersecurity Framework 2.0.
4. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security.
5. ISA/IEC 62443 series — Industrial Automation and Control Systems Security.

Reference resources:

- https://www.iso.org/standard/27001
- https://www.nist.gov/cyberframework
- https://csrc.nist.gov/pubs/sp/800/82/r3/final
- https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 11. Conclusion

The industrial cybersecurity risk register consolidates 15 representative risk scenarios across enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting infrastructure.

Each scenario is associated with affected assets, threat references, potential vulnerability references, likelihood, impact, inherent risk scores, risk classifications, ownership and recommended treatment measures.

The register provides the foundation for the next stage: developing a structured risk treatment plan that connects identified risks with practical security controls.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Industrial Cybersecurity Risk Register  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This is an independent educational portfolio deliverable. All risk scenarios, ratings and recommendations are hypothetical and do not represent verified vulnerabilities, incidents, risk ratings or security findings from JSW Steel or any other real organisation.
