---
layout: default
title: Raloxifene
parent: Model Prediction Only (L5)
nav_order: 1105
evidence_level: L5
indication_count: 4
monitor_inn: "Raloxifene"
predicted_indications: ["duodenal ulcer (disease)", "hypoalphalipoproteinemia", "duodenal obstruction", "duodenogastric reflux"]
last_modified_at: 2026-11-24
description: "Raloxifene: predicted new indication duodenal ulcer (evidence level L5). Approved use: Postmenopausal osteoporosis / osteoporosis"
---

# Raloxifene
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Raloxifene: From Postmenopausal Osteoporosis to Duodenal Ulcer
{: .text-alpha }

## One-Sentence Summary

Raloxifene is a selective estrogen receptor modulator (SERM), originally used to treat postmenopausal osteoporosis.
The TxGNN model predicts it may be effective for **duodenal ulcer**, but **0 clinical trials** and **0 publications** currently support this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Postmenopausal osteoporosis / osteoporosis |
| Predicted New Indication | Duodenal ulcer |
| TxGNN Prediction Score | 0.9972 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 10) |
| Number of FDA Applications | 10 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for raloxifene: "Raloxifene is an estrogen agonist/antagonist, commonly referred to as a selective estrogen receptor modulator (SERM). The biological actions of raloxifene are largely mediated through binding to estrogen receptors. This binding results in activation of estrogenic pathways in some tissues (agonism) and blockade of estrogenic pathways in others (antagonism)." ([DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9), label version 2026-02-11; accessed 2026-11-19.) Based on known information, raloxifene is a selective estrogen receptor modulator, and its efficacy in postmenopausal osteoporosis has been established. Whether it could apply to duodenal ulcer is unclear.

No mechanistic link is supported by the data compiled for this report. One speculative idea is that estrogen receptor effects might influence gastric or duodenal mucosal protection, but no retrieved evidence backs this. The high TxGNN score (0.9972) is a TxGNN model (deep learning) prediction only and should not be read as evidence of efficacy.

Other predicted indications show the same pattern:

| Rank | Predicted Indication | Score | Comment |
|------|------|------|------|
| 2 | Hypoalphalipoproteinemia | 0.9965 | Raloxifene modestly lowers LDL-C and total cholesterol, but has little documented HDL-raising effect. The link is speculative. |
| 3 | Duodenal obstruction | 0.9964 | The condition is mostly structural or mechanical and unlikely to respond to a SERM. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |
| 4 | Duodenogastric reflux | 0.9959 | A motility and pyloric-function disorder with no documented role for estrogen receptor modulation. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-raloxifene-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further cancelled ANDAs (ANDA211324 and ANDA206384) are not shown. All 7 records are oral dosage forms and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-raloxifene-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078193 | RALOXIFENE HYDROCHLORIDE | TEVA PHARMS USA | Tablet; oral | Valid |
| ANDA090842 | RALOXIFENE HYDROCHLORIDE | INVAGEN PHARMS | Tablet; oral | Valid |
| ANDA200825 | RALOXIFENE HYDROCHLORIDE | WATSON LABS INC | Tablet; oral | Valid |
| ANDA204310 | RALOXIFENE HYDROCHLORIDE | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA204491 | RALOXIFENE HYDROCHLORIDE | GLENMARK PHARMS LTD | Tablet; oral | Valid |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindication signals from the knowledge graph** (these come from model graph edges, not package insert text): hypertension and hypertensive disorder, liver disease, gallbladder disease, atrial fibrillation, hypertriglyceridemia, thrombophlebitis, coronary artery disease, stroke and cerebrovascular disorders, cerebral infarction, transient ischemic attack, vertebrobasilar insufficiency, pulmonary embolism, retinal artery occlusion, thrombophilia, antiphospholipid syndrome, and impaired renal function. The theme is mainly thromboembolic and cardiovascular risk.
- **Drug Interactions**: The interaction search returned 100 records. None carry a severity level. The first 20 listed include calcitriol, pantoprazole, glimepiride, mesalazine, doxycycline, clotrimazole, morphine, metformin, omeprazole, lansoprazole, sucralfate, rosiglitazone, vancomycin, lactulose, triamcinolone, simvastatin, nystatin, nateglinide, scopolamine, and tetracycline. Clinical significance cannot be judged without severity grading.

Please refer to the package insert for full warnings and contraindications, as label text was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials, literature, or mechanistic rationale (Evidence Level L5). The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The signals do not justify moving forward.

<!-- review:begin us-lic-20261106-raloxifene-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-raloxifene-2 -->

**To proceed, the following is needed:**
- Mechanism of action data and a credible biological link between estrogen receptor modulation and duodenal ulcer pathophysiology
- Preclinical or observational evidence in duodenal ulcer or related gastric mucosal models
- Package insert warnings and contraindications to complete the safety screening
- Severity grading for drug interactions, especially with agents commonly used in peptic ulcer disease (PPIs, sucralfate)
- Clarification of regulatory status for the new indication, and a review of the route and dosing needed for the new indication
- A benefit-risk assessment in a population different from postmenopausal women, given the thromboembolic risk signals

<!-- review:begin us-lic-20261106-raloxifene-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of regulatory status for the new indication, since the drug is marketed in the US with 7 valid licenses, and a review of the route and dosing needed for the new indication" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-raloxifene-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Two further cancelled ANDAs (ANDA211324 and ANDA206384) are not shown. All 7 records are oral dosage forms and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

