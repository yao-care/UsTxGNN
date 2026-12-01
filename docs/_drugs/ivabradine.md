---
layout: default
title: Ivabradine
parent: Model Prediction Only (L5)
nav_order: 820
evidence_level: L5
indication_count: 6
monitor_inn: "IVABRADINE"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-11-24
description: "Ivabradine: predicted new indication Hypertrichosis (disease) (evidence level L5). In the US: 8 FDA applications (6 active)"
---

# Ivabradine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Ivabradine: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Ivabradine is a heart-rate-lowering drug that selectively inhibits the HCN channel (If current) in the sinoatrial node. The TxGNN model predicts it may be effective for **hypertrichosis**, but **no clinical trials and no publications** currently support this direction. The prediction rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 8) |
| Number of FDA Applications | 8 (active: 6) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ivabradine: "Corlanor blocks the hyperpolarization-activated cyclic nucleotide-gated (HCN) channel responsible for the cardiac pacemaker I f current, which regulates heart rate. In clinical electrophysiology studies, the cardiac effects were most pronounced in the sinoatrial (SA) node, but prolongation of the AH interval has occurred as has PR interval prolongation." ([DailyMed: Corlanor (ivabradine) prescribing information, Amgen Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=92018a65-38f6-45f7-91d4-a34921b81d0d), label version 2026-11-09; accessed 2026-11-19.) Ivabradine is generally known as a selective inhibitor of the HCN channel (If current) in the sinoatrial node, which lowers heart rate.

For the predicted indication, **no established mechanistic link** to hair growth regulation was identified. HCN channel expression in hair follicles is speculative and unsupported by the available data. The high score (0.9979) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top predictions show the same pattern: Ambras-type hypertrichosis (0.9972), a malformation syndrome with a dental/periodontal component (0.9972), Dandy-Walker malformation syndromes (0.9970), isolated genetic hair shaft abnormality (0.9969), and nephrogenic syndrome of inappropriate antidiuresis (0.9908). Each is a genetic or developmental condition with no plausible link to HCN channel inhibition and no supporting trials or publications.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The data compiled for this report contain no approved indication text for any of them.

<!-- review:begin us-lic-20261105-ivabradine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All seven authorizations are valid. The data compiled for this report contain no approved indication text for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-ivabradine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA213276 | IVABRADINE HYDROCHLORIDE | BIONPHARMA | Tablet; oral | Valid |
| ANDA213366 | IVABRADINE HYDROCHLORIDE | ANNORA PHARMA | Tablet; oral | Valid |
| ANDA213442 | IVABRADINE HYDROCHLORIDE | ZYDUS PHARMS | Tablet; oral | Valid |
| ANDA213483 | IVABRADINE HYDROCHLORIDE | MSN | Tablet; oral | Valid |
| ANDA214051 | IVABRADINE HYDROCHLORIDE | INGENUS PHARMS LLC | Tablet; oral | Valid |

Showing 5 of 8 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in total. The 20 listed in the data include several **Major** interactions:
  - Aprepitant, clarithromycin, cobicistat, clotrimazole (CYP3A4-related agents)
  - Dolasetron, palonosetron, granisetron, ondansetron, cisapride, levofloxacin, papaverine (agents associated with QT prolongation or rhythm effects)
  - **Moderate** interactions include famotidine, ranitidine, cimetidine, nizatidine, dexamethasone, miconazole, metreleptin and troglitazone.

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is computational only (Evidence Level L5). There are no clinical trials or publications, and no plausible mechanistic link between HCN channel inhibition and hair growth.

<!-- review:begin us-lic-20261106-ivabradine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no clinical trials or publications, no plausible mechanistic link between HCN channel inhibition and hair growth, and the drug is marketed with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ivabradine-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Preclinical evidence of HCN channel involvement in hair follicle biology or the predicted conditions
- Assessment of route compatibility (oral drug versus a likely topical need for hair conditions)
- Review of the benefit-risk profile, given that ivabradine lowers heart rate and carries major interaction risks

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All seven authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Corlanor (ivabradine) prescribing information, Amgen Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=92018a65-38f6-45f7-91d4-a34921b81d0d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

