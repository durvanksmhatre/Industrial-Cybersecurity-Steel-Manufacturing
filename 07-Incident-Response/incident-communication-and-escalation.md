# Industrial Cybersecurity Incident Communication and Escalation

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Communication and Escalation |
| Document ID | IR-COM-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This document defines the proposed communication and escalation framework for cybersecurity incidents affecting the fictional SteelWorks Manufacturing Ltd. environment.

Effective communication is essential for coordinating incident response activities, ensuring that the appropriate personnel receive relevant information, and supporting timely decisions.

The framework establishes:

- Incident reporting channels.
- Internal communication responsibilities.
- Incident escalation requirements.
- Severity-based notification.
- IT/OT coordination.
- Management communication.
- External stakeholder communication.
- Incident status reporting.
- Communication records and evidence.

## 3. Scope

This document applies to incidents involving:

- Enterprise IT infrastructure.
- Industrial OT systems.
- IT/OT network boundaries.
- Security monitoring infrastructure.
- Remote access infrastructure.
- Backup and recovery systems.
- Supporting business services.

It covers communication between:

- SOC analysts.
- SOC Lead.
- Incident Response Manager.
- Information Security Manager.
- IT Infrastructure Manager.
- OT Operations Manager.
- OT Engineering Lead.
- Network and Infrastructure Lead.
- Business Continuity Manager.
- Legal and Compliance Representative.
- Senior Management.
- Approved external service providers.

## 4. Communication Principles

All incident-related communication should follow these principles.

| Principle | Requirement |
|---|---|
| Accuracy | Communicate verified information and clearly identify uncertainty |
| Timeliness | Notify appropriate personnel without unnecessary delay |
| Confidentiality | Share incident information only with authorised recipients |
| Accountability | Record important decisions and approvals |
| Consistency | Use standard incident identifiers and reporting formats |
| Coordination | Maintain communication between IT, OT and security teams |
| Safety | Prioritise personnel and process safety in OT-related incidents |
| Traceability | Preserve communication and escalation records |
| Controlled Disclosure | Avoid sharing unverified incident details externally |

## 5. Incident Reporting Channels

The fictional organisation should establish approved channels for reporting suspected cybersecurity incidents.

| Reporting Channel | Intended Use |
|---|---|
| Security Monitoring Platform | Automated security alerts |
| SOC Reporting Channel | Analyst-generated incident reports |
| IT Service Desk | Employee reports involving IT systems |
| OT Operations Reporting | Suspicious industrial system activity |
| Security Incident Email | Formal incident notification |
| Management Escalation Channel | Significant incidents requiring management attention |
| Emergency Operational Channel | Personnel safety or urgent operational concerns |

Actual contact details, telephone numbers and communication systems must be established by the organisation. They are intentionally not invented in this educational project.

## 6. Incident Reporting Requirements

A person reporting a suspected incident should provide as much of the following information as is available:

- Reporter or reporting function.
- Date and time observed.
- Affected system or asset.
- Asset identifier, if known.
- Description of suspicious activity.
- Relevant security alert or event identifier.
- Possible operational impact.
- Potential safety concerns.
- Actions already taken.
- Available supporting evidence.

Employees should report suspicious activity promptly and avoid independently investigating or modifying potentially affected industrial systems.

## 7. Internal Communication Responsibilities

| Role | Communication Responsibility |
|---|---|
| SOC Analyst | Report suspicious activity and investigation findings |
| SOC Lead | Coordinate SOC updates and technical findings |
| Incident Response Manager | Coordinate overall incident communications |
| Information Security Manager | Communicate security governance matters |
| IT Infrastructure Manager | Provide enterprise IT status updates |
| OT Operations Manager | Communicate operational impact and decisions |
| OT Engineering Lead | Provide authorised engineering assessment |
| Network and Infrastructure Lead | Communicate network investigation findings |
| Business Continuity Manager | Communicate continuity and recovery considerations |
| Legal and Compliance Representative | Advise on legal, contractual and regulatory matters |
| Senior Management | Receive significant incident briefings and make authorised executive decisions |

The Incident Response Manager coordinates incident communication but does not override operational authority held by OT operations or other designated system owners.

## 8. Incident Escalation Framework

Escalation ensures that incidents are communicated to personnel with the appropriate technical, operational and management authority.

### 8.1 Initial Escalation

When suspicious activity is identified:

1. The SOC Analyst records the alert or report.
2. The SOC Lead reviews the available information.
3. The Incident Response Manager is notified when incident escalation is required.
4. Relevant IT, OT or network owners are informed.
5. The incident is classified using the established severity framework.
6. Additional stakeholders are notified according to impact and severity.

### 8.2 Escalation Path

```text
Security Alert or Incident Report
              |
              v
          SOC Analyst
              |
              v
            SOC Lead
              |
              v
    Incident Response Manager
              |
       +------+------+
       |             |
       v             v
 Information       Relevant
 Security          IT / OT /
 Manager           Network Owner
       |             |
       +------+------+
              |
              v
     Business Continuity /
       Legal / Compliance
        (As Required)
              |
              v
        Senior Management
         (As Required)
```

For a potential OT safety or process issue, OT Operations must be notified promptly through the organisation's established operational reporting channel. Emergency operational procedures take precedence where personnel or process safety may be affected.

## 9. Severity-Based Communication

The incident severity framework defined in `incident-classification-and-severity.md` should determine the level of communication and escalation.

| Severity | Description | Communication Requirements |
|---|---|---|
| SEV-1 | Critical | Immediate escalation through designated emergency and incident management channels; senior management and relevant operational authorities must be informed |
| SEV-2 | High | Prompt escalation to incident leadership and affected system owners; management notification according to impact |
| SEV-3 | Medium | Notify the relevant response teams and system owners; provide updates as the investigation progresses |
| SEV-4 | Low | Record the incident and notify the responsible team according to established reporting procedures |

Severity-based communication is a proposed governance model. Actual notification deadlines and service-level requirements must be approved and defined by the organisation.

## 10. IT/OT Communication Requirements

IT/OT incidents require coordinated communication because actions in one environment may affect another.

### 10.1 Enterprise IT Incident

For incidents primarily affecting enterprise IT:

- SOC communicates technical findings.
- IT Infrastructure Manager coordinates IT response.
- Incident Response Manager coordinates overall incident handling.
- Information Security Manager provides security oversight.
- Business Continuity Manager is involved when business services are affected.

### 10.2 Industrial OT Incident

For incidents affecting industrial OT:

- SOC notifies OT Operations.
- OT Operations assesses operational impact.
- OT Engineering provides authorised technical assessment.
- Incident Response Manager coordinates cybersecurity response.
- Information Security Manager provides security oversight.

### 10.3 IT/OT Boundary Incident

For incidents involving the Industrial DMZ, OT Security Gateway or remote access:

- SOC communicates the observed activity.
- Network and Infrastructure Lead investigates relevant network infrastructure.
- OT Operations assesses potential process impact.
- OT Engineering participates when industrial systems may be affected.
- Incident Response Manager coordinates response and escalation.

## 11. Management Communication

Senior management should receive relevant information about incidents that may significantly affect:

- Manufacturing availability.
- Personnel or process safety.
- Critical business services.
- Sensitive organisational information.
- Financial or contractual obligations.
- Regulatory or legal requirements.
- Business continuity and recovery capability.

Management updates should focus on:

1. What happened?
2. Which systems or business functions are affected?
3. What is the known operational impact?
4. Is there any identified safety concern?
5. What response actions are underway?
6. What decisions or approvals are required?
7. What risks remain?
8. What is the current recovery status?

Technical details should be included where they support decision-making, without overwhelming management with unnecessary information.

## 12. External Communication

External communication may be necessary when an incident affects suppliers, service providers, customers, regulators, insurers or other external stakeholders.

External communication must be controlled and authorised.

| Stakeholder | Communication Consideration |
|---|---|
| Third-Party Service Provider | Technical coordination where their services or access are affected |
| Technology Vendor | Product or support investigation |
| Customers | Business impact and service-related updates where required |
| Regulators | Applicable reporting obligations |
| Law Enforcement | Communication through authorised organisational channels |
| Cyber Insurance Provider | Notification according to applicable policy requirements |
| Legal Counsel | Advice on disclosure, evidence and legal obligations |

No individual should independently make public statements or disclose sensitive incident information without appropriate authorisation.

## 13. Incident Communication Status Updates

Incident updates should be consistent and traceable.

A proposed update should include:

| Field | Description |
|---|---|
| Incident ID | Unique incident reference |
| Severity | Current incident severity |
| Status | Current response stage |
| Affected Assets | Known affected asset identifiers |
| Summary | Brief description of the incident |
| Business Impact | Known business impact |
| Operational Impact | Known industrial impact |
| Safety Considerations | Relevant personnel or process safety concerns |
| Actions Completed | Verified actions already performed |
| Current Actions | Activities currently underway |
| Outstanding Risks | Known unresolved risks |
| Decisions Required | Approvals or decisions needed |
| Next Update | Next planned communication point |

Updates must distinguish confirmed facts from assumptions and information that remains under investigation.

## 14. Communication During Incident Response Phases

| Response Phase | Communication Requirement |
|---|---|
| Identification | Notify the appropriate security or operational reporting function |
| Assessment | Communicate the initial findings and potential impact |
| Classification | Confirm the incident category and severity |
| Containment | Communicate proposed actions and required approvals |
| Eradication | Provide relevant technical progress updates |
| Recovery | Communicate restoration status and verification requirements |
| Closure | Notify relevant stakeholders of closure and outstanding actions |
| Lessons Learned | Share findings and corrective action responsibilities |

## 15. Communication Security

Incident communication may contain sensitive technical, operational and organisational information.

The following controls should be considered:

- Use approved organisational communication channels.
- Restrict distribution to authorised personnel.
- Avoid transmitting credentials or authentication secrets.
- Protect sensitive network and system information.
- Maintain appropriate access controls.
- Preserve relevant communication records.
- Verify recipient identity before sharing sensitive information.
- Avoid using potentially compromised communication channels for sensitive coordination.
- Follow organisational evidence retention requirements.

For suspected compromise of an organisational communication platform, an approved alternative communication channel should be used.

## 16. Escalation Matrix

| Incident Scenario | Primary Notification | Additional Escalation |
|---|---|---|
| Enterprise ransomware | SOC Lead, IT Infrastructure Manager | Incident Response Manager, Information Security Manager |
| Privileged account compromise | SOC Lead, Information Security Manager | IT Infrastructure Manager, Incident Response Manager |
| Unauthorised remote access | SOC Lead, Network Lead | OT Operations if OT access is involved |
| IT/OT boundary violation | Incident Response Manager, Network Lead | OT Operations, OT Engineering |
| Suspected PLC manipulation | OT Operations Manager | OT Engineering Lead, Incident Response Manager |
| SCADA/HMI disruption | OT Operations Manager | OT Engineering Lead, Incident Response Manager |
| Backup infrastructure compromise | IT Infrastructure Manager | Business Continuity Manager, Information Security Manager |
| Security monitoring failure | SOC Lead | Information Security Manager, IT Infrastructure Manager |
| Potential safety impact | Established operational emergency authority | OT Operations and Senior Management according to procedures |

The matrix is a proposed model and must be adapted to the organisation's approved reporting structure.

## 17. Communication Records

The following records should be retained:

- Initial incident notification.
- Incident severity and classification updates.
- Stakeholder notification records.
- Escalation decisions.
- Management updates.
- External communication approvals.
- Operational and engineering approvals.
- Recovery and closure notifications.

Suggested evidence structure:

```text
07-Incident-Response/
└── evidence/
    └── communication-and-escalation/
        ├── incident-notifications/
        ├── escalation-records/
        ├── management-updates/
        ├── operational-approvals/
        └── closure-communications/
```

Records should use the applicable incident identifier and follow evidence integrity and confidentiality requirements.

## 18. Communication Performance Measures

The organisation may evaluate communication effectiveness using:

| Metric | Purpose |
|---|---|
| Reporting Completeness | Measures whether essential incident information is recorded |
| Escalation Accuracy | Evaluates whether incidents reach the correct stakeholders |
| Notification Traceability | Measures the availability of notification records |
| Stakeholder Coverage | Evaluates whether relevant functions are included |
| Update Consistency | Measures the quality and consistency of incident status updates |
| Approval Documentation | Evaluates whether key decisions have documented authorisation |
| Closure Communication | Confirms that relevant stakeholders receive closure information |

These metrics should be interpreted in the context of incident complexity and organisational requirements.

## 19. Review and Validation

The communication and escalation framework should be evaluated through authorised tabletop exercises.

Validation should assess:

- Correct identification of reporting channels.
- Appropriate stakeholder notification.
- Severity-based escalation.
- IT/OT coordination.
- Management communication.
- External disclosure authorisation.
- Evidence and decision traceability.
- Closure communication.

Exercise outcomes should be documented and used to improve the proposed framework.

## 20. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- The communication framework is proposed and has not been formally approved.
- Actual contact information is not included.
- Notification deadlines and service levels must be organisation-approved.
- Legal and regulatory reporting requirements depend on the applicable jurisdiction and circumstances.
- External communication requires appropriate authorisation.
- OT operational and safety escalation procedures take precedence where applicable.
- No actual incident communication records are represented.

## 21. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident communication and escalation framework | Durvank Shashank Mhatre |
