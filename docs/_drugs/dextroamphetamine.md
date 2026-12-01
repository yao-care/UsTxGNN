---
layout: default
title: Dextroamphetamine
parent: Model Prediction Only (L5)
nav_order: 598
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "DEXTROAMPHETAMINE"
predicted_indications: ["faciodigitogenital syndrome", "specific developmental disorder", "chondromyxoid fibroma", "multiple system atrophy", "variably protease-sensitive prionopathy", "postural orthostatic tachycardia syndrome", "trichotillomania"]
description: "Dextroamphetamine: predicted new indication Faciodigitogenital syndrome (evidence level L5). In the US: 87 FDA applications (47 active)"
---

# Dextroamphetamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Dextroamphetamine: Faciodigitogenital syndrome
{: .text-alpha }

## One-Sentence Summary

Dextroamphetamine is a central nervous system stimulant, originally used to treat attention deficit hyperactivity disorder (ADHD) and narcolepsy.
The TxGNN model predicts it may be effective for **Faciodigitogenital Syndrome** (Aarskog-Scott syndrome), but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction. It is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Faciodigitogenital syndrome |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 47 of 87) |
| Number of FDA Applications | 87 (active: 47) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for dextroamphetamine: "Amphetamines are noncatecholamine, sympathomimetic amines with CNS stimulant activity. Peripheral actions include elevations of systolic and diastolic blood pressures and weak bronchodilator and respiratory stimulant action." ([DailyMed: Dextroamphetamine Sulfate Extended-Release (dextroamphetamine sulfate) prescribing information, SpecGx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69c40af8-3710-46bf-bd3d-137fe5eea23e), label version 2025-12-08; accessed 2026-11-19.) Based on known information, dextroamphetamine is a stimulant whose efficacy in ADHD and narcolepsy is established, and it is generally understood to increase catecholamine (dopamine and norepinephrine) activity in the brain.

Faciodigitogenital syndrome (Aarskog-Scott syndrome) is an X-linked developmental disorder caused by FGD1 variants. It often involves ADHD-like behavioral features. Dextroamphetamine might plausibly address those symptoms, but this link is inferred. The data compiled for this report contain no supporting studies, and the high score reflects a TxGNN model (deep learning) prediction rather than clinical findings.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040361 | DEXTROAMPHETAMINE SULFATE | BARR | Tablet; oral | Valid |
| ANDA040436 | DEXTROAMPHETAMINE SULFATE | SPECGX LLC | Tablet; oral | Valid |
| ANDA040776 | DEXTROAMPHETAMINE SULFATE | PRASCO | Solution; oral | Valid |
| ANDA076353 | DEXTROAMPHETAMINE SULFATE | SPECGX LLC | Capsule, extended release; oral | Valid |
| ANDA090533 | DEXTROAMPHETAMINE SULFATE | AZURITY | Tablet; oral | Valid |

Showing 5 of 87 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** hypertension and other cardiovascular disease (coronary artery disease, myocardial infarction, stroke, arteriosclerosis, heart conduction disease, sudden cardiac arrest), epilepsy, psychiatric disorders (bipolar disorder, psychotic disorders, schizophreniform and schizoaffective disorders), glaucoma, hyperthyroidism (including Graves disease), anorexia nervosa, hemoglobinopathy, and substance abuse or dependence.
- **Drug Interactions:** 62 interactions are recorded. Examples of **Major** interactions include bupropion, fenfluramine, dexfenfluramine, and sibutramine. **Moderate** interactions include epinephrine, ephedrine, isometheptene, and several antacids and alkalinizing agents (such as magnesium hydroxide, aluminum hydroxide, calcium carbonate, and potassium citrate).
- **Prediction-specific concerns:** Stimulant effects on heart rate and blood pressure are a concern for the lower-ranked predictions, such as postural orthostatic tachycardia syndrome and multiple system atrophy. A case report also describes new-onset trichotillomania during stimulant treatment.

Please refer to the package insert for complete safety information, as label warnings were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for faciodigitogenital syndrome rests on a model score alone (TxGNN model, deep learning), with no clinical trials or literature. The score may reflect similarities the model learned between related diseases, not biological evidence. The TxGNN model's output also lists many cardiovascular and psychiatric contraindications.

<!-- review:begin us-lic-20261106-dextroamphetamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In the US, this drug is marketed, with 12 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dextroamphetamine-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data, for example from DrugBank
- Evidence that dextroamphetamine helps ADHD-like symptoms in Aarskog-Scott syndrome, such as case series or small trials
- A risk assessment of cardiovascular and psychiatric safety in this population
- Confirmation of current US regulatory and marketing status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 12 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dextroamphetamine Sulfate Extended-Release (dextroamphetamine sulfate) prescribing information, SpecGx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69c40af8-3710-46bf-bd3d-137fe5eea23e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

