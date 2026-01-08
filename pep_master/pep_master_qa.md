## PEP Master: QA + trust mechanisms for open-source / DIY medical(-adjacent) devices

This note summarizes how PEP Master frames **quality assurance, validation, and trust** for open-source devices that can be fabricated locally by many actors (including DIY makers), and how this interacts with **regulatory approval** and certification.

Primary sources (project PDFs):

- [PEP Master – Regulatory Approval](./PEP%20Master%20-%20Regulatory%20Approval.pdf)
- [PEP Master – Design validation and certification – Trust-based economy](./PEP%20Master%20-%20Design%20validation%20and%20certification%20-%20Trust-based%20economy.pdf)
- [PEP Master – Fabrication validation](./PEP%20Master%20-%20Fabrication%20validation.pdf)

### 1) The core challenge: “anyone can make one” breaks the usual regulatory assumptions

The regulatory-approval document frames a key mismatch: classic medical-device regulation assumes a relatively bounded set of manufacturers with controlled production processes, whereas open-source DIY devices may be fabricated by **unknown, distributed actors**, making it harder to show *repeatable quality and safety* across instances (and harder to assign liability).

In the Health Canada context, the doc notes:

- Devices intended for sale/importation and meeting the definition of a device fall under the **Medical Devices Regulations** (the doc includes preliminary communication with the regulator and highlights the need to reason about risk classification and applicable rules). See [PEP Master – Regulatory Approval](./PEP%20Master%20-%20Regulatory%20Approval.pdf).
- The Regulations specify general **safety/effectiveness** and **labelling** requirements; “recognized standards” can be used as criteria to demonstrate compliance, but standards may not cover all elements for new/emerging device types. See [PEP Master – Regulatory Approval](./PEP%20Master%20-%20Regulatory%20Approval.pdf).

The doc therefore treats open-source medical(-adjacent) hardware as a socio-technical QA problem:

- **Reproducibility**: not knowing who will reproduce the hardware (and under what conditions) makes QA evidence harder to generalize.
- **Oversight**: DIY fabrication may not include the same controls and verification routines as institutional manufacturing.
- **Evolving designs**: open-source development iterates quickly while standards/regulatory processes move slowly.

### 2) The “platform + distributed architecture” idea: certify evidence trails, not only organizations

The regulatory doc points to an intervention strategy: work with regulators and peer-production stakeholders (including IoPA-linked communities) to identify incompatibilities and propose **novel regulatory requirements** for OS/DIY devices, potentially leveraging “platform approaches” and distributed architectures that increase standardization, trust, and accountability. See [PEP Master – Regulatory Approval](./PEP%20Master%20-%20Regulatory%20Approval.pdf).

At a high level, the proposed direction is:

- Use **standards and ISO alignment** where possible (bringing PEP Master “up to ISO standards” is an explicit objective).
- Add **data storage/transfer** and traceability mechanisms.
- Create explicit **design validation/certification** and **hardware fabrication validation** layers, so that (in principle) certification can attach to a *design version* and to *specific fabricated instances*, even when the fabricator is distributed.

### 3) Design validation + certification as a “chain of trust” (trust-based economy model)

The trust-economy document proposes that “trust, quality and security are valuable,” and that one can design an “economic game” that incentivizes producers (designers, validators, fabricators, enablers) to deliver higher-trust artifacts, even when the artifact is disseminated as open-source/DIY. See [PEP Master – Design validation and certification – Trust-based economy](./PEP%20Master%20-%20Design%20validation%20and%20certification%20-%20Trust-based%20economy.pdf).

#### 3.1 Roles and stages

The model decomposes trust into a staged pipeline (expressed using REA/Valueflows concepts plus “dWeb/web3 primitives”):

- **Design** (Designer Agents) produces a **Blueprint**: a bundle of design files + fabrication instructions + manuals + lab notes/reports.
- **Validation** (Validator Agents, e.g., scientists/medical doctors) tests a functional artifact made from the blueprint using “scientifically sound methods,” producing a **Scientific Publication** that references the blueprint.
- **Certification** cryptographically links the blueprint to validation evidence; a **Government Agency** can add “weight” by approving/regulating the use of the physical artifact in accordance with local regulations.
- **Valuation** assigns value/meaning to validations and certifications (as “tokens of trust”) through an ecosystem-level social protocol.
- **Transaction** is mediated by smart contracts to distribute rewards to designers/validators/etc., so that usage feeds incentives back into sustaining the commons.

This is explicitly meant to support peer production: the fabricator can also be the user (prosumer), but the trust chain still attempts to preserve the link to validated designs and responsible parties.

#### 3.2 Cryptographic anchoring: notarized blueprints + composable certificates

A key mechanism is **cryptographically anchoring** design and evidence:

- Blueprints are “notarized” (timestamped, made immutable) by minting a “Design NFT” that contains a hash of the content and links to an immutable/public repository (the doc recommends structuring content with OKH-style documentation).
- Validation is anchored by a peer-reviewed publication containing (or referencing) the blueprint hash, and by minting a “Verified Design” token that binds manuscript + blueprint hashes.
- Certification can add an authoritative attestation (e.g., linking an official approval report to the verified design token), propagating trust up the chain and addressing liability expectations in clinical contexts.

The doc also discusses storage strategies (e.g., storing large evidence off-chain with hashes/links on-chain) and optionally adding **identity and reputation** / verifiable claims for higher assurance.

#### 3.3 From design certification to instance-level traceability: the “Material Asset Passport”

A central QA bridge to DIY fabrication is the idea of a **Material Asset Passport** for each fabricated device instance:

- It references the certified/verified design token(s),
- adds fabrication reports + logs (e.g., parameters, equipment, methods),
- and can include legally binding warranties attesting to truthfulness of statements.

This creates an audit trail that can, in principle, answer questions like:

- “Which design version is this device built from?”
- “Was that design validated and/or certified?”
- “Who fabricated it, with what process evidence?”

The passport is also framed as enabling an economic feedback loop (transactions that reward the original designers/validators rather than “free riders”), reinforcing sustainability of the peer-produced design commons.

### 4) Fabrication validation: designing the device so it can be verified (even non-invasively)

The fabrication-validation document focuses on a concrete QA problem: even if a blueprint is certified, **how can you verify that a fabricated instance actually matches the critical parts of the design?** See [PEP Master – Fabrication validation](./PEP%20Master%20-%20Fabrication%20validation.pdf).

#### 4.1 Critical-components framing (risk-based QC)

The document argues that “100% conformity may not be required” for all parts; instead, validation should focus on **key components that can harm the patient** or compromise therapeutic parameters.

For PEP Master, an example of a critical component is the **pressure sensor**, since drift/out-of-calibration can falsify pressure readings while the device still appears functional.

#### 4.2 “Everything has a fingerprint”: electronic component verification by response signatures

The proposed approach is to add an **in situ electronic verification layer** (on top of the functional PCB layer) so the device can be checked without opening it (non-invasive verification).

The core idea:

- Electronic components respond in characteristic ways to controlled stimuli (pulses, frequency excitation).
- By exciting a sensor (e.g., supply pin or output pin through a resistor) and measuring the transient or frequency response, one can extract features (rise time, settling time, overshoot, spectral characteristics).
- These measured signatures can be compared against a **reference database** derived from known-good components/units to detect nonconforming/counterfeit parts or out-of-family behaviors.

The document discusses practical test procedures and equipment tradeoffs (e.g., DAC/PWM stimulus, ADC sampling limits, external ADCs or spectrum analysis tools for higher-frequency characterization).

#### 4.3 Calibration as a required companion to validation

Alongside component authenticity, the doc emphasizes that providing **calibration procedures** is essential to keep devices “functioning according to specifications,” since some failure modes are about drift rather than counterfeit substitution.

#### 4.4 Firmware verification limitations (and implications)

The document also notes that verifying the integrity of uploaded Arduino firmware “isn’t straightforward,” and points toward extracting/verifying binaries (e.g., via `avrdude`) as one possible route.

From a QA standpoint, this reinforces the project’s broader thesis: for DIY devices, quality assurance needs to be designed into the whole stack (hardware + firmware + evidence trails), not treated as a factory-only step.

### 5) How this ties back to distributed manufacturing QA (and Sensorica’s peer-production practice)

These three documents form a coherent QA architecture for distributed, open-source production:

- **Regulatory interface (policy layer)**: reframe approval so regulators can reason about open, distributed fabrication by relying on standards plus auditable evidence mechanisms. See [PEP Master – Regulatory Approval](./PEP%20Master%20-%20Regulatory%20Approval.pdf).
- **Design assurance (digital thread layer)**: immutable blueprint versions + validation evidence + certification attestations, chained together. See [PEP Master – Design validation and certification – Trust-based economy](./PEP%20Master%20-%20Design%20validation%20and%20certification%20-%20Trust-based%20economy.pdf).
- **Fabrication assurance (design-for-verification layer)**: embed testability and verification procedures into the device architecture, focusing on critical components and calibration. See [PEP Master – Fabrication validation](./PEP%20Master%20-%20Fabrication%20validation.pdf).

In practice, this is aligned with what we already documented in `sensorica_production.md`: QA in material peer production is treated as **documentation + traceability + explicit validation steps + accountability**, rather than relying solely on centralized factory controls.