# Functional architecture

[← Case overview](../README.md)

## Journey and responsibilities

![Functional flow](../diagrams/functional-flow.svg)

| Screen | Responsibility | Output |
|---|---|---|
| 01 Opportunity Context | Identify the opportunity and operational environment | Context |
| 02 Current Supervision | Capture frequency, distance and time | Reported and derived baseline |
| 03 Visit Analysis | Classify visits and reconcile counts | Potentially addressable activity |
| 04 Connectivity & Economics | Record constraints and optional costs | Context and evidence metadata |
| 05 Value Assessment | Consolidate estimates and validation priorities | Draft or Finalized presentation |
| 06 Commercial Decision | Record human recommendation, reason and note | Separate commercial decision |

## Lifecycle and interaction

![Assessment lifecycle](../diagrams/assessment-lifecycle.svg)

Draft and Finalized are logical Assessment states. Confirmation and blocked-validation modals are interaction steps, not new logical states. Cancellation retains Draft. When a travel cost is provided without assigned evidence status, finalization is blocked and Draft is retained. To Validate permits confirmation with applicable warnings, subject to other constraints.

The target contract preserves finalized inputs, evidence and outputs. Significant new evidence requires a new Assessment under the same Opportunity. The prototype demonstrates read-only presentation, not transactional immutability or persistence.

Commercial Decision is optional and separate. Save Decision requires a recommendation and a primary reason; Other requires a non-empty note. Recording a decision must not modify the finalized Assessment or automatically change a CRM stage.

See [blocking evidence](../evidence/screenshots/IMG-05_Finalization_Blocked.png), [confirmation](../evidence/screenshots/IMG-06C_Finalization_Confirmation.png) and [finalized assessment](../evidence/screenshots/IMG-07A_Value_Assessment_Finalized.png).

---
Source basis: Master Dossier V1.3 §§10, 14, 22; Design Rationale V0.7; Data Dictionary V4. Curated derivative of the accepted Post-CR-001 configuration.
