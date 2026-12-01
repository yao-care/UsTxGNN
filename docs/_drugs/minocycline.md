---
layout: default
title: Minocycline
parent: Model Prediction Only (L5)
nav_order: 932
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "MINOCYCLINE"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis"]
description: "Minocycline: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). In the US: 41 FDA applications (23 active)"
---

# Minocycline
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

## Minocycline: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Minocycline is a tetracycline-class antibiotic, originally used for infections such as urinary tract infection, bronchitis, gonorrhea and periodontitis, as well as acne.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 41) |
| Number of FDA Applications | 41 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for minocycline: "The mechanism of action of ARESTIN as an adjunct to scaling and root planing procedures for reduction of pocket depth in patients with adult periodontitis is unknown." ([DailyMed: Arestin (minocycline hydrochloride) prescribing information, OraPharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8515df41-1936-4f3b-86ba-d2bb2a8441fb), label version 2024-05-31; accessed 2026-11-19.) Based on known information, minocycline is a tetracycline-class antibiotic. Its efficacy in bacterial infections and acne is established, and mechanistically it may be applicable to inflammatory eye-surface disease.

From general pharmacology knowledge (not from the data compiled for this report), minocycline has two properties that could be relevant to the ocular surface. It has anti-inflammatory activity and inhibits matrix metalloproteinases (MMPs), enzymes involved in tissue breakdown. It also acts against bacteria. Both could in principle help in a condition with inflammation and surface damage of the cornea and conjunctiva.

This link is hypothetical. Without mechanism data or any supporting studies, it needs independent validation. A second prediction, exposure keratitis (score 0.9920), follows a similar rationale and has the same lack of evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-minocycline-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 8 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-minocycline-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA063009 | MINOCYCLINE HYDROCHLORIDE | ZYDUS | Capsule; oral | Valid |
| ANDA063011 | MINOCYCLINE HYDROCHLORIDE | ZYDUS | Capsule; oral | Valid |
| ANDA063065 | MINOCYCLINE HYDROCHLORIDE | WATSON LABS | Capsule; oral | Valid |
| ANDA063181 | MINOCYCLINE HYDROCHLORIDE | WATSON LABS TEVA | Capsule; oral | Valid |
| ANDA065005 | MINOCYCLINE HYDROCHLORIDE | IMPAX LABS | Capsule; oral | Valid |

Showing 5 of 41 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (these are model-graph associations, not package insert text): kidney disease, pyoureter, liver disease, gallbladder disease, *Clostridium difficile* colitis, perinatal necrotizing enterocolitis, pseudotumor cerebri, intracranial hypertension, and dyskinesia of esophagus.
- **Drug Interactions**: 100 interactions were found in total. Examples among those listed:
  - **Major**: isotretinoin, acitretin
  - **Moderate**: ethinylestradiol, amoxicillin, ampicillin, aminolevulinic acid (topical), sodium citrate, calcium phosphate, calcium acetate, balsalazide, bismuth subcitrate potassium, cannabidiol, asparaginase products, brentuximab vedotin
  - **Minor**: acetazolamide, hydrochlorothiazide, amiloride, bumetanide

<!-- review:begin us-lic-20261106-minocycline-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Three more cancelled ANDAs (ANDA063065, ANDA065436, ANDA091424) are not shown." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-minocycline-1 -->

Package insert warnings and contraindications were not available. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no clinical trials or literature behind it (Evidence Level L5). There is also no mechanism data. There is not enough basis to move forward.

<!-- review:begin us-lic-20261106-minocycline-3 -->

> **Review correction (2026-12-01)**: Originally stated: "There is also no mechanism data. The drug is marketed in the US, with 8 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-minocycline-3 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications, to allow safety screening
- Detailed mechanism of action data
- Preclinical or clinical evidence in punctate epithelial keratoconjunctivitis
- An assessment of route and formulation, since an ocular formulation would be needed and none of the listed products is for the eye
- Clarification of the regulatory status

<!-- review:begin us-lic-20261106-minocycline-4 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory status, since the drug is marketed in the US with 8 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-minocycline-4 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Three more cancelled ANDAs (ANDA063065, ANDA065436, ANDA091424) are not shown" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 8 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 8 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 8 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Arestin (minocycline hydrochloride) prescribing information, OraPharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8515df41-1936-4f3b-86ba-d2bb2a8441fb) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

