---
layout: default
title: Lanreotide
parent: Model Prediction Only (L5)
nav_order: 834
evidence_level: L5
indication_count: 5
monitor_inn: "LANREOTIDE"
predicted_indications: ["hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "Ambras type hypertrichosis universalis congenita"]
last_modified_at: 2026-11-24
description: "Lanreotide: predicted new indication Hypertrichosis (disease) (evidence level L5). In the US: 4 FDA applications (2 active)"
---

# Lanreotide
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

## Lanreotide: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Lanreotide is a somatostatin analog originally used to treat acromegaly, hyperpituitarism, and pituitary gigantism.
The TxGNN model predicts it may be effective for **hypertrichosis**, but **no clinical trials and no publications** currently support this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 4) |
| Number of FDA Applications | 4 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lanreotide: "Lanreotide, the active component of SOMATULINE DEPOT is an octapeptide analog of natural somatostatin. The mechanism of action of lanreotide is believed to be similar to that of natural somatostatin." ([DailyMed: Somatuline Depot (lanreotide acetate) prescribing information, Ipsen Biopharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e4a41fd-a753-4362-87ee-8cc56ed3660d), label version 2024-10-11; accessed 2026-11-19.) Based on known information, lanreotide is a somatostatin analog that suppresses growth hormone (GH) and IGF-1 signaling. Its efficacy in GH-excess conditions such as acromegaly is the basis of its original use.

A link to hair growth regulation is conceivable, since GH/IGF-1 signaling can influence hair follicles. However, this is speculative. Hypertrichosis is usually a drug-induced or genetic phenotype, so a causal or therapeutic rationale for lanreotide has not been established. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top predictions (malformation syndrome with odontal/periodontal component, Dandy-Walker malformation syndrome, isolated genetic hair shaft abnormality, and Ambras type hypertrichosis universalis congenita) all scored between 0.9996 and 0.9997. They also have no supporting trials or literature. The two hypertrichosis-related predictions are likely correlated rather than independent evidence. The remaining ones are structural or genetic conditions that a hormone-modulating drug is unlikely to reverse.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA218217 | LANREOTIDE ACETATE | AMNEAL | Solution; subcutaneous | Valid |
| NDA022074 | SOMATULINE DEPOT | IPSEN PHARMA | Solution; subcutaneous | Valid |
| ANDA217193 | LANREOTIDE ACETATE | INVAGEN PHARMS | Solution; subcutaneous | Discontinued in Drugs@FDA |
| NDA215395 | LANREOTIDE ACETATE | INVAGEN PHARMS | Solution; subcutaneous | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): hypertension and hypertensive disorder, liver disease, gallbladder disease (including cholelithiasis, cholecystolithiasis, and choledocholithiasis), hyperglycemia, hypoglycemia, hypothyroidism (including myxedema and congenital hypothyroidism), and impaired renal function.
- **Drug Interactions**: The interaction query returned 100 interactions in total. The 20 listed in the data compiled for this report are all rated Moderate. They are mainly glucose-lowering agents, which fits the glycemic effects above:
  - Acarbose, metformin, pioglitazone, chlorpropamide, glimepiride
  - Albiglutide, dulaglutide, semaglutide
  - Alogliptin, linagliptin
  - Canagliflozin, dapagliflozin, empagliflozin
  - Insulins (aspart, degludec, detemir, glargine, glulisine, human isophane, human regular)

Please refer to the package insert for label warnings and contraindications, as these were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score (Evidence Level L5), with no trials, no literature, and no plausible established mechanism.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (from FDA sources)
- Mechanism of action data (e.g., from DrugBank)
- A literature and trial search for lanreotide or somatostatin analogs in hypertrichosis and hair disorders
- Preclinical or mechanistic evidence linking GH/IGF-1 suppression to hair growth
- Clarification of the current US regulatory and commercial status
- A route and formulation compatibility assessment for the proposed indication

<!-- review:begin us-lic-20261106-lanreotide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the current US regulatory and commercial status; the drug is marketed, with 3 of 3 licenses valid" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lanreotide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 3 of 3 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Somatuline Depot (lanreotide acetate) prescribing information, Ipsen Biopharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e4a41fd-a753-4362-87ee-8cc56ed3660d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

