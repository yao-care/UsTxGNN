---
layout: default
title: Mirtazapine
parent: Model Prediction Only (L5)
nav_order: 934
evidence_level: L5
indication_count: 3
monitor_inn: "MIRTAZAPINE"
predicted_indications: ["Ohdo syndrome and variants", "blepharophimosis - intellectual disability syndrome, Ohdo type", "benign paroxysmal torticollis of infancy"]
last_modified_at: 2026-11-20
description: "Mirtazapine: predicted new indication Ohdo syndrome and variants (evidence level L5). In the US: 26 FDA applications (14 active)"
---

# Mirtazapine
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

## Mirtazapine: Ohdo syndrome and variants
{: .text-alpha }

## One-Sentence Summary

Mirtazapine is an antidepressant, originally used for depressive disorders and anxiety disorder.
The TxGNN model predicts it may be effective for **Ohdo syndrome and variants**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ohdo syndrome and variants |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 26) |
| Number of FDA Applications | 26 (active: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for mirtazapine: "The mechanism of action of mirtazapine for the treatment of major depressive disorder, is unclear. However, its efficacy could be mediated through its activity as an antagonist at central presynaptic α 2 -adrenergic inhibitory autoreceptors and heteroreceptors and enhancing central noradrenergic and serotonergic activity." ([DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887), label version 2025-08-06; accessed 2026-11-19.) Mirtazapine is generally described as a noradrenergic and serotonergic modulator, and its efficacy in depression and anxiety is established. However, the data compiled for this report contain no mechanistic link to the predicted indication.

Ohdo syndrome (a KAT6B-related condition) is a rare genetic neurodevelopmental disorder. No known pathway connects mirtazapine's pharmacology to its underlying pathophysiology. Any connection would be speculative and possibly limited to symptom-level effects (for example, sleep or appetite), and nothing in the data supports even that.

The score is very high (0.9942), but it is a model prediction only. Two other top predictions are also weak:
- **Blepharophimosis - intellectual disability syndrome, Ohdo type** (score 0.9911): this appears to be a closely related or duplicate disease concept to the top prediction. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be counted as independent evidence.
- **Benign paroxysmal torticollis of infancy** (score 0.9911): this is a paroxysmal movement disorder of infancy, often considered migraine-related. Mirtazapine has been discussed for migraine prophylaxis or nausea, which is a hypothetical connection at best. No trial or publication supports it, and using mirtazapine in infants would raise significant safety concerns.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076119 | MIRTAZAPINE | TEVA | Tablet; oral | Valid |
| ANDA076122 | MIRTAZAPINE | MYLAN | Tablet; oral | Valid |
| ANDA076219 | MIRTAZAPINE | CHARTWELL RX | Tablet; oral | Valid |
| ANDA076541 | MIRTAZAPINE | SUN PHARM INDS INC | Tablet; oral | Valid |
| ANDA076921 | MIRTAZAPINE | AUROBINDO | Tablet; oral | Valid |

Showing 5 of 26 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All are oral products.

<!-- review:begin us-lic-20261106-mirtazapine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Seven licenses were found in total; the five above are shown. All are oral products, and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-mirtazapine-1 -->

## Safety Considerations

Package insert warnings and contraindications were not available for this report, so please refer to the package insert for label-based safety information.

**Contraindication signals from the knowledge graph (not label text):** The knowledge graph links mirtazapine to the following conditions as contraindications. They should be verified against the official label:
- **Cardiovascular and cerebrovascular:** orthostatic hypotension, hypotensive disorder, postural orthostatic tachycardia syndrome, multiple system atrophy, stroke, cerebrovascular disorder, cerebral infarction, myocardial infarction, coronary thrombosis
- **Neurological and psychiatric:** epilepsy, manic bipolar affective disorder, serotonin syndrome, drug-induced akathisia
- **Haematological:** neutropenia, agranulocytosis, hemoglobinopathy
- **Metabolic, hepatic and renal:** hypertriglyceridemia, obesity (including monogenic obesity), liver disease, gallbladder disease, impaired renal function

**Drug interactions:** 100 interactions were recorded; 20 are listed in the data compiled for this report. Major-level interactions include:
- Bupropion
- Lorcaserin
- Dolasetron
- Palonosetron

Moderate-level interactions include famotidine, loperamide, aprepitant, morphine, dexamethasone, cimetidine, clarithromycin, levofloxacin and others.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no clinical trials, no literature and no supported mechanistic link (Evidence Level L5). The second prediction is likely a duplicate of the first. The third would involve infant use with no pediatric data. In addition, the safety data are incomplete.

<!-- review:begin us-lic-20261106-mirtazapine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, mirtazapine is marketed in the US with 7 valid licenses, and the safety data are incomplete." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-mirtazapine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data for mirtazapine, to assess any plausible link to KAT6B-related or paroxysmal movement disorders
- Package insert warnings and contraindications, to complete safety screening
- Preclinical or case-level evidence supporting the predicted indication
- Confirmation of whether the two Ohdo-related predictions are the same disease concept
- Pediatric safety data, if benign paroxysmal torticollis of infancy is pursued
- Clarification of the current US market status and available formulations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Seven licenses were found in total; the five above are shown. , and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

