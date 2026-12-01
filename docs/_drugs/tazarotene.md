---
layout: default
title: Tazarotene
parent: Model Prediction Only (L5)
nav_order: 1202
evidence_level: L5
indication_count: 3
monitor_inn: "TAZAROTENE"
predicted_indications: ["seborrheic dermatitis", "seborrheic keratosis", "vulvar inverted follicular keratosis"]
last_modified_at: 2026-11-24
description: "Tazarotene: predicted new indication Seborrheic dermatitis (evidence level L5). Approved use: Psoriasis, parapsoriasis, acne"
---

# Tazarotene
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Tazarotene: From Psoriasis to Seborrheic Dermatitis
{: .text-alpha }

## One-Sentence Summary

Tazarotene is a topical retinoid, originally used to treat psoriasis, parapsoriasis, and acne.
The TxGNN model predicts it may be effective for **Seborrheic Dermatitis**,
but there are currently **0 clinical trials** and **0 publications** directly supporting this prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Psoriasis, parapsoriasis, acne |
| Predicted New Indication | Seborrheic dermatitis |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 16) |
| Number of FDA Applications | 16 (active: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for tazarotene: "Tazarotene is a retinoid prodrug which is converted to its active form, the carboxylic acid of tazarotene, by deesterification. Tazarotenic acid binds to all three members of the retinoic acid receptor (RAR) family: RARα, RARβ, and RARγ, but shows relative selectivity for RARβ, and RARγ and may modify gene expression." ([DailyMed: Tazorac (tazarotene) prescribing information, Almirall, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4e4e4b81-420e-4492-8a74-80b692a80057), label version 2026-11-04; accessed 2026-11-19.) Based on known information, tazarotene is a topical retinoid (a RAR-beta/gamma agonist). Its efficacy in psoriasis and acne is established, and mechanistically it may be applicable to seborrheic dermatitis.

Retinoids normalize keratinocyte differentiation and reduce proliferation and inflammation. Psoriasis is a hyperproliferative, inflammatory skin disease. Seborrheic dermatitis also involves scaling and inflammation, so a shared mechanistic basis is plausible.

This link is a hypothesis only. No trials or literature were found to support it. Topical retinoids can cause irritation, and seborrheic dermatitis commonly affects the face, so tolerability is a potential concern.

Other predictions from the model include seborrheic keratosis (score 0.9951) and vulvar inverted follicular keratosis (score 0.9938). Seborrheic keratosis has two related publications, described below. Vulvar inverted follicular keratosis has no supporting evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for seborrheic dermatitis.

## Literature Evidence

Currently no related literature available for seborrheic dermatitis.

For reference, the second-ranked prediction, seborrheic keratosis, has two indirect publications. Only titles and partial abstracts were available, so it is not confirmed whether tazarotene showed efficacy in them:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36215682](https://pubmed.ncbi.nlm.nih.gov/36215682/) | 2023 | Systematic review | J Dermatolog Treat | Reviews efficacy and safety of topical treatments for seborrheic keratoses (26 reports included) |
| [15090020](https://pubmed.ncbi.nlm.nih.gov/15090020/) | 2004 | Cohort | Int J Dermatol | Compares standard cryosurgery with topical calcipotriene, tazarotene, and imiquimod for seborrheic keratoses |

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). Approved indication text was not available.

<!-- review:begin us-lic-20261106-tazarotene-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 11 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tazarotene-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA208258 | TAZAROTENE | SUN PHARMA CANADA | Cream; topical | Valid |
| ANDA208662 | TAZAROTENE | COSETTE PHARMS NC | Cream; topical | Valid |
| ANDA213079 | TAZAROTENE | PADAGIS ISRAEL | Gel; topical | Valid |
| ANDA213644 | TAZAROTENE | SOLARIS PHARMA CORP | Gel; topical | Valid |
| ANDA214136 | TAZAROTENE | COSETTE PHARMS NC | Gel; topical | Valid |

Showing 5 of 16 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

Not applicable. Tazarotene is not an antineoplastic drug, so this section is omitted from the assessment.

## Safety Considerations

- **Disease-related contraindications (knowledge graph, not label text)**: photoparoxysmal response, photosensitivity disease, sunburn.
- **Drug Interactions**: 25 potential interactions were identified, none with a severity level assigned. Examples include doxycycline, minocycline, adapalene, tretinoin, clobetasol, tacrolimus, diclofenac, etodolac, citalopram, and duloxetine. The retinoids (adapalene, tretinoin) and the tetracyclines (doxycycline, minocycline) deserve particular attention for additive irritation or photosensitivity.
- **Other considerations**: Tazarotene is contraindicated in pregnancy, which matters for women of reproductive age. Package insert warnings and contraindications were not available, so please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9979), but the evidence level is L5: there are no clinical trials and no literature for seborrheic dermatitis. In addition, package insert safety data and mechanism data are missing.

<!-- review:begin us-lic-20261106-tazarotene-3 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed with 11 valid licenses, but package insert safety data and mechanism data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tazarotene-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data (MOA) from DrugBank
- Literature and trial searches specific to tazarotene in seborrheic dermatitis
- Review of the full text of the seborrheic keratosis publications to confirm whether tazarotene was evaluated
- Clarification of the current availability of the product
- A tolerability assessment for topical retinoid use on facial seborrheic skin

<!-- review:begin us-lic-20261106-tazarotene-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the cancelled US market status and the current availability of the product" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tazarotene-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "the cancelled US market status and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tazorac (tazarotene) prescribing information, Almirall, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4e4e4b81-420e-4492-8a74-80b692a80057) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

