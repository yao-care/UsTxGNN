---
layout: default
title: Alpha -Tocopherol Dl- Ergocalciferol Phytonadione 
parent: Model Prediction Only (L5)
nav_order: 256
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Alpha -Tocopherol Dl- Ergocalciferol Phytonadione 
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **0** 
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

## Fat-Soluble Vitamins (A/D/E/K): No Repurposing Candidates Identified
{: .text-alpha }

## One-Sentence Summary

This entry represents a combination of four fat-soluble vitamins — DL-alpha-tocopherol (Vitamin E), ergocalciferol (Vitamin D2), phytonadione (Vitamin K1), and Vitamin A palmitate — typically co-administered in patients with fat malabsorption disorders.
The TxGNN model did not generate any repurposing predictions for this combination, most likely due to the absence of a DrugBank identifier and the multi-ingredient nature of the query string.
No clinical trial or literature evidence is available within this evaluation package, and the recommended action is **Hold** pending data remediation.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | None identified |
| TxGNN Prediction Score | N/A |
| Evidence Level | N/A — no predictions generated |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 3) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

<!-- review:begin us-lic-20261201h-alpha_-tocopherol_dl-_ergocalciferol_phytonadione_-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / Not available (no regulatory records found)" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-alpha_-tocopherol_dl-_ergocalciferol_phytonadione_-1 -->

---

## Why is This Prediction Reasonable?

No TxGNN repurposing predictions were generated for this entry. The most probable cause is that the query string consists of four distinct active ingredients separated by semicolons, with no associated DrugBank ID — preventing the system from mapping any single node in the knowledge graph.

Each component has a well-characterised physiological role: **Vitamin A palmitate** supports epithelial integrity, immune defence, and vision; **ergocalciferol (Vitamin D2)** regulates calcium/phosphate homeostasis and modulates innate immunity; **DL-alpha-tocopherol (Vitamin E)** functions as a lipid-soluble antioxidant protecting cell membranes from oxidative damage; and **phytonadione (Vitamin K1)** is an essential cofactor in the coagulation cascade (γ-carboxylation of clotting factors II, VII, IX, X). Together, this "ADEK" combination is a recognised clinical protocol for patients with chronic fat malabsorption (e.g., cystic fibrosis, cholestatic liver disease, short bowel syndrome).

Without a unified DrugBank identifier or TxGNN graph embedding, a formal mechanism-based repurposing analysis cannot be conducted at this stage.

---

## US Market Information

The data compiled for this report contain no FDA application (NDA, ANDA or BLA) for this product, only NDC listings, which are not FDA approval; the current status is shown in the Quick Overview.

<!-- review:begin us-lic-20261201h-alpha_-tocopherol_dl-_ergocalciferol_phytonadione_-2 -->

> **Review correction (2026-12-01)**: Originally stated: "No US NDA records were found for this specific four-component combination formulation." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-alpha_-tocopherol_dl-_ergocalciferol_phytonadione_-2 -->

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN pipeline produced zero predictions for this entry due to missing DrugBank mapping and the multi-ingredient query format; there is no evidence base on which to make a repurposing judgment.

**To proceed, the following is needed:**

- **Resolve DrugBank IDs** — query each component individually (DL-alpha-tocopherol, ergocalciferol, phytonadione, Vitamin A palmitate) to obtain graph-compatible identifiers
- **Re-run TxGNN prediction** — either per-component or by mapping the combination to a representative canonical entry
- **Obtain MOA data** — call DrugBank API for each ingredient to populate mechanism-of-action fields (currently listed as Data Gap DG002)
- **Download package insert** — retrieve the TFDA/FDA labelling PDF to resolve safety warnings and contraindications (Data Gap DG001)
- **Clarify product scope** — determine whether this combination exists as a single licensed product or as individually co-prescribed ingredients, as this affects regulatory pathway analysis

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “&#124; Original Indication &#124; Not available (no regulatory records…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “No US NDA records were found for this specific four-componen…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

