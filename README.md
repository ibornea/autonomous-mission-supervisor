# Autonomous Mission Supervisor

## What is Autonomous Mission Supervisor?

Autonomous Mission Supervisor (AMS) is a platform-independent mission supervision component for autonomous systems.

AMS continuously monitors operational telemetry, evaluates the current operational state using deterministic engineering rules, and produces explainable operational assessments together with recommended mitigation actions.

AMS does **not** control the autonomous platform. Instead, it provides an additional layer of mission supervision that can be consumed by a Mission Control System or presented to a human operator.

---

## Why does this project exist?

This project is a proof of concept created to demonstrate professional software engineering and systems engineering practices used in the development of safety-oriented autonomous systems.

The primary objective is not to build a drone or an autopilot, but to demonstrate how a reusable mission supervision component should be specified, designed, implemented, verified and documented.

---

## What problem does it solve?

Autonomous platforms continuously generate telemetry describing their operational state.

Examples include:

- Battery
- GPS
- IMU
- Radio Link
- Altitude
- Wind
- Obstacle Detection
- Mission State

AMS evaluates this information and determines whether current operational conditions may jeopardise mission execution.

Rather than directly controlling the vehicle, AMS produces operational assessments explaining:

- the detected conditions;
- their operational impact;
- the reasons behind the assessment;
- recommended mitigation actions.

The final operational decision always remains the responsibility of the integrating Mission Control System or the human operator.

---

## Example

### Input

```text
Battery = 11%

GPS = Lost

Radio Link = Good

Mission State = In Progress
```

### AMS Assessment

```text
Assessment:
Mission Execution at Risk

Detected Conditions:
- Battery Critical
- GPS Lost

Operational Impact:
Reliable mission continuation can no longer be guaranteed.

Recommended Actions:
- Evaluate mission continuation
- Consider Emergency Landing
```

---

## Project Goals

The project aims to demonstrate:

- Professional systems engineering practices.
- Modular software architecture.
- Deterministic and explainable operational assessments.
- Complete traceability between requirements, architecture, implementation and verification.
- Comprehensive automated testing.
- High maintainability and extensibility.
- Platform-independent design.

---

## System Responsibilities

AMS is responsible for:

- Receiving operational telemetry.
- Monitoring platform health.
- Evaluating operational conditions.
- Identifying situations that may compromise mission execution.
- Producing operational assessments.
- Providing recommended mitigation actions.

AMS is **not** responsible for:

- Flight control.
- Navigation.
- Mission planning.
- Tactical decision making.
- Executing vehicle commands.
- Hardware control.
- Sensor management.

---

## Integration

AMS is designed as an independent software component.

The initial implementation uses a deterministic telemetry simulator to demonstrate the complete engineering workflow without requiring a real autonomous platform.

The architecture is intentionally platform-independent and is designed so that platform-specific adapters can be introduced in future versions without modifying the internal assessment logic.

---

## Repository Goals

This repository demonstrates not only software implementation but also the complete engineering process behind the development of a mission supervision component, including:

- Vision
- Requirements
- System Architecture
- Risk Analysis
- Verification Strategy
- Automated Testing
- Documentation
- Release Management

---

## Current Status

Project initialisation.

The project is currently in the engineering and documentation phase.

---

## Roadmap

- Define product vision
- Define system requirements
- Design the software architecture
- Implement the assessment engine
- Develop automated tests
- Verify system behaviour
- Release version 1.0