---
layout: default
title: Adapalene
parent: Model Prediction Only (L5)
nav_order: 213
evidence_level: L5
indication_count: 1
monitor_inn: "ADAPALENE"
predicted_indications: ["zinc, elevated plasma"]
last_modified_at: 2026-11-24
description: "Adapalene: predicted new indication zinc, elevated plasma (evidence level L5). Approved use: Acne"
---

# Adapalene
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

## Adapalene: From Acne to zinc, elevated plasma
{: .text-alpha }

## One-Sentence Summary

Adapalene is a topical retinoid originally used to treat acne.
The TxGNN model predicts it may be effective for **elevated plasma zinc**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acne |
| Predicted New Indication | Elevated plasma zinc |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 27 of 31; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 31 (active: 27) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for adapalene: "Adapalene binds to specific retinoic acid nuclear receptors but does not bind to cytosolic receptor protein. Biochemical and pharmacological profile studies have demonstrated that adapalene is a modulator of cellular differentiation, keratinization, and inflammatory processes." ([DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec), label version 2023-12-27; accessed 2026-11-19.) Based on known information, adapalene is a topical retinoid that selectively acts on retinoic acid receptors RAR-beta and RAR-gamma. It regulates keratinocyte differentiation and inflammation, and this is the basis of its efficacy in acne.

Elevated plasma zinc (hyperzincemia) is a biochemical state. It is typically caused by excess zinc intake, altered zinc homeostasis, or specific disorders such as calprotectin-related hyperzincemia. No recognized pathway links retinoid receptor signaling to this condition, and acne and hyperzincemia are unrelated in disease nature.

The very high TxGNN score (0.9951) is a TxGNN model (deep learning) prediction only. It may reflect indirect network connections, such as retinoid- and zinc-related gene or protein associations, rather than true biological or clinical relevance. This prediction should be treated as a hypothesis with a weak mechanistic rationale, not as supported evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090824 | ADAPALENE | FOUGERA PHARMS | Cream; topical | Valid |
| ANDA090962 | ADAPALENE | P AND L | Gel; topical | Valid |
| ANDA091314 | ADAPALENE | GLENMARK PHARMS | Gel; topical | Valid |
| ANDA200298 | ADAPALENE | ENCUBE ETHICALS | Gel; topical | Valid |
| ANDA201000 | ADAPALENE | ACTAVIS MID ATLANTIC | Gel; topical | Valid |

Showing 5 of 32 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Approved indication text is not available for these authorizations. All forms are topical or swab formulations.

<!-- review:begin us-lic-20261106-adapalene-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Approved indication text is not available for these authorizations. There are 9 authorizations in total, and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-adapalene-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): photoparoxysmal response, photosensitivity disease, exfoliative dermatitis, and dermatitis.
- **Drug Interactions**: The interaction query identified 58 potential interacting drugs, but none has a severity level assigned. Examples include doxycycline, tetracycline, minocycline, metronidazole, prednisone, triamcinolone, budesonide, omeprazole, pantoprazole, clopidogrel, bupropion, and fluconazole. The clinical significance of these interactions has not been established.

For label-based warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or literature (evidence level L5). There is also no recognized mechanistic link between a topical retinoid and plasma zinc levels. Because it is topical, a systemic biochemical target is unlikely to be reachable.

<!-- review:begin us-lic-20261106-adapalene-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 9 valid authorizations, and because it is topical, a systemic biochemical target is unlikely to be reachable." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-adapalene-2 -->

**To proceed, the following is needed:**
- Mechanism of action data and a plausible mechanistic link between retinoid receptor signaling and zinc homeostasis
- Preclinical or observational evidence connecting adapalene to plasma zinc levels
- Route compatibility assessment (topical use versus a systemic target)
- FDA package insert warnings and contraindications, to allow safety screening
- Clarification of the clinical need, since elevated plasma zinc is a biochemical state rather than a typical treatment target

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "There are 9 authorizations in total, and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

