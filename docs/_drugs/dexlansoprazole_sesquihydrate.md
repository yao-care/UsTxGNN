---
layout: default
title: Dexlansoprazole Sesquihydrate
parent: Model Prediction Only (L5)
nav_order: 647
evidence_level: L5
indication_count: 1
drugbank_id: DB00448
monitor_inn: "Lansoprazole"
predicted_indications: ["duodenal obstruction"]
last_modified_at: 2026-12-20
description: "Dexlansoprazole Sesquihydrate: predicted new indication Duodenal obstruction (evidence level L5). In the US: 6 FDA applications (5 active)"
---

# Dexlansoprazole Sesquihydrate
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

## Dexlansoprazole Sesquihydrate: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Dexlansoprazole is a proton pump inhibitor that suppresses gastric acid secretion.
The TxGNN model predicts it may be relevant to **duodenal obstruction**, but the data compiled for this report contain **no clinical trials and no publications** on this use, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9968 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 6) |
| Authorization Number | 6 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for dexlansoprazole sesquihydrate: "Lansoprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the (H +, K + )-ATPase enzyme system at the secretory surface of the gastric parietal cell. Because this enzyme system is regarded as the acid (proton) pump within the parietal cell, lansoprazole has been characterized as a gastric acid-pump inhibitor, in that it blocks the final step of acid production." ([DailyMed: Prevacid (lansoprazole) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=71ba78cb-7e46-43eb-9425-fa130f537f84), label version 2025-07-08; accessed 2026-12-20.) Dexlansoprazole is known as a proton pump inhibitor, a class that lowers gastric acid output.

A theoretical link to duodenal obstruction exists only indirectly. Reducing acid could limit acid-related injury to the duodenal lining, such as peptic ulcer disease or inflammation that might contribute to narrowing. However, duodenal obstruction is mainly a mechanical problem (for example malignancy, annular pancreas, congenital atresia, superior mesenteric artery syndrome, or scarring after inflammation). These conditions usually need endoscopic or surgical treatment, and acid suppression would not be expected to clear a fixed blockage.

The high score may reflect the drug's proximity to other acid-related duodenal disorders in the model's network rather than a true therapeutic signal. Because the original mechanism data are missing, the prediction cannot be cross-checked against known pharmacology.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA202294 | DEXLANSOPRAZOLE | PH HEALTH | Capsule, delayed release; oral | Valid |
| ANDA202666 | DEXLANSOPRAZOLE | TWI PHARMS | Capsule, delayed release; oral | Valid |
| ANDA205205 | DEXLANSOPRAZOLE | MYLAN | Capsule, delayed release; oral | Valid |
| ANDA219115 | DEXLANSOPRAZOLE | ALEMBIC | Capsule, delayed release; oral | Valid |
| NDA022287 | DEXILANT | TAKEDA PHARMS USA | Capsule, delayed release; oral | Valid |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (evidence level L5), and the plausible mechanism is weak because duodenal obstruction is chiefly a mechanical condition that acid suppression is unlikely to resolve.

**To proceed, the following is needed:**
- Mechanism-of-action data for dexlansoprazole
- Package insert warnings and contraindications
- Any preclinical or clinical studies that directly address duodenal obstruction
- A clear clinical rationale for which subset of duodenal obstruction (for example ulcer-related stricture) might respond to acid suppression

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prevacid (lansoprazole) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=71ba78cb-7e46-43eb-9425-fa130f537f84) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

