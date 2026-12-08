# OpenPLC Laboratory Environment

## 1. Document Information

| Field | Details |
|---|---|
| Project | Industrial Cybersecurity for Steel Manufacturing |
| Organisation | SteelWorks Manufacturing Ltd. |
| Document | OpenPLC Laboratory Environment |
| Document ID | LAB-DOC-08 |
| Author | Durvank Shashank Mhatre |
| Platform | VMware Workstation Pro |
| Industrial Simulator | OpenPLC |
| Environment | Isolated Virtual OT Laboratory |
| Status | Proposed |
| Classification | Educational / Portfolio Documentation |

---

## 2. Purpose

This document describes the proposed OpenPLC simulation environment developed for the Industrial Cybersecurity Security Lab.

OpenPLC is used to explore programmable logic controller concepts and demonstrate selected industrial automation activities within a controlled virtual environment.

The objective is to understand the relationship between industrial controllers, supervisory systems, control logic and manufacturing processes.

The simulation also provides an opportunity to explore cybersecurity considerations associated with industrial control systems.

This environment is strictly educational and is not connected to real industrial equipment or production infrastructure.

## 3. OpenPLC Overview

OpenPLC is an open-source programmable logic controller platform designed for industrial automation education, development and experimentation.

It supports IEC 61131-3 programming concepts and provides an environment for working with simulated PLC logic.

Within this project, OpenPLC represents a simplified industrial controller.

Its purpose is to demonstrate:

- PLC architecture concepts.
- Industrial control logic.
- Digital input and output behaviour.
- Simulated process control.
- Industrial automation workflows.
- OT cybersecurity considerations.

OpenPLC is a simulation tool in this project, not a production-grade representation of an actual steel manufacturing PLC installation.

## 4. Laboratory Objectives

The primary objectives are:

1. Establish an isolated OpenPLC simulation environment.
2. Understand the role of PLCs in industrial automation.
3. Explore basic IEC 61131-3 programming concepts.
4. Simulate selected industrial process conditions.
5. Understand the relationship between controllers and process inputs and outputs.
6. Explore potential cybersecurity risks affecting industrial controllers.
7. Document the security boundaries of the simulated OT environment.
8. Identify opportunities for monitoring and incident detection.
9. Preserve evidence of successful simulation activities.
10. Demonstrate awareness of industrial safety and availability requirements.

## 5. Simulated Industrial Environment

The fictional SteelWorks Manufacturing Ltd. environment represents a simplified integrated steel manufacturing facility.

The simulation focuses on representative process stages rather than attempting to reproduce an entire industrial plant.

### 5.1 Manufacturing Process Model

```text
Raw Material Handling
          |
          v
     Iron Making
          |
          v
     Steel Making
          |
          v
 Continuous Casting
          |
          v
 Rolling and Finishing
          |
          v
    Quality Control
          |
          v
 Warehouse and Dispatch
```

The manufacturing workflow is conceptual and does not represent a verified production process or the actual process design of any particular steel manufacturer.

## 6. Proposed OT Laboratory Architecture

The OpenPLC environment represents the basic control layer of the simulated OT network.

### 6.1 Conceptual Architecture

```text
       SIMULATED OT ENVIRONMENT

        Supervisory Layer
               |
               v
        Simulated HMI
               |
               v
          OpenPLC
        Controller
               |
        +------+------+
        |             |
        v             v
   Simulated      Simulated
    Sensors        Actuators
        |             |
        +------+------+
               |
               v
      Simulated Process
```

The diagram represents conceptual relationships. The actual OpenPLC configuration may differ depending on the selected runtime and simulation approach.

## 7. OpenPLC Components

| Component | Purpose |
|---|---|
| OpenPLC Runtime | Executes simulated PLC programs |
| PLC Program | Defines control logic |
| Digital Inputs | Represent simulated input signals |
| Digital Outputs | Represent simulated output states |
| Simulated Sensors | Provide representative process measurements |
| Simulated Actuators | Represent controlled process actions |
| Engineering Interface | Supports authorised programming and configuration |

The exact components available depend on the OpenPLC version and deployment configuration.

## 8. Simulated Process Variables

The following variables represent illustrative process conditions.

| Variable ID | Variable Name | Description | Type |
|---|---|---|---|
| PLC-01 | Material_Feed_Status | Represents material feed availability | Boolean |
| PLC-02 | Conveyor_Run_Status | Represents conveyor operating state | Boolean |
| PLC-03 | Motor_Run_Status | Represents simulated motor state | Boolean |
| PLC-04 | Temperature_Status | Represents a temperature condition | Boolean |
| PLC-05 | Emergency_Stop_Status | Represents simulated emergency-stop input state | Boolean |
| PLC-06 | Process_Alarm_Status | Represents a simulated process alarm | Boolean |
| PLC-07 | Production_Mode | Represents the selected operating mode | Boolean |
| PLC-08 | System_Healthy | Represents simulated system health | Boolean |

These are educational variables, not actual plant tags or validated industrial control parameters.

## 9. Proposed PLC Simulation Scenarios

### Scenario 1 — Normal Process Operation

**Objective:** Demonstrate a basic simulated process operating condition.

Expected observations:

- Required simulated input conditions are available.
- The controller executes the configured logic.
- Simulated output states reflect the programmed conditions.
- No unexpected process alarm is generated.

### Scenario 2 — Process Input Change

**Objective:** Understand how a controller responds to changes in simulated input signals.

Expected observations:

- An input variable changes.
- The controller evaluates the programmed logic.
- Relevant output states update according to the simulation.

### Scenario 3 — Simulated Alarm Condition

**Objective:** Explore how a process condition can generate an alarm state.

Expected observations:

- A selected simulated condition is introduced.
- The configured logic evaluates the condition.
- The process alarm variable changes as programmed.
- The event is documented.

### Scenario 4 — Emergency-Stop State Representation

**Objective:** Understand the importance of emergency-stop concepts in industrial control environments.

Expected observations:

- A simulated emergency-stop input state is represented.
- The educational control logic responds according to its design.
- The resulting state is documented.

**Safety note:** This is not a functional safety implementation. It does not validate safety instrumented systems, emergency-stop circuits or machinery safety. Never use the simulation as a substitute for certified safety equipment or engineering review.

## 10. OT Cybersecurity Considerations

The OpenPLC simulation provides a foundation for discussing common industrial cybersecurity concerns.

| Risk Area | Description | Security Consideration |
|---|---|---|
| Unauthorised Access | Unapproved access to controller interfaces | Authentication and access control |
| Configuration Manipulation | Unauthorised changes to PLC logic | Change management and authorisation |
| Network Exposure | Unnecessary controller network access | Network segmentation |
| Engineering Workstation Compromise | Compromise of systems used to manage PLCs | Endpoint security and monitoring |
| Availability Disruption | Loss of controller or communication availability | Resilience and recovery |
| Insufficient Monitoring | Limited visibility into controller activity | Appropriate OT monitoring |

These are representative risk scenarios, not findings from an actual industrial environment.

## 11. OT Network Isolation

The OpenPLC environment must remain within the isolated OT-LAB network.

Security requirements:

- Use VMware host-only networking.
- Do not bridge the OT simulation to production networks.
- Do not connect to real PLCs.
- Restrict access to the OpenPLC management interface.
- Use synthetic process data.
- Avoid unnecessary network services.
- Document configuration changes.
- Preserve laboratory configurations before significant modifications.

Any required monitoring connectivity must be deliberately designed and validated.

## 12. Monitoring and Detection Considerations

The simulated OT environment can help explore how security monitoring relates to industrial control systems.

Potential monitoring areas include:

- Controller availability.
- Unusual communication patterns.
- Unauthorised engineering access attempts.
- Unexpected configuration changes.
- Simulated process alarm states.
- Network communication visibility.

Wazuh, Suricata and Wireshark may support selected observations where the relevant telemetry or network traffic is accessible.

However:

- Wazuh agents do not automatically provide complete PLC telemetry.
- Suricata requires visibility into the relevant network traffic.
- Wireshark requires access to the relevant packet capture interface.
- Process variables are not automatically security events.

Any monitoring integration must be configured and tested separately.

## 13. Laboratory Safety Requirements

The following requirements apply:

1. Use only the simulated OpenPLC environment.
2. Never connect to production PLCs.
3. Do not deploy experimental control logic to real machinery.
4. Keep OT-LAB isolated from external networks.
5. Use synthetic process variables.
6. Do not test disruptive behaviour against real industrial equipment.
7. Document all simulation changes.
8. Protect administrative credentials.
9. Maintain backups of important simulation configurations.
10. Clearly distinguish educational simulation from production engineering.

## 14. Validation Requirements

| ID | Validation Activity | Expected Result |
|---|---|---|
| OP-01 | Verify OpenPLC installation | Runtime is available |
| OP-02 | Verify runtime operation | Runtime starts successfully |
| OP-03 | Verify PLC program loading | Intended simulation program is available |
| OP-04 | Verify simulated input variables | Input states can be observed |
| OP-05 | Verify simulated output variables | Output states reflect programmed logic |
| OP-06 | Verify process simulation | Selected scenario behaves as expected |
| OP-07 | Verify OT network isolation | No unintended external connectivity |
| OP-08 | Document simulation evidence | Screenshots and observations are preserved |

Record each activity as Pass, Fail, Not Tested or Not Applicable.

Do not claim that a test has passed until its expected result has been observed.

## 15. Evidence Collection

Recommended evidence includes:

- OpenPLC installation details.
- Runtime status.
- PLC program overview.
- Simulated input and output states.
- Process simulation screenshots.
- Relevant configuration records.
- Network isolation evidence.
- Validation results.
- Investigation notes.

Do not publish sensitive credentials or information from systems outside the authorised laboratory.

## 16. Limitations

The OpenPLC environment is a simplified educational simulation.

It does not reproduce:

- Actual steel manufacturing control systems.
- Production PLC hardware behaviour.
- Real industrial fieldbus infrastructure.
- Safety instrumented systems.
- Real-time industrial process constraints.
- Production SCADA architecture.
- Validated industrial control performance.

Simulation results must not be interpreted as proof of production system security or safety.

## 17. Conclusion

OpenPLC provides an educational environment for exploring industrial controller concepts and simulated manufacturing processes.

Within this project, it complements the enterprise IT security laboratory by introducing an OT simulation component.

The environment supports practical learning about industrial automation, controller security, network isolation and the relationship between IT/OT monitoring capabilities.

All findings must be supported by actual simulation evidence and must remain clearly distinguished from real industrial operations.

---

## 18. References

1. OpenPLC Project — https://openplcproject.com/
2. OpenPLC Documentation — https://autonomylogic.com/docs/
3. IEC 61131-3 — Programmable Controllers: Programming Languages
4. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security: https://csrc.nist.gov/pubs/sp/800/82/r3/final
5. ISA/IEC 62443 Series — https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

---

## 19. Document Review and Change History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial document | Durvank Shashank Mhatre |
