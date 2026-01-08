## Comparing QA models for distributed / peer production

This note compares:

- **Sensorica’s QA model as articulated in the PEP Master work** (regulated/open-source DIY device context), summarized from [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md) and the broader Sensorica peer-production description in [`sensorica_production.md`](./sensorica_production.md).
- **IoPA/mAkE’s QA model for distributed manufacturing networks**, summarized from [`make_production.md`](./make_production.md).

### 1) What each model is trying to control (the “quality risk” framing)

- **Sensorica (PEP Master)**: the core risk is that open designs can be fabricated by “almost anyone,” so **instance-to-instance quality and safety** can vary, and responsibility/liability becomes unclear in regulated contexts. The proposed response emphasizes **auditable evidence trails** linking designs, validation evidence, certification, and fabricated instances. See [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).

- **IoPA/mAkE**: the core risk is that distributed procurement involves **many small suppliers** with variable capabilities, making it hard to assure quality at scale. The proposed response emphasizes **ex‑ante supplier qualification + role-based inspection + contract enforcement (payment gating)** to make outcomes dependable across a network. See [`make_production.md`](./make_production.md).

### 2) The unit of assurance (what is being “certified”)

- **Sensorica (PEP Master)**:
  - **Design-level assurance**: a specific *design/blueprint version* is anchored (e.g., hashed/notarized) and linked to validation evidence.
  - **Instance-level assurance**: a fabricated unit is linked back to the certified/validated design through an instance passport (the “Material Asset Passport” concept). See [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).

- **IoPA/mAkE**:
  - **Actor/capability-level assurance**: “who can do the work safely” is qualified via **Maker Passports** / skills attestations and capability discovery (OKW-style machinery mapping).
  - **Order/batch-level assurance**: conformance is checked through prototypes and batch inspection, and acceptance gates payment. See [`make_production.md`](./make_production.md).

### 3) Primary QA mechanisms (how quality is produced and verified)

#### A) Specification & documentation

- **Sensorica (PEP Master)**:
  - Treats the reproducible unit as **device + documentation + test/calibration procedure + revision control** (as reflected in the PEP Master documentation + manuals described in `sensorica_production.md`).
  - Explicitly targets **ISO alignment** and regulatory documentation streams. See [`sensorica_production.md`](./sensorica_production.md) and [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).

- **IoPA/mAkE**:
  - Emphasizes **standardized product specifications + inspection briefs**, framed as part of IoPA’s “design/documentation” standards family (OKH) and contracting templates. See [`make_production.md`](./make_production.md).

#### B) Verification & inspection

- **Sensorica (PEP Master)**:
  - Proposes **design validation** via scientifically sound testing with outputs that can be referenced (e.g., publications) and then cryptographically linked to the design.
  - Proposes **fabrication validation** by designing devices to be testable—e.g., **non-invasive electronic fingerprinting** for critical components (pressure sensor authenticity / in-family behavior), plus calibration procedures. See [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).

- **IoPA/mAkE**:
  - Uses **delegated/third-party inspection**, often by a makerspace acting as quality inspector.
  - Uses **prototype-first validation** (one prototype per manufacturer, only successful ones proceed).
  - Operationalizes acceptable quality explicitly via **AQL** in contracting, then performs acceptance inspection. See [`make_production.md`](./make_production.md).

#### C) Enforcement (how “doing QA” is made non-optional)

- **Sensorica (PEP Master)**:
  - Proposes a “trust economy” where incentives flow along an evidence-linked chain (design → validation → certification → use/transactions), potentially mediated by p2p/ledger tooling, so that actors are rewarded for producing higher-trust artifacts. See [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).
  - In Sensorica practice more broadly, “doing the work” includes **logging actions and evidence** (contribution logs and artifacts), which functions as a lightweight audit trail supporting accountability. See [`sensorica_production.md`](./sensorica_production.md).

- **IoPA/mAkE**:
  - QA is enforced via **contracts and payment schedules**: payments are released only when QC milestones are met (prototype validated, delivery accepted).
  - QA is also enforced via **role separation** (quality inspector) and **capability prerequisites** (Maker Passport, machine disclosure). See [`make_production.md`](./make_production.md).

### 4) Traceability models (what is tracked, and how)

- **Sensorica (PEP Master)**:
  - Emphasizes cryptographic/provenance-style linkage between:
    - a blueprint version,
    - its validation evidence,
    - certification attestations,
    - and a per-instance “passport” with fabrication logs and potentially warranties.
  - This is designed to answer “which exact design version was this built from?” and “what evidence supports its safety/effectiveness claims?” See [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md).

- **IoPA/mAkE**:
  - Treats traceability/provenance as a necessary extension to make distributed manufacturing auditable and recall-capable, but in the described trials it is more “workflow + contracting metadata” (who made it, with what machine, inspected by whom, and when payments were released) than device-specific cryptographic passports. See [`make_production.md`](./make_production.md).

### 5) Where they differ most (and why)

- **Scope**:
  - **PEP Master** is tuned to **medical(-adjacent) devices** where validation, traceability, and liability are dominant constraints.
  - **mAkE/IoPA** is tuned to **multi-supplier procurement and distributed manufacturing operations** (often humanitarian/local procurement contexts), where scaling coordination and predictable acceptance is central.

- **Verification locus**:
  - **PEP Master** pushes verification into the *artifact itself* (“design for verification” + calibration + instance passports).
  - **mAkE/IoPA** pushes verification into the *network process* (quality inspector role + prototype/batch inspection + contractual acceptance).

- **Primary enforcement lever**:
  - **PEP Master** emphasizes **evidence-linked trust tokens / attestations** and incentive alignment along the chain of trust (with optional decentralized identity/reputation).
  - **mAkE/IoPA** emphasizes **contractual enforcement** (payment gating) and capability credentialing (Maker Passport).

### 6) How the models can complement each other (a combined QA stack)

These approaches are not competing; they are composable:

- **Use mAkE/IoPA ex‑ante qualification + contracting** to select capable fabricators (Maker Passport + machine/capability mapping), define quality targets (AQL), and enforce QC through inspection roles and payment gating.
- **Use PEP Master’s design/instance assurance mechanisms** when the product domain requires deeper traceability and validation (medical devices, safety-critical components):
  - version-locked, validated blueprints,
  - per-instance passports,
  - artifact-embedded verification tests for critical components,
  - and a clearer regulator-facing evidence bundle.

In short: **IoPA/mAkE provides scalable network QA governance**, while **Sensorica’s PEP Master provides a high-assurance, evidence-rich QA architecture** suitable for regulated open hardware and DIY fabrication.

### References

- [`pep_master/pep_master_qa.md`](./pep_master/pep_master_qa.md)
- [`sensorica_production.md`](./sensorica_production.md)
- [`make_production.md`](./make_production.md)
- IoPA public context: [About us](https://www.internetofproduction.org/about-us), [Initiatives](https://www.internetofproduction.org/initiatives)