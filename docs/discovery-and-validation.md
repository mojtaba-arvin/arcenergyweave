# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ArcEnergyWeave product concept. It is not an approved execution plan, engineering specification, architecture, process-control policy, or release gate.

## Users and operating context

- Who is the primary user and buyer for EAF energy-optimization decision support?
- Which plant and furnace contexts should be considered first?
- Which operational decisions are most important to intended users?
- Who interprets scenario comparisons, and who is accountable for operating decisions?
- What decision cadence and time horizon are useful for the selected use cases?

## Process, material, power, and production context

- Which process-related information is necessary to describe a useful operating scenario?
- Which material attributes are relevant to energy-intensity analysis?
- Which power and energy measurements are available and permitted for use?
- Which production measures are needed to interpret energy use in context?
- How should timestamps, units, aggregation periods, and changing operating conditions be handled?
- What should happen when context is missing, stale, inconsistent, or uncertain?

## Energy-intensity and scenario evaluation

- How should energy intensity be defined for the intended EAF scenarios?
- Which normalization factors or production context are necessary for meaningful comparisons?
- What operating constraints should be considered?
- Which energy-related and production-related trade-offs matter to users?
- What evidence would show that scenario comparisons are understandable and useful?
- How can any claimed energy or production impact be measured against an appropriate baseline?

## Decision responsibility and control boundary

- Which outputs are informational, and which might be interpreted as an operational recommendation?
- Who reviews and approves any operational decision?
- How should the product avoid implying authority to control furnace equipment or change setpoints?
- What audit information is needed for consequential operational decisions?
- What plant-specific safety, process, or regulatory requirements may apply?

## Data rights, security, and trust

- Who owns each process, material, power, and production data source?
- What rights and contractual permissions exist to use the information?
- Which operational data is sensitive or commercially confidential?
- What access controls, retention, deletion, and audit expectations apply?
- How should plant, tenant, or customer boundaries be protected?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, the described product context should support the intended EAF scenario evaluation and record relevant assumptions.
2. Outputs should be traceable to input sources and to the applicable versions of data definitions or evaluation rules, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated operational conclusions.
4. Access boundaries should protect plant and customer information, and sensitive actions should be auditable where relevant.
5. Human responsibility for operational decisions should remain explicit; the documented concept does not grant furnace-control authority.
6. Any energy-intensity or production-impact claim should be evaluated against a defined baseline and representative operating context before publication.

## Evidence required before claims are made

Do not claim energy savings, reduced energy intensity, productivity gains, improved yield, operational safety, or production readiness without evidence appropriate to the exact plant context, process, baseline, and measurement period.

Useful evidence may eventually include representative operating scenarios, data-quality cases, normalized energy measures, comparison assumptions, repeatable evaluation procedures, security checks, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, process-data provider, sensor, control interface, data model, energy-intensity formula, optimization objective, algorithm, model, database, API, integration pattern, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, available operational data rights, the EAF decision-support boundary, and measurable requirements rather than being inferred from this discovery note.
