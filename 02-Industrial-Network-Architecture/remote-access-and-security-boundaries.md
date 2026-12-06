# Remote Access and Industrial Network Security Boundaries

## 1. Document Information

| Field | Details |
|---|---|
| Document Title | Remote Access and Industrial Network Security Boundaries |
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. (Fictional) |
| Document Owner | Durvank Shashank Mhatre |
| Document Type | Industrial Security Architecture Documentation |
| Version | 1.0 |
| Classification | Educational / Portfolio Project |

## 2. Purpose

This document defines the conceptual remote access security model and network trust boundaries for the fictional organisation, SteelWorks Manufacturing Ltd.

Industrial environments frequently require remote access for system administration, engineering support, maintenance and third-party vendor assistance.

However, uncontrolled remote connectivity can expose industrial systems to unauthorised access, credential compromise, malware and operational disruption.

This document establishes security principles for managing remote access while protecting corporate IT, the Industrial DMZ and critical OT environments.

## 3. Scope

This document covers:

- Employee remote access.
- Privileged administrator access.
- Engineering workstation access.
- Third-party vendor access.
- Industrial DMZ jump server access.
- OT Security Gateway boundaries.
- Authentication and authorisation requirements.
- Session monitoring and accountability.
- Access approval and revocation.
- Security boundary monitoring.

This is a conceptual security design. It does not provide production-ready remote access configurations or actual credentials.

## 4. Remote Access Security Objectives

The remote access model aims to:

1. Prevent unauthorised external access to industrial systems.
2. Ensure that every remote user is identifiable and accountable.
3. Enforce least-privilege access.
4. Require appropriate authentication and authorisation.
5. Restrict remote sessions to approved destinations.
6. Monitor privileged and third-party access activities.
7. Prevent unrestricted connectivity between external networks and OT.
8. Maintain appropriate operational approval for engineering activities.
9. Support timely access revocation.
10. Protect manufacturing availability and safety.

## 5. Remote Access Categories

### 5.1 Employee Remote Access

**Purpose:** Allow authorised employees to access approved corporate services remotely.

Representative activities:

- Corporate application access.
- Business email access.
- Approved enterprise resource access.
- Administrative activities within authorised responsibilities.

Security requirements:

- Strong authentication.
- MFA where supported.
- Managed and appropriately secured endpoints.
- Role-based access permissions.
- Logging of authentication activity.
- Restricted access to sensitive systems.

Employees must not receive direct unrestricted access to industrial control systems merely because they can access corporate IT remotely.

### 5.2 Privileged Administrator Access

**Purpose:** Allow authorised administrators to manage approved infrastructure and services.

Representative activities:

- Server administration.
- Identity service management.
- Security infrastructure maintenance.
- Approved system configuration changes.

Security requirements:

- Dedicated privileged accounts.
- MFA where supported.
- Least-privilege permissions.
- Privileged Access Management (PAM) where appropriate.
- Administrative session logging.
- Approval for sensitive changes.
- Separation of standard and administrative activities.

Privileged access must be limited to the systems and responsibilities assigned to each administrator.

### 5.3 Engineering Access

**Purpose:** Support authorised engineering and maintenance activities involving industrial systems.

Representative activities:

- Approved engineering workstation access.
- Controller diagnostics.
- Authorised configuration maintenance.
- Approved troubleshooting activities.

Security requirements:

- Explicit operational approval.
- Restricted engineering permissions.
- Controlled access pathways.
- Session monitoring where technically feasible.
- Documented engineering changes.
- Validated backup and recovery arrangements.
- Appropriate coordination with plant operations.

Engineering access must be treated as sensitive because changes to industrial configurations can affect process integrity and availability.

### 5.4 Third-Party Vendor Access

**Purpose:** Allow approved external vendors to provide authorised maintenance and technical support.

Representative activities:

- Equipment maintenance.
- Vendor troubleshooting.
- Approved software support.
- Technical diagnostics.

Security requirements:

- Formal vendor access approval.
- Named individual accounts.
- MFA where supported.
- Restricted access to designated systems.
- Access limited to the approved business requirement.
- Session logging and monitoring.
- Appropriate supervision by internal personnel.
- Timely revocation after the approved activity.

Third-party access must not create a permanent, unrestricted connection into the industrial environment.

## 6. Conceptual Remote Access Architecture

The following diagram represents the proposed remote access pathway.

```text
                AUTHORISED REMOTE USER
                 Employee / Administrator
                    / Vendor Engineer
                            |
                            |
                  Secure Authentication
                            |
                            |
                 Approved Remote Access
                       Infrastructure
                            |
                            |
                    CORPORATE IT ZONE
                        LEVEL 4
                            |
                            |
                    INDUSTRIAL DMZ
                       LEVEL 3.5
                            |
                  +-------------------+
                  |   JUMP SERVER     |
                  |                   |
                  | Access Control    |
                  | Session Logging   |
                  +-------------------+
                            |
                            |
                  AUTHORISATION CHECK
                            |
                            |
                 OT SECURITY GATEWAY
                            |
                            |
                 APPROVED OT DESTINATION
                            |
                  +-------------------+
                  | Engineering       |
                  | Workstation       |
                  +-------------------+
                            |
                            |
                 AUTHORISED OT ACTIVITY
```

**Architecture explanation:**

1. A remote user initiates an approved connection.
2. The user completes the required authentication process.
3. Access is routed through authorised remote access infrastructure.
4. The Industrial DMZ provides a controlled administrative access point.
5. The jump server supports restricted access to approved destinations.
6. The OT Security Gateway enforces the relevant network security boundary.
7. The user can access only the authorised OT destination and permitted services.
8. Relevant activities are logged and monitored.

The diagram is conceptual. The exact placement of remote access infrastructure and identity services must be validated in a detailed implementation design.

## 7. Industrial DMZ Jump Server Security

The jump server is a controlled access system used to support authorised administrative activities.

It must not become an unrestricted bridge between enterprise IT and OT.

### 7.1 Security Requirements

- Dedicated administrative purpose.
- Hardened operating system and approved software.
- Restricted user access.
- Named individual accounts.
- MFA where supported.
- Least-privilege permissions.
- Session logging and monitoring.
- Controlled clipboard, file transfer and removable media policies.
- Appropriate patch and vulnerability management.
- Backup and recovery arrangements.
- Regular access reviews.

### 7.2 Access Restrictions

The jump server must:

- Permit only approved users.
- Restrict access to designated OT destinations.
- Prevent unnecessary network browsing.
- Avoid unrestricted file transfers.
- Prohibit unauthorised software installation.
- Maintain relevant security logs.
- Prevent use as a general-purpose workstation.

### 7.3 Security Risks

| Risk | Potential Impact | Security Response |
|---|---|---|
| Compromised jump server | Unauthorised access to connected OT systems | Hardening, monitoring and restricted permissions |
| Stolen credentials | Impersonation of authorised users | MFA, account monitoring and access review |
| Unauthorised file transfer | Malware introduction or data exposure | Controlled transfer procedures |
| Excessive privileges | Unauthorised configuration changes | Least privilege and privileged access controls |
| Unmonitored sessions | Reduced accountability and investigation capability | Session logging and monitoring |

## 8. OT Security Gateway Responsibilities

The OT Security Gateway enforces controlled communication at the Industrial DMZ-to-OT boundary.

Its responsibilities include:

- Restricting unauthorised network communication.
- Enforcing documented access policies.
- Limiting access to approved destinations and services.
- Supporting monitoring of relevant traffic.
- Protecting OT network boundaries.
- Supporting controlled administrative pathways.

Security policies must be based on validated operational communication requirements.

The gateway must not be configured in a way that unintentionally blocks essential industrial communication or compromises operational safety.

## 9. Authentication and Authorisation Requirements

Remote access must use appropriate identity verification and access authorisation.

### Authentication Requirements

- Unique user identities.
- Strong authentication mechanisms.
- MFA where technically supported.
- Secure credential handling.
- Protection against credential reuse and compromise.
- Monitoring of repeated authentication failures.

### Authorisation Requirements

- Role-based access where appropriate.
- Least-privilege permissions.
- Explicit approval for sensitive access.
- Restrictions based on system and operational responsibility.
- Periodic access review.
- Immediate revocation when access is no longer authorised.

Authentication establishes who the user is. Authorisation determines what that user is permitted to access.

## 10. Remote Access Approval Process

All sensitive remote access must follow a controlled approval process.

### Approval Workflow

**Step 1 – Access Request**

The employee, administrator or vendor submits a request identifying the required access.

**Step 2 – Identity Verification**

The organisation verifies the identity and legitimacy of the requester.

**Step 3 – Business Justification**

The requester explains the operational or business reason for access.

**Step 4 – Risk Assessment**

The access requirement is evaluated for cybersecurity and operational impact.

**Step 5 – Approval**

The appropriate system owner and operational authority approve or reject the request.

**Step 6 – Access Provisioning**

Access is configured according to the approved permissions and destination restrictions.

**Step 7 – Monitoring**

Relevant authentication and session activity is monitored and recorded.

**Step 8 – Access Revocation**

Access is removed when the approved requirement ends or authorisation is withdrawn.

## 11. Network Security Boundaries

The architecture establishes the following logical trust boundaries.

### 11.1 External-to-Corporate Boundary

**Purpose:** Protect corporate IT from external threats.

Security controls may include:

- Perimeter security controls.
- Secure remote access.
- MFA.
- Endpoint security.
- External connection monitoring.

### 11.2 Corporate IT-to-Industrial DMZ Boundary

**Purpose:** Restrict communication between enterprise systems and intermediary industrial services.

Security controls may include:

- Network segmentation.
- Explicitly authorised communication.
- Access restrictions.
- Authentication and logging.
- Monitoring of relevant traffic.

### 11.3 Industrial DMZ-to-OT Boundary

**Purpose:** Protect industrial operations from unnecessary enterprise connectivity.

Security controls may include:

- OT Security Gateway.
- Restricted communication policies.
- Approved jump server pathways.
- Controlled data exchange.
- Monitoring of boundary activity.

### 11.4 Internal OT Security Boundaries

**Purpose:** Restrict unnecessary communication between operational, supervisory and basic control environments.

Security controls may include:

- Internal segmentation.
- Restricted engineering access.
- Controller access protection.
- Approved industrial communication.
- Passive monitoring where appropriate.

## 12. Remote Access Risk Register

| Risk ID | Risk Description | Potential Impact | Recommended Control |
|---|---|---|---|
| RA-01 | Stolen remote access credentials | Unauthorised access | MFA and authentication monitoring |
| RA-02 | Unauthorised vendor access | Exposure of industrial systems | Formal approval and restricted access |
| RA-03 | Compromised jump server | Access to connected OT assets | System hardening and monitoring |
| RA-04 | Excessive engineering privileges | Unauthorised control changes | Least privilege and access reviews |
| RA-05 | Unmonitored remote sessions | Reduced accountability | Session logging |
| RA-06 | Uncontrolled file transfer | Malware introduction | Approved transfer mechanisms |
| RA-07 | Access not revoked after maintenance | Persistent unauthorised access | Access expiry and revocation procedures |
| RA-08 | Direct external-to-OT connectivity | Increased industrial exposure | Controlled intermediary architecture |

These are preliminary qualitative risks. Formal likelihood, impact and risk ratings will be addressed in the dedicated Risk Assessment section.

## 13. Monitoring and Incident Response Considerations

Remote access events should be monitored to identify suspicious or unauthorised activities.

### Relevant Monitoring Events

- Repeated failed authentication attempts.
- Login activity outside approved access conditions.
- Unauthorised account usage.
- Unexpected privileged access.
- Unusual jump server activity.
- Unexpected file transfers.
- Attempts to access restricted OT destinations.
- Unapproved engineering configuration changes.
- Remote access activity after approval has expired.

### Investigation Considerations

When suspicious activity is identified:

1. Preserve relevant authentication and session logs.
2. Identify the affected account and destination systems.
3. Validate whether the activity was authorised.
4. Assess potential impact on connected OT systems.
5. Coordinate with operational stakeholders.
6. Contain the incident using approved procedures.
7. Preserve evidence and document findings.
8. Review access permissions and security controls.

Containment decisions must account for industrial availability and process safety.

## 14. Security Validation Requirements

The conceptual design will be evaluated through safe, isolated lab demonstrations where technically appropriate.

Potential validation activities include:

- Reviewing authentication and access logs.
- Demonstrating named user access.
- Testing restricted access to simulated destinations.
- Analysing relevant network boundary events.
- Reviewing jump server security settings.
- Demonstrating detection of failed authentication attempts.
- Documenting approved and rejected access scenarios.

No testing will be conducted against real production systems or industrial equipment.

## 15. Assumptions and Limitations

- SteelWorks Manufacturing Ltd. is a fictional organisation.
- All remote access pathways are conceptual.
- No actual remote access infrastructure is deployed for a real industrial organisation.
- Specific VPN, firewall, PAM or gateway configurations are not defined here.
- MFA and session recording capabilities depend on the selected technology.
- Industrial device limitations may restrict available security controls.
- Remote access must be evaluated against operational requirements and safety constraints.
- No formal compliance or security assurance is claimed.

## 16. Standards and References

1. NIST SP 800-82 Rev. 3 – Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
2. ISA/IEC 62443 Series – Industrial Automation and Control Systems Security: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
3. NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
4. ISO/IEC 27001:2022: https://www.iso.org/standard/27001

## 17. Conclusion

Remote access is an important operational requirement, but it introduces security risks when access pathways are not properly controlled.

By introducing strong authentication, least-privilege permissions, controlled jump server access, OT Security Gateway protection, session monitoring and formal approval procedures, the organisation can reduce the exposure associated with remote administration and third-party connectivity.

The defined security boundaries and access requirements will support the subsequent asset inventory, risk assessment, security lab and incident response activities.

---

**Document Owner:** Durvank Shashank Mhatre  
**Project:** Industrial Cybersecurity for Steel Manufacturing  
**Organisation:** SteelWorks Manufacturing Ltd. (Fictional)

**Document History**

| Version | Description |
|---|---|
| 1.0 | Initial remote access and security boundaries documentation |
