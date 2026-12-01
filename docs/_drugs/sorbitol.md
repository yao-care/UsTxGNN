---
layout: default
title: Sorbitol
parent: Model Prediction Only (L5)
nav_order: 1176
evidence_level: L5
indication_count: 1
monitor_inn: "SORBITOL"
predicted_indications: ["exercise-induced malignant hyperthermia"]
last_modified_at: 2026-11-24
description: "Sorbitol: predicted new indication Exercise-induced malignant hyperthermia (evidence level L5). Approved use: Not recorded"
---

# Sorbitol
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

## Sorbitol: From an Osmotic Agent and Excipient to Exercise-Induced Malignant Hyperthermia
{: .text-alpha }

## One-Sentence Summary

Sorbitol is a sugar alcohol used as an osmotic agent, sweetener and excipient, and no approved indication is recorded in the US regulatory data compiled for this report.
The TxGNN model predicts it may be relevant to **exercise-induced malignant hyperthermia**, but **0 clinical trials** and **0 publications** currently support this direction.
The prediction is a computational hypothesis only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded (approved indication text is empty in all licenses) |
| Predicted New Indication | Exercise-induced malignant hyperthermia |
| TxGNN Prediction Score | 0.9940 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 6; OTC monograph / unapproved listings: 12) |
| Number of FDA Applications | 6 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Sorbitol is known as a sugar alcohol used as an osmotic agent, sweetener and excipient. No therapeutic mechanism relevant to the predicted indication is documented in the data compiled for this report.

Malignant hyperthermia and exertional heat illness involve dysregulated calcium release in skeletal muscle (for example through RYR1) and hypermetabolism. No plausible pharmacological connection between sorbitol and these pathways is evident from the available information.

The high score (0.9940) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The prediction should be treated as a hypothesis to examine, not as supporting evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA016741 | SORBITOL 3.3% IN PLASTIC CONTAINER | B BRAUN | Solution; irrigation | Valid |
| NDA017863 | SORBITOL 3% IN PLASTIC CONTAINER | BAXTER HLTHCARE | Solution; irrigation | Valid |
| NDA018316 | SORBITOL-MANNITOL IN PLASTIC CONTAINER | OTSUKA ICU MEDCL | Solution; irrigation | Valid |
| NDA018512 | SORBITOL 3% IN PLASTIC CONTAINER | BAXTER HLTHCARE | Solution; irrigation | Discontinued in Drugs@FDA |
| ANDA080224 | SORBITOL-MANNITOL | HOSPIRA | Solution; irrigation | Discontinued in Drugs@FDA |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level contraindication signal (knowledge graph, not label text)**: active peptic ulcer disease.
- **Drug Interactions** (2 found):
  - Tolevamer: **Major**
  - Lamivudine: Moderate

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, with no clinical trials, no literature, no documented mechanism, and no plausible pharmacological link to the proposed indication. Package insert safety data are missing.

<!-- review:begin us-lic-20261106-sorbitol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 3 of 3 licenses valid, and package insert safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-sorbitol-1 -->

**To proceed, the following is needed:**
- Mechanism of action data for sorbitol, and a justification of any link to calcium-release dysregulation in skeletal muscle
- Preclinical or mechanistic studies supporting the prediction
- FDA package insert warnings and contraindications
- Route and formulation compatibility assessment for the proposed indication
- Review of the Major interaction with tolevamer and the peptic ulcer contraindication signal

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 3 of 3 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

