---
layout: default
title: Clemastine Fumarate
parent: Model Prediction Only (L5)
nav_order: 543
evidence_level: L5
indication_count: 3
drugbank_id: DB00283
monitor_inn: "Clemastine"
predicted_indications: ["nasal cavity disease", "recalcitrant atopic dermatitis", "IgE responsiveness, atopic"]
last_modified_at: 2026-12-19
description: "Clemastine Fumarate: predicted new indication Nasal cavity disease (evidence level L5). In the US: 15 FDA applications (3 active)"
---

# Clemastine Fumarate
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

## Clemastine Fumarate: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Clemastine fumarate is a first-generation H1-antihistamine with anticholinergic activity. The TxGNN model predicts it may be effective for **nasal cavity disease**, but the data compiled for this report contain **no clinical trials and no publications** supporting this direction, so the prediction rests on model output and mechanistic reasoning alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 15) |
| Number of FDA Applications | 15 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for clemastine fumarate: "Clemastine fumarate is an antihistamine with anticholinergic (drying) and sedative side effects. Antihistamines appear to compete with histamine for cell receptor sites on effector cells. The inherently long duration of antihistaminic effects of clemastine fumarate has been demonstrated in wheal and flare studies." ([DailyMed: Clemsza (clemastine fumarate) prescribing information, IPG Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9a35ed77-e35c-4c54-ad7f-1b92e450fa20), label version 2026-10-05; accessed 2026-12-19.) Based on its known drug class, clemastine is a first-generation H1-antihistamine with anticholinergic activity. Blocking histamine H1 receptors on the nasal mucosa could plausibly reduce sneezing, runny nose and itching in histamine-mediated nasal conditions such as allergic rhinitis.

The high TxGNN score (0.9987) is a computational prediction only. No trials or literature were available to confirm it, so the link is mechanistic inference. Clemastine is also already widely used for allergic rhinitis symptoms, so this prediction may reflect a use that already exists rather than true repurposing. Because the local licence records carry no indication text, this cannot be confirmed from the data at hand.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The local licence records contain 15 licences for clemastine fumarate, of which 3 single-ingredient licences are currently valid and 12 are cancelled. The licences are ANDA, NDA and combination-product records, and none of them carries approved-indication text. Available dosage forms are tablets (oral) and syrup.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA073283 | CLEMASTINE FUMARATE | GENUS | Tablet; oral | Valid |
| ANDA073399 | CLEMASTINE FUMARATE | GENUS | Syrup; oral | Valid |
| ANDA074884 | CLEMASTINE FUMARATE | GENUS LIFESCIENCES | Syrup; oral | Valid |
| ANDA073095 | CLEMASTINE FUMARATE | TEVA PHARMS | Syrup; oral | Discontinued in Drugs@FDA |
| ANDA073282 | CLEMASTINE FUMARATE | ANI PHARMS | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score and mechanistic reasoning, with no clinical trials or publications for nasal cavity disease. Safety label data and mechanism data are also missing, so a more favourable decision is not justified at this stage.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications, which are currently a blocking gap for safety screening
- Mechanism of action data (for example from DrugBank)
- Confirmation of whether the predicted use is already part of the labelled indications, which would show whether this is genuine repurposing
- Clinical trial or published evidence that directly studies clemastine in nasal cavity disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Clemsza (clemastine fumarate) prescribing information, IPG Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9a35ed77-e35c-4c54-ad7f-1b92e450fa20) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

