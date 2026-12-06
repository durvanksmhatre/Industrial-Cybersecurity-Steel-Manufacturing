# Project Methodology and Success Criteria

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Project Methodology and Success Criteria |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Author | Durvank Shashank Mhatre |
| Version | 1.0 |
| Status | Initial Draft |
| Classification | Public Portfolio Documentation |

---

## 2. Purpose

This document defines the methodology, execution phases, validation approach and success criteria for the Industrial Cybersecurity for Steel Manufacturing project.

The purpose is to establish a structured and repeatable approach for designing, implementing, testing and documenting the project's cybersecurity activities.

The methodology combines:

- Industrial cybersecurity architecture.
- IT/OT asset management.
- Cybersecurity risk assessment.
- Security laboratory development.
- Security monitoring and threat detection.
- Incident response.
- Governance, Risk and Compliance (GRC).
- Business continuity and recovery.

Each phase will produce documented deliverables and supporting evidence.

The project will distinguish between planned activities, completed documentation, implemented configurations and successfully validated capabilities.

---

## 3. Project Methodology

The project will follow a phased, evidence-driven methodology.

Each phase will contain:

1. Planning and requirement identification.
2. Research and design.
3. Implementation or documentation.
4. Testing and validation, where applicable.
5. Evidence collection.
6. Review and improvement.

The methodology is designed to ensure that project outputs are consistent, traceable and technically justified.

### 3.1 Core Methodological Principles

**A. Safety First**

All technical experiments will take place in an isolated virtual laboratory. No testing will be performed against real manufacturing infrastructure.

**B. Evidence-Based Work**

Technical claims must be supported by screenshots, configuration files, test results, diagrams, logs or other appropriate evidence.

**C. Risk-Based Security**

Security priorities will be determined by asset criticality, potential threats, vulnerabilities, operational impact and safety considerations.

**D. Defence in Depth**

The project will explore multiple layers of protection, including network segmentation, access control, endpoint monitoring, network detection, incident response and governance.

**E. IT/OT Separation**

Corporate IT and industrial OT will be treated as environments with different operational requirements and risk considerations.

**F. Continuous Improvement**

Findings from testing and review will be used to improve the architecture, risk assessment, detection logic and security documentation.

---

## 4. Project Execution Phases

The project will be executed through the following ten phases.

### Phase 1: Project Foundation and Overview

**Objective:** Establish the fictional organisation, project objectives, scope and methodology.

Activities:

- Define the fictional steel manufacturing organisation.
- Document the manufacturing process.
- Identify organisational functions.
- Define project objectives and boundaries.
- Establish safety and ethical requirements.
- Identify relevant cybersecurity frameworks.
- Define deliverables and success criteria.

Expected deliverables:

- Project charter.
- Organisation profile and scope.
- Executive summary.
- Methodology and success criteria.
- Project assumptions and disclaimer.

Validation:

- Verify that the project scope is clearly defined.
- Check consistency between project objectives and deliverables.
- Confirm that all safety restrictions are documented.

### Phase 2: Industrial Network Architecture

**Objective:** Develop a conceptual IT/OT network architecture for the fictional manufacturing environment.

Activities:

- Identify corporate IT and industrial OT zones.
- Develop a Purdue-inspired reference architecture.
- Define the industrial DMZ.
- Identify OT Security Gateway placement.
- Document approved communication pathways.
- Identify remote access requirements.
- Document network segmentation principles.
- Identify monitoring and security visibility points.

Expected deliverables:

- High-level IT/OT architecture diagram.
- Detailed network architecture diagram.
- Network zone descriptions.
- Communication flow documentation.
- Security design principles.

Validation:

- Confirm that IT and OT zones are clearly differentiated.
- Verify that the industrial DMZ is represented.
- Review whether communication pathways have documented business or operational purposes.
- Check that direct unrestricted IT-to-OT communication is not assumed.
- Review remote access and monitoring considerations.

### Phase 3: Asset Inventory and Classification

**Objective:** Identify and classify representative IT and OT assets.

Activities:

- Identify business IT assets.
- Identify industrial OT assets.
- Document asset purpose and ownership.
- Identify asset dependencies.
- Classify information and system criticality.
- Identify availability, integrity and confidentiality requirements.
- Record important security considerations.

Expected deliverables:

- IT asset inventory.
- OT asset inventory.
- Asset classification methodology.
- Asset dependency documentation.

Validation:

- Verify that each identified asset has a unique identifier.
- Confirm that asset descriptions and purposes are documented.
- Check that criticality classifications have supporting reasoning.
- Review consistency between the inventory and architecture.

### Phase 4: Cybersecurity Risk Assessment

**Objective:** Identify, evaluate and prioritise cybersecurity risks affecting the fictional organisation.

Activities:

- Identify critical assets and business processes.
- Identify relevant threat scenarios.
- Identify vulnerabilities and weaknesses.
- Evaluate likelihood and impact.
- Calculate inherent risk.
- Identify existing or proposed controls.
- Recommend risk treatment.
- Evaluate residual risk.
- Establish monitoring and review requirements.

Expected deliverables:

- Risk assessment methodology.
- Cybersecurity risk register.
- Risk scoring matrix.
- Risk treatment plan.
- Residual risk assessment.

Validation:

- Verify that each risk is linked to an asset or business process.
- Confirm that threat scenarios and vulnerabilities are explained.
- Check that risk ratings follow the documented methodology.
- Review whether treatment recommendations address the identified risks.
- Confirm that residual risk is not automatically assumed to be low.

### Phase 5: Security Laboratory Development

**Objective:** Build an isolated virtual laboratory for cybersecurity monitoring and experimentation.

Planned tools and technologies:

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtual machine environment. |
| Windows VM | Endpoint and Windows security monitoring. |
| Ubuntu VM | Linux administration and monitoring. |
| Wazuh | Security monitoring and event analysis. |
| Suricata | Network intrusion detection. |
| Wireshark | Network traffic analysis. |
| OpenPLC | Industrial control system simulation. |
| Git and GitHub | Project documentation and version control. |

Activities:

- Design the virtual laboratory.
- Configure isolated virtual networking.
- Deploy the required virtual machines.
- Configure Wazuh components.
- Connect supported monitoring agents.
- Deploy and configure Suricata where appropriate.
- Generate controlled laboratory activity.
- Document system configurations.

Expected deliverables:

- Laboratory architecture diagram.
- Virtual machine configuration documentation.
- Network configuration documentation.
- Installation and deployment records.
- Laboratory validation evidence.

Validation:

- Verify that required virtual machines operate correctly.
- Confirm that laboratory network boundaries are appropriate.
- Verify that Wazuh receives expected endpoint events.
- Confirm that Suricata can observe the intended laboratory traffic.
- Record configuration and troubleshooting evidence.

### Phase 6: Threat Detection and Monitoring

**Objective:** Develop and validate representative security detection capabilities.

Activities:

- Identify relevant threat scenarios.
- Identify the required telemetry sources.
- Examine available event fields.
- Develop detection logic.
- Configure appropriate alerts.
- Generate safe test activity.
- Investigate resulting alerts.
- Document detection limitations and false positives.

Potential detection scenarios:

- Multiple unsuccessful authentication attempts.
- Suspicious privileged account activity.
- Unexpected process execution.
- Suspicious network connections.
- Potentially malicious endpoint activity.
- Unusual communication involving simulated industrial assets.

Expected deliverables:

- Detection use case documentation.
- Detection rule configurations.
- Sample security alerts.
- Investigation notes.
- Detection validation results.

Validation:

- Verify that the expected telemetry is available.
- Confirm that detection rules produce the expected results during controlled tests.
- Document relevant event fields.
- Record false positives and detection limitations.
- Ensure that detection claims are supported by actual evidence.

### Phase 7: Incident Response

**Objective:** Develop incident response procedures for representative industrial cybersecurity scenarios.

Activities:

- Define incident classification.
- Identify detection and escalation requirements.
- Develop incident response scenarios.
- Document investigation procedures.
- Define containment considerations.
- Document eradication and recovery considerations.
- Establish evidence handling requirements.
- Develop post-incident review procedures.

Expected deliverables:

- Incident response plan.
- Incident classification methodology.
- Industrial incident scenarios.
- Incident investigation records.
- Incident response playbooks.
- Lessons-learned documentation.

Validation:

- Verify that each scenario has a defined detection method.
- Confirm that response actions consider operational impact.
- Check that escalation and communication responsibilities are documented.
- Review recovery and post-incident requirements.

### Phase 8: Governance, Risk and Compliance

**Objective:** Map relevant security requirements to documented controls and supporting evidence.

Reference frameworks and standards:

- ISO/IEC 27001:2022.
- ISO/IEC 27002:2022.
- ISA/IEC 62443 series.
- NIST Cybersecurity Framework 2.0.
- NIST SP 800-82 Rev. 3.

Activities:

- Identify relevant security requirements.
- Map applicable requirements to proposed controls.
- Document control objectives.
- Identify evidence requirements.
- Perform an educational gap analysis.
- Record recommendations and improvement opportunities.

Expected deliverables:

- Security control mapping.
- ISO/IEC 27001 reference mapping.
- ISA/IEC 62443 reference mapping.
- NIST CSF 2.0 alignment.
- Gap assessment documentation.
- Security policy and procedure drafts.

Validation:

- Verify that control mappings have clear explanations.
- Confirm that evidence supports implementation claims.
- Distinguish between proposed and implemented controls.
- Document limitations where controls cannot be validated in the laboratory.

### Phase 9: Business Continuity and Recovery

**Objective:** Evaluate how cybersecurity incidents could affect business operations and develop recovery recommendations.

Activities:

- Identify critical business processes.
- Identify important IT/OT dependencies.
- Evaluate potential operational disruptions.
- Identify backup requirements.
- Develop recovery priorities.
- Establish proposed Recovery Time Objectives (RTOs).
- Establish proposed Recovery Point Objectives (RPOs).
- Develop recovery scenarios.
- Document continuity recommendations.

Expected deliverables:

- Business impact assessment.
- Critical process identification.
- Backup and recovery strategy.
- Proposed RTO and RPO documentation.
- Business continuity plan.
- Disaster recovery recommendations.

Validation:

- Confirm that critical processes and dependencies are documented.
- Check that proposed recovery objectives have a stated rationale.
- Verify that recovery recommendations address identified scenarios.
- Distinguish between documented plans and successfully tested recovery procedures.

### Phase 10: Final Review and Reporting

**Objective:** Consolidate the project outputs and present the results in a professional technical report.

Activities:

- Review all project documentation.
- Verify the consistency of architecture and asset records.
- Review the risk register.
- Check laboratory configurations and evidence.
- Review detection validation results.
- Evaluate incident response documentation.
- Review framework mappings.
- Consolidate findings and recommendations.
- Document limitations and future improvements.

Expected deliverables:

- Final technical report.
- Executive-level findings.
- Consolidated evidence.
- Project completion summary.
- Lessons learned.
- Future improvement recommendations.

Validation:

- Verify that all planned deliverables have an appropriate status.
- Confirm that technical claims are supported by evidence.
- Identify incomplete or untested activities.
- Ensure that the final report accurately represents the work performed.

---

## 5. Evidence Collection Methodology

Evidence is required to demonstrate that project activities were performed and that technical capabilities were validated.

Evidence may include:

| Evidence Type | Example |
|---|---|
| Architecture Evidence | Network diagrams and zone descriptions. |
| Configuration Evidence | Relevant tool configuration files. |
| Monitoring Evidence | Wazuh dashboard and agent status screenshots. |
| Detection Evidence | Alert records and detection rule configurations. |
| Network Evidence | Suricata alerts and Wireshark packet analysis. |
| Risk Evidence | Risk register and scoring methodology. |
| GRC Evidence | Control mapping and gap assessment records. |
| Incident Response Evidence | Investigation notes and response records. |
| Recovery Evidence | Backup configuration and recovery test results. |

### 5.1 Evidence Quality Requirements

Each important piece of evidence should:

1. Have a clear description.
2. Identify the relevant project phase.
3. Explain what it demonstrates.
4. Include a date or version where appropriate.
5. Avoid exposing passwords, API keys, personal data or confidential information.
6. Distinguish between screenshots, simulated results and actual implementation evidence.
7. Be consistent with the related project documentation.

### 5.2 Evidence Status Classification

The following status labels will be used throughout the project.

| Status | Meaning |
|---|---|
| Planned | The activity has been identified but not started. |
| In Progress | Work is currently being performed. |
| Documented | The activity or design has been documented. |
| Implemented | The configuration or control has been implemented. |
| Tested | The implemented capability has undergone testing. |
| Validated | Test results have been reviewed against defined acceptance criteria. |
| Not Applicable | The activity does not apply to the project scope. |

A document being written does not automatically mean that the described security control has been implemented or validated.

---

## 6. Project Success Criteria

The following measurable criteria will be used to evaluate project completion.

| ID | Success Criterion | Completion Evidence |
|---|---|---|
| SC-01 | Project scope and objectives are documented. | Approved project documentation. |
| SC-02 | IT/OT architecture is documented. | Architecture diagrams and descriptions. |
| SC-03 | Representative IT/OT assets are inventoried. | Completed asset registers. |
| SC-04 | Risk assessment methodology is established. | Risk methodology and scoring matrix. |
| SC-05 | Cybersecurity risks are evaluated. | Completed risk register and treatment recommendations. |
| SC-06 | Isolated virtual laboratory is operational. | VM status and network validation evidence. |
| SC-07 | Wazuh receives expected endpoint telemetry. | Agent status and representative event records. |
| SC-08 | Network intrusion detection is demonstrated. | Suricata alerts or documented validation results. |
| SC-09 | Detection use cases are tested. | Test records and investigation evidence. |
| SC-10 | Industrial incident response scenarios are documented. | Incident response procedures and scenario records. |
| SC-11 | Security framework mappings are completed. | Control mapping and gap assessment documents. |
| SC-12 | Business continuity recommendations are documented. | Business impact and recovery documentation. |
| SC-13 | Final project report is completed. | Consolidated technical report and evidence review. |

Each criterion will be marked complete only when its corresponding evidence has been reviewed.

---

## 7. Project Quality Assurance

Quality assurance will be performed throughout the project.

### 7.1 Documentation Review

- Verify document accuracy and consistency.
- Use consistent terminology.
- Maintain document versions.
- Identify assumptions and limitations.
- Correct technical errors.

### 7.2 Technical Review

- Verify configurations against tool documentation.
- Confirm that laboratory activities remain isolated.
- Review test procedures before execution.
- Validate detection results against expected outcomes.
- Record unsuccessful tests and troubleshooting findings.

### 7.3 Security Review

- Avoid publishing secrets or credentials.
- Review network diagrams for sensitive information.
- Avoid exposing real organisation details.
- Check that proposed controls are appropriate for the scenario.
- Consider operational safety before recommending response actions.

### 7.4 Final Review

Before marking a deliverable complete:

- Confirm that the deliverable exists.
- Review its technical content.
- Check supporting evidence.
- Record outstanding limitations.
- Update its status accurately.

---

## 8. Project Risks and Constraints

Potential project execution risks include:

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Virtual machine compatibility issues | Laboratory deployment delays. | Verify system requirements and maintain configuration notes. |
| Insufficient telemetry | Detection development limitations. | Identify required log sources before writing detection rules. |
| Incorrect network isolation | Unintended connectivity outside the laboratory. | Review virtual network settings and use isolated networking. |
| Incomplete documentation | Reduced project traceability. | Maintain documentation throughout each phase. |
| Incorrect control mapping | Misleading GRC conclusions. | Refer to authoritative standards and document mapping rationale. |
| Unsupported security claims | Reduced project credibility. | Require evidence before claiming implementation or validation. |
| Technical complexity | Some planned activities may require redesign or additional investigation. | Document limitations and use technically appropriate alternatives. |

---

## 9. Project Review and Change Management

Project documents, architecture designs, configurations and risk records may require updates as the project develops.

Changes will be managed through:

1. Identifying the required change.
2. Recording the reason for the change.
3. Evaluating the potential impact.
4. Updating relevant documentation.
5. Reviewing affected deliverables.
6. Recording the updated version and change history.

GitHub version control will be used to maintain a history of project documentation and configuration changes.

Meaningful changes should include clear commit messages describing what was changed.

---

## 10. Completion and Acceptance

The project will be considered complete when:

- All ten project phases have been reviewed.
- Required documentation has been produced.
- Planned laboratory capabilities have been implemented where technically feasible.
- Relevant detection and monitoring activities have been tested.
- Test results and limitations have been documented.
- Risk and control assessments have been reviewed.
- Supporting evidence has been collected.
- The final report accurately describes completed and outstanding work.

Any activity that cannot be implemented or tested will be identified as a limitation rather than presented as a completed capability.

---

## 11. Conclusion

This methodology provides a structured approach for developing the Industrial Cybersecurity for Steel Manufacturing project.

By following phased execution, evidence collection, technical validation and quality assurance, the project aims to demonstrate practical knowledge across industrial cybersecurity, SOC operations and governance.

The emphasis will remain on technically accurate documentation, safe laboratory experimentation, justified risk assessments and transparent reporting.

The final project will demonstrate not only what was designed, but also what was implemented, tested and validated.

---

## 12. References

1. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series — Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001 — Information Security Management Systems: https://www.iso.org/standard/27001

---

## 13. Document Review and Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 06 December 2026 | Initial document creation. | Durvank Shashank Mhatre |

---

**End of Document**
