---
layout: default
title: Tapentadol
parent: Model Prediction Only (L5)
nav_order: 1200
evidence_level: L5
indication_count: 2
monitor_inn: "TAPENTADOL"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
last_modified_at: 2026-11-24
description: "Tapentadol: predicted new indication Migraine disorder (evidence level L5). In the US: 7 FDA applications (5 active)"
---

# Tapentadol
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

## Tapentadol: Migraine disorder
{: .text-alpha }

## One-Sentence Summary

Tapentadol is an opioid analgesic. The data compiled for this report do not list a specific approved indication for it.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are currently **0 clinical trials** and **no directly supporting publications**.
The prediction is model-based only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 7) |
| Number of FDA Applications | 7 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for tapentadol: "Tapentadol is a centrally-acting synthetic analgesic. The exact mechanism of action is unknown. Although the clinical relevance is unclear, preclinical studies have shown that tapentadol is a mu-opioid receptor (MOR) agonist and a norepinephrine reuptake inhibitor (NRI)." ([DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d), label version 2025-12-30; accessed 2026-11-19.) Based on general pharmacology, tapentadol is a mu-opioid receptor agonist that also inhibits norepinephrine reuptake. Both actions modulate central pain pathways, which gives a plausible but unverified link to migraine pain.

The prediction should be interpreted cautiously. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Opioids are generally not recommended for routine migraine treatment because of the risks of medication-overuse headache, chronification, and dependence. This link rests on general pharmacology, not on data supplied for this report.

The two other predictions are weaker still:
- **Migraine with brainstem aura** (score 0.9957): no trials or literature. It likely reflects the same network proximity as the parent migraine term, and no subtype-specific rationale is supported.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature is currently available for the top prediction (migraine disorder). Neither provides evidence of tapentadol efficacy.

<!-- review:begin us-lic-20261105-tapentadol-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All three US authorizations are valid, and no indication text is recorded for them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-tapentadol-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33689517](https://pubmed.ncbi.nlm.nih.gov/33689517/) | 2021 | Review | Expert Opinion on Pharmacotherapy | Reviews whether NSAIDs and acetaminophen can replace opioids for acute pain, amid the opioid overdose crisis. Not specific to migraine or tapentadol. |
| [29760569](https://pubmed.ncbi.nlm.nih.gov/29760569/) | 2018 | Cohort | Drug, Healthcare and Patient Safety | Opioids are not recommended for routine migraine treatment because of medication-overuse headache and dependence risks. Describes the FDA's 2016 warning on serotonin syndrome when opioids are combined with triptans or serotonergic antidepressants (SSRIs/SNRIs). |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA214378 | TAPENTADOL HYDROCHLORIDE | EPIC PHARMA LLC | Tablet; oral | Valid |
| ANDA219119 | TAPENTADOL HYDROCHLORIDE | NOVITIUM PHARMA | Solution; oral | Valid |
| ANDA220865 | TAPENTADOL HYDROCHLORIDE | MSN | Tablet; oral | Valid |
| NDA022304 | NUCYNTA | COLLEGIUM PHARM INC | Tablet; oral | Valid |
| NDA200533 | NUCYNTA ER | COLLEGIUM PHARM INC | Tablet, extended release; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

**Drug Interactions**: The interaction query returned 100 interacting drugs in total. Major-level interactions among those listed include:
- Bupropion
- Morphine
- Lorcaserin
- Diethylpropion
- Dolasetron
- Palonosetron
- Phentermine

Moderate-level interactions include epinephrine, hyoscyamine, atropine, glycopyrronium, dicyclomine, naloxone, eluxadoline, dronabinol, and nabilone.

For migraine specifically, the literature highlights a serotonergic interaction risk when opioids are used with triptans or SSRIs/SNRIs. Tapentadol's norepinephrine reuptake inhibition adds to this consideration.

Please refer to the package insert for warnings and contraindications, which were not available in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is model-based only (L5), with no clinical trials and no literature showing tapentadol efficacy in migraine. Opioids are not recommended for routine migraine care. The serotonergic interaction signal adds further concern.

<!-- review:begin us-lic-20261106-tapentadol-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Opioids are not recommended for routine migraine care, and the drug is marketed in the US (3 of 3 licenses valid)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tapentadol-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Original approved indication, which is missing from the authorization records
- Preclinical or clinical evidence of tapentadol efficacy in migraine
- Assessment of medication-overuse headache and dependence risk against existing migraine therapies
- Route and formulation compatibility assessment

<!-- review:begin us-lic-20261106-tapentadol-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Route and formulation compatibility assessment, since all current oral products are cancelled" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tapentadol-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All three US authorizations are valid, and no indication text is recorded for them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "since all current oral products are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(3 of 3 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

