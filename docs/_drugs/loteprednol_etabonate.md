---
layout: default
title: Loteprednol Etabonate
parent: Model Prediction Only (L5)
nav_order: 873
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Loteprednol Etabonate: predicted new indication Conjunctival folliculosis (evidence level L5). Approved use: Uveitis and other ocular inflammatory conditions (including atopic…"
monitor_inn: "LOTEPREDNOL ETABONATE"
predicted_indications: ["conjunctival folliculosis", "serous conjunctivitis except viral", "chronic follicular conjunctivitis", "parasitic conjunctivitis", "pseudomembranous conjunctivitis", "Angelucci syndrome", "acute hemorrhagic conjunctivitis", "acute contagious conjunctivitis", "otitis externa"]
---

# Loteprednol Etabonate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Loteprednol Etabonate: From Allergic and Inflammatory Eye Disease to Conjunctival Folliculosis
{: .text-alpha }

## One-Sentence Summary

Loteprednol etabonate is a topical corticosteroid originally used for inflammatory and allergic eye conditions such as uveitis, atopic and vernal conjunctivitis, and rosacea.
The TxGNN model predicts it may be effective for **conjunctival folliculosis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Uveitis and other ocular inflammatory conditions (including atopic, vernal and papillary conjunctivitis) |
| Predicted New Indication | Conjunctival folliculosis |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 23) |
| Number of FDA Applications | 23 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for loteprednol etabonate: "Loteprednol etabonate is a corticosteroid. Corticosteroids have been shown to inhibit the inflammatory response to a variety of inciting agents. They inhibit the edema, fibrin deposition, capillary dilation, leukocyte migration, capillary proliferation, fibroblast proliferation, deposition of collagen, and scar formation associated with inflammation." ([DailyMed: Lotemax Sm (loteprednol etabonate) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f9477b5-699f-4d3b-b9a6-0cc238266237), label version 2026-03-31; accessed 2026-11-19.) Based on known information, loteprednol etabonate is a topical corticosteroid with anti-inflammatory activity. Its efficacy in allergic and inflammatory conjunctival disease (atopic, vernal and papillary conjunctivitis) is established, so it may be mechanistically applicable to other conjunctival conditions.

However, the mechanistic rationale for conjunctival folliculosis is weak. Folliculosis is generally a benign, often non-inflammatory follicular change, so an anti-inflammatory steroid has little to treat. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions are also conjunctival conditions (serous conjunctivitis, chronic follicular conjunctivitis, parasitic conjunctivitis, pseudomembranous conjunctivitis, acute hemorrhagic conjunctivitis, rosacea conjunctivitis, acute contagious conjunctivitis). Many of these are infectious, where a steroid alone may worsen disease. Of the group, rosacea conjunctivitis is the most coherent extension, since rosacea and ocular inflammation are already among the original indications. It is rated "Research Question" at evidence level L4 (indirect, by indication adjacency).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature was found for the top-ranked prediction, conjunctival folliculosis. One indirectly related paper was retrieved for a lower-ranked prediction (pseudomembranous conjunctivitis):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40638366](https://pubmed.ncbi.nlm.nih.gov/40638366/) | 2025 | Comparative study | Ocular Immunology and Inflammation | PCR-based comparison of topical ganciclovir, povidone-iodine, and combinations with loteprednol etabonate for viral load reduction in adenoviral conjunctivitis. Indirect context only; the role of loteprednol was not confirmed from the available data. |

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). Main entries:

<!-- review:begin us-lic-20261106-loteprednol_etabonate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 14 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-loteprednol_etabonate-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA207609 | LOTEPREDNOL ETABONATE | SENTISS | Suspension/drops; ophthalmic | Valid |
| ANDA212080 | LOTEPREDNOL ETABONATE | SENTISS | Gel; ophthalmic | Valid |
| ANDA212450 | LOTEPREDNOL ETABONATE | SUN PHARM | Suspension/drops; ophthalmic | Valid |
| ANDA215203 | LOTEPREDNOL ETABONATE | PADAGIS US | Suspension/drops; ophthalmic | Valid |
| ANDA215204 | LOTEPREDNOL ETABONATE | PADAGIS US | Suspension/drops; ophthalmic | Valid |

Showing 5 of 23 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The remaining entries are generic (ANDA) applications from Amneal, Armas, NorthStar, Padagis and Lupin, in suspension/drops, suspension, and gel forms.

## Safety Considerations

- **Conditions flagged as contraindications in the knowledge graph** (not taken from label text): ocular hypertension, glaucoma, herpes simplex virus keratitis, fungal eye infection, viral eye infection, ocular tuberculosis, and ophthalmic herpes zoster.
- **Drug Interactions**: 30 potential interactions were recorded, none with a severity grade. Examples include pantoprazole, doxycycline, omeprazole, triamcinolone, prednisone, simvastatin, warfarin, clopidogrel, hydroxychloroquine and ibuprofen. Clinical significance cannot be judged from this data.
- **Relevance to the predictions**: Several predicted indications are infectious (parasitic, viral, acute contagious conjunctivitis). These overlap with the contraindicated infection types above, and steroids may worsen or prolong infection.

For label warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for conjunctival folliculosis rests on model score alone (L5). There are no trials or literature, and the condition is largely benign and non-inflammatory.

<!-- review:begin us-lic-20261106-loteprednol_etabonate-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no trials or literature, the condition is largely benign and non-inflammatory, and the drug is marketed in the US with 14 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-loteprednol_etabonate-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Clinical rationale for treating folliculosis
- Confirmation of whether any valid US marketing authorization exists or would need to be re-established
- Route and formulation compatibility assessment for the proposed indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 14 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 14 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lotemax Sm (loteprednol etabonate) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f9477b5-699f-4d3b-b9a6-0cc238266237) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

