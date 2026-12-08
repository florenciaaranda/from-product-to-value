# Logical data model

[← Case overview](../README.md)

## Information contract

![Logical data model](../diagrams/logical-data-model.svg)

The target logical contract contains six entities and 46 attributes, including eight derived attributes. It is independent of the guided Figma interaction state.

| Entity | Attributes | Purpose |
|---|---:|---|
| Prospect | 2 | Identify a prospective customer |
| Opportunity | 2 | Associate a commercial opportunity with a prospect |
| Assessment | 22 | Preserve context, operational baseline, status and derived outputs |
| Visit Analysis | 8 | Describe visit reasons, frequency, addressability and evidence |
| Economic Input | 6 | Represent optional costs and their metadata |
| Commercial Decision | 6 | Record human recommendation, reason and note |

Each child references one parent. A Prospect may have zero or more Opportunities; an Opportunity may have zero or more Assessments. An Assessment may have zero or more Visit Analysis and Economic Input records, and zero or one Commercial Decision. Economic Input is unique by (Assessment ID, Input Type); Commercial Decision is unique by Assessment ID and requires a Finalized Assessment. Evidence Gap and Validation Action are not separate V1 entities.

## Selected attributes and value domains

| Attribute | Logical constraint |
|---|---|
| Assessment.Status | Draft / Finalized |
| Visit Analysis.Physical Visit Requirement | Always necessary / Possibly avoidable / Better targeted / Needs validation |
| Visit Analysis.Potentially Avoidable Visits | Applicable only for Possibly avoidable; between zero and row visit count |
| Economic Input.Input Type | Travel Cost/km / Personnel Cost/hour |
| Economic Input.Value | Non-negative when provided; NULL when absent |
| Economic Input.Provenance | Customer provided / Company standard / Unknown |
| Evidence Status | Validated / To Validate; absence is not a third status |
| Commercial Decision.Decision | Develop Value Proposition / Validate Key Assumptions / Limited Value Evidence |

When an optional economic input is absent, its Value and Evidence Status remain NULL, while Provenance is Unknown. Missing optional costs do not automatically constitute evidence gaps. An explicitly provided zero is a valid value and must not be interpreted as missing. (BR-05.06, Data Dictionary V4 §6.)

Assessment Currency is conditionally required whenever any monetary value is recorded. Economic outputs are expressed in that currency per month. (Data Dictionary V4, Assessment Currency attribute.)

## Derived logic

| Metric | Expression | Completed example |
|---|---|---:|
| Monthly Supervision Distance | Visits/month × km/visit | 216 km |
| Monthly Supervision Time | Visits/month × h/visit | 18 h |
| Total Potentially Avoidable Visits | Sum eligible Possibly avoidable counts | 6 |
| Potentially Avoidable Visit Share | Avoidable / total supervision visits (positive denominator) | 50% |
| Estimated Potentially Addressable Distance | Avoidable × km/visit | 108 km |
| Estimated Potentially Releasable Time | Avoidable × h/visit | 9 h |
| Potential Travel-Cost Reduction | Addressable distance × travel cost, if provided | €54 |
| Personnel-Time Cost Equivalent | Releasable time × personnel cost, if provided | Unavailable |

Derived values inherit input uncertainty. Better targeted, Always necessary and Needs validation do not contribute to avoided-visit estimates. Do not sum travel reduction and personnel-time equivalents into Total Savings.

Zero, NULL and N/A are distinct. With zero supervision visits, per-visit metrics and avoidable share are N/A; monthly operational outputs are zero. Absent optional costs still yield unavailable monetary outputs. These are specified target-system rules, not fully executed guided cases.

## Implementation distinction

PK/FK and uniqueness describe the target logical model; no database enforces them in this prototype. UI flags and display variables are not additional business attributes.

---
Source basis: Data Dictionary V4 §§2–4; Release Record V1.1 §§4, 6. Curated derivative of the accepted Post-CR-001 configuration.
