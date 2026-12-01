---
layout: default
title: Zafirlukast
parent: Model Prediction Only (L5)
nav_order: 1300
evidence_level: L5
indication_count: 1
monitor_inn: "ZAFIRLUKAST"
predicted_indications: ["bronchitis"]
last_modified_at: 2026-11-24
description: "Zafirlukast: predicted new indication Bronchitis (evidence level L5). In the US: 5 FDA applications (5 active)"
---

# Zafirlukast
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

## Zafirlukast: Bronchitis
{: .text-alpha }

## One-Sentence Summary

Zafirlukast is an oral cysteinyl leukotriene receptor (CysLT1) antagonist.
The TxGNN model predicts it may be useful for **bronchitis**, but this rests on the model score alone: **no clinical trials** and **no publications** were found for this indication in the data compiled for this report.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 5) |
| Number of FDA Applications | 5 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Zafirlukast blocks the CysLT1 receptor, which cysteinyl leukotrienes use to drive airway inflammation, bronchoconstriction and mucus secretion. Because these processes are also part of inflammatory airway conditions, there is a plausible biological rationale for bronchitis.

According to the Mechanism of Action section of the FDA-approved prescribing information for zafirlukast: "Zafirlukast is a selective and competitive receptor antagonist of leukotriene D 4 and E 4 (LTD 4 and LTE 4 ), components of slow-reacting substance of anaphylaxis (SRSA). Cysteinyl leukotriene production and receptor occupation have been correlated with the pathophysiology of asthma, including airway edema, smooth muscle constriction, and altered cellular activity associated with the inflammatory process, which contribute to the signs and symptoms of asthma." ([DailyMed: zafirlukast prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a60f39f6-d590-4b00-8751-7f12b7ec5385), label version 2024-10-11; accessed 2026-11-19.) The mechanistic link described above comes from general pharmacology of the drug class and cannot be verified here. The TxGNN score of 0.9993 is a model output only; it is not evidence of clinical benefit. Similarity to the original use and route compatibility have not yet been assessed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090372 | ZAFIRLUKAST | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA204928 | ZAFIRLUKAST | RISING PHARMS | Tablet; oral | Valid |
| ANDA212475 | ZAFIRLUKAST | ANNORA PHARMA | Tablet; oral | Valid |
| ANDA213163 | ZAFIRLUKAST | AUROBINDO PHARMA | Tablet; oral | Valid |
| NDA020547 | ACCOLATE | STRIDES PHARMA INTL | Tablet; oral | Valid |

<!-- licenses:end -->

<!-- review:begin us-lic-20261106-zafirlukast-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All four licences are currently valid, and all products are single-ingredient oral tablets." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-zafirlukast-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the interaction screen. Examples at Moderate level include aprepitant, acetylsalicylic acid, metronidazole, budesonide (including nasal), saxagliptin, eliglustat, naltrexone, nateglinide, nitisinone, repaglinide, rosuvastatin, simvastatin and tinidazole. Sibutramine is rated Minor. Pantoprazole, mesalazine, morphine, metformin and omeprazole are of unknown level.

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score (0.9993), with no trials or publications on bronchitis and no mechanism-of-action data on file. This corresponds to evidence level L5.

**To proceed, the following is needed:**
- Retrieve and review the FDA package insert for warnings and contraindications (a blocking gap for safety screening)
- Obtain mechanism-of-action data to test the mechanistic link
- Search for clinical or observational studies of zafirlukast in bronchitis
- Assess similarity to the original use and route compatibility
- Review the drug-interaction list for relevance to the intended patient population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "ll four licences are currently valid, and a" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report, so t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: zafirlukast prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a60f39f6-d590-4b00-8751-7f12b7ec5385) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

