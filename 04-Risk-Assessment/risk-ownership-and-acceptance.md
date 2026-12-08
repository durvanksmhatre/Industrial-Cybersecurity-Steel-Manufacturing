# Industrial Cybersecurity Risk Ownership and Acceptance

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Risk Ownership and Acceptance Framework |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |
| Risks Covered | R-01 to R-15 |

## 2. Purpose

This document establishes the proposed governance framework for assigning ownership, managing accountability, approving risk treatment decisions and documenting risk acceptance within the fictional SteelWorks Manufacturing Ltd. environment.

It defines the responsibilities of business risk owners, technical custodians, cybersecurity personnel, OT operations and management.

The objective is to ensure that every identified cybersecurity risk has an accountable owner and that decisions concerning treatment, escalation and acceptance follow a documented governance process.

This framework is an educational model and does not represent the actual governance structure of any real manufacturing organisation.

## 3. Risk Ownership Principles

The following principles guide risk ownership and acceptance:

1. Every identified risk must have one clearly designated accountable risk owner.
2. Risk ownership should be assigned according to business responsibility and the potential consequences of the risk.
3. Technical teams are responsible for implementing approved security measures within their areas of responsibility.
4. Security teams provide guidance, assessment and monitoring support.
5. OT-related risks require consideration of industrial availability, operational continuity and safety.
6. Risk acceptance must be formally authorised and documented.
7. Risk owners must understand the potential business consequences of accepting a risk.
8. Risks exceeding the organisation's defined tolerance must be escalated.
9. Risk acceptance does not eliminate the underlying threat or vulnerability.
10. Risk ownership and treatment decisions must be reviewed when relevant business or technical conditions change.

## 4. Risk Ownership Structure

The proposed governance structure consists of the following roles.

### 4.1 Executive Management

**Responsibilities:**

- Establish organisational risk appetite and risk tolerance.
- Approve the overall risk governance framework.
- Review significant cybersecurity risks.
- Approve risk acceptance within delegated authority.
- Allocate resources for risk treatment.
- Review risks with potential major business or operational consequences.

### 4.2 IT Infrastructure Manager

**Responsibilities:**

- Own risks affecting enterprise IT infrastructure.
- Coordinate server, identity and backup security improvements.
- Review enterprise infrastructure security requirements.
- Coordinate remediation with technical teams.
- Report significant infrastructure risks.

### 4.3 Network Security Manager

**Responsibilities:**

- Own risks associated with network security boundaries and remote access.
- Review IT/OT segmentation requirements.
- Coordinate gateway and network security improvements.
- Review third-party network access arrangements.
- Support network security monitoring and remediation.

### 4.4 OT Operations Manager

**Responsibilities:**

- Own risks affecting industrial operational systems.
- Evaluate the potential impact on production availability.
- Coordinate SCADA, HMI and historian security requirements.
- Review proposed controls affecting operational activities.
- Coordinate operational approval for relevant security changes.

### 4.5 OT Engineering Manager

**Responsibilities:**

- Own risks involving engineering workstations, PLC configurations and engineering information.
- Review industrial configuration and change management requirements.
- Coordinate engineering security controls.
- Evaluate technical compatibility and operational safety implications.
- Approve relevant engineering activities within delegated authority.

### 4.6 SOC Manager

**Responsibilities:**

- Own risks associated with security monitoring and detection visibility.
- Coordinate SIEM and IDS monitoring requirements.
- Review detection coverage and alert handling.
- Escalate significant monitoring gaps.
- Coordinate security investigation and reporting activities.

### 4.7 Network Operations Manager

**Responsibilities:**

- Own risks associated with industrial network availability.
- Coordinate network infrastructure monitoring.
- Maintain relevant network configuration records.
- Support approved network resilience improvements.
- Coordinate network recovery requirements.

### 4.8 Technical Custodians

**Responsibilities:**

- Maintain assigned systems and configurations.
- Implement approved technical controls.
- Maintain configuration and operational records.
- Report technical weaknesses and control failures.
- Support risk treatment validation.

### 4.9 Cybersecurity Team

**Responsibilities:**

- Support risk identification and assessment.
- Recommend appropriate security controls.
- Monitor security control effectiveness.
- Review risk treatment evidence.
- Support risk reporting and escalation.
- Maintain relevant security documentation.

## 5. Risk Ownership Register

The following register assigns one accountable risk owner to each of the 15 identified risks.

| Risk ID | Risk Title | Accountable Risk Owner | Supporting Functions |
|---|---|---|---|
| R-01 | Enterprise Identity Compromise | IT Infrastructure Manager | IAM Team, SOC |
| R-02 | Enterprise Server Ransomware | IT Infrastructure Manager | IT Operations, SOC |
| R-03 | Backup Infrastructure Compromise | IT Infrastructure Manager | Backup Administration, IT Operations |
| R-04 | Inadequate IT/OT Network Segmentation | Network Security Manager | Network Operations, OT Engineering |
| R-05 | Unauthorised SCADA Access | OT Operations Manager | OT Engineering, Cybersecurity |
| R-06 | HMI Service Disruption | OT Operations Manager | OT Engineering, OT Support |
| R-07 | Engineering Workstation Compromise | OT Engineering Manager | Engineering Support, Cybersecurity |
| R-08 | Unauthorised PLC Configuration Changes | OT Engineering Manager | Control Systems Engineering, OT Operations |
| R-09 | Third-Party Remote Access Compromise | Network Security Manager | Vendor Management, IT Security |
| R-10 | Security Monitoring Visibility Loss | SOC Manager | Security Operations, IT Infrastructure |
| R-11 | Industrial Historian Data Compromise | OT Operations Manager | OT Engineering, Cybersecurity |
| R-12 | Industrial Network Availability Disruption | Network Operations Manager | OT Engineering, Network Security |
| R-13 | Exploitation of Legacy OT Technology | OT Engineering Manager | OT Operations, Cybersecurity |
| R-14 | Unauthorised Disclosure of Engineering Information | OT Engineering Manager | Engineering Management, Information Security |
| R-15 | Virtualisation Infrastructure Compromise | IT Infrastructure Manager | IT Operations, Cybersecurity |

The assigned roles are representative organisational positions for the fictional environment. Actual organisations may use different reporting structures and job titles.

## 6. Risk Ownership and Responsibility Matrix

The following RACI model defines the proposed responsibilities for major risk management activities.

**RACI definitions:**

- **R — Responsible:** Performs the activity.
- **A — Accountable:** Ultimately answerable for the activity.
- **C — Consulted:** Provides input or specialist advice.
- **I — Informed:** Receives relevant updates.

| Activity | Executive Management | Risk Owner | Cybersecurity Team | Technical Team | OT Operations / Engineering |
|---|---|---|---|---|---|
| Establish risk appetite | A | C | C | I | C |
| Identify cybersecurity risks | I | A | R | R | C |
| Assess likelihood and impact | I | A | R | C | C |
| Recommend treatment measures | I | A | R | R | C |
| Approve technical implementation | I | A | C | R | R |
| Implement approved controls | I | A | C | R | R |
| Validate control effectiveness | I | A | R | R | C |
| Review residual risk | I | A | R | C | C |
| Accept significant business risk | A | R | C | I | C |
| Escalate unacceptable risks | A | R | C | I | C |
| Monitor risk status | I | A | R | R | C |

This RACI matrix is a proposed governance model. Formal organisational delegations should determine the actual approval authority for each activity.

## 7. Risk Acceptance Framework

### 7.1 Definition

Risk acceptance is a formal decision by an authorised individual or management authority to retain an identified risk rather than implement further treatment at that point.

Risk acceptance may be considered when:

- Further treatment is technically infeasible.
- The cost of additional treatment is disproportionate to the expected benefit.
- Operational constraints prevent immediate implementation.
- Existing controls provide an acceptable level of protection.
- Management consciously decides to retain the remaining exposure.

Risk acceptance must never be treated as automatic approval to ignore a known security weakness.

### 7.2 Risk Acceptance Conditions

Before a risk can be accepted, the following information should be documented:

1. Unique risk identifier.
2. Risk description and affected assets.
3. Inherent risk rating.
4. Existing security controls.
5. Proposed or implemented treatment measures.
6. Residual risk assessment.
7. Business justification for acceptance.
8. Potential operational and financial consequences.
9. Risk owner recommendation.
10. Approval from the appropriate authority.
11. Conditions or compensating controls.
12. Required review and reassessment triggers.

### 7.3 Risk Acceptance Authority

The following model provides illustrative approval guidance.

| Risk Classification | Proposed Approval Authority | Governance Requirement |
|---|---|---|
| Low | Delegated Risk Owner | Document the acceptance decision. |
| Medium | Department Manager or Delegated Management Authority | Document justification and relevant controls. |
| High | Executive Management or Authorised Risk Committee | Formal review, documented approval and escalation consideration. |
| Critical | Executive Management with appropriate specialist review | Immediate escalation and documented management decision. |

The actual approval authority must be established through the organisation's formal risk appetite, delegation of authority and governance policies.

**Important:** A risk owner cannot automatically accept a risk simply because they are responsible for it. Acceptance must remain within their delegated authority.

Risks involving unacceptable safety consequences, legal obligations or mandatory security requirements must not be accepted solely on the basis of a favourable business cost calculation.

## 8. Risk Escalation Process

Risks should be escalated when their potential consequences exceed the authority or risk tolerance of the assigned owner.

### Escalation Triggers

Escalation may be required when:

- A risk is classified as Critical.
- A High risk remains untreated or inadequately controlled.
- An identified vulnerability affects an important industrial system.
- A security incident could disrupt manufacturing operations.
- A proposed treatment may affect operational safety.
- A critical security control fails.
- A risk owner cannot obtain the resources required for treatment.
- A third-party security issue affects critical services.
- Residual risk exceeds the organisation's approved tolerance.

### Escalation Workflow

1. Identify and document the risk.
2. Assign the accountable risk owner.
3. Assess likelihood, impact and business consequences.
4. Recommend treatment measures.
5. Determine whether the risk falls within delegated authority.
6. Escalate risks requiring higher-level approval.
7. Record management decisions.
8. Track treatment or acceptance actions.
9. Monitor the risk for relevant changes.

## 9. Risk Acceptance Record Template

The following template can be used to document an individual risk acceptance decision.

### Risk Acceptance Record

| Field | Details |
|---|---|
| Risk ID | [Enter Risk ID] |
| Risk Title | [Enter Risk Title] |
| Affected Asset(s) | [Enter Asset ID and Name] |
| Risk Description | [Describe the risk scenario] |
| Inherent Risk Rating | [Low / Medium / High / Critical] |
| Existing Controls | [List existing controls] |
| Treatment Measures | [List proposed or implemented treatments] |
| Residual Risk Rating | [Enter assessed residual risk] |
| Acceptance Justification | [Explain why the remaining risk is being retained] |
| Compensating Controls | [Document additional safeguards] |
| Accountable Risk Owner | [Enter role] |
| Approval Authority | [Enter authorised role] |
| Decision | [Accepted / Rejected / Returned for Treatment] |
| Decision Date | [Enter date] |
| Supporting Evidence | [Enter evidence references] |
| Review Triggers | [Identify events requiring reassessment] |

### Approval Record

| Approval Role | Name / Designation | Decision | Date |
|---|---|---|---|
| Risk Owner | To be assigned | Pending | Pending |
| Authorised Management Approver | To be assigned | Pending | Pending |
| Cybersecurity Reviewer | To be assigned | Pending | Pending |
| OT Specialist Reviewer, if applicable | To be assigned | Pending | Pending |

**Note:** This is a blank governance template. No actual risk acceptance decision or management approval is being claimed.

## 10. Risk Review and Reassessment

Risk ownership and acceptance decisions should be reconsidered when significant changes occur.

Relevant reassessment triggers include:

- Introduction of new IT or OT assets.
- Changes to industrial network architecture.
- Significant changes in business processes.
- Discovery of new vulnerabilities.
- Changes in threat intelligence.
- Security incidents.
- Failure of an existing security control.
- Changes in vendor access arrangements.
- Changes to applicable legal or regulatory requirements.
- Changes in the organisation's risk appetite.

The assigned risk owner should coordinate reassessment with cybersecurity and relevant technical or operational personnel.

## 11. Risk Governance Reporting

Management reporting should provide a clear view of the organisation's cybersecurity risk position.

Recommended reporting information includes:

| Reporting Area | Information |
|---|---|
| Risk Distribution | Number of risks by classification. |
| Risk Ownership | Assigned owner for every identified risk. |
| Treatment Progress | Proposed, approved, implemented and validated treatments. |
| Risk Acceptance | Formally accepted risks and approval records. |
| Overdue Remediation | Risks awaiting required treatment or management decisions. |
| Control Effectiveness | Results of control validation and monitoring. |
| OT Security Exposure | Significant industrial security risks. |
| Emerging Risks | Newly identified threats and vulnerabilities. |
| Escalations | Risks requiring management attention. |

Reporting should distinguish between proposed controls, implemented controls and independently or operationally validated controls.

## 12. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is a fictional organisation.
- All organisational roles are illustrative.
- No real management approval has been obtained.
- No actual risk has been formally accepted.
- Risk acceptance authority must be defined by an organisation's governance policies.
- Risk ratings are based on the educational assessment model established in this project.
- OT-related decisions require consideration of safety and operational continuity.
- This document does not constitute a formal audit or certified risk management assessment.

## 13. References

The framework is informed by the following standards and guidance:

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

## 14. Conclusion

Effective cybersecurity risk management requires more than identifying threats and recommending controls. It also requires clear ownership, appropriate decision-making authority, documented risk acceptance and management accountability.

This framework establishes a proposed governance structure for managing the 15 identified cybersecurity risks within the fictional SteelWorks Manufacturing Ltd. environment.

It supports the integration of cybersecurity risk management with enterprise governance, industrial operations and technical security responsibilities.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Risk Ownership and Acceptance Framework  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This is an independent educational portfolio document. It does not represent the actual risk governance, risk acceptance decisions or internal security practices of JSW Steel or any other real organisation.
