---
layout: default
title: Olmesartan Medoxomil
parent: Model Prediction Only (L5)
nav_order: 1135
evidence_level: L5
indication_count: 10
drugbank_id: DB00275
monitor_inn: "Olmesartan"
predicted_indications: ["Prinzmetal angina", "hypotrichosis simplex of the scalp", "migraine disorder", "alopecia", "pulmonary hypertension", "congenital hypotrichosis milia", "diffuse alopecia areata", "migraine with brainstem aura", "kyphoscoliotic heart disease", "open-angle glaucoma"]
last_modified_at: 2026-12-20
description: "Olmesartan Medoxomil: predicted new indication Prinzmetal angina (evidence level L5). In the US: 66 FDA applications (50 active)"
---

# Olmesartan Medoxomil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Olmesartan Medoxomil: Prinzmetal angina
{: .text-alpha }

## One-Sentence Summary

Olmesartan medoxomil is an angiotensin II type 1 (AT1) receptor blocker used as an antihypertensive.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** were found for this indication, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 50 of 66) |
| Authorization Number | 66 (active: 50) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for olmesartan medoxomil: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the renin-angiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation and renal reabsorption of sodium. […] Olmesartan blocks the vasoconstrictor effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in vascular smooth muscle." ([DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b6f8a18-8f8a-4521-81c3-3a39c73c6646), label version 2023-07-12; accessed 2026-12-20.) Based on known pharmacology, olmesartan blocks the AT1 receptor, producing vasodilation and lowering blood pressure.

Prinzmetal (vasospastic) angina is caused by transient coronary artery spasm, so a drug with vasodilatory effects could plausibly be relevant. However, this link is speculative: calcium channel blockers and nitrates are the standard therapy, and nothing in the compiled data shows that AT1 blockade prevents coronary vasospasm. The high score is therefore a model signal that needs independent confirmation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Olmesartan medoxomil is marketed in the United States as oral tablets. The brand product is Benicar (NDA021286), and many generic single-ingredient ANDAs are valid. Approved-indication text is not recorded in the local data for these licences.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203012 | OLMESARTAN MEDOXOMIL | ALEMBIC | Tablet; oral | Valid |
| ANDA203281 | OLMESARTAN MEDOXOMIL | GLENMARK PHARMS LTD | Tablet; oral | Valid |
| ANDA204798 | OLMESARTAN MEDOXOMIL | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA204814 | OLMESARTAN MEDOXOMIL | MACLEODS PHARMS | Tablet; oral | Valid |
| ANDA205192 | OLMESARTAN MEDOXOMIL | ZYDUS PHARMS | Tablet; oral | Valid |

Showing 5 of 66 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Prinzmetal angina prediction has a high model score (0.9984) but no trials, no literature and only a speculative mechanistic link. It is evidence level L5, and standard therapies already exist.

**To proceed, the following is needed:**
- Mechanistic or preclinical studies showing that AT1 blockade affects coronary vasospasm
- Retrospective or observational data on vasospastic angina in patients taking olmesartan
- Package insert warnings and contraindications, and the mechanism-of-action record
- A comparison against standard therapy (calcium channel blockers, nitrates) before any trial design

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b6f8a18-8f8a-4521-81c3-3a39c73c6646) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

