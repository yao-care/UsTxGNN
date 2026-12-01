---
layout: default
title: Ranolazine
parent: Model Prediction Only (L5)
nav_order: 1111
evidence_level: L5
indication_count: 1
monitor_inn: "RANOLAZINE"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-11-24
description: "Ranolazine: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). In the US: 29 FDA applications (19 active)"
---

# Ranolazine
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

## Ranolazine: Nephrogenic syndrome of inappropriate antidiuresis
{: .text-alpha }

## One-Sentence Summary

Ranolazine is an antianginal drug that inhibits the late sodium current. The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but **no clinical trials and no publications** currently support this direction. The prediction is based on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9965 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 19 of 29) |
| Number of FDA Applications | 29 (active: 19) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ranolazine: "The mechanism of action of ranolazine's antianginal effects has not been determined. Ranolazine has anti-ischemic and antianginal effects that do not depend upon reductions in heart rate or blood pressure. It does not affect the rate-pressure product, a measure of myocardial work, at maximal exercise." ([DailyMed: Aspruzyo Sprinkle (ranolazine) prescribing information, SUN PHARMACEUTICAL INDUSTRIES, INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd9f81e4-50da-4551-aed5-559d304df42e), label version 2025-01-29; accessed 2026-11-19.) Ranolazine is generally described as an antianginal agent that inhibits the late sodium current (INa) and, to a lesser extent, the rapid delayed rectifier potassium current (IKr).

NSIAD is caused by gain-of-function mutations in the vasopressin V2 receptor (AVPR2). These mutations cause constitutive receptor activation and unsuppressed water reabsorption, which leads to hyponatremia.

No established mechanistic link has been identified between ranolazine and this condition. No published data show that ranolazine acts on V2 receptor signaling, cAMP production, or aquaporin-2 trafficking. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It has not been supported by any clinical or experimental evidence, so it should be read as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA201046 | RANOLAZINE | CHARTWELL RX | Tablet, extended release; oral | Valid |
| ANDA209081 | RANOLAZINE | AUROBINDO PHARMA | Tablet, extended release; oral | Valid |
| ANDA209953 | RANOLAZINE | ALKEM LABS LTD | Tablet, extended release; oral | Valid |
| ANDA210054 | RANOLAZINE | AJANTA PHARMA LTD | Tablet, extended release; oral | Valid |
| ANDA210188 | RANOLAZINE | CADILA | Tablet, extended release; oral | Valid |

Showing 5 of 29 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Only the first five are listed here.

<!-- review:begin us-lic-20261106-ranolazine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Nine licenses are recorded in total, all cancelled. Only the first five are listed here." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ranolazine-1 -->

## Safety Considerations

- **Disease contraindications from the knowledge graph** (these come from the TxGNN knowledge graph, not from label text): long QT syndrome, familial long QT syndrome, torsades de pointes, kidney disease, pyoureter, and cirrhosis of liver.
- **Drug Interactions**: 100 interactions were found in total. Examples at the **Major** level include aprepitant, dexamethasone, clarithromycin, dolasetron, and eliglustat. Moderate-level examples include famotidine, metformin, loperamide, budesonide, canagliflozin, dapagliflozin, and empagliflozin. Minor-level examples include bupropion, lorcaserin, and cimetidine.

Both the QT-related contraindications and the kidney disease contraindication deserve attention for a possible renal indication such as NSIAD. Please refer to the package insert for the full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature, and no plausible mechanistic link to the V2 receptor pathway.

**To proceed, the following is needed:**
- Mechanism of action data for ranolazine, and any experimental evidence of an effect on V2 receptor signaling, cAMP production, or aquaporin-2 trafficking
- Preclinical studies (for example, cell-based AVPR2 gain-of-function models) to test the hypothesis
- Package insert warnings and contraindications, to allow a proper safety screening, particularly for renal impairment and QT prolongation
- Clarification of the original approved indication and of the regulatory status
- Assessment of route and formulation compatibility, which is still pending

<!-- review:begin us-lic-20261106-ranolazine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the original approved indication and of the regulatory status (the drug is marketed, with 9 valid licenses)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ranolazine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Nine licenses are recorded in total, all cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Aspruzyo Sprinkle (ranolazine) prescribing information, SUN PHARMACEUTICAL INDUSTRIES, INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd9f81e4-50da-4551-aed5-559d304df42e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

