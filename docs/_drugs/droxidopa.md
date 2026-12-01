---
layout: default
title: Droxidopa
parent: Model Prediction Only (L5)
nav_order: 631
evidence_level: L5
indication_count: 1
monitor_inn: "DROXIDOPA"
predicted_indications: ["variably protease-sensitive prionopathy"]
last_modified_at: 2026-11-20
description: "Droxidopa: predicted new indication Variably protease-sensitive prionopathy (evidence level L5). In the US: 17 FDA applications (12 active)"
---

# Droxidopa
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Droxidopa: Variably protease-sensitive prionopathy
{: .text-alpha }

## One-Sentence Summary

Droxidopa is an oral norepinephrine precursor, originally used for orthostatic hypotension and autonomic failure associated with Parkinson disease and multiple system atrophy.
The TxGNN model predicts it may be effective for **variably protease-sensitive prionopathy (VPSPr)**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Variably protease-sensitive prionopathy |
| TxGNN Prediction Score | 0.9933 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 17) |
| Number of FDA Applications | 17 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for droxidopa: "The exact mechanism of action of NORTHERA in the treatment of neurogenic orthostatic hypotension is unknown. NORTHERA is a synthetic amino acid analog that is directly metabolized to norepinephrine by dopa­-decarboxylase, which is extensively distributed throughout the body." ([DailyMed: Northera (droxidopa) prescribing information, Lundbeck Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2179f02c-48d7-48eb-8007-5ae43d8d16bc), label version 2019-07-01; accessed 2026-11-19.) Based on known pharmacology, droxidopa is a synthetic precursor of norepinephrine, converted by aromatic L-amino acid decarboxylase (DOPA decarboxylase). Its established role is in the noradrenergic system, where it helps treat neurogenic orthostatic hypotension in conditions such as Parkinson disease, multiple system atrophy and related autonomic failure.

The link to VPSPr is weak. VPSPr is a rare sporadic prion disease involving misfolded, partially protease-sensitive prion protein. Noradrenergic replacement does not target prion protein misfolding, aggregation or clearance, and no plausible mechanistic connection is documented.

The very high TxGNN score is a computational prediction from the TxGNN model (deep learning). It may reflect similarities the model learned between related diseases, such as droxidopa's neurodegenerative and parkinsonian indications and VPSPr, not biological evidence. No clinical or experimental data back it. At best, droxidopa could be considered for symptomatic management of autonomic dysfunction in a prion disease patient. That would not modify the disease and is unsupported by evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-droxidopa-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Ten authorizations are listed in total (all oral capsules, all cancelled); the five above are shown as the main ones." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-droxidopa-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA211726 | DROXIDOPA | ANNORA | Capsule; oral | Valid |
| ANDA211741 | DROXIDOPA | MSN PHARMS INC | Capsule; oral | Valid |
| ANDA211818 | DROXIDOPA | ZYDUS PHARMS | Capsule; oral | Valid |
| ANDA213033 | DROXIDOPA | BIONPHARMA | Capsule; oral | Valid |
| ANDA213911 | DROXIDOPA | ALKEM LABS LTD | Capsule; oral | Valid |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 32 interactions were identified. Those listed in the compiled data are mostly Moderate, with two Major:
  - **Major**: Cocaine (topical), Cocaine (nasal)
  - **Moderate** (examples): Epinephrine (including ophthalmic and topical forms), Ephedrine, Pseudoephedrine, Phenylephrine, Isometheptene, Diethylpropion, Phentermine, Fenfluramine, Mazindol, Methylene blue, Formoterol, Salbutamol, Indacaterol, Isoprenaline. Most are sympathomimetic or adrenergic agents, so additive pressor and cardiovascular effects are the main concern.

Please refer to the package insert for warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is model-only (evidence level L5) with no clinical trials or publications, and no plausible mechanistic link between noradrenergic replacement and prion protein pathology. The high TxGNN score alone is not enough to justify further investment. Package insert safety data are missing.

<!-- review:begin us-lic-20261106-droxidopa-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 10 valid licenses, but package insert safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-droxidopa-2 -->

**To proceed, the following is needed:**
- Mechanism of action data (MOA) and a credible hypothesis linking droxidopa to VPSPr pathology
- Preclinical evidence (for example, prion-infected cell or animal models) showing a disease-relevant effect
- FDA package insert warnings and contraindications, to complete the safety screening
- Clarification of the current regulatory and supply status
- Route and formulation compatibility assessment for the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Ten authorizations are listed in total (all oral capsules, all cancelled); the five above are shown as the main ones" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available from the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Northera (droxidopa) prescribing information, Lundbeck Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2179f02c-48d7-48eb-8007-5ae43d8d16bc) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

