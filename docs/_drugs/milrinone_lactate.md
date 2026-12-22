---
layout: default
title: Milrinone Lactate
parent: Model Prediction Only (L5)
nav_order: 965
evidence_level: L5
indication_count: 9
drugbank_id: DB00235
monitor_inn: "Milrinone"
predicted_indications: ["alopecia", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "headache disorder", "migraine disorder", "migraine with brainstem aura", "trigeminal autonomic cephalalgia", "acute pulmonary heart disease"]
last_modified_at: 2026-12-19
description: "Milrinone Lactate: predicted new indication Alopecia (evidence level L5). In the US: 28 FDA applications (14 active)"
---

# Milrinone Lactate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Milrinone Lactate: Alopecia
{: .text-alpha }

## One-Sentence Summary

Milrinone lactate is an intravenous phosphodiesterase-3 inhibitor that has been marketed in the United States as an injectable product.
The TxGNN model predicts it may be effective for **alopecia**, but **no clinical trials and no publications** were found for this prediction, so it rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alopecia |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 28) |
| Number of FDA Applications | 28 (active: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for milrinone lactate: "Milrinone is a positive inotrope and vasodilator, with little chronotropic activity different in structure and mode of action from either the digitalis glycosides or catecholamines." ([DailyMed: Milrinone Lactate In Dextrose (milrinone lactate) prescribing information, Gland Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=838da14b-c070-4c09-b088-99e7c64d9964), label version 2021-08-25; accessed 2026-12-19.) Milrinone is generally known as a PDE3 inhibitor that raises intracellular cAMP, producing increased cardiac contractility and vasodilation.

One speculative link is that vasodilation might influence scalp blood flow, similar in concept to minoxidil. This is only a hypothesis, with no supporting data. The prediction appears to reflect similarity in the model's network rather than a demonstrated mechanism. In addition, giving a systemic inodilator for a non-life-threatening cosmetic condition has an unfavorable risk-benefit balance, given the risks of hypotension and arrhythmia.

## Clinical Trial Evidence

Currently no related clinical trials registered for alopecia.

## Literature Evidence

Currently no related literature available for alopecia.

## US Market Information

The US licence records for this drug are all single-ingredient injectable products (28 records, of which 14 are valid and 14 are cancelled); no indication text is recorded in the local data. The licence list is generated separately by the site program.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075660 | MILRINONE LACTATE | HIKMA | Injectable; injection | Valid |
| ANDA075834 | MILRINONE LACTATE IN DEXTROSE 5% IN PLASTIC CONTAINER | BAXTER HLTHCARE | Injectable; injection | Valid |
| ANDA075936 | MILRINONE LACTATE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA076427 | MILRINONE LACTATE | BAXTER HLTHCARE CORP | Injectable; injection | Valid |
| ANDA077966 | MILRINONE LACTATE | HIKMA FARMACEUTICA | Injectable; injection | Valid |

Showing 5 of 28 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The alopecia prediction has a high model score but no trials, no literature and no established mechanism, so it is a model prediction only (L5). Systemic exposure to an inotropic vasodilator for a cosmetic indication carries an unfavorable risk-benefit profile.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological rationale linking PDE3 inhibition to hair growth
- Preclinical evidence (for example, hair follicle models) before any clinical consideration
- Package insert warnings and contraindications to support a safety assessment
- Consideration of whether a topical route could be feasible, since systemic use is unlikely to be acceptable for this condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Milrinone Lactate In Dextrose (milrinone lactate) prescribing information, Gland Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=838da14b-c070-4c09-b088-99e7c64d9964) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

