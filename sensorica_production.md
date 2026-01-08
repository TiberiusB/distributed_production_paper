
## Sensorica and “material peer production”: definition, practice, and comparison to `theory.md`

### What Sensorica calls “material peer production”

Across Sensorica’s own materials, “material peer production” is presented as an extension of peer production from digital commons to **physical products**: peers coordinate to produce **digital artifacts** (e.g., software, PCB designs, CAD files, documentation), share them as a commons under open/permissive terms, and then those designs are **materialized** (fabricated/assembled) by users or intermediaries. A concise statement of this framing appears on Sensorica’s NRP-CAS/HREA demo page: `https://www.sensorica.co/environment/hrea-demo-for-nrp-cas`.

In OVNwiki terms, Sensorica situates this within an **Open Value Network (OVN)** model, which is often explained through a triad:

- **Peer production**: open participation in creating value (designs, documentation, prototypes, products).
- **Peer governance**: coordination/accountability handled by the contributing community rather than a classic firm hierarchy.
- **Peer property**: shared assets managed as commons (with attribution and rules), rather than exclusively owned IP.

See OVNwiki’s overview: `https://ovn.world/index.php?title=What_is_an_open_value_network%3F` and the Sensorica entry: `https://ovn.world/index.php?title=Sensorica`.

### How Sensorica practices material peer production (operational mechanisms)

#### 1) Venture-based organization: “open ventures” as production units

Sensorica typically frames activity through **ventures**: open, project-like units where contributors coordinate around a product/service trajectory and its ecosystem (design, documentation, prototyping, manufacturing, regulatory work, outreach). Example venture pages include:

- Decanter centrifuge venture: `https://www.sensorica.co/ventures/food-and-agriculture/decanter-centrifuge`
- PEP Master venture (from your dataset links): `https://www.sensorica.co/ventures/scientific-instruments/pep-master`

This “venture” framing is important because it makes the network legible: work can be decomposed into modules, roles, deliverables, and budgets—supporting coordination and later value distribution.

#### 2) Contribution accounting: making peer production “economically actionable”

A distinctive Sensorica contribution is the **explicit coupling of collaboration to accounting and redistribution**. Instead of assuming unpaid volunteering, Sensorica operationalizes the question: *who contributed what, and how should benefits be redistributed?*

Sensorica points to an infrastructure for this (NRP-CAS / HREA demo): `https://www.sensorica.co/environment/hrea-demo-for-nrp-cas`.

In your local project data, we can see this practice concretely: the file `contributions/PEP Master CAS - no NRP - Data.csv` is a contribution log with timestamps, roles, hours, descriptions, and links to evidence (venture pages and working documents). For example, early entries explicitly mention setting up “benefit redistribution” tooling and agreements:

- Setting up tools and “benefit redistribution algorithm spreadsheet” (linked to the Sensorica venture page)
- Work on “Custodian Agreement” documents

This indicates that, for Sensorica, material peer production is not only a production model but also an **accounting and governance model** intended to keep cooperation sustainable over time.

#### 3) Shared infrastructure: labs, tools, and community spaces

Sensorica describes operating shared lab infrastructure (e.g., a Montreal lab) as a support for prototyping and collaboration: `https://www.sensorica.co/communities/sensorica/lab`. In OVNwiki, the broader pattern is described as networks of “open spaces” that host shared tools and practices: `https://ovn.world/index.php?title=Open_spaces`.

This is the material complement to “design as a commons”: even when designs circulate globally as data, fabrication capacity and tacit know-how are often anchored in places.

#### 4) Licensing and commons stewardship

OVNwiki includes guidance on licensing within OVNs: `https://ovn.world/index.php?title=OVN_license`. In the Sensorica framing, licensing supports “peer property”: keeping knowledge assets accessible and forkable, while still enabling attribution and network norms around reuse.

#### 5) Governance via agreements, roles, and process maintenance

Your contribution dataset shows governance work as a first-class activity (e.g., custodian agreements, stakeholder meetings, regulatory documentation, process maintenance). This suggests Sensorica implements “peer governance” not only through informal community norms, but also through **formalized documents and recurring coordination routines** (meetings, roles, decision processes).

### Comparison to what we documented in `theory.md`

Sensorica’s material peer production aligns strongly with the conceptual background in `theory.md`, but adds some concrete institutional machinery.

#### Alignments

- **Design-global / manufacture-local intuition**: digital artifacts (CAD/BOM/docs) travel; fabrication can be local/distributed.
- **Commons-based peer production (CBPP)**: modular work, open participation, shared knowledge artifacts.
- **Commons governance emphasis**: explicit attention to rules, documentation, and coordination (not “just technology”).
- **QA implications**: Sensorica’s emphasis on documentation, traceability, and regulatory artifacts resonates with the QA stack we added to `theory.md` (standard work, evidence, auditability).

#### What Sensorica adds (vs a generic “distributed manufacturing” description)

- **Value accounting and benefit redistribution as a core layer**: Sensorica treats contribution tracking and redistribution as essential infrastructure, not optional bookkeeping.
- **Venture-centric coordination**: projects are packaged as “ventures” with roles, processes, and evidence trails, creating a bridge from open collaboration to deliverables and funding.
- **Hybrid governance**: peer governance appears to include both community coordination and formal agreements (e.g., custodianship), which is especially salient for regulated production contexts.

### Takeaway

Sensorica’s use of the term “material peer production” is best understood as **distributed manufacturing + open design commons + explicit contribution accounting/governance**. Relative to the high-level theories in `theory.md`, Sensorica provides a concrete operational template: how to organize people, artifacts, and incentives so that distributed production can persist beyond one-off volunteer projects.


## The Sensorica “PEP Master” project (from `pep_master/` and `manuals/`) and how it practices material peer production

### Project overview (what PEP Master is)

The PEP Master venture is described as an effort to **improve and disseminate an open-source DIY therapy system** for people living with cystic fibrosis. The system consists of:

- **Software**: computer/mobile games for therapy,
- **Hardware**: a **pressure-sensing game controller** that interfaces with standard PEP therapy apparatus and sends pressure data to the game (USB and/or BLE).

The “main doc” explicitly frames PEP Master as a continuation/fork of Breathing Games, and it places strong emphasis on the *hardware* track and on the infrastructure needed to disseminate DIY medical devices at scale.

### Where the “production system” lives: documentation, repositories, and manuals

The PEP Master documentation set makes the production logic very explicit:

- **A venture-level coordination doc** (`pep_master/PEP Master - main doc.docx`): goals, roles, governance pointers, how-to-contribute rules, methodology (stigmergy/SKA), planning streams (hardware, ISO, regulatory, dissemination, data management, trust economy).
- **A detailed R&D document** (`manuals/PEP Master device- R&D doc.pdf`): design space, component choices, firmware options (USB/BLE), and “log contributions” hooks; licensed content/software/hardware (CC BY-SA / AGPL / CERN-OHL-S) and references to a GitLab workflow.
- **A DIY instructables manual** (`manuals/DIY instructables - BG pressure device 2024.pdf`): a step-by-step build/assembly/calibration guide (BOM, mechanical, electronics, software) that explicitly targets replication by “almost anyone,” including via a **fablab/makerspace**, and describes a calibration/verification procedure. It also points to a GitLab repo: `https://gitlab.com/breathinggames/bg_chu_pep_tools`.

Together, these artifacts implement a core principle of material peer production: **the reproducible unit is not just a device, but a device + documentation + test procedure + revision control**.

### How material peer production is practiced inside PEP Master (concrete mechanisms)

#### 1) Open venture + forking logic

PEP Master is treated as an **open venture** that “can be forked and remixed,” explicitly describing itself as a “fork of Breathing Games.” This maps directly to the “design commons” view in `theory.md`: designs and processes are meant to be copied, adapted, and improved by distributed peers.

#### 2) Stigmergic coordination: actions, guides, and “work parties”

The PEP Master main doc states a simple contribution rule:

- If your **action** advances the global objective (hardware improvement, game development support, and/or regulatory work), **log it** (NRP-CAS is named).
- For each action, contributors are expected to produce a **guide** explaining how others can contribute to that action.

This is a practical stigmergic pattern: contributors “signal” work through logs and guides, making tasks legible and inviting parallel contributions without a heavy centralized manager.

#### 3) Contribution accounting and governance as first-class work

Your local contribution logs (the “PEP Master CAS - no NRP” CSVs) show that Sensoricans treat **governance/process** and **accounting** as part of the production system, not overhead:

- Roles and work packages (formalization, capacity building, process maintenance, deliverables, regulatory) are tracked.
- The dataset includes explicit governance work (agreements/custodian documents, stakeholder meetings) and explicit “benefit redistribution” setup.

This is Sensorica’s distinctive “material peer production” move compared to generic distributed manufacturing: the project is built to sustain long-term collaboration through **transparent contribution records** and (eventually) redistribution rules.

Concretely, the contribution records in `contributions/` demonstrate **peer production in action** and act as a lightweight audit trail:

- **Volume and allocation of effort**: the log contains **112 contribution entries** across **5 affiliates**, with effort concentrated in **WP4 Deliverables (156.5h)**, followed by **WP2 Building capacity (59h)**, **WP3 Process maintenance (41h)**, and **Regulatory approval (6h)**.
- **Attribution and role traceability**: contributions are attributed to named peers and roles (e.g., in the parsed dataset: **Tibi: 229h across 96 logs**, **Mayssam: 26.5h**, **Sacha Pignot: 14h**), which supports accountability for decisions and implementations.
- **Evidence links (“show your work”)**: many entries include URLs to working documents and artifacts, e.g. creating the **Regulatory approval** doc (`https://docs.google.com/document/d/1E6tTlJQs5ZR-zTHqOqdKvZJi_oPlT0faQJXOSkKSL8Y/edit`) and the **Data Management** doc for regulatory approval (`https://docs.google.com/document/d/1yGMZL5d763z8YEhlvtc0kpJL_Kki-M2XJcSvw51CEys/edit#heading=h.u084hil03jpb`).
- **Materials and procurement transparency**: `PEP Master CAS - no NRP - Materials purchases.csv` records purchases (total shown as **$2,896.35**) with item descriptions and receipt/proof links. In a distributed manufacturing setting, this kind of record helps reconstruct which components and suppliers were used in which build batches.
- **Voluntary contributions**: `PEP Master CAS - no NRP - Volontary contributions.csv` shows **57h** recorded as voluntary by one contributor (Tibi), which is relevant for interpreting incentives and sustainability of the peer production process.

#### 3.1) How this affects quality control (QC)

This contribution-accounting practice can strengthen QA/QC in distributed manufacturing in at least three ways:

- **Traceability of changes and process decisions**: when design, firmware, and process changes are logged with links to documentation, it becomes easier to reproduce a build, review a change, or investigate defects. For example, entries explicitly log work on fabrication methods and process improvements (e.g., thermal forming to support larger quantities) with evidence documents (`https://docs.google.com/document/d/1zJh8Own1sjKpbT-8erYHm6xNMHLs2mMMhSEpnSIO7Oo/edit?usp=drive_link`).
- **Documented validation work becomes part of the “quality system”**: the log includes explicit “fabrication validation” work, e.g. planning hardware solutions for validation and setting up experimental gear (`https://docs.google.com/document/d/17OzTpFpqUqam1ZhwgkQX4hp--N1TfWWuu0x-UxZH0zg/edit?tab=t.0`). In practice, these logs can function as a distributed analogue of a lab notebook / CAPA evidence trail.
- **Component/BOM and batch accountability**: entries about inventorying parts and updating BOMs (`https://docs.google.com/spreadsheets/d/1VRIpwtvJlfjEFWndhp-WWyyAc4lHGBVONoyx35_qkGo/edit?gid=58106530#gid=58106530`) combined with procurement logs help connect “what was built” to “what was used,” supporting failure analysis, recalls, and reproducibility.

Two concrete “nonconformity / debugging” examples from the contribution log illustrate how this works in practice:

- **Device batch issue surfaced during firmware upload**: one entry logs closing multiple boxes, uploading firmware to a batch, then discovering at least one unit behaving unexpectedly (“turned out one of them…”), with a photo evidence link (`https://photos.app.goo.gl/2GGuycXCgaNoADz49`). This is exactly the kind of batch-level issue capture that supports later root-cause analysis.
- **Prototype verification of fabricated PCB traces**: another entry logs printing a PCB board using toner transfer and explicitly “testing electronically to see if traces are…” correct, again with photo evidence (`https://photos.app.goo.gl/YxMmHaGeijixgHWG8`). This is a micro-level QC practice (prototype → test → iterate) that becomes auditable when recorded.

#### 4) Distributed fabrication is enabled (and expected) via manuals + shared standards

The DIY instructables manual explicitly encourages replication by individuals and through local **fablabs/makerspaces**, and it describes the build as something that should not exceed typical makerspace capacity.

This operationalizes “Design Global, Manufacture Local”: anyone can use the shared design + procedure to build locally.

#### 5) QA, validation, and traceability are built into the documentation

PEP Master’s manuals embed QA-like practices that are critical for distributed medical-adjacent devices:

- A **calibration and verification procedure** is included in the DIY manual.
- The manual flags the need to add **serial numbers / identifiers**, later evolving toward a “product digital passport,” explicitly linking traceability to research use and contamination risk management.
- The venture objectives include “bring it up to ISO standards,” collaboration for ISO verification, and explicit “fabrication validation” / “design validation and certification” streams.

This aligns strongly with the QA section in `theory.md`: distributed production needs **standard work + evidence + traceability**, not just a shared CAD file.

#### 6) Regulatory and institutional interface as part of the production model

PEP Master treats engagement with regulators and institutions as a core stream of work (not a post-hoc step):

- The main doc calls out **Health Canada dialogue** and the development of a legal/regulatory framework for “materials peer production.”
- It also frames a “trust economy” layer: creating cryptographic links between deliverables, evidence, and contributors—an attempt to make distributed production more auditable and institutionally acceptable.

### Summary: what PEP Master illustrates about Sensorica-style material peer production

PEP Master shows material peer production as a **full-stack socio-technical system**:

- **Commons layer**: open licenses, open documentation, GitLab repositories, forkable manuals.
- **Local making layer**: reproducible DIY fabrication via makerspaces/fablabs, small-batch prototyping at Sensorica.
- **Assurance layer**: calibration/verification procedures, identifiers/traceability, ISO/regulatory workstreams.
- **Coordination + incentive layer**: contribution logging, roles/work packages, governance agreements, and benefit redistribution preparation.

