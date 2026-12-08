# Industrial Cybersecurity Risk Rating Matrix

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Risk Rating Matrix |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the qualitative risk rating framework used to evaluate cybersecurity risks within the fictional SteelWorks Manufacturing Ltd. environment.

It establishes consistent criteria for assessing:

- Likelihood of a cybersecurity risk scenario.
- Potential business and operational impact.
- Inherent risk scores.
- Risk classification levels.
- Risk prioritisation and escalation.
- Residual risk evaluation.

The matrix applies to enterprise IT, industrial OT, network infrastructure, cybersecurity systems and supporting infrastructure.

## 3. Risk Calculation

The project uses a 5 × 5 qualitative risk assessment model.

**Risk Score = Likelihood × Impact**

Both likelihood and impact receive a rating between 1 and 5.

The resulting score ranges from 1 to 25.

| Component | Minimum | Maximum |
|---|---:|---:|
| Likelihood | 1 | 5 |
| Impact | 1 | 5 |
| Risk Score | 1 | 25 |

The numerical score supports consistent prioritisation. It does not represent a statistically calculated probability or financial loss estimate.

## 4. Likelihood Rating Scale

Likelihood represents the assessed plausibility of a risk scenario occurring within the defined environment.

| Rating | Level | Description |
|---:|---|---|
| 1 | Rare | The scenario is highly unlikely under the stated assumptions. |
| 2 | Unlikely | The scenario is possible but would require unusual circumstances. |
| 3 | Possible | The scenario could occur under plausible conditions. |
| 4 | Likely | The scenario has credible conditions that make occurrence reasonably expected. |
| 5 | Almost Certain | The scenario is expected to occur frequently or is already recurring under the assessed conditions. |

### 4.1 Likelihood Assessment Considerations

Likelihood should be assessed using relevant information, including:

- Exposure of the affected asset.
- Accessibility of the attack path.
- Threat actor capability and motivation.
- Existing security controls.
- Known weaknesses or misconfigurations.
- Historical incidents, where reliable information is available.
- External connectivity and remote access arrangements.
- Availability of exploit techniques.
- Dependencies on other systems.

A high-profile threat does not automatically justify a high likelihood rating. The scenario must be evaluated in the context of the affected environment.

## 5. Impact Rating Scale

Impact represents the potential consequences if the risk scenario occurs.

The assessment considers:

- Business disruption.
- Manufacturing disruption.
- Confidentiality loss.
- Integrity compromise.
- Availability loss.
- Operational safety implications.
- Environmental consequences.
- Legal, regulatory and contractual consequences.
- Financial and reputational consequences.

| Rating | Level | Description |
|---:|---|---|
| 1 | Insignificant | Minimal disruption with negligible business or operational consequences. |
| 2 | Minor | Limited disruption that can be managed through normal operational processes. |
| 3 | Moderate | Noticeable disruption requiring coordinated technical or business response. |
| 4 | Major | Significant business or manufacturing disruption requiring substantial recovery or management intervention. |
| 5 | Severe | Potentially extensive or prolonged disruption, serious business consequences or significant safety and environmental implications. |

### 5.1 Enterprise IT Impact Considerations

For enterprise IT assets, impact may include:

- Loss of access to important business applications.
- Exposure of confidential business information.
- Compromise of identity and authentication services.
- Corruption of business records.
- Disruption of administrative and operational support services.
- Significant recovery costs.

### 5.2 Industrial OT Impact Considerations

For industrial OT assets, impact may include:

- Loss of supervisory visibility.
- Disruption of industrial control functions.
- Unauthorised modification of control configurations.
- Interruption of manufacturing activities.
- Loss of process data integrity.
- Damage to equipment or production infrastructure.
- Potential consequences for personnel safety or the environment.

Industrial safety consequences require specialist assessment and must not be reduced to a cybersecurity score alone.

## 6. Risk Classification Thresholds

The calculated risk score is assigned one of four risk levels.

| Risk Score | Risk Level | General Interpretation |
|---:|---|---|
| 1–4 | Low | Limited assessed exposure requiring appropriate routine controls. |
| 5–9 | Medium | Risk requiring documented management and appropriate treatment consideration. |
| 10–16 | High | Significant risk requiring prioritised treatment and management attention. |
| 17–25 | Critical | Very significant risk requiring urgent escalation and treatment consideration. |

The classification thresholds are project-defined qualitative criteria.

They are not universal thresholds prescribed by ISO 27001, IEC 62443 or NIST.

## 7. 5 × 5 Risk Matrix

The following matrix combines likelihood and impact ratings.

| Likelihood / Impact | 1 — Insignificant | 2 — Minor | 3 — Moderate | 4 — Major | 5 — Severe |
|---|---:|---:|---:|---:|---:|
| **5 — Almost Certain** | 5 Medium | 10 High | 15 High | 20 Critical | 25 Critical |
| **4 — Likely** | 4 Low | 8 Medium | 12 High | 16 High | 20 Critical |
| **3 — Possible** | 3 Low | 6 Medium | 9 Medium | 12 High | 15 High |
| **2 — Unlikely** | 2 Low | 4 Low | 6 Medium | 8 Medium | 10 High |
| **1 — Rare** | 1 Low | 2 Low | 3 Low | 4 Low | 5 Medium |

### 7.1 Risk Matrix Interpretation

The matrix supports consistent prioritisation across the project.

Examples:

| Likelihood | Impact | Score | Risk Level |
|---:|---:|---:|---|
| 5 | 5 | 25 | Critical |
| 4 | 4 | 16 | High |
| 3 | 3 | 9 | Medium |
| 2 | 2 | 4 | Low |
| 1 | 1 | 1 | Low |

## 8. Risk Response and Prioritisation

The following response principles apply.

| Risk Level | Response Expectation |
|---|---|
| Critical | Escalate promptly to the appropriate management and operational authorities. Prioritise treatment and evaluate whether the affected activity requires restriction or suspension through authorised procedures. |
| High | Prioritise treatment planning, assign a risk owner and establish appropriate monitoring and management oversight. |
| Medium | Document the risk, identify proportionate treatment measures and monitor changes in exposure. |
| Low | Maintain appropriate baseline controls and review when relevant changes occur. |

Risk levels guide prioritisation but do not replace formal business risk acceptance.

Where a scenario presents a potential immediate safety or environmental concern, the appropriate safety and operational escalation procedures take precedence over the numerical risk score.

## 9. Inherent Risk Assessment

Inherent risk is evaluated before considering the additional treatment measures proposed for the risk scenario.

The following information should be recorded:

| Field | Description |
|---|---|
| Risk ID | Unique identifier assigned to the risk. |
| Affected Asset | Asset or assets exposed to the scenario. |
| Likelihood | Rating from 1 to 5. |
| Impact | Rating from 1 to 5. |
| Inherent Score | Likelihood multiplied by impact. |
| Inherent Risk Level | Low, Medium, High or Critical. |

Existing controls should only influence an assessment when their presence and relevance are sufficiently supported.

## 10. Residual Risk Assessment

Residual risk represents the risk remaining after considering the relevant implemented controls.

The assessment should consider:

- Control implementation status.
- Control design and suitability.
- Evidence of operating effectiveness.
- Remaining vulnerabilities.
- Exposure through dependencies.
- Changes in likelihood.
- Changes in potential impact.

A proposed control must not automatically reduce a risk score.

Where treatment measures have not been implemented or validated, the resulting residual rating must be labelled as an estimated target rather than an established residual risk.

## 11. Risk Acceptance Considerations

Risk acceptance requires an authorised decision.

The following principles apply:

- Critical risks require escalation and documented management review.
- High risks require a documented treatment or acceptance decision by an authorised authority.
- Medium risks should have an assigned owner and documented treatment rationale.
- Low risks should remain subject to appropriate baseline controls and review.
- Safety-related concerns must be escalated through appropriate operational and safety governance.

Acceptance decisions should document the rationale, approving authority, applicable conditions and review requirements.

## 12. Assessment Consistency Rules

To maintain consistency across the risk register:

1. Every risk must use the same likelihood scale.
2. Every risk must use the same impact scale.
3. Risk scores must be calculated using likelihood multiplied by impact.
4. Risk classifications must follow the defined thresholds.
5. Ratings must be supported by a documented rationale.
6. IT and OT operational contexts must be considered separately where appropriate.
7. Risk ratings must not be lowered solely because a control has been recommended.
8. Safety-related consequences must receive appropriate specialist consideration.
9. Changes to ratings must be documented.
10. Risk acceptance must be assigned to an authorised risk owner or authority.

## 13. Assumptions and Limitations

- The scoring model is qualitative.
- Scores are not statistically derived probabilities.
- The thresholds are designed for this educational project.
- Actual organisations may use different risk appetite and classification criteria.
- Business impact depends on the organisation's operating context.
- Safety and environmental risks require specialist assessment.
- Risk ratings must be reviewed when relevant assumptions or conditions change.

## 14. References

The risk assessment approach is informed by:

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

This risk rating matrix establishes a consistent framework for evaluating likelihood, impact and risk severity across the fictional industrial environment.

It provides the scoring criteria required for the threat assessment, risk register, treatment plan and residual risk evaluation.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)  
**Document Type:** Risk Rating Matrix  
**Classification:** Educational / Portfolio Project

**Disclaimer:** This matrix is an independent educational assessment framework. It does not represent a universally prescribed risk scoring model or a formally approved risk appetite for any real organisation.
