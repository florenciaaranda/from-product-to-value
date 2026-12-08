# Requirements and rules

[← Case overview](../README.md)

## Selected traceability chain

![Requirements traceability](../diagrams/requirements-traceability.svg)

| ID | Contract / relationship |
|---|---|
| BN-04 | Capture solution context, economic inputs and evidence quality |
| FR-25 | Record Validated / To Validate separately from provenance; missing optional inputs are not a third evidence status |
| VR-F12 | Provided Travel Cost/km with unassigned Evidence Status blocks Assessment Finalization and retains Draft |

VR-F12 references FR-23 (optional travel cost), FR-25 (evidence status) and FR-40 (assessment lifecycle), among other design references. This is a selected chain, not a reconstructed mapping of every check.

## Expected versus observed behaviour

| Scenario | Expected rule outcome | Guided evidence |
|---|---|---|
| S0–S3 | Missing optional cost does not independently block finalization | Accepted guided confirmation with applicable warnings |
| S4/S5 | Provided travel cost; evidence status unassigned | Blocked; retain Draft |
| S6 | Provided travel cost; To Validate | Confirmation permitted; indicative value retained |

![Blocked finalization S5](../evidence/screenshots/IMG-05_Finalization_Blocked.png)

![Allowed confirmation S6](../evidence/screenshots/IMG-06C_Finalization_Confirmation.png)

VR-F12 is specifically limited to Travel Cost/km. Extension to personnel cost is not approved. Provided travel cost marked Validated is an allowed target condition but was not separately executed as a finalization scenario.

## Evidence relevance and grouped validation actions

Under BR-05.05 and BR-05.07, the canonical relevance calculation counts each distinct To Validate visit row with a positive avoidable contribution and each provided To Validate economic input used in a value metric once. Validation actions are grouped by validation need rather than generated separately for every unresolved input.

In the synthetic S6 scenario, two relevant visit-analysis rows and one travel-cost assumption produce three relevant evidence gaps and two grouped validation actions. The reported supervision baseline has no stored Evidence Status. Missing personnel cost does not automatically create an evidence gap (BR-05.06 and BR-05.08).

The prototype demonstrates scenario-dependent results, not a generalized relevance engine. Source: Data Dictionary V4 §6, BR-05.05–08; VR-12.

## Separate Save Decision rule

VR-13 (FR-39) requires a non-empty Decision Note when Primary Decision Reason is Other at Save Decision. A recommendation and reason are also mandatory. The guided regression tested missing mandatory values, Other without note (blocked), and Other with the sample note (allowed). A standard reason permits an absent note.

## Verification qualification

The RTM defines 40 FRs and 55 original test cases. Definition, demonstration and production implementation are distinct. FR-25 and FR-40 have partial demonstration status; TC-P04-04 passed within the guided MVP. General evidence review, arbitrary input validation and durable snapshot management remain outside that evidence.

See [quality and governance](06-quality-and-governance.md) for aggregate verification accounting.

---
Source basis: RTM V10 FR-23/25/39/40, BN-04, VR-13, VR-F12, TC-P04-04; Runtime Evidence V2. Curated derivative of the accepted Post-CR-001 configuration.
