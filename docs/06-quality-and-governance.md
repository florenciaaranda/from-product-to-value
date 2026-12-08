# Quality and governance

[← Case overview](../README.md)

## FARO working framework

Flow identifies process responsibilities; Architecture structures functional and logical information; Rules establish explicit constraints; Orchestration coordinates human-led decisions and controlled AI-assisted implementation.

![Controlled change cycle](../diagrams/faro-governance.svg)

The change cycle is a governance practice within FARO, not an external certification. Human acceptance is distinct from structural inspection.

## Verification accounting

| Workstream | Accepted cumulative checks |
|---|---:|
| Navigation | 286 |
| Finalization | 61 |
| Commercial decision | 39 |
| End-to-end | 32 |
| Historical visual normalization | 105 |
| Historical subtotal | 523 |
| CR-001.A Scroll containment | 8 |
| CR-001.B Assessment layout and modal | 13 |
| CR-001.C Commercial decision UX | 16 |
| Additional regression subtotal | 37 |
| Total | 560 |

418 historical functional + 105 historical visual + 37 directed regression checks. Only the CR-001 aggregate enters the rollup; subordinate records are excluded. The eight documentary controls are not counted. These totals include repeated checks, human confirmations and targeted structural verification, not independent production tests.

## Controlled refinement

| Change | Demonstrated result |
|---|---|
| A | Finite scroll after reversible relocation of hidden legacy layouts; root cause not independently established |
| B | Compact Draft/Finalized and refined confirmation; bindings preserved; some redundancy retained |
| C | Compact decision screens and synchronized exclusive indicators; original save conditions preserved |

### Regression defect CDUX-09.F01

During human QA, the reason menu failed to open after its layout was changed. The opening reaction's relative overlay anchor was corrected from (760, 496) to (0, 41). The destination remained unchanged. Opening and six reason selections were verified, four through direct human confirmation. The failure remains part of the defect history and is not an additional passed check.

The final normalized comparison of reactions and bindings matched the recorded pre-change fingerprint after excluding authorized changes. This was a limited, noncryptographic structural check, not an exhaustive comparison of every property or an immutable backup.

## Acceptance boundary

Post-CR-001 was formally accepted on 6 December 2026, including qualified documentary review and residual observations. The underlying working Figma file remains mutable. Original technical documents and evidence archives are retained privately.

---
Source basis: RTM V10 QA execution register; Design Rationale V0.7 §15; Release Record V1.1 §11; recorded human acceptance. Curated derivative of the accepted Post-CR-001 configuration.
