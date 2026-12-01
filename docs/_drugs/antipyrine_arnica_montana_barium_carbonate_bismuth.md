---
layout: default
title: Antipyrine Arnica Montana Barium Carbonate Bismuth
parent: Model Prediction Only (L5)
nav_order: 367
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Antipyrine Arnica Montana Barium Carbonate Bismuth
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

## Multi-Ingredient Homeopathic Formula: No Drug Repurposing Predictions Generated
{: .text-alpha }

> **Ingredients**: Antipyrine · Arnica Montana · Barium Carbonate · Bismuth Subnitrate · Calcium Fluoride · Delphinium Staphisagria Seed · Hypericum Perforatum · Iron · Matricaria Chamomilla · Plantago Major · Sepia Officinalis Juice · Spigelia Anthelmia · Strychnos Nux-Vomica Seed · Veratrum Album Root

---

## One-Sentence Summary

This product is a complex mixture of 14 components spanning a synthetic analgesic (antipyrine), homeopathic botanicals, and mineral preparations.
The TxGNN model did not generate any repurposing predictions for this compound, most likely because no recognized DrugBank identifier could be resolved for the multi-ingredient entry as a whole.
Without a prediction target and with all regulatory and safety fields absent, no evidence-level evaluation can be conducted at this time.

<!-- review:begin us-lic-20261201s-antipyrine_arnica_montana_barium_carbonate_bismuth-1 -->

> **Review correction (2026-12-01)**: Originally stated: "This product is a complex mixture of 14 components spanning a synthetic analgesic (antipyrine), homeopathic botanicals, and mineral preparations, with no formal market registration found in the evaluated jurisdiction." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-antipyrine_arnica_montana_barium_carbonate_bismuth-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | No predictions generated |
| TxGNN Prediction Score | N/A |
| Evidence Level | Below L5 — TxGNN produced no output for this entry |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

<!-- review:begin us-lic-20261201h-antipyrine_arnica_montana_barium_carbonate_bismuth-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / No licensed indications on record" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-antipyrine_arnica_montana_barium_carbonate_bismuth-1 -->

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No DrugBank ID could be resolved for this multi-ingredient homeopathic preparation, preventing TxGNN from generating any repurposing candidates; combined with absent safety data, there is no actionable basis to proceed.

<!-- review:begin us-lic-20261201s-antipyrine_arnica_montana_barium_carbonate_bismuth-2 -->

> **Review correction (2026-12-01)**: Originally stated: "combined with zero market registrations and absent safety data, there is no actionable basis to proceed." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-antipyrine_arnica_montana_barium_carbonate_bismuth-2 -->

**To proceed, the following is needed:**

- **Ingredient decomposition**: Identify which component(s) should serve as the primary active ingredient and resolve a corresponding DrugBank ID (e.g., Antipyrine → DB04946; Hypericum Perforatum → DB01070)
- **Mechanism of action (MOA)**: Retrieve pharmacological mechanism for the lead component via DrugBank API — currently a High-severity data gap (DG002)
- **Original indication**: Clarify the approved therapeutic use in at least one reference jurisdiction
- **Safety data**: Download and parse the product package insert to fill the Blocking-severity gap on warnings and contraindications (DG001)
- **Re-run TxGNN**: Once a single INN or DrugBank ID is confirmed, resubmit as a single-ingredient query to obtain a valid prediction score and ranked indication list

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “no formal market registration” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “zero market registrations” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “&#124; Original Indication &#124; No licensed indications on record &#124;…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

