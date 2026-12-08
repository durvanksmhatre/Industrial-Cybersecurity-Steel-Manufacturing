# Wazuh Detection Rules and Engineering

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | Wazuh Detection Rules and Engineering |
| Document ID | DET-DOC-04 |
| Author | Durvank Shashank Mhatre |
| Technology | Wazuh SIEM |
| Environment | Isolated Virtual Security Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document defines the proposed Wazuh detection rule engineering approach for the Industrial Cybersecurity for Steel Manufacturing project.

It describes how custom Wazuh rules can identify selected security events across enterprise IT endpoints and supporting infrastructure.

The document includes:

- Wazuh rule architecture.
- Custom rule development requirements.
- Rule identification and severity classification.
- Example XML detection rules.
- Mapping to the project's detection use cases.
- Rule testing and validation.
- False-positive management.
- Evidence collection and maintenance.

The rules are intended for controlled laboratory use and must be reviewed against the actual event fields and installed Wazuh ruleset before deployment.

## 3. Wazuh Detection Architecture

Wazuh provides endpoint security monitoring through its agent-based architecture and centralised analysis capabilities.

The proposed detection workflow is:

**Endpoint → Wazuh Agent → Wazuh Server → Rule Evaluation → Alert Generation → Wazuh Dashboard → Analyst Investigation**

### 3.1 Wazuh Agent

The Wazuh agent collects supported security telemetry from monitored endpoints.

Examples include:

- Authentication events.
- Operating system security logs.
- File integrity events.
- Security configuration information.
- Other configured system logs.

### 3.2 Wazuh Server

The Wazuh server receives and analyses collected events.

It evaluates events against the configured ruleset and generates alerts when detection conditions are satisfied.

### 3.3 Wazuh Ruleset

Wazuh rules determine how collected events are interpreted.

Rules can identify:

- Authentication failures.
- Suspicious account activity.
- File modifications.
- Security configuration changes.
- Other events supported by the available telemetry.

### 3.4 Wazuh Dashboard

The dashboard supports alert review and investigation.

Analysts can examine available event information, including:

- Rule ID.
- Alert level.
- Event timestamp.
- Affected endpoint.
- Event description.
- Relevant event fields.

## 4. Custom Rule Development

Wazuh custom rules are written in XML.

Custom rules should be maintained separately from the default Wazuh ruleset.

The commonly used local custom rule file is:

```text
/var/ossec/etc/rules/local_rules.xml
```

The custom rules directory and configuration should be checked against the installed Wazuh version.

### 4.1 Basic Rule Structure

Example:

```xml
<group name="industrial_security,">
  <rule id="100100" level="8">
    <description>Example industrial security detection</description>
    <group>industrial_security,</group>
  </rule>
</group>
```

### 4.2 Important Rule Elements

| Element | Purpose |
|---|---|
| `group` | Organises related rules |
| `rule` | Defines an individual detection rule |
| `id` | Identifies the rule |
| `level` | Defines the alert severity |
| `if_sid` | Matches an event associated with a previous rule |
| `if_group` | Matches an event belonging to a rule group |
| `field` | Matches a decoded event field |
| `match` | Matches text within event content |
| `description` | Describes the detection |
| `frequency` | Defines an occurrence threshold for frequency-based rules |
| `timeframe` | Defines the time window for frequency-based rules |

Not every rule requires all these elements.

Rule conditions must be selected according to the actual event structure.

## 5. Rule Identification and Severity

Custom rules will use the following proposed ID range.

| Rule ID Range | Purpose |
|---|---|
| 100100–100199 | Authentication monitoring |
| 100200–100299 | Privileged account monitoring |
| 100300–100399 | Account management |
| 100400–100499 | File integrity monitoring |
| 100500–100599 | Endpoint security |
| 100600–100699 | Monitoring availability |

These identifiers are reserved for this project's custom rules. Verify that they do not conflict with existing local rules.

### Proposed Severity Mapping

| Wazuh Level | Project Interpretation |
|---|---|
| 0–3 | Informational or low significance |
| 4–7 | Low to moderate significance |
| 8–11 | Significant security event |
| 12–14 | High-priority security event |
| 15 | Critical security event |

Wazuh's alert levels are not identical to the project's P1–P4 operational priorities or the risk classifications in Folder 04.

## 6. Custom Detection Rules

The following examples illustrate how selected detection scenarios can be implemented.

They are proposed rule examples, not evidence of an existing deployment.

Before using a rule, inspect the actual event in Wazuh and confirm that its decoded field names and matching conditions are correct.

### WAZUH-DET-01: Windows Failed Authentication

**Related Detection:** DET-01

**Related Risk:** R-01

**Objective:** Identify Windows authentication failures.

**Relevant Event:** Windows Security Event ID 4625.

**Example Rule:**

```xml
<group name="industrial_security,authentication,">

  <rule id="100100" level="8">
    <field name="win.system.eventID">^4625$</field>
    <description>
      Industrial Lab: Windows failed authentication attempt
    </description>
    <group>authentication_failed,windows,</group>
  </rule>

</group>
```

**Detection Logic:**

The rule identifies an event containing the Windows Security Event ID 4625 field.

This event represents a failed logon attempt.

**Investigation Requirements:**

- Identify the affected endpoint.
- Review the account involved.
- Examine available source information.
- Review the authentication timestamp.
- Determine whether the attempt was expected.

**Validation:**

Generate a controlled unsuccessful authentication attempt on an authorised Windows laboratory endpoint and confirm that Wazuh collects the event and evaluates the custom rule.

**Important:** Confirm that the Windows event is collected and that the actual decoded field name matches the rule. The example is not a complete repeated-failure or brute-force detection.

### WAZUH-DET-02: Linux SSH Authentication Failure

**Related Detection:** DET-01

**Related Risk:** R-01

**Objective:** Identify failed SSH authentication events on a monitored Linux endpoint.

**Example Rule:**

```xml
<group name="industrial_security,authentication,">

  <rule id="100101" level="8">
    <if_group>authentication_failed</if_group>
    <match>sshd</match>
    <description>
      Industrial Lab: SSH authentication failure observed
    </description>
    <group>linux,authentication_failed,</group>
  </rule>

</group>
```

**Detection Logic:**

The example looks for events classified within the `authentication_failed` group and containing the text `sshd`.

The exact parent rule groups and event decoding must be checked against the installed Wazuh ruleset.

**Investigation Requirements:**

- Identify the Linux endpoint.
- Review the affected account.
- Examine source IP information where available.
- Review related authentication activity.
- Determine whether the activity is legitimate.

**Validation:**

Generate an authorised unsuccessful SSH login attempt in the isolated laboratory.

Verify the resulting event and rule evaluation.

### WAZUH-DET-03: File Integrity Modification

**Related Detection:** DET-04

**Related Risk:** R-02, R-14

**Objective:** Identify modifications to monitored files.

**Example Rule:**

```xml
<group name="industrial_security,file_integrity,">

  <rule id="100400" level="8">
    <if_group>syscheck</if_group>
    <field name="syscheck.event">^modified$</field>
    <description>
      Industrial Lab: Monitored file modification detected
    </description>
    <group>file_integrity,</group>
  </rule>

</group>
```

**Detection Logic:**

The rule identifies a Wazuh File Integrity Monitoring event indicating a file modification.

**Investigation Requirements:**

- Identify the affected file.
- Review the endpoint.
- Examine available file metadata.
- Check whether the modification was authorised.
- Review associated system activity where available.

**Validation:**

Modify a designated test file within a configured FIM directory.

Confirm that Wazuh generates the expected event and evaluates the custom rule.

**Important:** FIM must be configured to monitor the test directory. The exact event field must be verified against an actual Wazuh alert.

### WAZUH-DET-04: Security Monitoring Agent Disconnection

**Related Detection:** DET-11

**Related Risk:** R-10

**Objective:** Identify loss of endpoint monitoring connectivity.

**Detection Approach:**

Monitor Wazuh agent health and connection status.

Relevant information may include:

- Agent connection state.
- Last activity information.
- Agent service status.
- Server-side monitoring records.

**Implementation Considerations:**

Wazuh provides agent management and monitoring functionality. The project should verify the available agent status information and alerting mechanisms in the installed version.

Do not assume that a simple endpoint event rule will reliably detect every agent disconnection.

**Validation:**

Perform a controlled availability check on an authorised laboratory agent and verify how the Wazuh server reports its connection state.

**Evidence:**

- Agent status.
- Relevant server records.
- Monitoring investigation notes.

## 7. Detection Rule Development Register

| Rule Reference | Detection Scenario | Related Use Case | Proposed Rule ID |
|---|---|---|---|
| WAZUH-DET-01 | Windows Failed Authentication | DET-01 | 100100 |
| WAZUH-DET-02 | Linux SSH Authentication Failure | DET-01 | 100101 |
| WAZUH-DET-03 | File Integrity Modification | DET-04 | 100400 |
| WAZUH-DET-04 | Monitoring Agent Disconnection | DET-11 | Implementation-dependent |

Additional rules may be developed for:

- Privileged account activity.
- Account creation.
- Endpoint security events.
- Unexpected service changes.
- Security configuration changes.

## 8. Rule Testing and Validation

Every custom rule must be tested before being considered validated.

### 8.1 Configuration Validation

Review the XML structure and confirm that the rule IDs are unique.

Use the Wazuh ruleset testing utility:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

Review the command output for configuration errors.

### 8.2 Event Testing

Use the Wazuh log testing utility:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Enter an appropriate representative event and examine:

- Decoder information.
- Extracted fields.
- Matched rules.
- Generated alert level.

The test event must reflect the actual event structure expected by the rule.

### 8.3 Functional Validation

Where practical:

1. Perform an authorised laboratory activity.
2. Confirm that the endpoint generates the expected event.
3. Confirm that the Wazuh agent collects it.
4. Review the event at the Wazuh server.
5. Confirm the intended custom rule is matched.
6. Save the result as evidence.

A successful `wazuh-logtest` result alone does not prove that an end-to-end endpoint monitoring workflow works.

## 9. False Positive Management

Detection rules may match legitimate activities.

Potential causes include:

- Users entering incorrect passwords.
- Approved administrative actions.
- Routine file modifications.
- Software updates.
- System maintenance.
- Automated service activity.

Recommended practices:

1. Review the original event.
2. Identify the affected endpoint and user.
3. Examine available event context.
4. Compare activity against approved operations.
5. Document the investigation result.
6. Adjust rule conditions only when justified.
7. Retest any modified rule.

Rule tuning must not suppress meaningful security events simply to reduce alert volume.

## 10. Rule Maintenance

Custom rules should be reviewed when:

- The Wazuh version changes.
- Endpoint operating systems change.
- Log collection settings change.
- Event decoding changes.
- New assets are introduced.
- Detection use cases are updated.
- False positives are identified.
- New monitoring requirements are established.

Maintain a record of every significant rule modification.

## 11. Detection Rule Status

| Status | Description |
|---|---|
| Proposed | Rule documented but not configured |
| In Development | Rule being developed |
| Configured | Rule added to the Wazuh environment |
| Tested | Rule tested using representative events |
| Validated | End-to-end testing completed with supporting evidence |
| Retired | Rule no longer required |

The examples in this document should initially be treated as Proposed.

## 12. Evidence Management

Maintain evidence for each completed rule.

Suggested structure:

```text
06-Threat-Detection/
└── evidence/
    └── wazuh/
        ├── WAZUH-DET-01/
        │   ├── rule-configuration.xml
        │   ├── logtest-output.txt
        │   └── validation-screenshot.png
        ├── WAZUH-DET-02/
        │   ├── rule-configuration.xml
        │   ├── logtest-output.txt
        │   └── validation-screenshot.png
        ├── WAZUH-DET-03/
        │   ├── rule-configuration.xml
        │   ├── logtest-output.txt
        │   └── validation-screenshot.png
        └── WAZUH-DET-04/
            └── agent-status.png
```

Only add genuine evidence after completing the corresponding activity.

Do not publish credentials, private keys, sensitive user information or unredacted security logs.

## 13. Relationship with Other Project Sections

| Project Section | Relationship |
|---|---|
| 03 - Asset Inventory | Identifies monitored assets |
| 04 - Risk Assessment | Provides threat and risk references |
| 05 - Security Lab | Provides the Wazuh testing environment |
| 06 - Threat Detection | Defines detection scenarios and rules |
| 07 - Incident Response | Defines response to confirmed security incidents |
| 08 - ISO 27001 / IEC 62443 | Provides governance and control references |

## 14. Limitations

- The examples are proposed custom rules.
- Actual event fields must be verified against the deployed environment.
- Default Wazuh rules and groups may vary by version.
- Rule testing does not establish complete production detection coverage.
- Wazuh endpoint monitoring does not automatically provide visibility into all OT network communications.
- PLC and SCADA monitoring depends on available telemetry and supported integrations.
- All activities must remain within the isolated laboratory.

## 15. Conclusion

This document establishes the Wazuh detection engineering approach for the Industrial Cybersecurity for Steel Manufacturing project.

It demonstrates how custom XML rules can support authentication monitoring, file integrity detection and monitoring availability assessment.

The documented rules provide a foundation for practical SIEM engineering, alert investigation and detection validation.

Only rules that have been configured, tested and supported by genuine evidence should be presented as operational.

---

## 16. References

1. Wazuh Documentation — https://documentation.wazuh.com/
2. Wazuh Rules Syntax — https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/index.html
3. Wazuh Ruleset Testing — https://documentation.wazuh.com/current/user-manual/ruleset/testing.html
4. Wazuh Local Rules — https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html
5. NIST SP 800-82 Rev. 3 — https://csrc.nist.gov/pubs/sp/800/82/r3/final

---

## 17. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
