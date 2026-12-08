# Industrial Cybersecurity Incident Report Template

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Incident Report Template |
| Document ID | IR-REPORT-01 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Environment | Fictional Industrial IT/OT Environment |
| Status | Proposed Template |
| Classification | Educational / Portfolio Documentation |

## 2. Purpose

This template provides a standardised format for documenting cybersecurity incidents affecting the fictional SteelWorks Manufacturing Ltd. environment.

It supports consistent recording of:

- Incident identification and classification.
- Affected systems and assets.
- Business and operational impact.
- Investigation findings.
- Evidence collection.
- Containment and eradication.
- Recovery and validation.
- Communication and escalation.
- Root cause analysis.
- Corrective and preventive actions.
- Incident closure and lessons learned.

This template can be used for simulated laboratory incidents, authorised tabletop exercises and educational case studies.

It does not represent an actual incident report from a real manufacturing organisation.

## 3. Incident Report Status

| Field | Value |
|---|---|
| Incident ID | [Enter unique incident ID] |
| Incident Title | [Enter incident title] |
| Incident Category | [Select applicable category] |
| Severity | [SEV-1 / SEV-2 / SEV-3 / SEV-4] |
| Current Status | [Open / Investigating / Contained / Recovering / Closed] |
| Environment | [IT / OT / IT/OT Boundary / Security Infrastructure] |
| Report Prepared By | [Name or role] |
| Incident Owner | [Responsible role] |
| Report Version | [Enter version] |
| Report Classification | [Internal / Confidential / Other approved classification] |

## 4. Incident Summary

### 4.1 Executive Summary

[Provide a concise description of the incident, what was detected, which systems were affected, the known impact and the current response status.]

### 4.2 Incident Description

[Describe the reported or observed cybersecurity activity.]

### 4.3 Detection Source

Select or specify the applicable source:

- [ ] Wazuh SIEM alert
- [ ] Suricata IDS alert
- [ ] Endpoint security alert
- [ ] Windows Security Event Log
- [ ] Linux system or authentication log
- [ ] Firewall or gateway log
- [ ] SCADA or HMI application log
- [ ] PLC or controller diagnostic information
- [ ] Employee or operator report
- [ ] Third-party notification
- [ ] Manual security investigation
- [ ] Other: [Specify]

### 4.4 Initial Observations

[Record the initial observations that resulted in the incident being investigated.]

### 4.5 Confirmed Facts and Unverified Information

| Information | Classification | Supporting Evidence |
|---|---|---|
| [Observation] | [Confirmed / Suspected / Unverified] | [Evidence reference] |
| [Observation] | [Confirmed / Suspected / Unverified] | [Evidence reference] |
| [Observation] | [Confirmed / Suspected / Unverified] | [Evidence reference] |

Do not present assumptions or suspected activity as confirmed facts.

## 5. Incident Identification and Classification

### 5.1 Incident Category

Select the applicable category from the project's incident classification framework.

| Incident ID | Category |
|---|---|
| IR-01 | Malware or Ransomware |
| IR-02 | Identity or Account Compromise |
| IR-03 | Privilege Misuse |
| IR-04 | Unauthorised Remote Access |
| IR-05 | Network Intrusion |
| IR-06 | Industrial Configuration Manipulation |
| IR-07 | Denial of Service or Availability Disruption |
| IR-08 | Data Exfiltration or Unauthorised Disclosure |
| IR-09 | Third-Party Security Incident |
| IR-10 | Backup or Recovery Infrastructure Compromise |
| IR-11 | Endpoint Compromise |
| IR-12 | Security Monitoring or Logging Failure |
| IR-13 | Industrial Application or SCADA/HMI Disruption |
| IR-14 | Unauthorised Network Communication |
| IR-15 | Other Cybersecurity Incident |

Selected category: [Enter incident category and ID]

### 5.2 Incident Severity

| Severity | Description |
|---|---|
| SEV-1 | Critical |
| SEV-2 | High |
| SEV-3 | Medium |
| SEV-4 | Low |

Assigned severity: [Enter severity]

Reason for classification:

[Explain the assessed impact, affected assets, scope, operational consequences and other relevant factors.]

### 5.3 Severity Assessment

| Assessment Factor | Findings |
|---|---|
| Personnel Safety | [No identified impact / Potential impact / Confirmed impact / Unknown] |
| Process Safety | [No identified impact / Potential impact / Confirmed impact / Unknown] |
| Manufacturing Availability | [Describe impact] |
| System Integrity | [Describe impact] |
| Information Confidentiality | [Describe impact] |
| Number of Affected Assets | [Enter known number or unknown] |
| Business Impact | [Describe impact] |
| Recovery Impact | [Describe expected recovery implications] |

### 5.4 Related Project References

| Reference Type | Identifier |
|---|---|
| Risk Register | [R-01 to R-15, if applicable] |
| Detection Use Case | [DET-01 to DET-12, if applicable] |
| Asset Register | [Relevant SWM asset IDs] |
| Incident Playbook | [IR-PB-01 to IR-PB-08, if applicable] |
| Threat Reference | [TH-01 to TH-12, if applicable] |
| Vulnerability Reference | [VA-01 to VA-15, if applicable] |

## 6. Affected Asset Information

| Asset ID | Asset Name | Environment | Purdue Level | Criticality | Impact |
|---|---|---|---|---|---|
| [Asset ID] | [Asset name] | [IT/OT] | [Level] | [Criticality] | [Impact] |
| [Asset ID] | [Asset name] | [IT/OT] | [Level] | [Criticality] | [Impact] |

Additional affected assets:

[Document any other systems, services, accounts or network components involved.]

### 6.1 Asset Ownership

| Asset ID | Asset Owner | Technical Custodian | Relevant Contact or Function |
|---|---|---|---|
| [Asset ID] | [Owner] | [Custodian] | [Function] |

## 7. Incident Timeline and Activity Record

Record relevant incident events in chronological order.

| Record ID | Date and Time | Event or Activity | Responsible Role | Evidence Reference |
|---|---|---|---|---|
| EVT-001 | [Date/time/time zone] | [Initial detection] | [Role] | [Evidence ID] |
| EVT-002 | [Date/time/time zone] | [Initial assessment] | [Role] | [Evidence ID] |
| EVT-003 | [Date/time/time zone] | [Escalation] | [Role] | [Evidence ID] |
| EVT-004 | [Date/time/time zone] | [Containment decision] | [Role] | [Evidence ID] |
| EVT-005 | [Date/time/time zone] | [Recovery activity] | [Role] | [Evidence ID] |

Use a consistent time zone and preserve the original timestamps from source systems where available.

## 8. Investigation Findings

### 8.1 Investigation Objectives

[Describe what the investigation aims to establish.]

### 8.2 Investigation Activities

| Investigation ID | Activity | Result | Investigator | Evidence Reference |
|---|---|---|---|---|
| INV-001 | [Activity] | [Finding] | [Role] | [Evidence ID] |
| INV-002 | [Activity] | [Finding] | [Role] | [Evidence ID] |
| INV-003 | [Activity] | [Finding] | [Role] | [Evidence ID] |

### 8.3 Technical Findings

Document relevant findings from available sources, including:

- Authentication activity.
- Endpoint security telemetry.
- File integrity events.
- Network traffic observations.
- Security monitoring alerts.
- System configuration records.
- Industrial application logs.
- Controller diagnostics where available.
- Remote access records.

Findings:

[Enter technical investigation findings.]

### 8.4 Scope Assessment

| Assessment Area | Result |
|---|---|
| Initial Affected Asset | [Asset ID or unknown] |
| Additional Affected Assets | [List or unknown] |
| Affected Network Zone | [Zone or unknown] |
| Potential IT/OT Interaction | [Yes / No / Under Investigation] |
| Unauthorised Access Confirmed | [Yes / No / Unknown] |
| Data Exposure Identified | [Yes / No / Unknown] |
| Operational Impact Identified | [Yes / No / Unknown] |

### 8.5 Root Cause Assessment

[Describe the identified root cause, if established.]

If the root cause has not been established, state that it remains under investigation.

## 9. Containment Actions

Record actions taken to limit the incident's impact.

| Action ID | Containment Action | Authorising Role | Implementing Role | Result |
|---|---|---|---|---|
| CON-001 | [Action] | [Role] | [Role] | [Result] |
| CON-002 | [Action] | [Role] | [Role] | [Result] |

### 9.1 IT/OT Safety and Approval

For incidents involving OT assets, record:

- OT Operations Manager notification: [Details]
- OT Engineering Lead involvement: [Details]
- Operational impact assessment: [Details]
- Safety considerations: [Details]
- Containment approval: [Details]
- Operational restrictions: [Details]

No production OT containment action should be recorded as authorised unless the appropriate authority approved it.

## 10. Eradication Actions

| Action ID | Eradication Activity | Responsible Role | Result | Evidence Reference |
|---|---|---|---|---|
| ERD-001 | [Activity] | [Role] | [Result] | [Evidence ID] |
| ERD-002 | [Activity] | [Role] | [Result] | [Evidence ID] |

Document any remaining malicious components, compromised credentials, configuration weaknesses or unresolved exposure.

## 11. Recovery Activities

| Recovery ID | Recovery Activity | Responsible Role | Verification Result | Approval |
|---|---|---|---|---|
| REC-001 | [Activity] | [Role] | [Result] | [Approver] |
| REC-002 | [Activity] | [Role] | [Result] | [Approver] |

### 11.1 Recovery Verification

| Verification Area | Result | Evidence Reference |
|---|---|---|
| System Integrity | [Verified / Failed / Pending] | [Evidence ID] |
| Authentication Controls | [Verified / Failed / Pending] | [Evidence ID] |
| Network Connectivity | [Verified / Failed / Pending] | [Evidence ID] |
| Application Availability | [Verified / Failed / Pending] | [Evidence ID] |
| Security Monitoring | [Verified / Failed / Pending] | [Evidence ID] |
| OT Operational Verification | [Verified / Failed / Not Applicable / Pending] | [Evidence ID] |
| Backup and Recovery Integrity | [Verified / Failed / Not Applicable / Pending] | [Evidence ID] |

### 11.2 Recovery Approval

| Approval Role | Name or Identifier | Decision | Record Reference |
|---|---|---|---|
| IT System Owner | [Details] | [Approved / Rejected / Pending / N/A] | [Reference] |
| OT Operations Manager | [Details] | [Approved / Rejected / Pending / N/A] | [Reference] |
| OT Engineering Lead | [Details] | [Approved / Rejected / Pending / N/A] | [Reference] |
| Incident Response Manager | [Details] | [Approved / Rejected / Pending / N/A] | [Reference] |

Only applicable approvals should be completed.

## 12. Evidence Register

| Evidence ID | Evidence Description | Source | Collection Details | Integrity Reference | Storage Location |
|---|---|---|---|---|---|
| EVD-001 | [Description] | [Source] | [Details] | [Hash or other record] | [Path/reference] |
| EVD-002 | [Description] | [Source] | [Details] | [Hash or other record] | [Path/reference] |
| EVD-003 | [Description] | [Source] | [Details] | [Hash or other record] | [Path/reference] |

Evidence handling requirements:

- Preserve original evidence where possible.
- Record the source and collection method.
- Restrict access to authorised personnel.
- Record evidence transfers.
- Use integrity checks where appropriate.
- Avoid storing credentials, secrets or unnecessary personal information in portfolio evidence.
- Sanitise sensitive information before public publication.

## 13. Communication and Escalation Record

| Communication ID | Recipient or Function | Communication Purpose | Date and Time | Responsible Role |
|---|---|---|---|---|
| COM-001 | [Recipient] | Initial notification | [Date/time] | [Role] |
| COM-002 | [Recipient] | Incident escalation | [Date/time] | [Role] |
| COM-003 | [Recipient] | Status update | [Date/time] | [Role] |

### 13.1 Stakeholder Notification

| Stakeholder | Notified? | Communication Reference |
|---|---|---|
| SOC Lead | [Yes / No / N/A] | [Reference] |
| Incident Response Manager | [Yes / No / N/A] | [Reference] |
| Information Security Manager | [Yes / No / N/A] | [Reference] |
| IT Infrastructure Manager | [Yes / No / N/A] | [Reference] |
| OT Operations Manager | [Yes / No / N/A] | [Reference] |
| OT Engineering Lead | [Yes / No / N/A] | [Reference] |
| Network and Infrastructure Lead | [Yes / No / N/A] | [Reference] |
| Business Continuity Manager | [Yes / No / N/A] | [Reference] |
| Senior Management | [Yes / No / N/A] | [Reference] |

## 14. Business and Operational Impact

### 14.1 Business Impact

[Describe the effect on business services, information systems, financial operations or organisational functions.]

### 14.2 Manufacturing Impact

[Describe any known impact on manufacturing operations, industrial availability, production visibility or supporting processes.]

### 14.3 Safety Considerations

[Document any personnel safety or process safety concerns. If none are identified, state the basis for that assessment.]

### 14.4 Business Continuity Considerations

[Document any continuity measures, backup dependencies or recovery requirements.]

## 15. Corrective and Preventive Actions

| Action ID | Identified Issue | Recommended Action | Priority | Responsible Owner | Status |
|---|---|---|---|---|---|
| CAPA-001 | [Issue] | [Action] | [Priority] | [Owner] | [Proposed / In Progress / Completed] |
| CAPA-002 | [Issue] | [Action] | [Priority] | [Owner] | [Proposed / In Progress / Completed] |

Corrective actions should address identified weaknesses and underlying causes rather than only the immediate symptoms.

## 16. Lessons Learned

### 16.1 What Worked Well?

[Document effective detection, investigation, communication or recovery activities.]

### 16.2 What Could Be Improved?

[Document gaps in monitoring, procedures, coordination, evidence or response capability.]

### 16.3 Detection Improvements

[Identify potential improvements to Wazuh, Suricata, logging, alerting or monitoring coverage.]

### 16.4 Risk Management Improvements

[Identify relevant changes to the risk register or proposed risk treatment plan.]

### 16.5 Incident Response Improvements

[Identify updates required to policies, plans, playbooks or IT/OT procedures.]

## 17. Incident Closure Assessment

| Closure Requirement | Status | Notes |
|---|---|---|
| Incident scope assessed | [Complete / Pending / N/A] | [Notes] |
| Incident classification recorded | [Complete / Pending / N/A] | [Notes] |
| Required containment completed | [Complete / Pending / N/A] | [Notes] |
| Eradication assessed | [Complete / Pending / N/A] | [Notes] |
| Recovery verified | [Complete / Pending / N/A] | [Notes] |
| Evidence preserved | [Complete / Pending / N/A] | [Notes] |
| Stakeholders informed | [Complete / Pending / N/A] | [Notes] |
| Corrective actions assigned | [Complete / Pending / N/A] | [Notes] |
| Outstanding risks documented | [Complete / Pending / N/A] | [Notes] |

### 17.1 Final Incident Status

- [ ] Closed
- [ ] Closed with outstanding corrective actions
- [ ] Remains under investigation
- [ ] Escalated for further action

### 17.2 Closure Summary

[Provide a final summary of the incident, response outcome, remaining exposure and outstanding actions.]

An incident should not be marked closed merely because the immediate alert has disappeared. The closure decision must consider investigation findings, recovery verification, outstanding risks and required approvals.

## 18. Final Approval

| Role | Name or Identifier | Approval Status | Date |
|---|---|---|---|
| Incident Response Manager | [Details] | [Approved / Pending] | [Date] |
| Information Security Manager | [Details] | [Approved / Pending / N/A] | [Date] |
| Relevant System Owner | [Details] | [Approved / Pending / N/A] | [Date] |
| OT Operations Manager | [Details] | [Approved / Pending / N/A] | [Date] |

## 19. Document Control and Confidentiality

- Incident records must be maintained according to organisational retention requirements.
- Access must be restricted to authorised personnel.
- Sensitive information must not be published in a public portfolio repository.
- Public case studies should use fictionalised or sanitised information.
- Evidence integrity and confidentiality must be maintained.
- Applicable legal and regulatory obligations must be considered.

## 20. Limitations and Assumptions

- SteelWorks Manufacturing Ltd. is fictional.
- This document is a proposed incident report template.
- No actual production incident is represented.
- No real incident evidence is included.
- Fields must be completed using genuine evidence from an authorised exercise or investigation.
- Incident severity must follow the project's approved classification methodology.
- OT response actions require appropriate operational and engineering approval.
- This template does not replace organisation-specific incident reporting or regulatory procedures.

## 21. References

1. NIST SP 800-61 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
2. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final
3. NIST Cybersecurity Framework 2.0 — https://www.nist.gov/cyberframework
4. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## 22. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial incident report template | Durvank Shashank Mhatre |
