---
layout: default
title: Docusate
parent: Model Prediction Only (L5)
nav_order: 618
drugbank_id: DB11089
evidence_level: L5
indication_count: 2
monitor_inn: "DOCUSATE"
predicted_indications: ["Plummer-Vinson syndrome", "vitamin B12- and folate-independent constitutional megaloblastic anemia"]
last_modified_at: 2026-11-24
description: "Docusate: predicted new indication Plummer-Vinson syndrome (evidence level L5). In the US: no FDA-approved application; 335 OTC monograph/unapproved NDC listings"
---

# Docusate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Docusate: Plummer-Vinson syndrome
{: .text-alpha }

## One-Sentence Summary

Docusate is a stool-softening surfactant, originally used to treat constipation.
The TxGNN model predicts it may be effective for **Plummer-Vinson syndrome**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Plummer-Vinson syndrome |
| TxGNN Prediction Score | 0.9918 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 335) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of docusate as: Surfactant laxative ([ChEMBL CHEMBL1477036 (docusate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1477036), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, docusate is a stool-softening surfactant, and its efficacy in constipation is established. The data compiled for this report do not support a direct mechanistic link to Plummer-Vinson syndrome.

Plummer-Vinson syndrome combines iron deficiency anemia, dysphagia and esophageal webs. Docusate's listed original indications include iron deficiency anemia and related anemias, so the high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Docusate does not correct iron deficiency, esophageal webs or dysphagia.

At most, docusate could play a supportive role, such as easing constipation associated with oral iron therapy. That is not a repurposing indication.

A second prediction, vitamin B12- and folate-independent constitutional megaloblastic anemia (score 0.9915), was also evaluated. It likewise has no supporting trials or literature and no plausible pharmacologic rationale. Such conditions are typically driven by inherited defects in nucleotide synthesis or metabolism, so it is not pursued further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0113-0486 | good sense stool softener | L. Perrigo Company | Capsule, liquid filled | NDC listing, no FDA application (OTC monograph drug) |
| NDC 0121-0935 | Docusate Sodium | PAI Holdings, LLC dba PAI Pharma | Liquid | NDC listing, no FDA application (OTC monograph drug) |
| NDC 0121-1870 | Docusate Sodium | PAI Holdings, LLC dba PAI Pharma | Liquid | NDC listing, no FDA application (OTC monograph drug) |
| NDC 0132-0113 | Pedia-Lax | C.B. Fleet Company, Inc. | Liquid | NDC listing, no FDA application (OTC monograph drug) |
| NDC 0132-0402 | Fleet | C.B. Fleet Company, Inc. | Capsule, liquid filled | NDC listing, no FDA application (OTC monograph drug) |

Showing 5 of 335 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The drug is marketed in the US.

<!-- review:begin us-lic-20261106-docusate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The drug is marketed in the US, and 2 licenses are currently valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-docusate-1 -->

## Safety Considerations

- **Drug Interactions** (4 found; none rated major):
  - Lactulose: Moderate
  - Mineral oil: Moderate
  - Phenolphthalein: Moderate
  - Linaclotide: Minor
- **Knowledge-graph contraindication signals** (not label text): peptic ulcer disease, potassium deficiency disease, sickle cell anemia, hereditary persistence of fetal hemoglobin, primary hyperoxaluria, hereditary hemochromatosis, hemosiderosis, iron metabolism disease, Wilson disease, ulcerative colitis, inflammatory bowel disease, hemolytic anemia, appendicitis, chronic atrophic gastritis, Leber hereditary optic neuropathy, gastroenteritis.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials, no literature and no plausible mechanism. It most likely reflects shared anemia associations. Docusate is marketed in the US, and the label safety review is blocked by missing package insert data.

<!-- review:begin us-lic-20261106-docusate-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Docusate is marketed in the US with 2 valid licenses, and the label safety review is blocked by missing package insert data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-docusate-2 -->

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- FDA package insert warnings and contraindications
- Evidence of a plausible pharmacologic link to iron deficiency, esophageal webs or dysphagia
- Any clinical or preclinical study relevant to Plummer-Vinson syndrome
- Route compatibility and similarity-to-original-indication assessments (currently pending)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "and 2 licenses are currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "with 2 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1477036 (docusate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1477036) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

