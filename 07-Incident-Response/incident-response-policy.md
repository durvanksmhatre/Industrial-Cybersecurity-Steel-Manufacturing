# Industrial Cybersecurity Incident Response Policy

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Response Policy |
| Document ID | IR-POL-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

The purpose of this policy is to establish the management principles, governance requirements and organisational expectations for identifying, reporting, managing and resolving cybersecurity incidents.

The policy provides a consistent foundation for incident response across enterprise IT, industrial OT, network infrastructure and supporting systems.

It aims to:

- Protect organisational information and technology assets.
- Minimise the impact of cybersecurity incidents.
- Support the safe continuation of essential manufacturing operations.
- Establish clear incident reporting and escalation responsibilities.
- Ensure coordinated response between IT, OT and cybersecurity teams.
- Preserve relevant evidence for investigation.
- Support business continuity and recovery.
- Promote continuous improvement through post-incident reviews.

## 3. Policy Scope

This policy applies to the fictional SteelWorks Manufacturing Ltd. environment and covers the following areas.

### 3.1 Enterprise IT

- Identity and access management systems.
- Enterprise servers.
- ERP and business applications.
- Email systems.
- Employee workstations.
- Database infrastructure.
- Backup systems.

### 3.2 Industrial OT

- SCADA systems.
- Human-Machine Interfaces.
- Engineering workstations.
- Programmable Logic Controllers.
- Industrial historians.
- Industrial network infrastructure.
- Manufacturing operations systems.

### 3.3 Supporting Infrastructure

- Enterprise and industrial network gateways.
- Firewalls and network switches.
- Security monitoring infrastructure.
- Virtualisation platforms.
- Remote access infrastructure.
- Backup storage systems.

### 3.4 People and Responsibilities

The policy applies to personnel and authorised third parties who manage, operate, support or access the in-scope environment.

## 4. Policy Statement

SteelWorks Manufacturing Ltd. shall maintain a structured incident response capability to identify, report, assess, contain, investigate, recover from and learn from cybersecurity incidents.

All personnel must report suspected cybersecurity incidents through the designated reporting channels.

Incident response activities must be authorised, documented and coordinated with the appropriate system owners and operational teams.

For incidents involving industrial environments, personnel safety and process safety shall take precedence over ordinary IT containment procedures.

No individual shall independently perform disruptive actions against industrial systems without the required operational approval.

## 5. Policy Principles

### 5.1 Safety First

Personnel safety, environmental protection and industrial process safety must remain the highest priorities during incident response.

### 5.2 Timely Reporting

Employees, contractors and authorised third parties must promptly report suspected incidents through approved reporting channels.

### 5.3 Controlled Incident Handling

Incident response activities must follow approved procedures and the authority assigned to the relevant response personnel.

### 5.4 Least Privilege

Access to systems, investigation tools and incident evidence must be restricted to authorised personnel.

### 5.5 Evidence Integrity

Relevant evidence must be protected against unauthorised modification, deletion or disclosure.

### 5.6 IT/OT Coordination

Incidents affecting industrial assets must involve appropriate OT operations and engineering representatives.

### 5.7 Business Continuity

Incident response decisions must consider the availability of critical business services and manufacturing processes.

### 5.8 Continuous Improvement

Lessons identified during incident investigations and exercises must be considered for improvements to security controls, procedures and training.

## 6. Incident Reporting Requirements

All personnel must report suspected or confirmed cybersecurity incidents.

Examples include:

- Unexpected authentication failures.
- Suspicious account creation.
- Unauthorised privileged activity.
- Malware or ransomware alerts.
- Unexpected changes to important files.
- Suspicious network communication.
- Unauthorised remote access.
- Unusual SCADA or HMI behaviour.
- Suspected PLC configuration changes.
- Loss of security monitoring visibility.
- Backup failures or suspected backup compromise.
- Unauthorised disclosure of business or engineering information.

Incident reports should contain, where known:

- Name or role of the reporting person.
- Date and time observed, including time zone.
- Affected system or asset.
- Description of the suspicious activity.
- Relevant alerts or error messages.
- Business or operational impact.
- Actions already taken.
- Supporting evidence or references.

Personnel must not delay reporting merely because the incident has not been confirmed.

## 7. Incident Classification and Severity

All reported incidents must be assessed and assigned an appropriate classification and severity.

The proposed severity categories are:

| Severity | Description | General Response Expectation |
|---|---|---|
| Critical | Severe impact on safety, critical manufacturing operations, major infrastructure or widespread organisational services | Immediate escalation to senior management and relevant operational authorities |
| High | Significant compromise of important systems, sensitive information or essential services | Prompt escalation and coordinated incident response |
| Medium | Limited compromise or disruption affecting identifiable systems or business functions | Investigation and controlled remediation |
| Low | Minor security event with limited impact and no confirmed significant compromise | Record, assess and resolve through the appropriate process |

Detailed classification criteria and examples are defined in `incident-classification-and-severity.md`.

Severity must be based on actual and potential impact, not merely the technology that generated the alert.

## 8. Incident Response Authority

Incident response activities must be performed by authorised personnel.

The proposed authority structure is:

| Role | Policy Responsibility |
|---|---|
| Senior Management | Provides executive oversight and approves major organisational decisions |
| Information Security Manager | Oversees incident response governance and security escalation |
| Incident Response Manager | Coordinates incident handling and response activities |
| SOC Analyst | Reviews alerts, performs initial analysis and escalates suspected incidents |
| IT Infrastructure Team | Supports investigation and remediation of enterprise IT systems |
| OT Operations Team | Assesses operational impact and coordinates industrial response |
| OT Engineering Team | Provides technical assessment of industrial control systems |
| Network Team | Investigates network infrastructure and communication pathways |
| Business Continuity Team | Coordinates business continuity and recovery requirements |

Detailed responsibilities and accountability are defined in the incident response roles and responsibilities document.

## 9. Industrial OT Incident Response Requirements

Industrial environments require additional safeguards because cybersecurity actions may affect manufacturing operations.

The following requirements apply:

1. OT incidents must be coordinated with the responsible OT operations and engineering personnel.
2. Safety and operational impact must be assessed before containment.
3. Unauthorised changes to PLC, SCADA or HMI configurations are prohibited.
4. Active scanning or disruptive testing must not be performed during incident investigation without explicit technical and operational approval.
5. Network isolation decisions must consider process dependencies and safety requirements.
6. Evidence collection must avoid unnecessary disruption to industrial systems.
7. Recovery must include appropriate engineering and operational verification.
8. Vendor access must follow the approved access authorisation process.
9. Industrial incidents must be escalated to the relevant operational authorities.
10. Existing safety systems and procedures must not be bypassed for cybersecurity investigation.

Where immediate action is necessary to protect personnel or the process, the established emergency and operational safety procedures take precedence.

## 10. Evidence Collection and Preservation

Evidence collected during incident response must be handled in a controlled manner.

Examples include:

- SIEM alerts.
- Endpoint security alerts.
- Authentication records.
- Firewall and gateway logs.
- Network packet captures.
- Application audit logs.
- System configuration records.
- Relevant timestamps.
- Screenshots of alerts or system states.
- Approved forensic investigation outputs.

Evidence handling requirements:

- Record the source of each evidence item.
- Record collection date and time.
- Preserve original evidence where practical.
- Restrict access to authorised personnel.
- Maintain an evidence register.
- Use cryptographic hashes where appropriate to support integrity verification.
- Document evidence transfers and access.
- Avoid modifying original evidence during analysis.

The collection of evidence from industrial systems must be coordinated with responsible operational personnel.

## 11. Incident Communication

Incident-related communication must be accurate, controlled and directed to authorised recipients.

The following requirements apply:

- Suspected incidents must be reported through approved channels.
- Critical and high-severity incidents must be escalated according to the incident response plan.
- OT incidents must involve appropriate operations and engineering representatives.
- External communication must be authorised by management.
- Regulatory, contractual or legal notification obligations must be assessed by the responsible organisational functions.
- Sensitive technical information must not be shared through unauthorised channels.
- Incident decisions and significant updates must be documented.

Detailed communication procedures are defined in `incident-communication-and-escalation.md`.

## 12. Incident Containment and Recovery

Containment and recovery activities must be based on the incident's scope, severity, affected assets and operational impact.

For enterprise IT systems, containment may include authorised account restrictions, endpoint isolation, access revocation and network controls.

For industrial OT systems, containment must be coordinated with OT operations and engineering personnel.

Recovery activities must include:

- Verification of the affected system's integrity.
- Confirmation that unauthorised access has been addressed.
- Review of relevant security configurations.
- Validation of required business and operational functionality.
- Confirmation of appropriate monitoring.
- Documentation of recovery approval.

No system should be considered recovered solely because it is powered on or accessible.

## 13. Training and Awareness

Personnel with incident response responsibilities should receive appropriate training for their assigned duties.

Awareness activities should cover:

- Recognising suspicious activity.
- Reporting suspected incidents.
- Protecting credentials.
- Handling sensitive information.
- Understanding incident escalation procedures.
- Recognising the operational sensitivity of OT environments.
- Preserving evidence without interfering with investigations.

Incident response exercises should be conducted in authorised and controlled environments.

## 14. Policy Exceptions

Any exception to this policy must:

1. Have a documented business or operational justification.
2. Identify the systems and activities affected.
3. Include an assessment of associated security and safety risks.
4. Be reviewed by the relevant security and operational authorities.
5. Receive approval from the designated authority.
6. Include appropriate compensating controls where necessary.
7. Have a documented review and expiry condition.

Exceptions must not override mandatory safety or legal requirements.

## 15. Compliance and Enforcement

Personnel and authorised third parties are expected to follow this policy and the associated incident response procedures.

Failure to comply may result in appropriate organisational action under applicable policies, contractual requirements and legal obligations.

The policy is a proposed educational governance document and has not been formally approved or adopted by a real organisation.

## 16. Policy Review

The policy should be reviewed when:

- Significant changes occur in the IT or OT environment.
- New incident response requirements are identified.
- A major incident reveals weaknesses in existing procedures.
- Relevant legal or regulatory requirements change.
- Security frameworks or organisational responsibilities change.
- A review identifies opportunities for improvement.

All revisions should be recorded in the document change history.

## 17. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
5. ISO/IEC 27001:2022 — https://www.iso.org/standard/27001

## 18. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial policy document | Durvank Shashank Mhatre |
