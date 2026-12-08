# Industrial Cybersecurity Residual Risk Assessment

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Residual Risk Assessment |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |
| Risks Assessed | R-01 to R-15 |

## 2. Purpose

This document evaluates the potential residual cybersecurity risks remaining after considering the proposed treatment measures documented in the Industrial Cybersecurity Risk Treatment Plan.

Residual risk represents the level of risk that remains after security controls have been implemented and their effectiveness has been assessed.

The purpose of this assessment is to:

- Evaluate the expected effect of proposed security treatments.
- Identify risks that may remain after treatment.
- Establish illustrative target residual risk ratings.
- Highlight risks requiring additional security measures.
- Support management risk acceptance decisions.
- Establish residual risk monitoring requirements.

**Assessment limitation:** The security treatments in this project are proposed recommendations, not verified implementations. Therefore, the ratings in this document are illustrative target estimates. They must not be interpreted as measured or validated residual risk.

## 3. Relationship Between Inherent and Residual Risk

### 3.1 Inherent Risk

Inherent risk is the level of risk before considering additional treatment measures.

It is evaluated using the likelihood and impact of the identified risk scenario.

### 3.2 Residual Risk

Residual risk is the level of risk remaining after relevant security controls have been implemented and their effectiveness has been evaluated.

Residual risk may remain even when multiple security controls are operating effectively.

### 3.3 Target Residual Risk

For this educational project, target residual risk represents the estimated risk level that may be achievable if the proposed treatment measures are successfully implemented and validated.

Target residual risk is not equivalent to actual residual risk.

Actual residual risk must be reassessed using evidence of implemented controls and their effectiveness.

## 4. Risk Assessment Methodology

The project uses the established 5×5 qualitative risk assessment model.

**Risk Score = Likelihood × Impact**

Both likelihood and impact are assessed using a scale from 1 to 5.

### 4.1 Likelihood Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Unlikely to occur under normal circumstances. |
| 2 | Unlikely | Could occur, but is not expected frequently. |
| 3 | Possible | May occur under certain conditions. |
| 4 | Likely | Expected to occur in relevant circumstances. |
| 5 | Almost Certain | Highly likely to occur or recur. |

### 4.2 Impact Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational or business consequences. |
| 2 | Minor | Limited disruption or manageable consequences. |
| 3 | Moderate | Noticeable operational or business impact. |
| 4 | Major | Significant service disruption or business consequences. |
| 5 | Severe | Potentially serious consequences for safety, production, operations or business continuity. |

### 4.3 Risk Classification

| Risk Score | Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

The same scoring method and classification thresholds are used for inherent and residual risk assessments.

## 5. Residual Risk Assessment Principles

The following principles apply:

1. A proposed control does not automatically reduce risk.
2. Risk reduction must be supported by implementation and validation evidence.
3. Residual likelihood may decrease when controls reduce the probability of a threat scenario.
4. Residual impact may decrease when controls reduce the consequences of an incident.
5. Some risks may remain significant even after effective controls are introduced.
6. OT risks require consideration of process availability and safety.
7. Risk acceptance requires documented approval from an authorised authority.
8. Risk ratings must be reassessed when relevant conditions change.
9. Control effectiveness must be monitored rather than assumed.
10. Target ratings must remain separate from actual assessed residual ratings.

## 6. Inherent and Target Residual Risk Register

The following table compares the original inherent risk ratings with illustrative target residual risk estimates.

| Risk ID | Risk Title | Inherent L | Inherent I | Inherent Score | Inherent Rating | Target L | Target I | Target Score | Target Rating |
|---|---|---:|---:|---:|---|---:|---:|---:|---|
| R-01 | Enterprise Identity Compromise | 4 | 4 | 16 | High | 2 | 4 | 8 | Medium |
| R-02 | Enterprise Server Ransomware | 4 | 4 | 16 | High | 2 | 4 | 8 | Medium |
| R-03 | Backup Infrastructure Compromise | 3 | 5 | 15 | High | 2 | 4 | 8 | Medium |
| R-04 | Inadequate IT/OT Network Segmentation | 3 | 5 | 15 | High | 2 | 5 | 10 | High |
| R-05 | Unauthorised SCADA Access | 3 | 5 | 15 | High | 2 | 5 | 10 | High |
| R-06 | HMI Service Disruption | 3 | 4 | 12 | High | 2 | 4 | 8 | Medium |
| R-07 | Engineering Workstation Compromise | 3 | 5 | 15 | High | 2 | 5 | 10 | High |
| R-08 | Unauthorised PLC Configuration Changes | 2 | 5 | 10 | High | 1 | 5 | 5 | Medium |
| R-09 | Third-Party Remote Access Compromise | 3 | 5 | 15 | High | 2 | 5 | 10 | High |
| R-10 | Security Monitoring Visibility Loss | 3 | 4 | 12 | High | 2 | 4 | 8 | Medium |
| R-11 | Industrial Historian Data Compromise | 3 | 3 | 9 | Medium | 2 | 3 | 6 | Medium |
| R-12 | Industrial Network Availability Disruption | 2 | 4 | 8 | Medium | 1 | 4 | 4 | Low |
| R-13 | Exploitation of Legacy OT Technology | 3 | 5 | 15 | High | 2 | 5 | 10 | High |
| R-14 | Unauthorised Disclosure of Engineering Information | 3 | 3 | 9 | Medium | 2 | 3 | 6 | Medium |
| R-15 | Virtualisation Infrastructure Compromise | 3 | 4 | 12 | High | 2 | 4 | 8 | Medium |

**Rating note:** These target likelihood and impact values are illustrative assumptions for demonstrating the risk assessment process. They are not derived from control testing or real operational data.

## 7. Residual Risk Analysis

### R-01 — Enterprise Identity Compromise

**Inherent Risk:** High (16)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- MFA for privileged accounts.
- Role-based access control.
- Privileged Access Management.
- Periodic access reviews.
- Authentication monitoring.

**Expected Risk Reduction:**

Stronger authentication, restricted privileges and improved identity monitoring may reduce the likelihood of successful account compromise.

**Remaining Exposure:**

Compromised credentials, social engineering and misuse of authorised accounts may still occur.

**Validation Evidence:**

- MFA configuration evidence.
- Privileged account review.
- Access control records.
- Authentication monitoring results.

### R-02 — Enterprise Server Ransomware

**Inherent Risk:** High (16)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- EDR.
- Patch management.
- Server hardening.
- Network segmentation.
- Protected backups.
- Security monitoring.

**Expected Risk Reduction:**

Improved endpoint protection, secure configurations and recovery arrangements may reduce the likelihood and impact of ransomware incidents.

**Remaining Exposure:**

Sophisticated attacks, unknown vulnerabilities and compromised administrative credentials may still affect enterprise servers.

**Validation Evidence:**

- EDR monitoring records.
- Patch compliance reports.
- Server configuration reviews.
- Backup restoration evidence.

### R-03 — Backup Infrastructure Compromise

**Inherent Risk:** High (15)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- Immutable or offline backups.
- Separate backup administration.
- MFA.
- Restricted backup permissions.
- Restoration testing.

**Expected Risk Reduction:**

Protected recovery copies and restricted administration may reduce the possibility of backup deletion or unauthorised modification.

**Remaining Exposure:**

Backup systems may still be affected by compromised administrators, infrastructure failures or weaknesses in recovery processes.

**Validation Evidence:**

- Backup protection configuration.
- Backup access review.
- Restoration test results.
- Backup integrity records.

### R-04 — Inadequate IT/OT Network Segmentation

**Inherent Risk:** High (15)

**Target Residual Risk:** High (10)

**Relevant Treatments:**

- Zone-based segmentation.
- Deny-by-default network policies.
- Controlled Industrial DMZ.
- Approved communication flows.
- Network boundary monitoring.

**Expected Risk Reduction:**

Improved segmentation may reduce unnecessary connectivity and limit the movement of threats between enterprise IT and industrial OT environments.

**Remaining Exposure:**

Misconfigured rules, authorised but compromised pathways and complex operational dependencies may still create exposure.

**Validation Evidence:**

- Updated architecture diagrams.
- Communication flow reviews.
- Approved gateway policy records.
- Controlled lab validation evidence.

**Residual Risk Consideration:**

The target remains High because compromise of an industrial boundary could still have serious operational consequences.

### R-05 — Unauthorised SCADA Access

**Inherent Risk:** High (15)

**Target Residual Risk:** High (10)

**Relevant Treatments:**

- Role-based access control.
- Strong authentication.
- Restricted administrative connectivity.
- Secure configuration.
- Access monitoring.

**Expected Risk Reduction:**

Restricted access and improved authentication may reduce the likelihood of unauthorised SCADA access.

**Remaining Exposure:**

Compromised authorised accounts, software vulnerabilities and operational dependencies may continue to expose supervisory systems.

**Validation Evidence:**

- SCADA access matrix.
- Authentication configuration.
- Administrative activity logs.
- Configuration review records.

### R-06 — HMI Service Disruption

**Inherent Risk:** High (12)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- HMI hardening.
- Restricted access.
- Availability monitoring.
- Approved backup arrangements.
- Recovery procedures.

**Expected Risk Reduction:**

Improved configuration and availability monitoring may reduce the likelihood and duration of HMI-related disruptions.

**Remaining Exposure:**

Hardware failure, software faults and disruptions affecting supporting infrastructure may still affect operator access.

**Validation Evidence:**

- HMI configuration review.
- Availability monitoring records.
- Backup documentation.
- Recovery procedure validation.

### R-07 — Engineering Workstation Compromise

**Inherent Risk:** High (15)

**Target Residual Risk:** High (10)

**Relevant Treatments:**

- Dedicated engineering accounts.
- Least privilege.
- Approved software.
- Controlled removable media.
- Endpoint protection compatible with OT.
- Engineering change management.

**Expected Risk Reduction:**

Restricting workstation access and controlling software and removable media may reduce the likelihood of compromise.

**Remaining Exposure:**

Engineering workstations may remain exposed to malicious files, vulnerable applications and compromised authorised accounts.

**Validation Evidence:**

- Engineering workstation baseline.
- Access review records.
- Approved software inventory.
- Removable media procedures.
- Change records.

### R-08 — Unauthorised PLC Configuration Changes

**Inherent Risk:** High (10)

**Target Residual Risk:** Medium (5)

**Relevant Treatments:**

- Restricted PLC engineering access.
- Formal change approval.
- Version-controlled configuration backups.
- Change logging where supported.
- Engineering validation.

**Expected Risk Reduction:**

Restricted engineering access and controlled configuration changes may reduce the likelihood of unauthorised PLC modifications.

**Remaining Exposure:**

Authorised personnel may make incorrect changes, and configuration errors may still affect industrial operations.

**Validation Evidence:**

- PLC access records.
- Approved change records.
- Configuration comparison evidence.
- Backup and restoration documentation.
- Simulated validation results.

**Safety Consideration:**

No real PLC modification or production control change is performed as part of this educational project.

### R-09 — Third-Party Remote Access Compromise

**Inherent Risk:** High (15)

**Target Residual Risk:** High (10)

**Relevant Treatments:**

- MFA.
- Formal vendor approval.
- Time-limited access.
- Controlled jump server access.
- Session monitoring.
- Access revocation procedures.

**Expected Risk Reduction:**

Restricted remote access and improved supplier governance may reduce the likelihood of unauthorised vendor access.

**Remaining Exposure:**

A compromised vendor identity, supplier infrastructure or authorised remote session may still introduce risk.

**Validation Evidence:**

- Vendor access register.
- Remote access approval records.
- Session logs.
- MFA configuration.
- Access review documentation.

### R-10 — Security Monitoring Visibility Loss

**Inherent Risk:** High (12)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- Centralised logging.
- SIEM monitoring.
- IDS health monitoring.
- Alert escalation.
- Detection rule validation.
- Log source reviews.

**Expected Risk Reduction:**

Improved monitoring coverage and service health visibility may reduce the likelihood of prolonged undetected security monitoring failures.

**Remaining Exposure:**

Incomplete logging, detection gaps and delayed investigations may still reduce visibility.

**Validation Evidence:**

- SIEM log ingestion records.
- IDS health monitoring.
- Simulated security alerts.
- Alert investigation records.
- Detection rule testing results.

### R-11 — Industrial Historian Data Compromise

**Inherent Risk:** Medium (9)

**Target Residual Risk:** Medium (6)

**Relevant Treatments:**

- Role-based access.
- Restricted administration.
- Data transfer controls.
- Access monitoring.
- Data integrity protection.

**Expected Risk Reduction:**

Improved access restrictions and monitoring may reduce the likelihood of unauthorised historian data access or modification.

**Remaining Exposure:**

Compromised authorised accounts and weaknesses in supporting data transfer systems may still affect historian information.

**Validation Evidence:**

- Historian access matrix.
- Data transfer documentation.
- Access logs.
- Backup and integrity records.

### R-12 — Industrial Network Availability Disruption

**Inherent Risk:** Medium (8)

**Target Residual Risk:** Low (4)

**Relevant Treatments:**

- Network health monitoring.
- Approved redundancy design.
- Configuration backups.
- Controlled change management.
- Recovery procedures.

**Expected Risk Reduction:**

Appropriate resilience measures and monitoring may reduce the likelihood and operational impact of network disruptions.

**Remaining Exposure:**

Hardware failures, power issues and common-mode failures may still disrupt network availability.

**Validation Evidence:**

- Network architecture.
- Monitoring records.
- Configuration backups.
- Approved resilience and recovery documentation.

**Important:** The Low target rating is illustrative and would require strong evidence of effective resilience measures before being considered an actual residual rating.

### R-13 — Exploitation of Legacy OT Technology

**Inherent Risk:** High (15)

**Target Residual Risk:** High (10)

**Relevant Treatments:**

- OT asset lifecycle management.
- Vendor advisory monitoring.
- Vulnerability assessment.
- Compensating controls.
- Network isolation where appropriate.
- Controlled patch assessment.

**Expected Risk Reduction:**

Improved asset visibility and compensating controls may reduce exposure associated with unsupported or difficult-to-update industrial technology.

**Remaining Exposure:**

Legacy systems may continue to contain vulnerabilities that cannot be safely or immediately remediated.

**Validation Evidence:**

- OT asset inventory.
- Vendor lifecycle information.
- Vulnerability assessment records.
- Compensating control documentation.
- Approved patch assessment records.

### R-14 — Unauthorised Disclosure of Engineering Information

**Inherent Risk:** Medium (9)

**Target Residual Risk:** Medium (6)

**Relevant Treatments:**

- Information classification.
- Least-privilege access.
- Secure document storage.
- Controlled removable media.
- Access monitoring.

**Expected Risk Reduction:**

Improved information handling and access restrictions may reduce unauthorised disclosure of engineering information.

**Remaining Exposure:**

Human error, compromised accounts and inappropriate information sharing may still result in disclosure.

**Validation Evidence:**

- Information classification records.
- Access permissions.
- Data handling procedures.
- Removable media records.
- Access monitoring reports.

### R-15 — Virtualisation Infrastructure Compromise

**Inherent Risk:** High (12)

**Target Residual Risk:** Medium (8)

**Relevant Treatments:**

- Management network isolation.
- MFA.
- Administrative role separation.
- Secure configuration baselines.
- Patch management.
- Configuration backups.

**Expected Risk Reduction:**

Restricted management access and stronger configuration security may reduce the likelihood of virtualisation infrastructure compromise.

**Remaining Exposure:**

Compromised privileged accounts, platform vulnerabilities and management plane weaknesses may still affect virtualised services.

**Validation Evidence:**

- Virtualisation configuration review.
- Administrative access records.
- Patch management records.
- Management network architecture.
- Configuration backup evidence.

## 8. Residual Risk Summary

Based on the illustrative target ratings:

| Classification | Inherent Risk Count | Target Residual Risk Count |
|---|---:|---:|
| Critical | 0 | 0 |
| High | 12 | 5 |
| Medium | 3 | 9 |
| Low | 0 | 1 |
| **Total** | **15** | **15** |

The comparison demonstrates how proposed controls could change the organisation's risk profile if successfully implemented and validated.

The reduction in target ratings must not be interpreted as an achieved security improvement.

## 9. Risks Requiring Continued Attention

The following risks remain High in the illustrative target assessment:

| Risk ID | Risk | Reason for Continued Attention |
|---|---|---|
| R-04 | IT/OT Network Segmentation | Industrial boundary compromise may have serious operational consequences. |
| R-05 | SCADA Access | Supervisory system compromise may affect monitoring and control functions. |
| R-07 | Engineering Workstation Compromise | Engineering systems may provide access to sensitive industrial configurations. |
| R-09 | Third-Party Remote Access | External identities and supplier connectivity introduce additional exposure. |
| R-13 | Legacy OT Technology | Technical limitations may prevent complete vulnerability remediation. |

These risks require ongoing treatment evaluation, monitoring and appropriate management oversight.

## 10. Residual Risk Acceptance Considerations

A residual risk should only be accepted when:

- Relevant treatment measures have been assessed.
- Remaining exposure is understood.
- The accountable risk owner has reviewed the assessment.
- The proposed acceptance is within delegated authority.
- Required management approval has been obtained.
- The decision is documented.
- Relevant monitoring and reassessment conditions are established.

High and Critical risks require appropriate escalation under the risk governance framework.

Risks with unacceptable safety implications or mandatory legal and regulatory requirements must not be accepted without appropriate specialist and authorised management review.

## 11. Residual Risk Monitoring

Residual risks should be monitored through:

- Periodic risk register reviews.
- Security monitoring and alert investigation.
- Vulnerability and asset lifecycle reviews.
- Access control assessments.
- Network segmentation reviews.
- Backup restoration validation.
- Incident reviews.
- Control effectiveness assessments.
- Review of significant technology and business changes.

Monitoring should identify whether implemented controls remain effective and whether the assessed residual risk has changed.

## 12. Evidence Requirements

The following evidence types may support future validation of the proposed treatment measures.

| Evidence Category | Example Evidence |
|---|---|
| Identity Security | MFA configuration and privileged access review. |
| Endpoint Security | EDR deployment and simulated alert evidence. |
| Network Security | Segmentation diagrams and controlled lab communication tests. |
| OT Security | Simulated SCADA and OpenPLC security observations. |
| Remote Access | Access approval and session monitoring records. |
| Backup Security | Backup integrity and restoration test reports. |
| Security Monitoring | Wazuh alerts, Suricata events and investigation notes. |
| Configuration Management | Approved configuration records and change documentation. |
| Vulnerability Management | Asset lifecycle records and vulnerability assessment reports. |
| Governance | Risk acceptance and management approval records. |

Evidence must accurately represent what was actually implemented and tested. Screenshots, simulated alerts and laboratory results must not be presented as proof of security controls operating in a real manufacturing facility.

## 13. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- All risk scenarios are educational examples.
- Target residual risk ratings are illustrative estimates.
- Proposed controls have not been verified as implemented.
- No actual residual risk reduction is claimed.
- Actual ratings require control implementation evidence and validation.
- OT safety and availability must be considered during control assessment.
- Risk acceptance must follow appropriate organisational authority.
- This document is not a formal audit or certification assessment.

## 14. References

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

## 15. Conclusion

This residual risk assessment establishes an illustrative view of the cybersecurity exposure that may remain after the proposed risk treatment measures are implemented and validated.

It connects the inherent risk assessment, treatment plan and risk ownership framework into a structured risk management process.

By distinguishing inherent risk, target residual risk and actual assessed residual risk, the document promotes accurate reporting and responsible cybersecurity governance across the fictional industrial IT/OT environment.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Residual Risk Assessment  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This is an independent educational portfolio document. All risk ratings and treatment assumptions are hypothetical and do not represent the actual security posture, risk exposure or control effectiveness of JSW Steel or any other real organisation.
