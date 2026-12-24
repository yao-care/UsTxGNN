---
layout: default
title: Esomeprazole Magnesium
parent: Model Prediction Only (L5)
nav_order: 751
evidence_level: L5
indication_count: 1
drugbank_id: DB00736
monitor_inn: "Esomeprazole"
predicted_indications: ["duodenal obstruction"]
last_modified_at: 2026-12-23
description: "Esomeprazole Magnesium: predicted new indication Duodenal obstruction (evidence level L5). In the US: 65 FDA applications (49 active)"
---

# Esomeprazole Magnesium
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

## Esomeprazole Magnesium: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Esomeprazole magnesium is a proton pump inhibitor that suppresses gastric acid secretion.
The TxGNN model predicts it may be useful for **duodenal obstruction**, but this is a model prediction only:
**0 clinical trials** and **0 publications** were found in the data compiled for this report.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 49 of 65) |
| Authorization Number | 65 (active: 49) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for esomeprazole magnesium: "Esomeprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the H+/K+ ATPase enzyme system at the secretory surface of the gastric parietal cell. Esomeprazole is protonated and converted in the acidic compartment of the parietal cell forming the active inhibitor, the achiral sulphenamide." ([DailyMed: esomeprazole magnesium prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e92676a-6c59-796d-e063-6294a90aaab4), label version 2026-11-25; accessed 2026-12-20.) Based on general pharmacology, esomeprazole is a proton pump inhibitor that blocks the H+/K+ ATPase in gastric parietal cells and lowers gastric acid output.

A possible link is that lower acid load might ease obstruction-related symptoms when the obstruction comes from peptic ulcer disease, duodenitis, or peptic stricture, and might reduce the risk of upper gastrointestinal mucosal injury. At most this would be symptomatic or supportive care.

Acid suppression does not treat mechanical duodenal obstruction, for example from a tumor, annular pancreas, or adhesions. These cases need endoscopic or surgical intervention. Because the original indication and mechanism data are missing, the prediction cannot be cross-checked against known pharmacology. The model may be learning from neighboring upper gastrointestinal disease associations rather than a specific causal mechanism.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The licence records compiled for this report (64 in total; 45 single-ingredient valid, 3 combination valid, 16 cancelled) do not carry approved-indication text. Representative single-ingredient products:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078279 | ESOMEPRAZOLE MAGNESIUM | DR REDDYS | Capsule, delayed rel pellets; oral | Valid |
| ANDA078936 | ESOMEPRAZOLE MAGNESIUM | MYLAN | Capsule, delayed rel pellets; oral | Valid |
| ANDA090841 | ESOMEPRAZOLE MAGNESIUM | ETHYPHARM | Capsule, delayed rel pellets; oral | Valid |
| ANDA205563 | ESOMEPRAZOLE MAGNESIUM | LANNETT CO INC | Capsule, delayed rel pellets; oral | Valid |
| ANDA205606 | ESOMEPRAZOLE MAGNESIUM | AUROBINDO PHARMA LTD | Capsule, delayed rel pellets; oral | Valid |

Showing 5 of 65 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score (0.9945) rests on model prediction alone. No clinical trials or publications address duodenal obstruction, and acid suppression is not expected to relieve mechanical obstruction. Evidence level is L5.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for safety screening
- Mechanism of action data
- Literature or clinical evidence on esomeprazole in duodenal obstruction, especially obstruction due to peptic ulcer disease or stricture
- Clarification of whether any benefit would be symptomatic or supportive rather than disease-modifying

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: esomeprazole magnesium prescribing information, Advanced Rx of Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e92676a-6c59-796d-e063-6294a90aaab4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

