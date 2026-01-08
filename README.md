# Distributed production paper — research notes + QA synthesis

This repository contains a set of short research notes about **distributed / decentralized manufacturing** and **material peer production**, with a focus on **quality assurance (QA)** in real organizational contexts (Sensorica, IoPA, mAkE) and a detailed case study (PEP Master).

## What we produced (output files)

All outputs are Markdown reports in this repo:

- **`theory.md`**: theory + history of distributed manufacturing/material peer production, plus a QA section (a practical “QA stack” for distributed production).
- **`sensorica_production.md`**: what Sensorica calls “material peer production,” how it practices it (OVN + contribution accounting), plus a PEP Master section grounded in local project documents and contribution logs (including concrete debugging/nonconformity examples).
- **`make_production.md`**: IoPA/mAkE framing of material peer production via “open digital infrastructure families,” and the QC model proposed in mAkE trials (AQL, quality inspector role, prototype-first qualification, QC-gated payments, capability disclosure).
- **`sensorica_iopa/sensorica_iopa_qa_summary.md`**: Sensorica × IoPA collaboration summary through a QA/QC lens, including the “six dimensions” dependability model and the “living systems/ecosystem-based synthesis” framework.
- **`pep_master/pep_master_qa.md`**: PEP Master QA + trust architecture for open-source/DIY medical(-adjacent) devices (regulatory mismatch, evidence-based certification, chain-of-trust, material asset passports, fabrication validation).
- **`qa.md`**: direct comparison of the **PEP Master (Sensorica)** QA model vs the **IoPA/mAkE** QA model, and how they compose.

## Primary sources used (local files)

### Sensorica / PEP Master documents

- **`pep_master/PEP Master - Regulatory Approval.pdf`**
- **`pep_master/PEP Master - Design validation and certification - Trust-based economy.pdf`**
- **`pep_master/PEP Master - Fabrication validation.pdf`**
- **`pep_master/PEP Master - main doc.pdf`** (project coordination and methodology context)
- **`pep_master/PEP Master - Data Management and Transfer.pdf`** (referenced via contribution evidence links/context)
- **`manuals/PEP Master device- R&D doc.pdf`**
- **`manuals/DIY instructables - BG pressure device 2024.pdf`**

### Sensorica contribution evidence (CSV logs)

- **`contributions/PEP Master CAS - no NRP - Data.csv`**
- **`contributions/PEP Master CAS - no NRP - Materials purchases.csv`**
- **`contributions/PEP Master CAS - no NRP - Volontary contributions.csv`**
- **`contributions/PEP Master CAS - no NRP - Gouvernance.csv`**
- **`contributions/PEP Master CAS - no NRP - Process per contributor.csv`**
- **`contributions/PEP Master CAS - no NRP - Roles per contributor.csv`**

### mAkE / IoPA deliverables (decentralized manufacturing experiments)

- **`make_papers/mAkE_Deliverable_4.1 Skills.pdf`**
- **`make_papers/mAkE_Deliverable_4.2-Skills_Maker_Passport_Prototype.pdf`**
- **`make_papers/mAkE_Deliverable_4.3 Map of Machinery.pdf`**
- **`make_papers/mAkE_Deliverable_4.4 Contracting System.pdf`**

### Sensorica × IoPA collaboration documents

- **`sensorica_iopa/IoPA Report 1 - Dependable distributed material production networks.pdf`**
- **`sensorica_iopa/IoPA collaboration - Main doc.pdf`**

## Web sources used (during browser research)

The notes also include selected online references and organization pages, including (non-exhaustive):

- Distributed manufacturing background:
  - `https://www.weforum.org/stories/2015/03/emerging-tech-2015-distributed-manufacturing/`
  - `https://arxiv.org/abs/1809.06551`
  - `https://primer.commonstransition.org/1-short-articles/1-4-what-is-distributed-manufacturing`
- Distributed QA pointers:
  - `https://www.internetofproduction.org/pages/distributed-quality-systems`
  - `https://www.pubinv.org/gosqas-team/`
  - `https://gaorfid.com/cloud-based-quality-assurance-monitoring-systems/`
- Sensorica + OVNwiki context:
  - `https://www.sensorica.co/environment/hrea-demo-for-nrp-cas`
  - `https://www.sensorica.co/ventures/scientific-instruments/pep-master`
  - `https://www.sensorica.co/communities/sensorica/lab`
  - `https://ovn.world/index.php?title=Sensorica`
  - `https://ovn.world/index.php?title=What_is_an_open_value_network%3F`
- IoPA context:
  - `https://www.internetofproduction.org/about-us`
  - `https://www.internetofproduction.org/initiatives`

## Helper artifacts created during analysis

To enable text-based analysis of PDFs, we extracted local PDF text to:

- **`.extracted_pep_master/`**: text dumps for the three PEP Master QA PDFs
  - `PEP Master - Regulatory Approval.txt`
  - `PEP Master - Design validation and certification - Trust-based economy.txt`
  - `PEP Master - Fabrication validation.txt`
- **`.extracted_make/`**: text dumps for the four mAkE deliverables
  - `mAkE_Deliverable_4.1 Skills.txt`
  - `mAkE_Deliverable_4.2-Skills_Maker_Passport_Prototype.txt`
  - `mAkE_Deliverable_4.3 Map of Machinery.txt`
  - `mAkE_Deliverable_4.4 Contracting System.txt`

## Notes on method (what we actually did)

- **Browser research**: used targeted web searches to ground definitions and QA framing, then wrote synthesis into `theory.md` and the org-specific reports.
- **PDF extraction**: used `pdftotext` to extract content into `.extracted_pep_master/` and `.extracted_make/` for search/quoting and faster navigation.
- **CSV analysis without pandas**: a `pandas` import failed (`ModuleNotFoundError`), so CSV parsing/aggregation was done using standard Python/CSV logic and manual summarization.
- **Evidence-first QA framing**: across all notes, QA is treated as a combination of **standards + documentation + traceability + verification + incentives/contracts**, rather than only end-of-line inspection.

## Quick navigation (recommended reading order)

1. `theory.md` (concepts + distributed QA stack)
2. `sensorica_production.md` (Sensorica/OVN practice + PEP Master as concrete implementation)
3. `make_production.md` (IoPA/mAkE infrastructure framing + contracting/QC model)
4. `qa.md` (direct comparison of the two QA models)
5. `sensorica_iopa/sensorica_iopa_qa_summary.md` (dependability model and living-systems synthesis)
6. `pep_master/pep_master_qa.md` (deep dive: regulated DIY/open hardware QA and trust chain)

