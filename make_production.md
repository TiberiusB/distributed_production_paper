
## Internet of Production Alliance (IoPA) and mAkE: material peer production, decentralized manufacturing experiments, and the proposed quality control model

### What IoPA calls (and builds for) “material peer production”

In the mAkE deliverables, the Internet of Production Alliance (IOP/IoPA) frames its mission as building **open digital infrastructure** that enables “anyone, everywhere, to participate in production.” In this framing, “material peer production” is treated as a decentralized manufacturing paradigm that requires shared standards and coordination mechanisms to become **dependable** (i.e., repeatable, trustworthy, scalable).

The clearest statement of IoPA’s operational definition appears in the mAkE “Skills” deliverable, where IoPA organizes the infrastructure needed for decentralized production into **five families**:

- **Designs & Documentation** (**Open Know-How / OKH**)
- **Machines & Tools** (**Open Know-Where / OKW**)
- **People & Skills** (the People & Skills Specification / PSS, and “maker passports”)
- **Materials & Components**
- **Contracts & Business Models**

This is a “material peer production” definition by architecture: **shared designs + shared capability discovery + verified skills + standardized components/materials + contracting** to coordinate distributed manufacturing.

Primary source: `make_papers/mAkE_Deliverable_4.1 Skills.pdf` (text extract in `.extracted_make/mAkE_Deliverable_4.1 Skills.txt`, see the “Open Digital Infrastructure Families” section).

Complementary context: IoPA’s public overview of decentralized manufacturing and initiatives is on `https://www.internetofproduction.org/about-us` and `https://www.internetofproduction.org/initiatives`.

### How mAkE (an affiliate organization in this ecosystem) practices material peer production

The `make_papers/` deliverables describe mAkE as an applied research program that **tests decentralized manufacturing** by building the connective tissue of a distributed manufacturing network—especially across Africa/Europe makerspaces and related small manufacturing nodes.

Operationally, mAkE’s practice corresponds closely to IoPA’s five-family infrastructure model:

#### 1) People & skills: mutual recognition + “Maker Passport”

mAkE develops an open standard for “mutual recognition” of maker skills (**People and Skills Specification / PSS**) and then prototypes a **Maker Passport** as an implementation path.

The core idea is that distributed production needs ways to answer:

- *Who is this maker?* (identity verification)
- *What are they qualified to do safely and competently?* (credentials/attestations)

The Maker Passport deliverable proposes identity verification via standard authentication approaches, and credentialing via “stamps” (attestations/certificates) issued by authorized issuers (often makerspaces/makerspace leaders). It explicitly links this to safe tool use (“you are permitted to use this CNC”) and to mobility across “nodes” in a makerspace ecosystem.

Primary sources:
- `make_papers/mAkE_Deliverable_4.1 Skills.pdf` (PSS as a knowledge verification framework)
- `make_papers/mAkE_Deliverable_4.2-Skills_Maker_Passport_Prototype.pdf` (maker passport prototype and credentialing workflows)

#### 2) Machines & tools: “Map of Machinery” built on OKW

mAkE develops and tests a GIS-style “Map of Machinery” that helps locate manufacturing sites and capabilities as part of a distributed manufacturing network, and it is explicitly aligned with **Open Know-Where (OKW)**.

The deliverable is also candid about the “data quality” problem: many mapping efforts lack formal QA, formats are inconsistent, and validation approaches vary (in-person verification, peer validation, automatic metadata capture).

Primary source: `make_papers/mAkE_Deliverable_4.3 Map of Machinery.pdf`.

#### 3) Contracts & business models: contracting system + trials

mAkE develops and tests contracting models for distributed manufacturing, including role frameworks, scenario-based workflows, and a prototype order/contracting workflow tool.

Primary source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf`.

### What quality control model is proposed in the mAkE experiments?

Across the deliverables, the proposed QC model is best understood as a **distributed QA/QC stack** that mixes:

1) **ex-ante qualification of producers** (via Maker Passports and capability mapping),
2) **standardized product specifications + inspection briefs** (design + documentation),
3) **third-party / delegated quality inspection**, and
4) **contract + payment gating** based on QC outcomes.

Below is the concrete model described in the `Contracting System` deliverable.

#### A) Define explicit quality targets: Acceptable Quality Level (AQL)

The contracting deliverable discusses an earlier “smart contracting” trial (MakerNet) where an **Acceptable Quality Level (AQL)** is used as the quality expectation for the product, and quality approval inputs can trigger approvals/payments.

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (see “Smart Contracting prototype trial” section).

#### B) Assign a dedicated “quality inspector” role (often a makerspace)

In the 2023 distributed manufacturing trials (IMA sister project, supported by IoPA), makerspaces were explicitly assigned the **quality inspector** role:

- Manufactured items are delivered to an affiliated makerspace for **quality inspection**
- Makers receive **final payments only after items pass inspection**
- Makerspaces also helped ensure standardization of **packaging and labelling**

The deliverable reports measurable outcomes (items failing inspection and requiring remakes) and argues that involving makerspaces in inspection succeeded “technically” and supported makerspace sustainability (training, guidance, machine rental).

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (IMA trials process + “The Quality Inspection” + “Results & Learnings”).

#### C) Prototype-first qualification before full production runs

The “contracting system prototype” scenario for virtual trials proposes:

- Each manufacturer produces **one prototype item**
- A quality inspector evaluates prototypes
- Only manufacturers whose prototypes pass are assigned the remainder of the production quantity

This explicitly addresses the “unknown supplier capability” problem in distributed production (typical in humanitarian/local procurement contexts).

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (Testing of Contracting System Prototype).

#### D) Tie QC to payment schedules (automation-ready)

The contracting prototype workflow divides payment into tranches tied to QC milestones, e.g.:

- payment before prototype production,
- payment after prototype validation,
- payment after delivery / final acceptance.

This is a practical enforcement mechanism: QC is not just advice; it becomes a **condition of settlement**.

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (prototype workflow steps + payment tranches).

#### E) Require capability evidence in contracting: Maker Passport + machine disclosure

In the IMA trials contracting template, makers were required to specify:

- which machine(s) were used,
- that the maker has a **Maker Passport**,
- and to price in all costs including “quality assurance, marking and/or packaging…”.

This is a hybrid of qualification + transparency: QC is supported by process metadata and by prior credentialing.

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (contract requirements in IMA trials).

#### F) Add traceability and provenance as a future extension

The contracting deliverable explicitly calls out expanding work on **traceability/provenance/tracking** as a cornerstone for trust and efficiency in distributed manufacturing (supporting auditability and recall).

Source: `make_papers/mAkE_Deliverable_4.4 Contracting System.pdf` (traceability/provenance section).

### Synthesis (in one sentence)

In mAkE’s experiments, “quality control” is not a single inspection step; it is a **role-based, contract-enforced system** that combines (1) capability qualification (Maker Passport + mapped machines), (2) shared specs and inspection briefs, (3) delegated makerspace-based inspection (often centralized per region), (4) prototype validation before scaling, and (5) payments released on QC milestones.

### References used (local + web)

- Local PDFs in `make_papers/`:
  - `mAkE_Deliverable_4.1 Skills.pdf`
  - `mAkE_Deliverable_4.2-Skills_Maker_Passport_Prototype.pdf`
  - `mAkE_Deliverable_4.3 Map of Machinery.pdf`
  - `mAkE_Deliverable_4.4 Contracting System.pdf`
- Web context:
  - `https://www.internetofproduction.org/about-us`
  - `https://www.internetofproduction.org/initiatives`

