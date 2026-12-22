---
layout: default
title: Varenicline Tartrate
parent: Model Prediction Only (L5)
nav_order: 1344
evidence_level: L5
indication_count: 10
drugbank_id: DB01273
monitor_inn: "Varenicline"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "congenital hypotrichosis milia", "hypotrichosis simplex of the scalp", "diffuse alopecia areata", "alopecia", "open-angle glaucoma", "primary hereditary glaucoma", "headache disorder", "pulmonary hypertension"]
last_modified_at: 2026-12-19
description: "Varenicline Tartrate: predicted new indication Migraine disorder (evidence level L5). In the US: 24 FDA applications (22 active)"
---

# Varenicline Tartrate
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

## Varenicline Tartrate: Migraine disorder
{: .text-alpha }

## One-Sentence Summary

Varenicline tartrate is a nicotinic acetylcholine receptor partial agonist marketed in the United States as tablets and as a nasal spray.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are **no registered clinical trials** and **no publications that study varenicline as a treatment for migraine**, so support comes from the model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 22 of 24) |
| Number of FDA Applications | 24 (active: 22) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for varenicline tartrate: "Varenicline binds with high affinity and selectivity at α4β2 neuronal nicotinic acetylcholine receptors. The efficacy of CHANTIX in smoking cessation is believed to be the result of varenicline's activity at α4β2 sub-type of the nicotinic receptor where its binding produces agonist activity, while simultaneously preventing nicotine binding to these receptors." ([DailyMed: Chantix (varenicline tartrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f0ff4f27-5185-4881-a749-c6b7a0ca5696), label version 2026-01-23; accessed 2026-12-19.) Varenicline is generally described as a partial agonist at the alpha4beta2 nicotinic acetylcholine receptor and a full agonist at alpha7. Nicotinic cholinergic signaling has been loosely linked to pain and headache pathways, so a connection to migraine is conceivable.

That link is speculative. No biological rationale is supplied with the prediction, and none of the retrieved publications evaluates varenicline for migraine. The only migraine-adjacent item is a case report of bath-related headache induced by varenicline, which concerns headache as an adverse effect, not as a treatment target.

The score is very high (0.9992), but a score alone is not evidence of efficacy. Other predictions for this drug include unrelated conditions such as hair disorders and glaucoma, which suggests the model's output should be treated as hypothesis-generating only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publication directly studies varenicline for migraine disorder. The only item retrieved for this prediction is a case report of a safety event.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19585710](https://pubmed.ncbi.nlm.nih.gov/19585710/) | 2009 | Case report | Therapie | Report of cardiac arrest in a patient taking varenicline; no abstract available and not relevant to migraine efficacy |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA201785 | VARENICLINE TARTRATE | PH HEALTH | Tablet; oral | Valid |
| ANDA201962 | VARENICLINE TARTRATE | APOTEX | Tablet; oral | Valid |
| ANDA211862 | VARENICLINE TARTRATE | LUPIN | Tablet; oral | Valid |
| ANDA212879 | VARENICLINE TARTRATE | VIWIT PHARM | Tablet; oral | Valid |
| ANDA213019 | VARENICLINE TARTRATE | AJANTA PHARMA LTD | Tablet; oral | Valid |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The licence list may include further generic tablet products; only five are shown here.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no clinical trials and no studies of varenicline in migraine, so the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data and a documented biological rationale linking nicotinic receptor activity to migraine
- Preclinical or early clinical studies that directly test varenicline in migraine
- Package insert warnings and contraindications to support a safety screening, including review of headache reported as an adverse effect

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Chantix (varenicline tartrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f0ff4f27-5185-4881-a749-c6b7a0ca5696) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

