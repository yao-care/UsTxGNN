---
layout: default
title: Esomeprazole Magnesium Dihydrate
parent: Model Prediction Only (L5)
nav_order: 752
evidence_level: L5
indication_count: 1
drugbank_id: DB00736
monitor_inn: "Esomeprazole"
predicted_indications: ["duodenal obstruction"]
last_modified_at: 2026-12-20
description: "Esomeprazole Magnesium Dihydrate: predicted new indication Duodenal obstruction (evidence level L5). In the US: 64 FDA applications (48 active)"
---

# Esomeprazole Magnesium Dihydrate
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

## Esomeprazole Magnesium Dihydrate: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Esomeprazole magnesium dihydrate is a proton pump inhibitor that suppresses gastric acid secretion.
The TxGNN model predicts it may be effective for **duodenal obstruction**, but the data compiled for this report contain **no clinical trials** and **no publications** supporting this direction, so the prediction currently rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 48 of 64) |
| Authorization Number | 64 (active: 48) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for esomeprazole magnesium dihydrate: "Esomeprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the H+/K+ ATPase enzyme system at the secretory surface of the gastric parietal cell. Esomeprazole is protonated and converted in the acidic compartment of the parietal cell forming the active inhibitor, the achiral sulphenamide." ([DailyMed: esomeprazole magnesium prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e92676a-6c59-796d-e063-6294a90aaab4), label version 2026-11-25; accessed 2026-12-20.) Esomeprazole belongs to the proton pump inhibitor class, which blocks the H+/K+ ATPase in gastric parietal cells and lowers stomach acid.

A plausible link is indirect. If a duodenal obstruction is caused by peptic ulcer disease, with swelling or inflammation narrowing the lumen, reducing acid could help ulcer healing and ease symptoms. This is a hypothesis, not demonstrated evidence.

There are important limits. Acid suppression cannot relieve mechanical obstruction from fibrosis, strictures, tumors, annular pancreas, or compression from outside the bowel. The high score (0.9945) may reflect the drug's closeness to acid-related upper gastrointestinal conditions in the model's network rather than a true therapeutic effect on obstruction. No cited study directly addresses duodenal obstruction, so this prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug is marketed in the United States. The local records list 64 licences, of which 48 are currently valid (45 single-ingredient and 3 combination with naproxen) and 16 are cancelled. Indication text is not recorded in these licence entries. Main single-ingredient authorizations:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078279 | ESOMEPRAZOLE MAGNESIUM | DR REDDYS | Capsule, delayed rel pellets; oral | Valid |
| ANDA078936 | ESOMEPRAZOLE MAGNESIUM | MYLAN | Capsule, delayed rel pellets; oral | Valid |
| ANDA090841 | ESOMEPRAZOLE MAGNESIUM | ETHYPHARM | Capsule, delayed rel pellets; oral | Valid |
| ANDA205563 | ESOMEPRAZOLE MAGNESIUM | LANNETT CO INC | Capsule, delayed rel pellets; oral | Valid |
| ANDA205606 | ESOMEPRAZOLE MAGNESIUM | AUROBINDO PHARMA LTD | Capsule, delayed rel pellets; oral | Valid |

Showing 5 of 64 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no supporting clinical trials or publications for duodenal obstruction, and the mechanism (acid suppression) would not address most causes of obstruction. Evidence is limited to model prediction only (L5).

**To proceed, the following is needed:**
- Literature and trial searches specifically on proton pump inhibitors in duodenal obstruction, especially ulcer-related obstruction
- Mechanism-of-action data and a defined patient subgroup (for example, obstruction caused by peptic ulcer edema) where acid suppression could plausibly help
- Package insert warnings and contraindications, which are currently missing
- Route and formulation compatibility assessment for patients with obstruction, who may not tolerate oral dosing

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: esomeprazole magnesium prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e92676a-6c59-796d-e063-6294a90aaab4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

