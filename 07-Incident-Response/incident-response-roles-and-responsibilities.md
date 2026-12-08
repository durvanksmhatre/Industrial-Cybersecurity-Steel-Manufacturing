# Incident Response Roles and Responsibilities

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Response Roles and Responsibilities |
| Document ID | IR-ROLES-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This document defines the proposed roles, responsibilities, authority and accountability of personnel involved in cybersecurity incident response.

It establishes a coordinated response structure covering enterprise IT, industrial OT, cybersecurity monitoring, network infrastructure and business continuity.

The objectives are to:

- Establish clear incident response ownership.
- Define individual and team responsibilities.
- Establish decision-making authority.
- Support effective communication and escalation.
- Coordinate IT and OT response activities.
- Reduce confusion during incident handling.
- Establish accountability for containment and recovery decisions.
- Support consistent incident documentation.

## 3. Scope

The proposed responsibility framework applies to personnel involved in:

- Security monitoring and alert investigation.
- Incident identification and reporting.
- Incident classification and prioritisation.
- Technical investigation.
- IT system containment and remediation.
- OT incident assessment.
- Network security response.
- Evidence collection and preservation.
- Business continuity and recovery.
- Incident communication.
- Post-incident reviews.

The framework is designed for the fictional SteelWorks Manufacturing Ltd. environment.

## 4. Incident Response Organisational Structure

The proposed incident response structure includes the following roles:

1. Senior Management
2. Information Security Manager
3. Incident Response Manager
4. SOC Lead
5. SOC Analyst
6. IT Infrastructure Manager
7. OT Operations Manager
8. OT Engineering Lead
9. Network and Infrastructure Lead
10. Business Continuity Manager
11. Legal and Compliance Representative
12. External Service Provider

### 4.1 Organisational Response Structure

```text
Senior Management
       |
       v
Information Security Manager
       |
       v
Incident Response Manager
       |
       +-------------------------+
       |                         |
       v                         v
    SOC Lead              OT Operations Manager
       |                         |
       v                         v
   SOC Analysts             OT Engineering Lead
       |                         |
       +------------+------------+
                    |
                    v
          Technical Response Teams
                    |
          +---------+---------+
          |         |         |
          v         v         v
         IT       Network   Business
       Team        Team    Continuity
```

This is a conceptual reporting and coordination model. Actual reporting lines and authority depend on organisational governance.

## 5. Roles and Responsibilities

### 5.1 Senior Management

**Primary responsibility:** Executive oversight and organisational decision-making.

Responsibilities:

- Provide executive oversight during significant incidents.
- Approve major business decisions.
- Support allocation of required response resources.
- Review major incident impact.
- Approve authorised external communications where required.
- Review significant residual business risks.
- Support organisational recovery decisions.

### 5.2 Information Security Manager

**Primary responsibility:** Security governance and incident response oversight.

Responsibilities:

- Oversee the incident response framework.
- Ensure alignment with organisational security policies.
- Support incident prioritisation and escalation.
- Review significant security incidents.
- Coordinate security-related stakeholder communication.
- Ensure appropriate evidence handling.
- Review corrective actions and security improvements.
- Report significant security matters to senior management.

### 5.3 Incident Response Manager

**Primary responsibility:** Overall coordination of incident response activities.

Responsibilities:

- Coordinate the incident response team.
- Maintain the incident response record.
- Assign investigation responsibilities.
- Coordinate incident classification and severity reviews.
- Track containment, eradication and recovery actions.
- Ensure appropriate stakeholder involvement.
- Escalate significant incidents.
- Maintain incident status and decision records.
- Coordinate incident closure and post-incident reviews.

The Incident Response Manager coordinates the response but does not independently override operational safety authority.

### 5.4 SOC Lead

**Primary responsibility:** Security monitoring and investigation supervision.

Responsibilities:

- Supervise SOC monitoring activities.
- Review significant security alerts.
- Assign investigation tasks to analysts.
- Ensure relevant evidence is preserved.
- Coordinate detection and investigation activities.
- Escalate suspected incidents.
- Support incident classification.
- Review detection coverage and monitoring gaps.

### 5.5 SOC Analyst

**Primary responsibility:** Initial security event analysis and incident investigation.

Responsibilities:

- Monitor Wazuh and Suricata alerts.
- Review authentication and system logs.
- Investigate suspicious network activity.
- Identify potentially affected assets.
- Record investigation findings.
- Preserve relevant alert evidence.
- Escalate suspected incidents.
- Support incident response documentation.
- Verify monitoring status where authorised.

SOC analysts must not perform disruptive actions against industrial systems without the appropriate authority and operational coordination.

### 5.6 IT Infrastructure Manager

**Primary responsibility:** Enterprise IT incident response.

Responsibilities:

- Coordinate investigation of affected IT systems.
- Support authorised endpoint and server containment.
- Review identity and access infrastructure.
- Coordinate system remediation.
- Support secure system restoration.
- Verify IT infrastructure integrity.
- Provide relevant technical evidence.
- Report recovery status to the Incident Response Manager.

### 5.7 OT Operations Manager

**Primary responsibility:** Industrial operational impact assessment and coordination.

Responsibilities:

- Assess the effect of incidents on manufacturing operations.
- Coordinate with plant operations personnel.
- Evaluate operational risks associated with containment.
- Approve or coordinate authorised operational actions within delegated authority.
- Support safe restoration of industrial services.
- Communicate process availability and operational status.
- Ensure that cybersecurity activities do not bypass established safety procedures.

The OT Operations Manager is a key decision-maker for operational feasibility and process continuity.

### 5.8 OT Engineering Lead

**Primary responsibility:** Technical assessment of industrial control systems.

Responsibilities:

- Assess affected PLC, SCADA and HMI systems.
- Review industrial configuration changes.
- Analyse engineering and controller records where available.
- Evaluate dependencies between affected OT assets.
- Support approved technical remediation.
- Validate industrial configuration integrity.
- Coordinate engineering verification during recovery.
- Provide technical recommendations to OT operations.

### 5.9 Network and Infrastructure Lead

**Primary responsibility:** Network investigation and infrastructure response.

Responsibilities:

- Investigate suspicious network communication.
- Review firewall and gateway logs.
- Assess network segmentation and boundary activity.
- Support authorised network containment.
- Review remote access pathways.
- Validate approved network changes.
- Assist with network recovery.
- Preserve relevant network evidence.

Industrial network containment must be coordinated with OT operations and engineering personnel.

### 5.10 Business Continuity Manager

**Primary responsibility:** Business continuity and recovery coordination.

Responsibilities:

- Assess the impact on critical business functions.
- Coordinate continuity arrangements.
- Support recovery prioritisation.
- Review dependencies on affected systems.
- Coordinate relevant business stakeholders.
- Support recovery status reporting.
- Document continuity-related decisions.

### 5.11 Legal and Compliance Representative

**Primary responsibility:** Legal, regulatory and compliance assessment.

Responsibilities:

- Assess applicable legal and contractual obligations.
- Advise on notification requirements.
- Support appropriate evidence preservation.
- Review external disclosure requirements.
- Assist with regulatory and compliance-related incident documentation.
- Coordinate with authorised legal representatives where required.

### 5.12 External Service Provider

**Primary responsibility:** Authorised specialist support.

Responsibilities:

- Provide technical support within the approved scope.
- Assist with specialist investigation activities.
- Follow organisational access requirements.
- Maintain confidentiality.
- Preserve evidence appropriately.
- Document actions performed.
- Escalate discovered security concerns.
- Avoid unauthorised modifications to systems.

External providers must not receive unrestricted access simply because an incident is underway.

## 6. Incident Response Responsibility Matrix

The following matrix identifies the primary responsibility of each role across the incident response lifecycle.

| Activity | Primary Responsible Role |
|---|---|
| Incident identification | SOC Analyst / Reporting Employee |
| Initial alert investigation | SOC Analyst |
| Incident classification | Incident Response Manager |
| Severity assessment | Incident Response Manager with relevant technical and operational stakeholders |
| Security escalation | Incident Response Manager |
| IT investigation | IT Infrastructure Manager |
| OT operational assessment | OT Operations Manager |
| OT technical investigation | OT Engineering Lead |
| Network investigation | Network and Infrastructure Lead |
| Evidence coordination | Incident Response Manager |
| IT containment approval | Authorised IT System Owner / IT Infrastructure Manager |
| OT containment approval | Authorised OT Operational Authority |
| Security remediation oversight | Information Security Manager |
| IT recovery | IT Infrastructure Manager |
| OT recovery verification | OT Operations Manager and OT Engineering Lead |
| Business continuity coordination | Business Continuity Manager |
| Legal and regulatory assessment | Legal and Compliance Representative |
| Executive oversight | Senior Management |
| Post-incident review coordination | Incident Response Manager |

The designated authority must be confirmed through the organisation's approved governance arrangements.

## 7. RACI Responsibility Matrix

The RACI model defines responsibility and accountability for key incident response activities.

- **R – Responsible:** Performs the activity.
- **A – Accountable:** Owns the outcome and decision.
- **C – Consulted:** Provides input or specialist advice.
- **I – Informed:** Receives relevant updates.

Abbreviations:

| Abbreviation | Role |
|---|---|
| SM | Senior Management |
| ISM | Information Security Manager |
| IRM | Incident Response Manager |
| SOC | SOC Lead / Analyst |
| IT | IT Infrastructure Manager |
| OT | OT Operations Manager |
| ENG | OT Engineering Lead |
| NET | Network and Infrastructure Lead |
| BCM | Business Continuity Manager |
| LC | Legal and Compliance Representative |

### 7.1 RACI Matrix

| Activity | SM | ISM | IRM | SOC | IT | OT | ENG | NET | BCM | LC |
|---|---|---|---|---|---|---|---|---|---|---|
| Incident identification | I | I | A | R | C | C | I | C | I | I |
| Initial investigation | I | C | A | R | C | C | C | C | I | I |
| Incident classification | I | C | A/R | C | C | C | C | C | I | I |
| Incident escalation | I | C | A/R | C | I | I | I | I | I | I |
| IT technical investigation | I | C | A | C | R | I | I | C | I | I |
| OT operational assessment | I | C | C | I | I | A/R | C | C | I | I |
| OT technical investigation | I | C | C | C | I | A | R | C | I | I |
| IT containment | I | C | C | C | A/R | I | I | C | I | I |
| OT containment | I | C | C | I | C | A | R | C | I | I |
| Network containment | I | C | C | C | C | C | C | A/R | I | I |
| Evidence coordination | I | C | A | R | C | C | C | C | I | C |
| IT recovery | I | C | C | I | A/R | I | I | C | C | I |
| OT recovery verification | I | C | C | I | C | A | R | C | C | I |
| Business continuity | I | C | C | I | C | C | C | I | A/R | I |
| Legal assessment | I | C | C | I | I | I | I | I | C | A/R |
| Major business decisions | A | C | R | I | C | C | C | C | C | C |
| Post-incident review | I | C | A/R | C | C | C | C | C | C | C |

Each activity has one designated accountable role in this proposed matrix. The assignments are illustrative and must be approved by the actual organisation before operational use.

## 8. Decision-Making Authority

Incident response decisions must be made by personnel with appropriate organisational and operational authority.

| Decision | Proposed Authority |
|---|---|
| Initial alert investigation | SOC Lead |
| Incident classification | Incident Response Manager |
| Security escalation | Incident Response Manager |
| IT containment | Authorised IT System Owner or IT Infrastructure Manager |
| OT operational containment | Authorised OT Operational Authority |
| OT engineering modification | Authorised OT Engineering Authority under change control |
| Major business continuity decision | Senior Management with Business Continuity Manager |
| External communication | Authorised Management / Communications Authority |
| Legal notification assessment | Legal and Compliance Representative |
| Incident closure | Incident Response Manager with relevant system-owner approvals |

Emergency and personnel safety procedures take precedence over the normal cybersecurity approval workflow.

## 9. IT/OT Coordination Requirements

For incidents affecting industrial systems:

1. The SOC must notify the Incident Response Manager.
2. The Incident Response Manager must involve the OT Operations Manager.
3. The OT Engineering Lead must assess relevant technical dependencies.
4. The Network Team must provide network investigation support where required.
5. Containment actions must be assessed for operational and safety impact.
6. Recovery must involve appropriate engineering verification.
7. Significant decisions must be documented.

No cybersecurity team member should assume that an IT containment procedure is automatically suitable for an OT environment.

## 10. Communication Responsibilities

| Communication Activity | Responsible Role |
|---|---|
| Initial incident notification | SOC Analyst / Reporting Employee |
| Technical investigation updates | Relevant Technical Lead |
| Incident status reporting | Incident Response Manager |
| Security management updates | Information Security Manager |
| OT operational updates | OT Operations Manager |
| Executive reporting | Information Security Manager / Incident Response Manager |
| Legal and regulatory coordination | Legal and Compliance Representative |
| Business recovery updates | Business Continuity Manager |

Communications must use approved organisational channels and protect sensitive incident information.

## 11. Role Availability and Substitution

The organisation should establish authorised deputies for critical incident response roles.

Substitution arrangements should:

- Identify the primary role holder.
- Identify an approved alternate.
- Define the scope of delegated authority.
- Maintain appropriate access permissions.
- Document any temporary authority changes.
- Ensure operational decisions remain within approved limits.

A substitute must not assume authority beyond the permissions formally assigned to that role.

## 12. Incident Response Documentation

Each participating role should document relevant activities, decisions and evidence.

Records should include:

- Assigned responsibilities.
- Investigation activities.
- Decisions and approvals.
- Containment actions.
- Recovery verification.
- Communication records.
- Outstanding tasks.
- Lessons learned.

All records should reference the relevant incident identifier.

## 13. Review and Maintenance

This responsibility framework should be reviewed when:

- Organisational reporting lines change.
- IT or OT responsibilities change.
- New response roles are introduced.
- Incident investigations reveal accountability gaps.
- Third-party support arrangements change.
- Operational authority requirements change.

Changes must be recorded in the document history.

## 14. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- All roles and reporting structures are illustrative.
- No actual organisational appointments are represented.
- Decision-making authority requires formal organisational approval.
- OT operational and engineering responsibilities must be assigned to qualified personnel.
- Legal and regulatory responsibilities depend on applicable jurisdiction and contractual requirements.
- This document does not establish a real organisation's reporting hierarchy.

## 15. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 16. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident response roles and responsibilities framework | Durvank Shashank Mhatre |
