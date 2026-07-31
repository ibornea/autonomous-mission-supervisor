# Vision

## Purpose

Autonomous Mission Supervisor (AMS) is a mission supervision component designed to continuously evaluate the operational state of autonomous platforms and provide deterministic operational assessments based on available telemetry.

The project focuses on building a reusable and maintainable software component rather than demonstrating a complete autonomous platform.

---

## Problem Statement

Modern autonomous systems continuously generate large volumes of telemetry describing their operational state.


The objective of AMS is not to replace existing autonomous software, but to complement it by providing an additional layer of mission supervision, continuously evaluating the available operational data, identifying conditions that may jeopardise mission execution and providing clear, deterministic and explainable operational assessments.


---

## Product Vision

Autonomous Mission Supervisor is a platform-independent mission supervision component that continuously evaluates the operational state of an autonomous platform using available telemetry.

AMS identifies conditions that may compromise mission execution and produces deterministic operational assessments together with explainable recommendations.

AMS intentionally remains independent from vehicle control and does not execute actions on behalf of the autonomous platform.

Its purpose is to provide reliable operational awareness that can be consumed by higher-level autonomous software or presented to a human operator.

---

## Guiding Principles

The design and implementation of AMS are guided by the following principles:

- Platform independence.
- Separation of responsibilities.
- Deterministic behaviour.
- Explainable assessments.
- Safety by design.
- Modularity and extensibility.
- Traceability between requirements, architecture, implementation and verification.
- Testability.
- Maintainability.
- Non-intrusive supervision.

Every architectural and implementation decision should support these principles.

---

## System Scope

AMS is responsible for:

- Receiving operational telemetry from an autonomous platform.
- Monitoring the operational state of the platform.
- Evaluating telemetry using deterministic engineering rules.
- Identifying operational conditions that may jeopardise mission execution.
- Producing operational assessments.
- Explaining the reasons behind each assessment.
- Providing recommendations for possible mitigation actions.

AMS is not responsible for:

- Flight control.
- Navigation.
- Vehicle stabilisation.
- Mission planning.
- Tactical decision making.
- Executing vehicle commands.
- Hardware integration.
- Sensor management.

---

## Integration Philosophy

AMS is designed as an independent software component that integrates with existing autonomous systems through well-defined interfaces.

The component is intentionally platform-agnostic and can be adapted to different autonomous platforms without changing its internal assessment logic.

The initial implementation uses a deterministic telemetry simulator in order to demonstrate the complete engineering process without depending on specific hardware or flight control software.

Future integrations may use platform-specific adapters while preserving the same internal assessment logic.

---

## Operational Philosophy

AMS is mission-agnostic.

It does not interpret the tactical objective of a mission and does not determine whether the mission itself should continue or terminate.

Instead, AMS evaluates the operational state of the autonomous platform based exclusively on the telemetry available to it.

Whenever operational conditions indicate an increased risk to mission execution, AMS produces an assessment describing:

- the detected conditions;
- the operational impact;
- the reasons supporting the assessment;
- recommended mitigation actions.

The final operational decision always belongs to the integrating Mission Control System or to the human operator, who may possess additional operational context unavailable to AMS.

---

## Safety Philosophy

AMS is designed to improve operational awareness without introducing additional operational risk.

The component never directly controls the autonomous platform and never interferes with vehicle control, navigation or safety mechanisms.

If AMS becomes unavailable or is removed from the system, the autonomous platform must remain capable of operating according to its own control software.

---

## Telemetry Model

AMS consumes a limited set of high-level operational telemetry values sufficient to evaluate the operational state of the autonomous platform.

The project intentionally avoids modelling complete hardware diagnostics or platform-specific telemetry structures.

Telemetry is presented to AMS as a normalised operational model, allowing AMS to remain independent of communication protocols, autopilot implementations and hardware platforms.

The exact telemetry model is defined during the requirements and architecture phases.

---

## Long-Term Vision

Although the initial implementation focuses on a simulated environment, the architecture is intended to support future integration with real autonomous platforms through dedicated adapters.

The long-term objective is to demonstrate an engineering approach that can be applied consistently across different autonomous domains while keeping the mission supervision logic independent from the underlying platform.

---

## Success Criteria

The project will be considered successful if it demonstrates:

- Professional systems engineering practices.
- Clean and modular software architecture.
- Complete traceability between requirements, implementation and verification.
- Deterministic and explainable operational assessments.
- Comprehensive test and validation strategy.
- High maintainability and extensibility.
- Independence from specific autonomous platforms.

---

## Out of Scope

The following capabilities are intentionally outside the scope of AMS:

- Autonomous flight control.
- Vehicle navigation.
- Computer vision.
- Swarm coordination.
- Artificial intelligence decision making.
- Mission planning.
- Hardware drivers.
- Low-level sensor processing.
- Platform-specific autopilot implementation.

These capabilities may exist in the surrounding autonomous system but are not responsibilities of AMS.