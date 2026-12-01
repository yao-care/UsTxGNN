---
layout: default
title: Triheptanoin
parent: Model Prediction Only (L5)
nav_order: 1262
evidence_level: L5
indication_count: 10
monitor_inn: "TRIHEPTANOIN"
predicted_indications: ["tetanic cataract", "diabetes mellitus type 2 associated cataract", "mature cataract", "craniostenosis cataract", "immature cataract", "diabetic cataract", "cortical cataract", "nuclear senile cataract", "senile cataract", "antithrombin deficiency type 2"]
last_modified_at: 2026-11-20
description: "Triheptanoin: predicted new indication Tetanic cataract (evidence level L5). Approved use: Not available"
---

# Triheptanoin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Triheptanoin: From an Unspecified Original Indication to Tetanic Cataract
{: .text-alpha }

## One-Sentence Summary

Triheptanoin is a synthetic triglyceride of heptanoate (a seven-carbon fatty acid). Its US brand name is DOJOLVI, but the data compiled for this report do not list an approved indication.
The TxGNN model predicts it may be effective for **tetanic cataract**, but there are currently **0 clinical trials** and **0 publications** supporting this direction.
The prediction rests on the model score alone.

<!-- review:begin us-lic-20261201s-triheptanoin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "It was marketed in the US as DOJOLVI, but" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-triheptanoin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (the approved indication text is empty in the US license record) |
| Predicted New Indication | Tetanic cataract |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for triheptanoin: "Triheptanoin is a medium-chain triglyceride consisting of three odd-chain 7-carbon length fatty acids (heptanoate) that provide a source of calories and fatty acids to bypass the long-chain FAOD enzyme deficiencies for energy production and replacement." ([DailyMed: Dojolvi (triheptanoin) prescribing information, Ultragenyx Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4cfeb8bd-143e-4dd7-bc34-b0bcda02460d), label version 2025-06-10; accessed 2026-11-19.) Based on general knowledge of its chemistry, triheptanoin is a triglyceride of heptanoate (C7). It is thought to supply anaplerotic substrates, such as propionyl-CoA and succinyl-CoA, to the TCA cycle, which supports cellular energy metabolism.

The link to the predicted indication is speculative. Tetanic cataract is a lens opacity associated with low blood calcium. No connection between triheptanoin's metabolic action and calcium-related lens changes has been identified, and no trial or publication tests it.

The same score (0.9998) is shared by other cataract subtypes, including mature and immature cataract, while diabetic, cortical and senile cataract score 0.9997. These scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Other top-ranked predictions, such as type 2 antithrombin deficiency (0.9997), also lack any plausible mechanism.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA213687 | DOJOLVI | ULTRAGENYX PHARM INC | Liquid; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: One interaction is recorded in the DDInter database. **Orlistat** carries a **Major** interaction level with triheptanoin. Orlistat reduces dietary fat absorption, so this pairing should be avoided or reviewed carefully.

Please refer to the package insert for warnings and contraindications, which are not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for tetanic cataract is supported only by a model score, with no clinical trials, literature or plausible mechanism. The key safety labeling is missing. The evidence level is L5.

<!-- review:begin us-lic-20261106-triheptanoin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US license is also cancelled, and the key safety labeling is missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-triheptanoin-1 -->

**To proceed, the following is needed:**
- The FDA package insert (warnings, contraindications and approved indication), which is a blocking gap for safety screening
- Mechanism of action data from DrugBank
- Preclinical or mechanistic evidence linking anaplerotic metabolism to lens physiology or calcium-related cataract
- Route and formulation feasibility for an ocular or systemic indication, which has not been assessed
- Review of the other top-ranked predictions, since their scores are essentially identical and none has supporting evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "he US license is also cancelled, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dojolvi (triheptanoin) prescribing information, Ultragenyx Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4cfeb8bd-143e-4dd7-bc34-b0bcda02460d) |
| 2026-12-01 | “was marketed as DOJOLVI” → US brand name DOJOLVI | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

