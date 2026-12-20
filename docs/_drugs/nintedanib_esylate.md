---
layout: default
title: Nintedanib Esylate
parent: Model Prediction Only (L5)
nav_order: 1111
evidence_level: L5
indication_count: 3
drugbank_id: DB09079
monitor_inn: "Nintedanib"
predicted_indications: ["dermatofibrosarcoma protuberans", "liposarcoma", "ovarian myxoid liposarcoma"]
last_modified_at: 2026-12-20
description: "Nintedanib Esylate: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). In the US: 11 FDA applications (11 active)"
---

# Nintedanib Esylate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Nintedanib Esylate: Dermatofibrosarcoma protuberans
{: .text-alpha }

## One-Sentence Summary

Nintedanib esylate is an oral multi-target tyrosine kinase inhibitor that blocks PDGFR, FGFR and VEGFR signaling.
The TxGNN model predicts it may be useful for **dermatofibrosarcoma protuberans**,
but at present there are **0 registered clinical trials** and **1 publication** (a general review of PDGFR inhibitors, not direct evidence for nintedanib in this disease).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9915 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 11) |
| Authorization Number | 11 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for nintedanib esylate: "Nintedanib is a small molecule that inhibits multiple receptor tyrosine kinases (RTKs) and non-receptor tyrosine kinases (nRTKs). Nintedanib inhibits the following RTKs: platelet-derived growth factor receptor (PDGFR) α and β, fibroblast growth factor receptor (FGFR) 1-3, vascular endothelial growth factor receptor (VEGFR) 1-3, colony stimulating factor 1 receptor (CSF1R), and Fms-like tyrosine kinase-3 (FLT-3)." ([DailyMed: Nintedanib Capsules, 100 Mg And 150 Mg (nintedanib) prescribing information, EXELAN PHARMACEUTICALS INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60d8104e-cb6c-4f4f-8159-95ed57346ffa), label version 2026-04-21; accessed 2026-12-20.) Based on the known pharmacology of the drug class, nintedanib inhibits PDGFR alpha/beta, FGFR 1-3 and VEGFR 1-3.

Dermatofibrosarcoma protuberans (DFSP) is typically driven by a COL1A1-PDGFB fusion, which causes constitutive activation of PDGFR-beta. A drug that blocks PDGFR signaling therefore has a plausible mechanistic rationale in this tumour. The only supporting publication is a 2018 review of small-molecule PDGFR inhibitors in neoplastic disorders. It supports the pathway rationale but does not study nintedanib in DFSP.

Imatinib is the established PDGFR-targeted agent in DFSP, so nintedanib would need to show a differentiated benefit, for example in imatinib-resistant disease. Because no cited study directly addresses nintedanib in DFSP, the evidence level is L5 (model prediction with indirect pathway support only).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29408302](https://pubmed.ncbi.nlm.nih.gov/29408302/) | 2018 | Review | Pharmacological Research | Review of small-molecule PDGFR inhibitors in neoplastic disorders; supports the PDGFR pathway rationale but is not direct clinical evidence for nintedanib |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA212555 | NINTEDANIB ESYLATE | GLENMARK PHARMS LTD | Capsule; oral | Valid |
| ANDA212609 | NINTEDANIB ESYLATE | CIPLA | Capsule; oral | Valid |
| ANDA216915 | NINTEDANIB ESYLATE | SANDOZ | Capsule; oral | Valid |
| ANDA218472 | NINTEDANIB ESYLATE | HUMANWELL PURACAP | Capsule; oral | Valid |
| ANDA219227 | NINTEDANIB ESYLATE | APOTEX | Capsule; oral | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

These are 5 of the 11 valid US authorizations (1 NDA and 10 ANDAs); all are single-ingredient oral capsules.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high and the PDGFR-driven biology of DFSP is plausible, but no clinical trials or direct studies of nintedanib in this disease were identified. Imatinib is already an established targeted option, so a differentiated role for nintedanib has not been shown.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking data gap for safety screening)
- Detailed mechanism of action data
- Preclinical or clinical data of nintedanib in DFSP, particularly in imatinib-resistant disease
- Comparison with imatinib to define a differentiated benefit

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nintedanib Capsules, 100 Mg And 150 Mg (nintedanib) prescribing information, EXELAN PHARMACEUTICALS INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60d8104e-cb6c-4f4f-8159-95ed57346ffa) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

