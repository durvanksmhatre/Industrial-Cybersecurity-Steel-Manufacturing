# Industrial Cybersecurity Risk Summary and Recommendations

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | Risk Summary and Recommendations |
| Document ID | FR-03 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Status | Illustrative Risk Summary |

---

## 2. Purpose

This document consolidates the cybersecurity risk assessment performed for the fictional SteelWorks Manufacturing Ltd. environment.

It presents the overall risk profile, risk distribution, major risk themes, treatment priorities and proposed management recommendations.

The objective is to translate the detailed risk register into a concise management-level view that supports cybersecurity governance and improvement planning.

This document should be read alongside the detailed risk assessment documentation in Folder 04.

## 3. Risk Assessment Overview

The project uses a qualitative 5×5 risk assessment methodology.

The assessment considers:

- Critical business and manufacturing processes.
- Enterprise IT assets.
- Industrial OT assets.
- Network infrastructure.
- Cybersecurity systems.
- Threat scenarios.
- Identified vulnerabilities.
- Existing and proposed security controls.
- Business and operational impact.
- Proposed risk treatment.

Risk is calculated using:

**Risk Score = Likelihood × Impact**

Both likelihood and impact are rated on a scale from 1 to 5.

The resulting score determines the risk classification.

## 4. Risk Rating Classification

| Risk Score | Rating | Interpretation |
|---|---|---|
| 1–4 | Low | Limited assessed risk requiring appropriate monitoring |
| 5–9 | Medium | Risk requiring planned treatment or monitoring |
| 10–16 | High | Significant risk requiring prioritised treatment |
| 17–25 | Critical | Severe risk requiring urgent management attention |

The rating model is a project-defined qualitative methodology and does not represent an externally certified risk calculation method.

## 5. Overall Risk Register Summary

The project identifies 15 representative cybersecurity risk scenarios.

### Inherent Risk Distribution

| Risk Classification | Number of Risks |
|---|---:|
| Critical | 0 |
| High | 12 |
| Medium | 3 |
| Low | 0 |
| **Total** | **15** |

### Key Interpretation

The illustrative assessment identifies a concentration of High-rated risks.

This indicates that the fictional organisation should give significant attention to industrial network security, access management, threat detection, recovery protection and incident response.

The absence of Critical-rated scenarios in this particular assessment does not mean that the environment is free from severe cybersecurity threats.

## 6. Target Residual Risk Summary

The residual risk assessment documents proposed target ratings following the application of recommended treatment measures.

| Risk Classification | Inherent Risk Count | Target Residual Risk Count |
|---|---:|---:|
| Critical | 0 | 0 |
| High | 12 | 5 |
| Medium | 3 | 9 |
| Low | 0 | 1 |
| **Total** | **15** | **15** |

**Important:** Target residual ratings are illustrative estimates. They do not demonstrate that risk has actually been reduced or that recommended controls have been implemented and validated.

Actual residual risk must be reassessed using evidence of control implementation and effectiveness.

## 7. Major Cybersecurity Risk Themes

The following themes represent important areas considered in the project's risk assessment.

### 7.1 IT/OT Network Segmentation

**Risk Area:** Industrial Network Security

Inadequate separation between enterprise IT and industrial OT may create additional attack paths into manufacturing environments.

Potential consequences include:

- Unauthorised access to industrial systems.
- Lateral movement between network zones.
- Disruption to industrial communication.
- Increased incident containment complexity.

**Recommended Treatment:**

- Establish controlled IT/OT security boundaries.
- Implement an appropriately designed Industrial DMZ.
- Restrict cross-zone communication.
- Apply deny-by-default principles.
- Monitor approved network flows.

### 7.2 Privileged Access Compromise

**Risk Area:** Identity and Access Management

Compromised administrative or engineering accounts may provide unauthorised control over critical infrastructure.

Potential consequences include:

- Unauthorised system changes.
- Privilege escalation.
- Access to sensitive information.
- Disruption of business or industrial services.

**Recommended Treatment:**

- Implement least privilege.
- Separate administrative and standard accounts.
- Apply MFA where supported.
- Monitor privileged activity.
- Review access permissions.

### 7.3 Unauthorised Remote Access

**Risk Area:** Remote Access Security

Poorly controlled remote access may expose enterprise and industrial systems to external threats.

Potential consequences include:

- Unauthorised vendor access.
- Compromised remote sessions.
- Unapproved engineering activity.
- Increased exposure of industrial networks.

**Recommended Treatment:**

- Use approved remote access gateways.
- Require documented authorisation.
- Restrict access to approved systems.
- Monitor remote sessions.
- Review vendor access periodically.

### 7.4 Incomplete Asset Visibility

**Risk Area:** Asset Management

Incomplete asset information may prevent the organisation from understanding its technology exposure and critical dependencies.

Potential consequences include:

- Unknown or unmanaged assets.
- Incomplete vulnerability assessment.
- Weak ownership accountability.
- Delayed incident investigation.

**Recommended Treatment:**

- Maintain an accurate asset register.
- Identify asset owners.
- Document dependencies.
- Classify business criticality.
- Review inventory changes.

### 7.5 Insufficient Industrial Monitoring

**Risk Area:** Security Monitoring

Limited visibility into industrial network communication may delay the identification of suspicious activity.

Potential consequences include:

- Undetected network anomalies.
- Incomplete security investigations.
- Delayed incident escalation.
- Reduced understanding of industrial activity.

**Recommended Treatment:**

- Deploy appropriately designed monitoring capabilities.
- Evaluate passive network monitoring.
- Verify sensor visibility.
- Integrate relevant security events.
- Validate detection coverage.

### 7.6 Ransomware and Business Disruption

**Risk Area:** Enterprise Security and Business Continuity

A ransomware incident affecting enterprise services may disrupt essential business functions and supporting manufacturing dependencies.

Potential consequences include:

- Unavailable business applications.
- Loss of access to information.
- Disruption to planning and logistics.
- Recovery difficulties.
- Potential impact on manufacturing coordination.

**Recommended Treatment:**

- Strengthen endpoint protection.
- Protect privileged accounts.
- Improve security monitoring.
- Maintain protected backups.
- Establish tested incident response and recovery procedures.

### 7.7 Backup Infrastructure Compromise

**Risk Area:** Backup and Recovery

Compromised backup infrastructure may reduce the organisation's ability to recover following a major incident.

Potential consequences include:

- Unavailable recovery copies.
- Corrupted backups.
- Extended recovery periods.
- Loss of important configurations.

**Recommended Treatment:**

- Restrict backup administration.
- Protect recovery copies.
- Verify backup integrity.
- Maintain appropriate backup separation.
- Conduct controlled restoration validation.

### 7.8 OT Configuration Integrity

**Risk Area:** Industrial Engineering Security

Unauthorised or undocumented configuration changes may affect industrial system reliability and recovery.

Potential consequences include:

- Unexpected controller behaviour.
- Configuration inconsistency.
- Difficult recovery.
- Reduced investigation capability.

**Recommended Treatment:**

- Maintain approved configuration baselines.
- Restrict engineering access.
- Apply change management.
- Preserve authorised configuration backups.
- Validate configuration integrity.

## 8. Risk Treatment Strategy

The project considers four recognised risk treatment approaches.

| Treatment | Description | Example |
|---|---|---|
| Mitigate | Reduce likelihood or impact through security controls | Improve segmentation and access restrictions |
| Avoid | Discontinue an activity that creates unacceptable risk | Remove an unnecessary remote access pathway |
| Transfer | Allocate certain financial or contractual consequences to another party | Appropriate cyber insurance or contractual arrangements |
| Accept | Formally acknowledge and approve a remaining risk | Authorised acceptance of a documented residual risk |

Risk acceptance must be performed by an authorised organisational representative.

It must include documented justification, ownership and review requirements.

## 9. Recommended Risk Treatment Priorities

The following recommendations represent proposed priorities for the fictional organisation.

| Priority | Recommended Action | Responsible Function |
|---|---|---|
| Critical | Review and establish secure IT/OT network boundaries | IT and OT Management |
| High | Strengthen privileged and administrative access controls | IT Security |
| High | Formalise industrial remote access procedures | OT Management |
| High | Improve OT asset visibility and ownership | OT Engineering |
| High | Establish industrial network monitoring | OT Security |
| High | Improve threat detection and alert investigation | Security Operations |
| High | Establish coordinated IT/OT incident response | Incident Response Management |
| High | Protect and validate backup infrastructure | IT Infrastructure |
| Medium | Improve security control evidence management | GRC / Information Security |
| Medium | Strengthen supplier security arrangements | Procurement and Security |
| Medium | Improve configuration management | OT Engineering |
| Medium | Conduct continuity and recovery exercises | Business Continuity Management |

These priorities are proposed recommendations, not approved organisational commitments.

## 10. Management Recommendations

### Recommendation 1 — Establish Strong IT/OT Security Boundaries

Management should support a formally documented industrial network security architecture.

The architecture should define approved communication pathways, security zones, network boundaries and monitoring requirements.

### Recommendation 2 — Strengthen Identity and Access Governance

Administrative, engineering and vendor access should be governed through documented approval, authentication, least privilege and monitoring requirements.

### Recommendation 3 — Improve OT Asset Visibility

A maintained asset inventory should identify critical systems, asset owners, dependencies and relevant security requirements.

### Recommendation 4 — Improve Industrial Threat Detection

Security monitoring should include appropriate enterprise and industrial telemetry, with validated detection use cases and defined investigation responsibilities.

### Recommendation 5 — Formalise IT/OT Incident Response

Incident response procedures should establish decision-making authority and coordination between cybersecurity, IT, OT operations, engineering and management.

### Recommendation 6 — Strengthen Backup and Recovery Resilience

Critical recovery sources should be protected, verified and periodically assessed through authorised restoration exercises.

### Recommendation 7 — Improve Security Governance

Security controls should have defined owners, implementation evidence, validation criteria and corrective action tracking.

### Recommendation 8 — Improve Business Continuity Preparedness

Business continuity and disaster recovery arrangements should account for manufacturing dependencies, operational safety and recovery acceptance requirements.

## 11. Risk Monitoring and Review

Risk management should be maintained as an ongoing organisational activity.

Recommended activities include:

- Reviewing risk register entries.
- Monitoring changes in threat exposure.
- Reviewing newly identified vulnerabilities.
- Assessing changes to industrial assets.
- Evaluating security control effectiveness.
- Reviewing incidents and near misses.
- Tracking treatment progress.
- Reassessing residual risk.
- Escalating risks that exceed organisational acceptance criteria.

Risk reviews should be conducted by appropriate risk owners and relevant technical stakeholders.

## 12. Risk Ownership and Accountability

| Function | Risk Management Responsibility |
|---|---|
| Senior Management | Risk governance and major risk acceptance |
| IT Management | Enterprise IT risk ownership |
| OT Management | Industrial operational risk coordination |
| OT Engineering | Engineering and configuration-related risks |
| Information Security | Cybersecurity governance and oversight |
| Security Operations | Detection and monitoring risks |
| Incident Response | Incident-related risk coordination |
| Business Continuity Management | Continuity and recovery risks |
| Procurement | Supplier and third-party risk coordination |
| Asset Owners | Asset-specific risk management |

The actual allocation of accountability must follow the organisation's approved governance structure.

## 13. Risk Assessment Limitations

The assessment has several limitations:

- The organisation is fictional.
- Asset information is representative rather than production-derived.
- Threat and vulnerability scenarios are illustrative.
- Risk ratings use qualitative judgement.
- No real industrial infrastructure has been assessed.
- Proposed controls have not automatically been treated as implemented.
- Target residual risk values are not verified reductions.
- Risk ownership is proposed rather than formally assigned by a real organisation.

A real industrial risk assessment would require validated asset information, operational input, technical evidence and management review.

## 14. Relationship With Other Project Documents

| Document | Relationship |
|---|---|
| Risk Assessment Methodology | Defines the assessment approach |
| Risk Rating Matrix | Defines likelihood and impact scoring |
| Threat and Vulnerability Assessment | Identifies representative threats and weaknesses |
| Industrial Cybersecurity Risk Register | Contains the 15 detailed risk scenarios |
| Risk Treatment Plan | Documents proposed treatment actions |
| Risk Ownership and Acceptance | Defines risk accountability |
| Residual Risk Assessment | Documents illustrative target residual ratings |
| Project Findings and Observations | Consolidates improvement opportunities |
| Control Assessment and Validation | Defines evidence-based control assessment |

## 15. Conclusion

The project's illustrative risk assessment highlights the importance of managing cybersecurity risks across interconnected enterprise IT and industrial OT environments.

Network segmentation, privileged access, industrial remote access, asset visibility, security monitoring, incident response and recovery resilience represent important improvement areas.

Effective industrial cybersecurity requires coordinated technical controls, operational governance, risk ownership and continuous validation.

The recommendations in this document provide a structured basis for prioritising cybersecurity improvements within the fictional SteelWorks Manufacturing Ltd. environment.

---

## 16. Author

**Durvank Shashank Mhatre**

Industrial Cybersecurity | IT/OT Security | SOC | GRC

---

**End of Document**
