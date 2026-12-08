# Industrial Cybersecurity Control Evidence Register

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Security Control Evidence Register |
| Document ID | GRC-08 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Proposed |

---

## 2. Purpose

The purpose of this document is to establish a structured evidence management framework for the cybersecurity controls proposed within the fictional SteelWorks Manufacturing Ltd. environment.

Evidence is essential for demonstrating whether a security control has been appropriately designed, implemented and validated.

This register provides a consistent approach to:

- Identify required cybersecurity evidence.
- Assign evidence ownership.
- Record evidence sources.
- Link evidence to relevant security controls.
- Map evidence to identified cybersecurity risks.
- Track evidence collection status.
- Validate evidence quality.
- Record assessment findings.
- Support security reviews and future audits.

The register supports the project's ISO/IEC 27001, IEC 62443 and NIST CSF 2.0 mapping activities.

This document does not establish that the listed controls have been implemented or that the required evidence has been collected.

## 3. Scope

The evidence management framework covers the following areas:

| Domain | Evidence Scope |
|---|---|
| Governance | Policies, responsibilities, approvals and management reviews |
| Asset Management | Asset registers, ownership and classification |
| Access Management | Authentication, permissions and privileged access |
| Network Security | Architecture, segmentation and communication restrictions |
| Industrial Security | SCADA, HMI, PLC and engineering workstation protection |
| Vulnerability Management | Vulnerability assessments and remediation records |
| Security Monitoring | Wazuh, Suricata, logs and detection validation |
| Incident Response | Incident records, investigations and response exercises |
| Backup and Recovery | Backup records and restoration validation |
| Third-Party Security | Vendor assessments and access approvals |
| Business Continuity | Recovery procedures and exercise records |
| Control Assurance | Control mappings, evidence reviews and validation results |

## 4. Evidence Management Principles

Evidence must be managed according to the following principles.

### 4.1 Authenticity

Evidence should originate from an identifiable and appropriate source.

Examples include:

- System-generated security logs.
- Approved policies.
- Access review records.
- Configuration exports.
- Test reports.
- Incident investigation records.

### 4.2 Integrity

Evidence should be protected against unauthorised modification.

Where appropriate, use cryptographic hashes to verify that collected evidence has not changed.

For example, SHA-256 may be used to calculate a file hash.

### 4.3 Traceability

Every evidence item should have:

- A unique evidence identifier.
- A description.
- A source.
- An owner.
- A collection or creation date.
- A related control or assessment reference.
- A review status.

### 4.4 Confidentiality

Evidence may contain sensitive information, including:

- Usernames.
- Internal IP addresses.
- Security alerts.
- System configurations.
- Network architecture.
- Incident details.

Access must be restricted according to the sensitivity of the evidence.

Sensitive credentials, passwords, private keys and authentication secrets must never be included in the public portfolio repository.

### 4.5 Relevance

Evidence should directly support the control or security outcome being assessed.

A document describing a proposed control is not sufficient evidence that the control is operating effectively.

### 4.6 Accuracy

Evidence must not be altered, fabricated or presented in a misleading manner.

If an activity has not been performed, its status must remain pending or proposed.

## 5. Evidence Classification

The following classification is used for project evidence.

| Classification | Description | Example |
|---|---|---|
| Documentation Evidence | Documents defining policies, processes and requirements | Incident response policy |
| Configuration Evidence | Evidence of actual system settings | Firewall or endpoint configuration export |
| Operational Evidence | Records generated during normal operation | Authentication logs |
| Monitoring Evidence | Evidence of security monitoring and detection | Wazuh and Suricata alerts |
| Testing Evidence | Results from authorised validation activities | Detection rule test report |
| Approval Evidence | Records demonstrating formal authorisation | Access approval or change approval |
| Review Evidence | Records demonstrating periodic assessment | Privileged access review |
| Recovery Evidence | Records demonstrating recovery activities | Backup restoration test report |

## 6. Evidence Status Classification

| Status | Meaning |
|---|---|
| Required | Evidence has been identified as necessary |
| Pending Collection | Evidence has not yet been collected |
| Collected - Pending Review | Evidence has been collected but not reviewed |
| Under Review | Evidence is being assessed |
| Accepted | Evidence has been reviewed and accepted for its stated purpose |
| Rejected | Evidence is insufficient, invalid or unsuitable |
| Expired / Requires Update | Previously accepted evidence is no longer current or relevant |
| Not Applicable - Justified | Evidence is not required for the specific assessment, with a documented rationale |

Evidence acceptance does not automatically establish control effectiveness. The control must still be assessed against its intended requirements.

## 7. Evidence Register

The following register identifies representative evidence requirements.

All entries are proposed evidence requirements. They are not claims that the evidence has already been collected.

| Evidence ID | Evidence Description | Related Control Area | Evidence Source | Proposed Owner | Status |
|---|---|---|---|---|---|
| EV-001 | Approved cybersecurity policy | Governance | Policy repository | Information Security Manager | Pending Collection |
| EV-002 | IT/OT responsibility matrix | Governance | Governance documentation | Senior Management | Pending Collection |
| EV-003 | Industrial asset register | Asset Management | Asset inventory | IT and OT Management | Pending Collection |
| EV-004 | Asset classification records | Asset Management | Asset inventory | Asset Owners | Pending Collection |
| EV-005 | Privileged account inventory | Access Management | Identity systems | IT Infrastructure Manager | Pending Collection |
| EV-006 | Access approval records | Access Management | Access management process | System Owners | Pending Collection |
| EV-007 | Remote access approval records | Remote Access | Remote access infrastructure | OT Operations Manager | Pending Collection |
| EV-008 | Vendor access register | Third-Party Security | Vendor management records | Vendor Management | Pending Collection |
| EV-009 | IT/OT network architecture | Network Security | Architecture documentation | Network Lead | Pending Collection |
| EV-010 | Approved communication flow register | Network Security | Network architecture documentation | Network Lead | Pending Collection |
| EV-011 | Network segmentation validation | Network Security | Approved test records | Network Lead | Pending Collection |
| EV-012 | PLC configuration baseline | Industrial Security | Engineering records | OT Engineering Lead | Pending Collection |
| EV-013 | Engineering workstation security configuration | Endpoint Security | Endpoint management records | OT Engineering Lead | Pending Collection |
| EV-014 | OT vulnerability register | Vulnerability Management | Vulnerability management process | Information Security Manager | Pending Collection |
| EV-015 | Wazuh monitoring evidence | Security Monitoring | Wazuh platform | SOC Lead | Pending Collection |
| EV-016 | Suricata network detection evidence | Security Monitoring | Suricata logs | SOC Lead | Pending Collection |
| EV-017 | Security log source inventory | Security Monitoring | Logging documentation | SOC Lead | Pending Collection |
| EV-018 | Detection validation results | Detection Engineering | Laboratory test records | SOC Lead | Pending Collection |
| EV-019 | Incident response playbook | Incident Response | Incident response documentation | Incident Response Manager | Pending Collection |
| EV-020 | Incident tabletop exercise report | Incident Response | Exercise records | Incident Response Manager | Pending Collection |
| EV-021 | Backup configuration evidence | Backup and Recovery | Backup infrastructure | IT Infrastructure Manager | Pending Collection |
| EV-022 | Backup restoration test report | Recovery | Restoration exercise records | Business Continuity Manager | Pending Collection |
| EV-023 | Vendor security assessment | Third-Party Security | Supplier assessment records | Vendor Management | Pending Collection |
| EV-024 | Industrial change approval records | Change Management | Change management system | OT Engineering Lead | Pending Collection |
| EV-025 | Security control assessment report | Control Assurance | Assessment documentation | GRC Team | Pending Collection |
| EV-026 | Business continuity exercise report | Business Continuity | Exercise records | Business Continuity Manager | Pending Collection |
| EV-027 | Incident investigation report | Incident Response | Incident management records | Incident Response Manager | Pending Collection |
| EV-028 | Security monitoring availability records | Security Monitoring | Monitoring platform | SOC Lead | Pending Collection |
| EV-029 | Security control review records | Control Assurance | Control review documentation | Information Security Manager | Pending Collection |
| EV-030 | Corrective action closure evidence | Continuous Improvement | Improvement tracking register | Control Owner | Pending Collection |

## 8. Evidence-to-Framework Mapping

The following table maps representative evidence to relevant framework requirements.

| Evidence ID | ISO/IEC 27001:2022 | IEC 62443 | NIST CSF 2.0 |
|---|---|---|---|
| EV-001 | A.5.1 | 2-1 | GV.PO |
| EV-002 | A.5.2 | 2-1 | GV.RR |
| EV-003 | A.5.9 | 2-1 | ID.AM |
| EV-004 | A.5.9 | 3-2 | ID.AM |
| EV-005 | A.5.16, A.8.2 | 3-3 FR-1 | PR.AA |
| EV-006 | A.5.15, A.5.18 | 3-3 FR-2 | PR.AA |
| EV-007 | A.5.15, A.8.5 | 3-3 FR-1, FR-2 | PR.AA |
| EV-008 | A.5.19-A.5.22 | 2-4 | GV.SC |
| EV-009 | A.8.20, A.8.22 | 3-2 | ID.AM, PR.IR |
| EV-010 | A.8.20-A.8.22 | 3-2, 3-3 FR-5 | PR.IR |
| EV-011 | A.8.20-A.8.22 | 3-3 FR-5 | PR.IR |
| EV-012 | A.8.9, A.8.32 | 3-3 FR-3 | PR.PS |
| EV-013 | A.8.1, A.8.7, A.8.9 | 3-3 FR-1, FR-2, FR-3 | PR.PS |
| EV-014 | A.8.8 | 2-1, 3-2 | ID.RA |
| EV-015 | A.8.15, A.8.16 | 3-3 FR-6 | DE.CM |
| EV-016 | A.8.15, A.8.16 | 3-3 FR-6 | DE.CM |
| EV-017 | A.8.15 | 3-3 FR-6 | DE.CM |
| EV-018 | A.8.16 | 3-3 FR-6 | DE.AE |
| EV-019 | A.5.24, A.5.26 | 2-1 | RS.MA |
| EV-020 | A.5.24, A.5.27 | 2-1 | RS.MA, RS.CO |
| EV-021 | A.8.13 | 3-3 FR-7 | PR.IR |
| EV-022 | A.8.13, A.8.14 | 3-3 FR-7 | RC.RP |
| EV-023 | A.5.19-A.5.22 | 2-4 | GV.SC |
| EV-024 | A.8.32 | 3-3 FR-3 | PR.PS |
| EV-025 | A.5.35, A.5.36 | 2-1 | GV.OV |
| EV-026 | A.5.29, A.5.30 | 2-1 | RC.RP |
| EV-027 | A.5.28, A.5.26 | 2-1 | RS.AN |
| EV-028 | A.8.16 | 3-3 FR-6 | DE.CM |
| EV-029 | A.5.35, A.5.36 | 2-1 | GV.OV |
| EV-030 | A.5.27, A.5.36 | 2-1 | ID.IM |

Framework references are indicative mappings, not a complete interpretation of the referenced standards or proof of conformity.

## 9. Evidence Collection Procedure

### 9.1 Identify Evidence Requirements

Identify the security control or assessment requirement that needs supporting evidence.

### 9.2 Identify the Evidence Source

Determine the appropriate source.

Examples:

- Policy repository.
- Asset management system.
- Identity platform.
- Network security infrastructure.
- Wazuh.
- Suricata.
- Incident management records.
- Backup platform.
- Approved laboratory environment.

### 9.3 Obtain Authorisation

Obtain appropriate approval before accessing systems or collecting operational evidence.

Do not collect information from production industrial systems without appropriate organisational and engineering authorisation.

### 9.4 Collect Evidence

Collect the relevant document, configuration record, log, screenshot, test output or report.

Record:

- Evidence identifier.
- Description.
- Source.
- Owner.
- Collection date.
- Related control.
- Collection method.

### 9.5 Protect Evidence

Store evidence in an appropriately restricted location.

Remove or redact sensitive information before using any evidence in a public portfolio.

### 9.6 Review Evidence

Review evidence for:

- Authenticity.
- Integrity.
- Completeness.
- Relevance.
- Accuracy.
- Traceability.
- Currency.

### 9.7 Record Assessment Results

Record whether evidence is accepted, rejected, pending or requires further information.

Document any assessment limitations.

## 10. Evidence Naming Convention

Use a consistent naming convention for project evidence.

Recommended format:

`EV-[Evidence-ID]_[Category]_[Description]_[Version].[Extension]`

Examples:

```text
EV-015_Monitoring_Wazuh-Alert-Sample_v1.png
EV-016_Monitoring_Suricata-Alert-Sample_v1.json
EV-018_Testing_Detection-Validation-Report_v1.pdf
EV-022_Recovery_Backup-Restoration-Test_v1.pdf
EV-024_ChangeManagement_Approved-Change-Record_v1.pdf
```

These are naming examples, not records of completed evidence collection.

## 11. Proposed Evidence Repository Structure

```text
Evidence/
├── 01-Governance/
├── 02-Asset-Management/
├── 03-Access-Management/
├── 04-Network-Security/
├── 05-Industrial-Security/
├── 06-Vulnerability-Management/
├── 07-Security-Monitoring/
├── 08-Incident-Response/
├── 09-Backup-and-Recovery/
├── 10-Third-Party-Security/
├── 11-Change-Management/
└── 12-Control-Assurance/
```

For the public GitHub portfolio, include only safe, sanitised and authorised evidence.

Do not publish:

- Real passwords or credentials.
- Private keys or tokens.
- Sensitive internal network configurations.
- Confidential vendor information.
- Personal information.
- Production security logs.
- Restricted industrial system documentation.

## 12. Evidence Integrity and Hash Verification

Evidence integrity can be supported through cryptographic hashing.

SHA-256 is recommended for generating file integrity hashes.

Example PowerShell command:

```powershell
Get-FileHash .\evidence-file.png -Algorithm SHA256
```

Example Linux command:

```bash
sha256sum evidence-file.png
```

Record the resulting hash alongside the evidence metadata when appropriate.

A matching hash can help demonstrate that a file has not changed between two verification points. It does not independently prove that the original evidence was authentic or accurate.

## 13. Evidence Review Record Template

Use the following template when reviewing an evidence item.

| Field | Details |
|---|---|
| Evidence ID | |
| Evidence Description | |
| Related Control | |
| Evidence Source | |
| Evidence Owner | |
| Collection Date | |
| Review Date | |
| Reviewer | |
| Authenticity Check | |
| Integrity Check | |
| Completeness Check | |
| Relevance Assessment | |
| Review Result | |
| Identified Issues | |
| Corrective Action | |
| Final Status | |

## 14. Evidence-to-Risk Mapping

Evidence should also support the assessment and treatment of cybersecurity risks.

| Risk ID | Risk Scenario | Relevant Evidence IDs |
|---|---|---|
| R-01 | Enterprise Identity Compromise | EV-005, EV-006, EV-015 |
| R-02 | Enterprise Server Ransomware | EV-013, EV-015, EV-018 |
| R-03 | Backup Infrastructure Compromise | EV-021, EV-022 |
| R-04 | Inadequate IT/OT Network Segmentation | EV-009, EV-010, EV-011 |
| R-05 | Unauthorised SCADA Access | EV-006, EV-009, EV-015 |
| R-06 | HMI Service Disruption | EV-015, EV-021, EV-022 |
| R-07 | Engineering Workstation Compromise | EV-013, EV-015, EV-018 |
| R-08 | Unauthorised PLC Configuration Changes | EV-012, EV-024, EV-027 |
| R-09 | Third-Party Remote Access Compromise | EV-007, EV-008, EV-015 |
| R-10 | Security Monitoring Visibility Loss | EV-015, EV-016, EV-017, EV-028 |
| R-11 | Industrial Historian Data Compromise | EV-015, EV-017, EV-027 |
| R-12 | Industrial Network Availability Disruption | EV-009, EV-011, EV-022 |
| R-13 | Exploitation of Legacy OT Technology | EV-003, EV-014, EV-015 |
| R-14 | Unauthorised Disclosure of Engineering Information | EV-006, EV-013, EV-027 |
| R-15 | Virtualisation Infrastructure Compromise | EV-015, EV-021, EV-022, EV-028 |

The listed evidence references identify proposed supporting evidence. They do not demonstrate that the risks have been mitigated.

## 15. Evidence Retention and Access Management

Evidence retention should follow the organisation's approved information retention requirements.

The proposed evidence management process should define:

- Evidence retention periods.
- Evidence access permissions.
- Secure storage requirements.
- Evidence backup requirements.
- Disposal procedures.
- Legal and regulatory retention obligations.
- Restrictions on public disclosure.

Evidence containing sensitive information should be stored separately from public portfolio materials.

## 16. Evidence Quality and Assessment Limitations

Evidence may be insufficient if:

- Its source cannot be identified.
- It is incomplete.
- It does not support the relevant control.
- It has been modified without explanation.
- It is outdated.
- It lacks appropriate approval.
- It cannot be independently reviewed.
- It does not demonstrate actual implementation.

Evidence should be evaluated according to its purpose.

For example, a network architecture diagram may demonstrate design intent but cannot independently demonstrate that segmentation is technically enforced.

Similarly, a Wazuh rule configuration does not prove that the intended security event was detected successfully. Appropriate test results are also required.

## 17. Governance and Continuous Improvement

The evidence register should be reviewed when:

- New security controls are introduced.
- Existing controls are changed.
- New assets are added.
- Security incidents occur.
- Risk assessments are updated.
- Control validation identifies weaknesses.
- Audit or management review findings are recorded.

Evidence gaps should be linked to the improvement plan and assigned to responsible owners.

## 18. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- Evidence requirements are proposed.
- No evidence collection is claimed.
- No production systems have been assessed.
- No control implementation is claimed.
- No formal audit or certification has been performed.
- Evidence acceptance does not automatically establish control effectiveness.
- Sensitive information must not be exposed in the public portfolio.

## 19. References

1. ISO/IEC 27001:2022 — Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 — Information Security Controls Guidance.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final

## 20. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial industrial cybersecurity control evidence register | Durvank Shashank Mhatre |

---

**End of Document**
