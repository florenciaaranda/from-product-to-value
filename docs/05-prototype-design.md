# Guided prototype design

[← Case overview](../README.md)

## Scenario-based implementation

The accepted Figma prototype represents a predefined guided journey. Variables and bindings maintain scenario-dependent display values; reactions implement selected state changes, overlays and conditional navigation. It is not a general computation engine.

The initial Visit Analysis classifies 10 of 12 visits and identifies five potentially avoidable visits (41.7%). Adding Feeding (two visits, one potentially avoidable, Validated in the synthetic fixture) produces 12/12 classified and six potentially avoidable (50%).

![Initial visit analysis](../evidence/screenshots/IMG-02_Visit_Analysis_Initial.png)

![Completed visit analysis](../evidence/screenshots/IMG-03_Visit_Analysis_Completed.png)

S0–S6 represent guided connectivity and economic input progression. In S6 the connectivity condition is Partial-intermittent, insufficient coverage is Yes, the description is supplied, travel cost is €0.50/km with Company standard provenance and To Validate evidence, and personnel cost is absent.

![S6 connectivity and costs](../evidence/screenshots/IMG-04_Connectivity_Economics_S6.png)

## Assessment presentation

The compact Post-CR-001 layout separates the snapshot, operational estimates, conditional economics and validation priorities. The evidence section uses two columns. Missing costs are shown as unavailable; validation actions are non-blocking unless a separate finalization rule applies.

![Draft S6](../evidence/screenshots/IMG-06A_Value_Assessment_Draft.png)

![Finalized S6](../evidence/screenshots/IMG-07A_Value_Assessment_Finalized.png)

## Commercial interaction state

A canonical recommendation variable is the commercial value. Three visual Boolean variables synchronize exclusive check visibility without adding logical data attributes. Native restart clears the indicators and selection within the tested journey. The reason menu and note controls remain separate.

![Selected recommendation, reason not yet assigned](../evidence/screenshots/IMG-09_Commercial_Decision_Selected.png)

![Recorded decision](../evidence/screenshots/IMG-08_Commercial_Decision_Saved.png)

The terminal screen demonstrates recorded values and read-only presentation, not persistent storage. [Open the guided prototype (Figma)](https://www.figma.com/proto/iFw0Mlrundcd48ecgLX5Pe/FPTV-%E2%80%94-Working-Copy-%E2%80%94-Corrections-V1?node-id=120-293&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=120%3A293&show-proto-sidebar=0).

---
Source basis: Design Rationale V0.7 §§10–15; Release Record V1.1 §§4, 11; Runtime Evidence V2. Curated derivative of the accepted Post-CR-001 configuration.
