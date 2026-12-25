# Product scope

## Product boundary

ArcEnergyWeave is intended to support energy-optimization decisions specific to electric arc furnace steelmaking. The product concept uses process, material, power, and production context to evaluate operating scenarios and address energy intensity.

The intended boundary is software decision support for EAF operations. It is not furnace hardware, autonomous furnace control, or generic industrial energy monitoring.

## Context categories in the product concept

| Context category | Intended purpose | Documentation status |
|---|---|---|
| Process | Describe relevant EAF process and operating conditions. | Part of the stated product concept; signals and definitions remain open. |
| Material | Provide material-related context for interpreting operating scenarios. | Part of the stated product concept; attributes and scope remain open. |
| Power | Include electrical and energy-related context for scenario evaluation. | Part of the stated product concept; measurements and aggregation remain open. |
| Production | Connect energy-related context with production conditions and outcomes. | Part of the stated product concept; measures and relationships remain open. |

## Intended capability areas

The concept points toward these areas:

- EAF-specific energy and process context interpretation;
- evaluation and comparison of operating scenarios;
- consideration of energy-intensity trade-offs in steelmaking context; and
- evidence-supported decision support for operational users.

These are intended capability areas, not claims that the repository already contains data integrations, optimization software, recommendations, or furnace-control functionality.

## Product-level expectations

The concept suggests that future scenario comparisons should be:

- grounded in process, material, power, and production context actually available;
- clear about assumptions and data limitations;
- understandable in the context of EAF operations;
- explicit about missing, stale, or uncertain inputs; and
- presented as decision support for responsible users.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Non-goals and boundaries

- **Not furnace hardware.** No furnace equipment or physical process component is part of the documented software concept.
- **Not autonomous control.** No authority to change setpoints or control furnace equipment is established.
- **Not generic energy monitoring.** The product focus is EAF-specific energy and process optimization.
- **Not a measured savings claim.** No energy reduction, productivity improvement, or economic result is demonstrated.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or measured performance.

## Scope still to be resolved

- initial user roles and supported plant contexts;
- EAF operating scenarios to consider;
- definitions and normalization of energy intensity;
- process, material, power, and production data requirements;
- constraints and trade-offs relevant to scenario evaluation;
- handling of missing, stale, or inconsistent operational data;
- human review and responsibility for operational decisions;
- data rights, security, access, and retention; and
- measurable evidence of usefulness and operational impact.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe process-control systems, sensors, models, optimization algorithms, databases, APIs, integrations, programming languages, or deployment topology.
