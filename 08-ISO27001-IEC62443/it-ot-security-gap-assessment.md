# IT/OT Cybersecurity Gap Assessment

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Name | IT/OT Cybersecurity Gap Assessment |
| Document ID | GRC-06 |
| Version | 1.0 |
| Author | Durvank Shashank Mhatre |
| Classification | Educational / Portfolio Documentation |
| Assessment Status | Preliminary / Proposed |

---

## 2. Purpose

The purpose of this document is to identify and organise potential cybersecurity gaps within the fictional SteelWorks Manufacturing Ltd. environment.

The assessment brings together the project's:

- Industrial network architecture.
- IT/OT asset inventory.
- Cybersecurity risk assessment.
- Risk treatment plan.
- Security laboratory design.
- Threat detection framework.
- Incident response documentation.
- ISO/IEC 27001:2022 control mapping.
- ISO/IEC 27002:2022 guidance mapping.
- IEC 62443 security requirements mapping.
- NIST CSF 2.0 mapping.

The objective is to identify areas where additional security controls, documentation, technical capabilities, governance processes or validation evidence may be required.

This assessment is a proposed portfolio exercise. It is not a formal audit, certification assessment or verified evaluation of a real manufacturing organisation.

## 3. Assessment Scope

The assessment covers the following areas.

| Assessment Area | Scope |
|---|---|
| Governance | Policies, responsibilities, risk ownership and oversight |
| Asset Management | IT/OT asset identification, classification and ownership |
| Identity and Access Management | Authentication, authorisation and privileged access |
| Network Security | IT/OT segmentation, Industrial DMZ and communication control |
| Industrial System Security | SCADA, HMI, PLC and engineering workstation protection |
| Vulnerability Management | Vulnerability identification, prioritisation and remediation |
| Security Monitoring | Endpoint, network and industrial security visibility |
| Incident Response | Detection, investigation, containment and escalation |
| Backup and Recovery | Backup protection, restoration and recovery validation |
| Third-Party Security | Vendor access and service provider governance |
| Security Assurance | Control evidence, validation and continuous improvement |

## 4. Assessment Methodology

The proposed gap assessment uses a structured review process.

### 4.1 Assessment Steps

1. Identify the relevant security requirement or expected outcome.
2. Identify the associated asset, system or organisational function.
3. Review existing project documentation.
4. Identify the proposed control or security capability.
5. Determine whether implementation evidence is available.
6. Record the identified gap or evidence limitation.
7. Assess the potential business and operational impact.
8. Recommend an improvement action.
9. Assign a proposed responsible function.
10. Define evidence and validation requirements.

### 4.2 Assessment Status Classification

The following status labels are used.

| Status | Meaning |
|---|---|
| Not Assessed | The control area has not been sufficiently reviewed |
| Gap Identified | A potential missing or insufficient security capability has been identified |
| Proposed | A security improvement has been documented but not verified as implemented |
| Partially Addressed - Design Only | A conceptual design or procedure exists, but implementation has not been established |
| Implemented - Evidence Required | Implementation is reported or indicated, but supporting evidence has not been reviewed |
| Implemented - Validated | Implementation and effectiveness have been supported by appropriate validation evidence |
| Not Applicable - Justified | The requirement has been determined not applicable with a documented rationale |

**Assessment integrity rule:** A document describing a control does not establish that the control is implemented or effective.

For this fictional portfolio assessment, proposed controls and design documentation must not be treated as proof of operational implementation.

## 5. Reference Frameworks

The gap assessment uses the following references.

| Framework | Assessment Focus |
|---|---|
| ISO/IEC 27001:2022 | Information security management and Annex A control areas |
| ISO/IEC 27002:2022 | Practical information security control guidance |
| IEC 62443-2-1 | IACS asset owner cybersecurity programme |
| IEC 62443-2-4 | IACS service provider security programme |
| IEC 62443-3-2 | Industrial cybersecurity risk assessment and system design |
| IEC 62443-3-3 | Industrial system security requirements |
| NIST CSF 2.0 | Govern, Identify, Protect, Detect, Respond and Recover |
| NIST SP 800-82 Rev. 3 | Operational technology security guidance |

The assessment uses relevant concepts and control identifiers rather than reproducing copyrighted standards text.

## 6. Gap Assessment Register

The following register identifies representative potential gaps in the fictional IT/OT environment.

All findings are proposed assessment scenarios. They are not observations from an actual steel manufacturing facility.

| Gap ID | Security Area | Potential Gap | Related Risk | Status |
|---|---|---|---|---|
| GAP-01 | Governance | Formal IT/OT cybersecurity governance approval has not been established | R-04, R-10 | Gap Identified |
| GAP-02 | Asset Management | Asset inventory ownership and review evidence requires validation | R-07, R-13 | Proposed |
| GAP-03 | Access Management | Privileged access controls require implementation evidence | R-01, R-05 | Gap Identified |
| GAP-04 | Remote Access | Vendor access approval and session monitoring require validation | R-09 | Gap Identified |
| GAP-05 | Network Segmentation | IT/OT segmentation effectiveness requires technical validation | R-04, R-05 | Partially Addressed - Design Only |
| GAP-06 | Industrial System Security | PLC configuration protection requires implementation evidence | R-08, R-13 | Gap Identified |
| GAP-07 | Endpoint Security | OT engineering workstation protection requires validation | R-07, R-13 | Proposed |
| GAP-08 | Vulnerability Management | OT vulnerability assessment and remediation processes require definition and evidence | R-13, R-15 | Gap Identified |
| GAP-09 | Security Monitoring | Complete IT/OT security event visibility has not been demonstrated | R-10, R-11 | Partially Addressed - Design Only |
| GAP-10 | Incident Response | IT/OT incident response procedures require exercise and validation evidence | R-05, R-08 | Proposed |
| GAP-11 | Backup and Recovery | Backup restoration and recovery effectiveness require validation | R-03, R-06 | Gap Identified |
| GAP-12 | Third-Party Security | Formal vendor cybersecurity assurance evidence requires validation | R-09 | Proposed |
| GAP-13 | Change Management | Industrial configuration change approval and verification require validation | R-08, R-13 | Gap Identified |
| GAP-14 | Security Evidence | Centralised control evidence and assessment records require formal governance | R-10, R-15 | Proposed |
| GAP-15 | Business Continuity | Industrial recovery priorities and operational acceptance require validation | R-03, R-06, R-12 | Proposed |

## 7. Detailed Gap Analysis

### GAP-01: IT/OT Cybersecurity Governance

**Description:**

The proposed environment requires formal governance arrangements for industrial cybersecurity, including management oversight, assigned responsibilities, approved policies and risk acceptance authority.

**Potential impact:**

- Unclear security accountability.
- Inconsistent security decisions.
- Weak coordination between IT and OT.
- Inadequate management oversight.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.1, A.5.2.
- IEC 62443-2-1.
- NIST CSF 2.0 — GV.RR, GV.PO, GV.OV.

**Recommended action:**

Establish a documented industrial cybersecurity governance structure with defined approval responsibilities, risk ownership and policy review arrangements.

**Responsible function:** Senior Management and Information Security Manager.

**Expected evidence:**

- Approved policies.
- Governance responsibility matrix.
- Management review records.
- Risk acceptance approvals.

### GAP-02: Asset Inventory Governance

**Description:**

The project contains a representative 31-asset inventory. However, a real environment would require evidence that asset records are accurate, current, assigned to accountable owners and periodically reviewed.

**Potential impact:**

- Unknown or unmanaged assets.
- Incomplete risk assessment.
- Unclear asset responsibility.
- Inadequate protection of critical systems.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.9.
- IEC 62443-2-1.
- NIST CSF 2.0 — ID.AM.

**Recommended action:**

Establish an asset lifecycle process covering discovery, registration, ownership, classification, change tracking and review.

**Responsible function:** IT Infrastructure Manager and OT Operations Manager.

**Expected evidence:**

- Approved asset inventory.
- Asset ownership records.
- Asset review records.
- Asset lifecycle procedures.

### GAP-03: Privileged Access Management

**Description:**

Privileged access to enterprise and industrial systems requires stronger governance, authentication, authorisation and monitoring.

**Potential impact:**

- Unauthorised administrative access.
- Privilege misuse.
- Compromise of critical industrial systems.
- Unauthorised configuration changes.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.15, A.5.16, A.5.18, A.8.2, A.8.5.
- IEC 62443-3-3 — FR-1 and FR-2.
- NIST CSF 2.0 — PR.AA.

**Recommended action:**

Implement role-based access, privileged account governance, authentication safeguards, access reviews and activity monitoring appropriate to each environment.

**Responsible function:** IT Infrastructure Manager and OT Operations Manager.

**Expected evidence:**

- Privileged account inventory.
- Access approval records.
- Role and permission configurations.
- Authentication settings.
- Privileged access review reports.

### GAP-04: Vendor and Remote Access Security

**Description:**

External service providers may require access to industrial systems for maintenance and support. The proposed access architecture requires evidence of formal approval, access restriction, monitoring and revocation.

**Potential impact:**

- Unauthorised external access.
- Compromised vendor credentials.
- Uncontrolled access to industrial systems.
- Unauthorised engineering activity.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.19, A.5.20, A.5.21, A.5.22.
- IEC 62443-2-4.
- IEC 62443-3-3 — FR-1, FR-2 and FR-5.
- NIST CSF 2.0 — GV.SC, PR.AA.

**Recommended action:**

Establish a controlled vendor access process with documented approvals, appropriate authentication, restricted destinations, session records and access revocation.

**Responsible function:** OT Operations Manager and Information Security Manager.

**Expected evidence:**

- Vendor access register.
- Approved access requests.
- Remote access logs.
- Service provider security assessments.
- Access review records.

### GAP-05: IT/OT Network Segmentation

**Description:**

The proposed architecture defines enterprise IT, Industrial DMZ and OT security zones. However, a conceptual diagram alone does not demonstrate that technical segmentation is implemented or effective.

**Potential impact:**

- Unauthorised IT-to-OT communication.
- Lateral movement.
- Uncontrolled access to industrial systems.
- Increased exposure of critical control assets.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.20, A.8.21, A.8.22.
- IEC 62443-3-2.
- IEC 62443-3-3 — FR-5.
- NIST CSF 2.0 — PR.IR.

**Recommended action:**

Validate actual network boundaries, approved communication pathways, access restrictions and monitoring controls.

**Responsible function:** Network and Infrastructure Lead and OT Engineering Lead.

**Expected evidence:**

- Network architecture diagrams.
- Approved communication flow register.
- Gateway configuration evidence.
- Segmentation test records.
- Network monitoring evidence.

### GAP-06: PLC Configuration Protection

**Description:**

The proposed environment requires stronger governance over PLC programming access, configuration changes, engineering activities and recovery of approved configurations.

**Potential impact:**

- Unauthorised control logic changes.
- Loss of configuration integrity.
- Manufacturing disruption.
- Operational safety consequences.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.9, A.8.32.
- IEC 62443-3-3 — FR-2 and FR-3.
- NIST CSF 2.0 — PR.PS, DE.CM.

**Recommended action:**

Establish approved engineering access, configuration baselines, documented change approval, backup procedures and verification of authorised PLC changes.

**Responsible function:** OT Engineering Lead and OT Operations Manager.

**Expected evidence:**

- Approved PLC configuration records.
- Engineering access records.
- Change approval documentation.
- Configuration comparison records.
- Recovery validation records.

### GAP-07: OT Engineering Workstation Security

**Description:**

Engineering workstations may provide access to industrial configuration tools and control system management functions. Their security requirements should be defined and validated.

**Potential impact:**

- Compromise of engineering credentials.
- Unauthorised configuration changes.
- Malware propagation.
- Access to sensitive industrial information.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.1, A.8.7, A.8.8, A.8.9.
- IEC 62443-3-3 — FR-1, FR-2 and FR-3.
- NIST CSF 2.0 — PR.PS.

**Recommended action:**

Establish appropriate endpoint protection, application control where supported, restricted administrative access, secure configuration and monitoring.

**Responsible function:** OT Engineering Lead and IT Security Team.

**Expected evidence:**

- Engineering workstation inventory.
- Endpoint security configuration.
- Access permissions.
- Approved software inventory.
- Security monitoring records.

### GAP-08: OT Vulnerability Management

**Description:**

Industrial systems may contain legacy technology, vendor-dependent software and components with limited patching options.

A risk-based vulnerability management process must account for industrial availability and safety requirements.

**Potential impact:**

- Exposure to known vulnerabilities.
- Uncontrolled exploitation risk.
- Unsupported software.
- Increased operational disruption risk.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.8.
- IEC 62443-2-1.
- IEC 62443-3-2.
- NIST CSF 2.0 — ID.RA, PR.PS.

**Recommended action:**

Establish an OT vulnerability management process that includes asset identification, vulnerability review, vendor advisories, risk prioritisation, compensating controls and approved remediation.

**Responsible function:** OT Engineering Lead and Information Security Manager.

**Expected evidence:**

- Vulnerability register.
- Vendor security advisories.
- Risk assessments.
- Remediation approvals.
- Compensating control records.

### GAP-09: IT/OT Security Monitoring Visibility

**Description:**

The project proposes Wazuh and Suricata monitoring, but actual visibility across every industrial asset and network segment has not been demonstrated.

**Potential impact:**

- Undetected malicious activity.
- Incomplete incident investigation.
- Monitoring blind spots.
- Delayed security response.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.15, A.8.16.
- IEC 62443-3-3 — FR-6.
- NIST CSF 2.0 — DE.CM, DE.AE.

**Recommended action:**

Identify available log sources, validate monitoring coverage, document unsupported assets and establish monitoring health checks.

**Responsible function:** SOC Lead and OT Engineering Lead.

**Expected evidence:**

- Log source inventory.
- Wazuh alert records.
- Suricata event records.
- Network visibility validation.
- Monitoring coverage matrix.
- Investigation reports.

### GAP-10: IT/OT Incident Response Validation

**Description:**

The project includes incident response policies, plans and playbooks. However, the effectiveness of those procedures must be established through authorised exercises and evidence.

**Potential impact:**

- Delayed incident response.
- Confusion over response authority.
- Unsafe OT containment decisions.
- Inadequate coordination between IT and OT.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.24, A.5.25, A.5.26, A.5.27.
- IEC 62443-2-1.
- IEC 62443-3-3 — FR-6.
- NIST CSF 2.0 — RS.MA, RS.AN, RS.CO, RS.MI.

**Recommended action:**

Conduct controlled tabletop exercises and authorised laboratory scenarios. Validate escalation, communications, evidence handling and operational decision authority.

**Responsible function:** Incident Response Manager and OT Operations Manager.

**Expected evidence:**

- Tabletop exercise records.
- Incident response test reports.
- Escalation records.
- Investigation documentation.
- Corrective action register.

### GAP-11: Backup Infrastructure Protection

**Description:**

The fictional environment depends on backup infrastructure for recovery. Backup integrity, access restrictions, protection and restoration effectiveness require validation.

**Potential impact:**

- Loss of recovery capability.
- Extended service disruption.
- Ransomware-related recovery failure.
- Loss of critical configuration data.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.13, A.8.14.
- IEC 62443-3-3 — FR-7.
- NIST CSF 2.0 — PR.IR, RC.RP.

**Recommended action:**

Establish backup protection, access control, appropriate separation, backup monitoring and controlled restoration testing.

**Responsible function:** IT Infrastructure Manager and Business Continuity Manager.

**Expected evidence:**

- Backup policy.
- Backup job records.
- Access permissions.
- Backup integrity checks.
- Restoration test reports.

### GAP-12: Third-Party Cybersecurity Assurance

**Description:**

External service providers may introduce cybersecurity risks through remote access, software support, maintenance and technology dependencies.

**Potential impact:**

- Supply-chain compromise.
- Unauthorised access.
- Exposure through insecure vendor systems.
- Inadequate incident coordination.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.19, A.5.20, A.5.21, A.5.22.
- IEC 62443-2-4.
- NIST CSF 2.0 — GV.SC.

**Recommended action:**

Establish vendor security requirements, supplier reviews, contractual security obligations, access approvals and periodic assurance activities.

**Responsible function:** Information Security Manager and Procurement / Vendor Management.

**Expected evidence:**

- Vendor inventory.
- Supplier security assessments.
- Contractual security requirements.
- Access approval records.
- Vendor review records.

### GAP-13: Industrial Change Management

**Description:**

Industrial configuration changes can affect system integrity, availability and operational safety. The project requires evidence of formal change approval and verification processes.

**Potential impact:**

- Unauthorised system modifications.
- Configuration errors.
- Production disruption.
- Inadequate recovery from changes.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.8.9, A.8.32.
- IEC 62443-3-3 — FR-3.
- NIST CSF 2.0 — PR.PS.

**Recommended action:**

Establish an industrial change management process covering request approval, risk review, testing, implementation authorisation, rollback planning and post-change verification.

**Responsible function:** OT Engineering Lead and OT Operations Manager.

**Expected evidence:**

- Change requests.
- Approval records.
- Test results.
- Configuration baselines.
- Post-change verification records.

### GAP-14: Security Control Evidence Management

**Description:**

The project contains proposed security policies, control mappings and technical procedures. A real assessment requires a structured evidence repository and traceable validation records.

**Potential impact:**

- Unsupported compliance claims.
- Incomplete assessments.
- Weak audit traceability.
- Difficulty demonstrating control effectiveness.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.33, A.5.35, A.5.36.
- NIST CSF 2.0 — GV.OV, ID.IM.

**Recommended action:**

Establish a control evidence register with evidence owners, source references, review status, validation results and retention requirements.

**Responsible function:** Information Security Manager and GRC Team.

**Expected evidence:**

- Security control evidence register.
- Evidence ownership records.
- Validation reports.
- Assessment review records.
- Corrective action records.

### GAP-15: Industrial Business Continuity and Recovery

**Description:**

Industrial recovery requires consideration of manufacturing dependencies, critical systems, recovery priorities, safety requirements and operational acceptance.

**Potential impact:**

- Extended production disruption.
- Incomplete restoration.
- Recovery of compromised configurations.
- Unsafe return to operation.

**Relevant frameworks:**

- ISO/IEC 27001:2022 — A.5.29, A.5.30, A.8.13, A.8.14.
- IEC 62443-3-3 — FR-7.
- NIST CSF 2.0 — RC.RP, RC.CO.

**Recommended action:**

Establish recovery priorities, documented restoration procedures, backup validation, operational acceptance requirements and recovery exercises.

**Responsible function:** Business Continuity Manager and OT Operations Manager.

**Expected evidence:**

- Business continuity documentation.
- Disaster recovery procedures.
- Backup restoration records.
- Recovery exercise reports.
- Operational acceptance approvals.

## 8. Gap Assessment Summary

### 8.1 Gap Distribution

The assessment register contains 15 proposed gap scenarios.

| Assessment Status | Number of Gaps |
|---|---:|
| Gap Identified | 8 |
| Proposed | 5 |
| Partially Addressed - Design Only | 2 |
| Not Assessed | 0 |
| Implemented - Evidence Required | 0 |
| Implemented - Validated | 0 |
| Not Applicable - Justified | 0 |
| **Total** | **15** |

These figures describe the status labels assigned within this fictional portfolio assessment. They are not measured findings from an operating organisation.

### 8.2 Key Security Observations

The proposed assessment highlights several important industrial cybersecurity priorities:

1. IT/OT network segmentation must be technically validated, not merely documented.
2. Privileged and third-party access require strong governance.
3. PLC and engineering workstation integrity require protection.
4. Industrial monitoring visibility must be established and tested.
5. Incident response must account for operational safety.
6. Backup and recovery procedures must be validated.
7. Security control evidence must be traceable and reliable.
8. Vendor and supply-chain security must be included in risk management.

## 9. Recommended Improvement Priorities

| Priority | Gap IDs | Improvement Area | Proposed Owner |
|---|---|---|---|
| P1 | GAP-03, GAP-04, GAP-05 | Privileged access, vendor access and IT/OT segmentation | IT Infrastructure, Network and OT Operations |
| P1 | GAP-06, GAP-09 | PLC integrity and industrial security monitoring | OT Engineering and SOC |
| P1 | GAP-10, GAP-11 | Incident response validation and backup protection | Incident Response and IT Infrastructure |
| P2 | GAP-01, GAP-02, GAP-08 | Governance, asset management and vulnerability management | Management, IT and OT |
| P2 | GAP-07, GAP-12, GAP-13 | Endpoint protection, vendor assurance and change management | IT Security and OT Engineering |
| P2 | GAP-14, GAP-15 | Evidence governance and business continuity | GRC and Business Continuity |

P1 and P2 are proposed improvement priorities for this project. They are not formal ratings defined by ISO, IEC or NIST.

## 10. Relationship With Risk Assessment

The gap assessment connects to the existing risk register.

| Risk ID | Related Gap IDs |
|---|---|
| R-01 | GAP-03 |
| R-02 | GAP-07, GAP-09 |
| R-03 | GAP-11 |
| R-04 | GAP-05, GAP-01 |
| R-05 | GAP-03, GAP-04, GAP-05 |
| R-06 | GAP-11, GAP-15 |
| R-07 | GAP-03, GAP-07 |
| R-08 | GAP-06, GAP-13 |
| R-09 | GAP-04, GAP-12 |
| R-10 | GAP-01, GAP-09, GAP-14 |
| R-11 | GAP-09 |
| R-12 | GAP-05, GAP-15 |
| R-13 | GAP-06, GAP-08, GAP-13 |
| R-14 | GAP-03, GAP-07 |
| R-15 | GAP-08, GAP-11, GAP-14 |

## 11. Relationship With Other Project Sections

| Project Section | Relationship |
|---|---|
| 01 - Project Overview | Defines organisational assumptions and assessment scope |
| 02 - Industrial Network Architecture | Provides the proposed IT/OT architecture and security boundaries |
| 03 - Asset Inventory | Provides the representative asset register and criticality |
| 04 - Risk Assessment | Provides risk scenarios, ratings and treatment recommendations |
| 05 - Security Lab | Provides the proposed technical validation environment |
| 06 - Threat Detection | Provides detection capabilities and monitoring coverage |
| 07 - Incident Response | Provides response processes and operational procedures |
| 08 - Standards Mapping | Provides standards and framework requirements |
| 09 - Business Continuity | Provides recovery and resilience requirements |
| 10 - Final Report | Consolidates assessment conclusions and recommendations |

## 12. Evidence and Validation Requirements

Before a gap can be considered closed, the responsible function should provide appropriate evidence.

Evidence should demonstrate:

- The relevant control has been implemented.
- The implementation is appropriate for the system and operational context.
- Required approvals have been obtained.
- The control has been tested or reviewed.
- Identified weaknesses have been addressed.
- Residual risks have been evaluated.
- The relevant owner has reviewed the result.

### 12.1 Gap Closure Record

Use the following structure to document future gap closure activities.

| Field | Description |
|---|---|
| Gap ID | Unique gap reference |
| Gap Description | Description of the identified issue |
| Responsible Owner | Accountable organisational function |
| Improvement Action | Proposed corrective action |
| Implementation Evidence | Evidence demonstrating implementation |
| Validation Method | Method used to verify effectiveness |
| Validation Result | Actual assessment result |
| Residual Risk | Remaining risk after treatment |
| Closure Approval | Authorised approval record |
| Closure Status | Open, In Progress, Pending Validation or Closed |

A gap must not be marked closed merely because an improvement action has been documented.

## 13. Assessment Limitations

- SteelWorks Manufacturing Ltd. is fictional.
- No real manufacturing organisation has been audited.
- No actual production environment has been assessed.
- Gap scenarios are proposed educational findings.
- The assessment does not establish ISO/IEC 27001 compliance.
- The assessment does not establish IEC 62443 conformity.
- No NIST CSF implementation tier or certification is claimed.
- Actual control effectiveness requires implementation and supporting evidence.
- The assessment should be updated when new technical evidence becomes available.
- Industrial security recommendations must consider safety, operational availability and engineering approval.

## 14. References

1. ISO/IEC 27001:2022 — Information Security Management Systems: https://www.iso.org/standard/27001
2. ISO/IEC 27002:2022 — Information Security Controls Guidance.
3. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
4. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
5. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final

## 15. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial IT/OT cybersecurity gap assessment | Durvank Shashank Mhatre |

---

**End of Document**
