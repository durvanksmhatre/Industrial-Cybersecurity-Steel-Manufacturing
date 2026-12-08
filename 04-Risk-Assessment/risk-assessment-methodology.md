# Industrial Cybersecurity Risk Assessment Methodology

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Risk Assessment Methodology |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the methodology used to identify, analyse, evaluate and treat cybersecurity risks within the fictional SteelWorks Manufacturing Ltd. environment.

The methodology provides a consistent approach to evaluating risks affecting enterprise IT, industrial Operational Technology (OT), network infrastructure, cybersecurity systems and supporting infrastructure.

It considers the different operational requirements of IT and OT environments, particularly the importance of industrial availability, system integrity, manufacturing continuity and operational safety.

The methodology is designed for an educational portfolio project and is not a substitute for an organisation's formally approved risk management procedure.

## 3. Risk Assessment Objectives

The objectives are to:

- Establish a consistent cybersecurity risk assessment process.
- Identify threats and potential vulnerabilities affecting representative assets.
- Evaluate the likelihood of cybersecurity risk scenarios.
- Determine potential business and operational impacts.
- Calculate inherent risk ratings.
- Recommend suitable risk treatment measures.
- Identify accountable risk owners.
- Evaluate residual risk after treatment.
- Support ongoing risk monitoring and review.

## 4. Assessment Scope

The methodology applies to the following environments:

| Environment | Scope |
|---|---|
| Enterprise IT | Identity services, business applications, servers, endpoints and backup systems. |
| Industrial OT | SCADA, HMI, PLCs, engineering workstations, historians and industrial process components. |
| Network Infrastructure | Network switches, Industrial DMZ, OT Security Gateway and remote access infrastructure. |
| Cybersecurity Systems | SIEM, EDR, IDS, log management and vulnerability management. |
| Supporting Infrastructure | Virtualisation, storage, power backup and supporting recovery systems. |

The assessment uses the 31 representative assets documented in the asset inventory.

## 5. Risk Assessment Approach

The project follows a structured risk assessment process.

### Phase 1 — Asset Identification

Identify the assets that support business and manufacturing operations.

Asset information is obtained from:

- Asset register.
- Asset classification and criticality assessment.
- Asset dependency matrix.
- Asset ownership and responsibility documentation.
- Industrial network architecture.

### Phase 2 — Threat Identification

Identify events or circumstances that could negatively affect an asset or business process.

Examples include:

- Ransomware infection.
- Credential compromise.
- Unauthorised privileged access.
- Malicious insider activity.
- Third-party compromise.
- Industrial network intrusion.
- Unauthorised controller configuration changes.
- Backup infrastructure compromise.
- Denial of service.
- Loss of security monitoring visibility.

### Phase 3 — Vulnerability Identification

Identify weaknesses that could be exploited by a threat.

Examples include:

- Inadequate network segmentation.
- Weak authentication practices.
- Excessive privileges.
- Insecure remote access arrangements.
- Unsupported software.
- Insufficient logging.
- Inadequate backup protection.
- Weak change management.
- Inadequate vendor access controls.

These are potential weaknesses for assessment, not confirmed vulnerabilities in real systems.

### Phase 4 — Risk Scenario Development

Combine the relevant asset, threat, vulnerability and potential consequence into a clearly defined risk scenario.

Example:

| Element | Description |
|---|---|
| Asset | SWM-OT-003 — SCADA Server |
| Threat | Unauthorised access by a malicious actor |
| Potential Vulnerability | Insufficient access restrictions |
| Risk Event | An unauthorised user gains access to the SCADA environment. |
| Potential Consequence | Loss of supervisory visibility or disruption of industrial operations. |

### Phase 5 — Likelihood Assessment

Evaluate how plausible the risk scenario is based on the defined likelihood criteria.

### Phase 6 — Impact Assessment

Evaluate the potential consequences for business operations, manufacturing, safety, confidentiality, integrity and availability.

### Phase 7 — Inherent Risk Evaluation

Calculate the initial risk rating before considering additional proposed treatment measures.

**Inherent Risk = Likelihood × Impact**

### Phase 8 — Risk Treatment

Determine whether the risk should be avoided, mitigated, transferred or accepted.

### Phase 9 — Residual Risk Evaluation

Evaluate the remaining risk after considering the effectiveness of implemented controls.

Where controls are only proposed, the residual rating must be clearly identified as an estimated or target assessment rather than a verified result.

### Phase 10 — Monitoring and Review

Identify responsible owners, monitoring requirements, review triggers and evidence needed to reassess the risk.

## 6. Risk Assessment Model

The project uses a qualitative 5 × 5 risk assessment model.

Each risk scenario receives:

- A likelihood rating from 1 to 5.
- An impact rating from 1 to 5.
- A calculated risk score from 1 to 25.

The calculation is:

**Risk Score = Likelihood × Impact**

The risk score is used to assign an initial risk category.

Detailed rating definitions and thresholds are documented in `risk-rating-matrix.md`.

## 7. Inherent Risk Assessment

Inherent risk represents the assessed risk before considering the additional risk treatment measures being evaluated.

The assessment considers the existing conceptual environment and its stated assumptions.

For each risk scenario, the assessment records:

- Risk ID.
- Risk title.
- Affected asset or assets.
- Threat.
- Potential vulnerability.
- Risk event.
- Potential consequence.
- Likelihood.
- Impact.
- Inherent risk score.
- Inherent risk level.

Existing controls may be acknowledged where supported by project evidence, but their effectiveness must not be assumed.

## 8. Risk Treatment Strategy

Four risk treatment options are considered.

| Treatment | Description | Example |
|---|---|---|
| Mitigate | Introduce or strengthen controls to reduce likelihood or impact. | Implement controlled remote access and stronger authentication. |
| Avoid | Stop or change an activity that creates unacceptable risk. | Remove an unnecessary direct connection to an OT environment. |
| Transfer | Share or transfer defined financial or contractual consequences. | Use suitable insurance or contractual risk allocation. |
| Accept | Formally acknowledge and retain a risk within authorised risk tolerance. | Accept a documented low residual risk with an approved rationale. |

Risk acceptance must be authorised by the appropriate business or risk authority.

Transferring financial consequences does not eliminate the underlying cybersecurity or operational risk.

## 9. Residual Risk Assessment

Residual risk is the risk remaining after implemented controls have been considered.

The assessment evaluates:

- Whether the proposed treatment has actually been implemented.
- Whether implementation evidence is available.
- Whether the control addresses the identified risk scenario.
- Whether the control has been tested or otherwise validated.
- Whether additional vulnerabilities or dependencies remain.
- Whether the remaining risk is acceptable to the authorised risk owner.

A control recommendation alone does not justify reducing a risk rating.

For portfolio scenarios where controls have not been implemented or validated, the residual rating must be presented as an illustrative target or estimated rating.

## 10. IT and OT Risk Considerations

Enterprise IT and industrial OT risks must be assessed using the operational context of the affected environment.

| Assessment Area | Enterprise IT Considerations | Industrial OT Considerations |
|---|---|---|
| Confidentiality | Protection of business and personal information. | Protection of process information, engineering data and configurations. |
| Integrity | Accuracy of business records and system configurations. | Integrity of control logic, process data and industrial configurations. |
| Availability | Availability of business applications and services. | Availability of industrial operations and control systems. |
| Change Management | Controlled software and infrastructure changes. | Carefully authorised and validated engineering changes. |
| Vulnerability Management | Patch management and vulnerability remediation. | Risk-based assessment considering compatibility and operational constraints. |
| Monitoring | Endpoint, identity, application and network monitoring. | Passive network monitoring and suitable industrial security telemetry. |
| Incident Response | Containment and recovery of affected IT services. | Coordinated response that protects safety and process stability. |

### 10.1 Operational Safety

Potential consequences involving physical processes, personnel safety or environmental impact require specialist assessment.

Cybersecurity risk ratings in this project do not replace process hazard analysis, safety engineering or safety integrity assessments.

No active testing of real industrial control equipment is included in this project.

## 11. Risk Ownership

Each identified risk should have an assigned risk owner.

The risk owner is responsible for:

- Understanding the business consequences of the risk.
- Reviewing the proposed treatment.
- Supporting treatment prioritisation.
- Coordinating relevant stakeholders.
- Reviewing residual risk.
- Escalating risks requiring formal acceptance.

Technical teams may implement controls, but technical implementation responsibility does not automatically make them the business risk owner.

Detailed responsibilities are documented in `risk-ownership-and-acceptance.md`.

## 12. Risk Monitoring and Review

Risk assessments should be reviewed when significant changes occur.

Examples include:

- Introduction of new industrial assets.
- Changes to IT/OT network architecture.
- New remote access arrangements.
- Significant software or firmware changes.
- Identification of new vulnerabilities.
- Major cybersecurity incidents.
- Changes in business or manufacturing requirements.
- Changes in applicable legal, regulatory or contractual obligations.
- Changes to security controls or their effectiveness.

Monitoring evidence may include:

- Security event records.
- Vulnerability assessment reports.
- Access review records.
- Change management records.
- Backup and recovery test results.
- Incident reports.
- Network architecture reviews.
- Control validation records.

## 13. Evidence and Documentation Requirements

Each assessed risk should have sufficient supporting information to explain its rating and treatment.

Evidence may include:

| Evidence Type | Purpose |
|---|---|
| Asset Register | Identifies affected assets. |
| Architecture Diagram | Provides network and system context. |
| Risk Scenario Description | Explains the potential risk event. |
| Security Configuration Evidence | Supports assessment of existing controls. |
| Monitoring Records | Demonstrates available security visibility. |
| Access Review Records | Supports access control assessment. |
| Backup Test Evidence | Supports recovery capability assessment. |
| Treatment Validation | Demonstrates whether a treatment is effective. |

Where evidence is unavailable, the assessment must state its assumptions and limitations.

## 14. Methodology Limitations

- The organisation and assets are fictional.
- Risk scenarios are representative and educational.
- Likelihood and impact ratings are qualitative.
- No real production environment has been inspected.
- No formal penetration test or vulnerability assessment has been performed.
- Control effectiveness is not assumed without evidence.
- Residual risk estimates are not verified operational results.
- Safety-related assessments require specialist involvement.

## 15. References

The methodology is informed by the following frameworks and guidance:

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

## 16. Conclusion

This methodology establishes a consistent and documented approach for evaluating cybersecurity risks within the fictional steel manufacturing environment.

By connecting asset identification, threat analysis, vulnerability assessment, risk evaluation, treatment and residual risk review, it provides the foundation for a structured industrial cybersecurity risk management process.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Risk Assessment Methodology  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This document is an independent educational portfolio deliverable. It does not represent a formally approved organisational risk management methodology or a verified assessment of any real industrial environment.
