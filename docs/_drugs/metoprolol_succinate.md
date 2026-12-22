---
layout: default
title: Metoprolol Succinate
parent: Model Prediction Only (L5)
nav_order: 952
evidence_level: L5
indication_count: 6
drugbank_id: DB00264
monitor_inn: "Metoprolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease", "trichotillomania"]
last_modified_at: 2026-12-19
description: "Metoprolol Succinate: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the US: 31 FDA applications (20 active)"
---

# Metoprolol Succinate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Metoprolol Succinate: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Metoprolol succinate is an extended-release beta-1 selective blocker marketed in the United States in multiple generic and brand products.
The TxGNN model predicts it may be relevant to **malignant hypertensive renal disease**, but this is a model-only signal: **no clinical trials** and **no publications** specifically address this disease in the data compiled for this report.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 31) |
| Number of FDA Applications | 31 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for metoprolol succinate: "Metoprolol is a beta 1 -selective (cardioselective) adrenergic receptor blocking agent. This preferential effect is not absolute, however, and at higher plasma concentrations, metoprolol also inhibits beta 2 -adrenoreceptors, chiefly located in the bronchial and vascular musculature." ([DailyMed: Lopressor (metoprolol tartrate) prescribing information, Validus Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0283bc9d-6998-493a-824a-d4c85f704111), label version 2023-09-14; accessed 2026-12-19.) Metoprolol is generally known as a beta-1 selective blocker that lowers blood pressure and reduces renin release, which is plausible in hypertensive kidney injury.

However, malignant hypertension is a hypertensive emergency, normally managed with rapid, titratable parenteral agents rather than an oral extended-release beta-blocker. No trials or literature were provided for this disease, so the high score cannot be verified and rests on the model alone.

## Clinical Trial Evidence

Currently no related clinical trials registered for this predicted indication.

## Literature Evidence

Currently no related literature available for this predicted indication.

## US Market Information

The licence records in the local data (31 in total; 20 valid single-ingredient records, 11 cancelled) include the following examples. None of them carries indication text.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076862 | METOPROLOL SUCCINATE | ACTAVIS LABS FL INC | Tablet, extended release; oral | Valid |
| ANDA078889 | METOPROLOL SUCCINATE | REDDYS | Tablet, extended release; oral | Valid |
| ANDA090615 | METOPROLOL SUCCINATE | WOCKHARDT BIO AG | Tablet, extended release; oral | Valid |
| ANDA090617 | METOPROLOL SUCCINATE | DR REDDYS LABS LTD | Tablet, extended release; oral | Valid |
| ANDA203028 | METOPROLOL SUCCINATE | ALICORA | Tablet, extended release; oral | Valid |

Showing 5 of 31 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No warnings, contraindications or drug-interaction data were available in the data compiled for this report.

Beta-blockade may also be a concern in other settings related to this drug's predicted uses (for example, impaired right ventricular adrenergic support in pulmonary hypertension), so safety needs to be established before any further evaluation.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score (0.9991). No trials or publications address malignant hypertensive renal disease, the mechanism data are missing, and the clinical setting (hypertensive emergency) favours rapid parenteral therapy over an oral extended-release beta-blocker.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (currently a blocking data gap)
- Mechanism-of-action data
- Any clinical or observational evidence on beta-1 blockade in malignant hypertension with renal involvement
- A clinical rationale for oral extended-release use in a hypertensive emergency setting

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lopressor (metoprolol tartrate) prescribing information, Validus Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0283bc9d-6998-493a-824a-d4c85f704111) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

