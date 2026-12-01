---
layout: default
title: Cevimeline
parent: Model Prediction Only (L5)
nav_order: 517
evidence_level: L5
indication_count: 4
monitor_inn: "CEVIMELINE"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature"]
last_modified_at: 2026-11-24
description: "Cevimeline: predicted new indication Hypertrichosis (disease) (evidence level L5). In the US: 11 FDA applications (10 active)"
---

# Cevimeline
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Cevimeline: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Cevimeline is an oral muscarinic agonist that stimulates saliva production. It has been used for dry mouth in Sjögren's syndrome, although the US licence data compiled for this report contain no approved-indication text.
The TxGNN model predicts it may be effective for **hypertrichosis**, but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 11) |
| Number of FDA Applications | 11 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for cevimeline: "Cevimeline is a cholinergic agonist which binds to muscarinic receptors. Muscarinic agonists in sufficient dosage can increase secretion of exocrine glands, such as salivary and sweat glands and increase tone of the smooth muscle in the gastrointestinal and urinary tracts." ([DailyMed: cevimeline hydrochloride prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8da082f8-a6a3-46b3-8405-fbc4c220e60b), label version 2026-10-05; accessed 2026-11-19.) Based on general pharmacology, cevimeline is a muscarinic M1/M3 receptor agonist that increases exocrine gland secretion. Its efficacy in dry mouth is the basis of its original use.

No plausible mechanistic link between muscarinic agonism and hair follicle cycling or hypertrichosis is established in the available data. The high score (0.9926) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No trial or publication backs it. Because the original mechanism data are missing, the prediction cannot be cross-checked against them.

The other top predictions are similarly weak:
- **Ambras type hypertrichosis universalis congenita** (0.9908): a rare genetic disorder tied to chromosome 8q22 rearrangements affecting TRPS1 regulation. A drug is unlikely to correct this defect, and the prediction probably reflects network proximity to the broader hypertrichosis node.
- **Malformation syndrome with odontal and/or periodontal component** (0.9907): increased salivation could at best give symptomatic oral relief, without addressing the developmental defect.
- **Syndrome with a Dandy-Walker malformation as major feature** (0.9906): cevimeline's peripheral action has no recognized way to modify cerebellar development. This score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The approved-indication text is not available in the compiled data.

<!-- review:begin us-lic-20261106-cevimeline-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All eight US authorisations are oral capsules and all are listed as cancelled. The approved-indication text is not available in the compiled data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-cevimeline-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091591 | CEVIMELINE HYDROCHLORIDE | HIKMA | Capsule; oral | Valid |
| ANDA203775 | CEVIMELINE HYDROCHLORIDE | RISING | Capsule; oral | Valid |
| ANDA204746 | CEVIMELINE HYDROCHLORIDE | NOVEL LABS INC | Capsule; oral | Valid |
| ANDA206808 | CEVIMELINE HYDROCHLORIDE | MACLEODS PHARMS | Capsule; oral | Valid |
| ANDA215056 | CEVIMELINE HYDROCHLORIDE | AUROBINDO PHARMA | Capsule; oral | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

- **Disease contraindications from the knowledge graph** (derived from the TxGNN knowledge graph, not from label text): asthma (including intrinsic and allergic asthma), bronchitis, myocardial infarction and coronary thrombosis, sudden cardiac arrest, heart conduction disease, angle-closure glaucoma, iritis, nephrolithiasis, cholelithiasis and cholecystitis, cholangitis (including sclerosing forms), hemoglobinopathy, acute urate nephropathy, and night-blindness disorders.
- **Drug Interactions**: 100 interactions were found; the first 20 reviewed are mostly moderate.
  - Anticholinergics (likely pharmacodynamic opposition): atropine (including ophthalmic), hyoscyamine, glycopyrronium (including topical), clidinium, dicyclomine, mepenzolate, methscopolamine.
  - Other moderate interactions: bupropion, aprepitant, lorcaserin, fenfluramine, dexfenfluramine, cimetidine, clarithromycin, clotrimazole, eliglustat, glycerol phenylbutyrate.
  - Minor: dexamethasone.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications and no plausible mechanistic link. The evidence level is L5.

<!-- review:begin us-lic-20261106-cevimeline-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is currently marketed in the US (8 of 8 licenses valid)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-cevimeline-2 -->

**To proceed, the following is needed:**
- Label warnings and contraindications from the FDA package insert (a blocking gap for safety screening)
- Mechanism of action data for cevimeline
- Preclinical evidence that muscarinic signalling affects hair follicle biology
- Route and formulation compatibility assessment for the proposed indication
- A review of the knowledge-graph contraindications (cardiopulmonary, glaucoma, biliary and renal) against the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All eight US authorisations are oral capsules and all are listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(8 of 8 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: cevimeline hydrochloride prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8da082f8-a6a3-46b3-8405-fbc4c220e60b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

