
# Autonomous Mission Supervisor

## What is Autonomous Mission Supervisor?

Autonomous Mission Supervisor (AMS) is a software solution that receives telemetry from a generic autonomous system and evaluates its operational state.

Based on predefined decision logic, it determines whether the mission can safely continue or whether corrective actions should be recommended or triggered.

AMS acts as the mission decision engine. It does not control the autonomous platform directly but provides safety-oriented decisions that can be consumed by higher-level autonomous software.

---

## Why does this project exist?

This project is a proof of concept created to demonstrate professional software engineering, systems engineering, and software verification practices used in the development of autonomous systems such as drones and robotic platforms.

The primary objective is not to build a drone, but to demonstrate how software for safety-critical autonomous systems should be designed, documented, implemented, and verified.

---

## What problem does it solve?

A generic autonomous platform continuously provides telemetry such as:

- GPS
- Battery
- IMU
- Altitude
- Radio Link
- Mission State
- Wind
- Obstacle Detection

AMS evaluates this information to determine whether the system remains in a safe operational state while successfully executing its mission.

If one or more conditions jeopardise the safety of the platform or compromise mission success, AMS recommends the most appropriate mitigation strategy in order to minimise the risk of losing the vehicle, its payload, or the mission objective.

### Example

**Input**

```
Battery = 11%

GPS = Lost

Radio = Good

Mission = Survey
```

**Output**

```
ABORT MISSION

Reason:
- Battery Critical
- GPS Lost

Priority:
Return To Home impossible

Recommended Action:
Emergency Landing
```

---

## Project Goals

### Goal 1

Follow recognised software engineering standards and best practices, including:

- PEP 8
- SOLID principles
- Clear naming conventions
- Structured logging
- Consistent exception handling
- Relevant software engineering standards where applicable

### Goal 2

Design a modular architecture that can be extended and maintained as the project evolves.

### Goal 3

Maintain complete traceability between:

- Requirements
- Architecture
- Source Code
- Tests
- Documentation
- Releases

### Goal 4

Develop software that is:

- Testable
- Easy to debug
- Resilient
- Fault tolerant where appropriate
- Safe
- Secure against misuse and interference

### Goal 5

Provide a solution that can be easily integrated into larger autonomous systems.

---

## Project Scope

AMS is responsible for:

- Receiving telemetry from an autonomous platform
- Evaluating the current operational state
- Applying mission and safety decision logic
- Producing recommendations or decisions for the higher-level autonomous software

---

## Out of Scope

AMS does **not**:

- Control the autonomous vehicle directly
- Interface with hardware
- Perform flight control
- Implement navigation algorithms
- Replace the autonomous platform's onboard software

---

## Current Project Status

Project initialisation.

The documentation phase is currently in progress.

---

## Repository Structure

Project documentation and source code are organised into dedicated directories in order to maintain clear separation between requirements, architecture, implementation, verification, and supporting artefacts.

---

## Roadmap

- Define project vision
- Define system requirements
- Design the system architecture
- Implement the mission decision engine
- Develop automated tests
- Validate the complete system
- Release version 1.0