---
layout: default
title: Glatiramer
parent: Model Prediction Only (L5)
nav_order: 752
evidence_level: L5
indication_count: 1
monitor_inn: "GLATIRAMER"
predicted_indications: ["hemoglobinopathy"]
last_modified_at: 2026-11-24
description: "Glatiramer: predicted new indication Hemoglobinopathy (evidence level L5). Approved use: Not listed in the data compiled for this report (generally used for r…"
---

# Glatiramer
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

## Glatiramer: From Multiple Sclerosis to Hemoglobinopathy
{: .text-alpha }

## One-Sentence Summary

Glatiramer is an immunomodulator marketed under the brand name Copaxone and as generics, used in multiple sclerosis (MS).
The TxGNN model predicts it may be effective for **hemoglobinopathy**,
but currently there are **0 clinical trials** and only **1 loosely related publication**, which does not study glatiramer in this condition.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the data compiled for this report (generally used for relapsing multiple sclerosis) |
| Predicted New Indication | Hemoglobinopathy |
| TxGNN Prediction Score | 0.9903 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 11) |
| Number of FDA Applications | 11 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for glatiramer: "The mechanism(s) by which glatiramer acetate exerts its effects in patients with MS are not fully understood. However, glatiramer acetate is thought to act by modifying immune processes that are believed to be responsible for the pathogenesis of MS." ([DailyMed: Glatopa (glatiramer acetate) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0679689e-8930-4d6a-b922-5125082b2716), label version 2026-10-26; accessed 2026-11-19.) Based on general knowledge, glatiramer acetate is an immunomodulator that shifts T-cell responses toward a Th2 phenotype and induces regulatory T cells. It is used in multiple sclerosis.

No plausible direct mechanistic link to hemoglobinopathies (such as sickle cell disease or thalassemia) has been established. The only linked publication (PMID 28372806) is a case-based commentary on immune disorders after natalizumab discontinuation in an MS patient who also had beta thalassemia. It does not evaluate glatiramer in hemoglobinopathy. The very high score (0.9903) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28372806](https://pubmed.ncbi.nlm.nih.gov/28372806/) | 2017 | Case-based commentary | Revue neurologique | Multiple immune disorders after natalizumab discontinuation in a woman with MS and a history of beta thalassemia; glatiramer was not evaluated for hemoglobinopathy |

## US Market Information

The drug has been marketed in the US, and no approved indication text is available in the data compiled for this report (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-glatiramer-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 9 of 9 licenses valid, and no approved indication text is available in the data compiled for this report." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-glatiramer-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090218 | GLATOPA | SANDOZ | Injectable; subcutaneous | Valid |
| ANDA091646 | GLATIRAMER ACETATE | MYLAN | Injectable; subcutaneous | Valid |
| ANDA203857 | GLATIRAMER ACETATE | SYNTHON BV | Injectable; subcutaneous | Valid |
| ANDA206873 | GLATIRAMER ACETATE | SYNTHON BV | Injectable; subcutaneous | Valid |
| ANDA206921 | GLATOPA | SANDOZ | Injectable; subcutaneous | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: One interaction is recorded. **Natalizumab** is classed as **Major** (source: DDInter).

For other safety information, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a score from the TxGNN model (deep learning). There are no clinical trials, the single linked publication does not study glatiramer in hemoglobinopathy, and no mechanistic link is established.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently blocking safety screening)
- Mechanism of action data (e.g., from DrugBank)
- Preclinical or mechanistic evidence linking glatiramer's immunomodulation to hemoglobinopathy pathophysiology
- Clarification of which hemoglobinopathy (sickle cell disease, thalassemia, etc.) is targeted, and of the route and formulation requirements
- Confirmation of current regulatory and market status

<!-- review:begin us-lic-20261106-glatiramer-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmation of current regulatory and market status (9 of 9 US licenses are currently valid)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-glatiramer-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 9 of 9 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "(9 of 9 US licenses are currently valid)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Glatopa (glatiramer acetate) prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0679689e-8930-4d6a-b922-5125082b2716) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

