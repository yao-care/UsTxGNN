---
layout: default
title: Amiloride Hydrochloride Anhydrous
parent: Model Prediction Only (L5)
nav_order: 329
evidence_level: L5
indication_count: 5
drugbank_id: DB00594
monitor_inn: "Amiloride"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease"]
last_modified_at: 2026-12-20
description: "Amiloride Hydrochloride Anhydrous: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the US: 11 FDA applications (5 active)"
---

# Amiloride Hydrochloride Anhydrous
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Amiloride Hydrochloride Anhydrous: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Amiloride is an oral potassium-sparing diuretic that blocks the epithelial sodium channel (ENaC). The TxGNN model predicts it may be useful for **malignant hypertensive renal disease**, but **no clinical trials and no publications** directly study this disease, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 11) |
| Authorization Number | 11 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for amiloride hydrochloride anhydrous: "Amiloride HCl is a potassium-conserving (antikaliuretic) drug that possesses weak (compared with thiazide diuretics) natriuretic, diuretic, and antihypertensive activity. These effects have been partially additive to the effects of thiazide diuretics in some clinical studies." ([DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68), label version 2026-11-11; accessed 2026-12-20.) Based on general pharmacology, amiloride blocks ENaC in the distal nephron. This promotes sodium excretion and potassium retention, which could in principle lower blood pressure and volume load.

Malignant hypertensive renal disease involves severe hypertension with kidney injury, so a diuretic with antihypertensive effects is a plausible theoretical fit. However, no trial or publication was found that tests amiloride in this condition. The high TxGNN score is a computational prediction only.

A major safety concern also applies. Amiloride can cause hyperkalaemia, and the risk is greater in renal impairment, which is the very population in question.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for this disease.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA070346 | AMILORIDE HYDROCHLORIDE | PH HEALTH | Tablet; oral | Valid |
| ANDA079133 | AMILORIDE HYDROCHLORIDE | SIGMAPHARM LABS LLC | Tablet; oral | Valid |
| NDA018200 | MIDAMOR | PADAGIS US | Tablet; oral | Valid |
| ANDA071111 | AMILORIDE HYDROCHLORIDE AND HYDROCHLOROTHIAZIDE | BARR | Tablet; oral | Valid |
| ANDA073209 | AMILORIDE HYDROCHLORIDE AND HYDROCHLOROTHIAZIDE | RISING | Tablet; oral | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Single-ingredient products are listed above. Several combination products with hydrochlorothiazide also exist, and their licences are not used here to describe the single-ingredient drug.

## Safety Considerations

Please refer to the package insert for safety information. The only safety signal in the data compiled for this report is the general hyperkalaemia risk of amiloride in renal impairment, noted above.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no direct clinical or literature support (evidence level L5). The hyperkalaemia risk in kidney disease makes this a poor candidate to advance without supporting evidence.

**To proceed, the following is needed:**
- Mechanism-of-action data (MOA)
- Package insert warnings and contraindications, to enable safety screening
- Any preclinical or clinical studies of amiloride in malignant hypertensive renal disease
- A hyperkalaemia risk assessment for patients with renal impairment

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

