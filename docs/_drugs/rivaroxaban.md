---
layout: default
title: Rivaroxaban
parent: Model Prediction Only (L5)
nav_order: 1130
evidence_level: L5
indication_count: 4
monitor_inn: "RIVAROXABAN"
predicted_indications: ["rheumatoid arthritis", "gout", "HIV infectious disease", "brachydactyly-syndactyly syndrome"]
last_modified_at: 2026-11-24
description: "Rivaroxaban: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not available in the compiled data"
---

# Rivaroxaban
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

## Rivaroxaban: From Thromboembolic Disorders to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Rivaroxaban is an oral factor Xa inhibitor (anticoagulant). The data compiled for this report do not include an original indication text.
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but there are **0 registered clinical trials** and **4 publications** for this indication, none of which shows that rivaroxaban modifies rheumatoid arthritis activity or outcomes.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data (the approved-indication text is empty for all licenses) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 25 of 29) |
| Number of FDA Applications | 29 (active: 25) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for rivaroxaban: "XARELTO is a selective inhibitor of FXa. It does not require a cofactor (such as Anti-thrombin III) for activity. Rivaroxaban inhibits free FXa and prothrombinase activity. Rivaroxaban has no direct effect on platelet aggregation, but indirectly inhibits platelet aggregation induced by thrombin." ([DailyMed: Xarelto (rivaroxaban) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10db92f9-2300-4a80-836b-673e1ae91610), label version 2026-09-10; accessed 2026-11-19.) Based on general pharmacological knowledge, rivaroxaban is a direct factor Xa inhibitor used for anticoagulation. Its efficacy in venous thromboembolism and atrial fibrillation is established outside this dataset, but the compiled data do not state the original indication.

The only mechanistic link is a loose one. Rheumatoid arthritis is associated with a prothrombotic state, and inflammation-driven coagulation activation (for example, increased thrombin generation) gives a rationale for factor Xa inhibition. At most, this supports thromboprophylaxis in patients who also have rheumatoid arthritis. It does not support disease-modifying activity, and no evidence shows that rivaroxaban changes rheumatoid arthritis activity or outcomes. The high TxGNN score is a network-based prediction and should be read with caution.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin us-lic-20261105-rivaroxaban-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 9 licenses are valid, and the approved-indication text is not available for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-rivaroxaban-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33141212](https://pubmed.ncbi.nlm.nih.gov/33141212/) | 2020 | Review | JAMA | Review of diagnosis and treatment of lower extremity venous thromboembolism. Reports DVT incidence of 88 to 112 per 100,000 person-years and recurrence of 20% to 36% over 10 years. Not specific to rheumatoid arthritis. |
| [34175144](https://pubmed.ncbi.nlm.nih.gov/34175144/) | 2021 | Review | La Revue de médecine interne | Thrombin generation assay as a tool to assess hypercoagulability in autoimmune disease. Provides background on the prothrombotic state, with no rivaroxaban efficacy data. |
| [29621248](https://pubmed.ncbi.nlm.nih.gov/29621248/) | 2018 | Cohort | PLoS One | Adherence to rivaroxaban versus apixaban in non-valvular atrial fibrillation. Not related to rheumatoid arthritis. |
| [41918541](https://pubmed.ncbi.nlm.nih.gov/41918541/) | 2026 | Case report | Cureus | Recurrent embolic events despite anticoagulation in an 88-year-old woman with atrial fibrillation, chronic kidney disease, and rheumatoid arthritis on oral steroids. A comorbidity report only. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA208220 | RIVAROXABAN | BRECKENRIDGE | Tablet; oral | Valid |
| ANDA208334 | RIVAROXABAN | MICRO LABS | Tablet; oral | Valid |
| ANDA208534 | RIVAROXABAN | DR REDDYS | Tablet; oral | Valid |
| ANDA208544 | RIVAROXABAN | AUROBINDO PHARMA LTD | Tablet; oral | Valid |
| ANDA208546 | RIVAROXABAN | MSN | Tablet; oral | Valid |

Showing 5 of 29 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications are not available in the compiled data. Please refer to the package insert for these.

- **Disease associations from the knowledge graph** (network-derived contraindication edges, not label text): liver failure, kidney disease, pyoureter, liver disease, gallbladder disease, and blood coagulation disease.
- **Drug Interactions**: 100 interactions were found in total. The first 20 returned include these main ones:
  - **Major**: acetylsalicylic acid (aspirin), cobicistat, deferasirox, ibritumomab tiuxetan, tositumomab (I-131).
  - **Moderate**: aprepitant, dexamethasone, cimetidine, clarithromycin, eliglustat, miconazole, clotrimazole, fenfluramine, dexfenfluramine, rolapitant, sibutramine, troglitazone, sugammadex, iodide I-131, iodide I-123.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but it is a model output only. There are no clinical trials and no literature showing that rivaroxaban affects rheumatoid arthritis. In addition, the package insert safety information is missing, which blocks progression to safety screening.

<!-- review:begin us-lic-20261106-rivaroxaban-3 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US with 9 valid licenses, but the package insert safety information is missing, which blocks progression to safety screening." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-rivaroxaban-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap)
- Mechanism of action data and the original approved indications
- Preclinical or exploratory clinical evidence that factor Xa inhibition modifies rheumatoid arthritis activity

<!-- review:begin us-lic-20261106-rivaroxaban-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Preclinical or exploratory clinical evidence that factor Xa inhibition modifies rheumatoid arthritis activity / Clarification of the cancelled US licensing status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-rivaroxaban-2 -->

---

*Other predicted indications were also evaluated and all are on Hold:*
- **Gout** (score 0.9951, L5): no clinical trials, and the retrieved literature does not show efficacy.
- **HIV infectious disease** (score 0.9917, L4): the evidence concerns anticoagulant safety and drug interactions with boosted antiretrovirals, not treatment of HIV. The one Phase 2 trial (NCT00786422) is a venous thromboembolism study.
- **Brachydactyly-syndactyly syndrome** (score 0.9910, L5): no trials or literature, and no plausible mechanism. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 9 licenses are valid, and the approved-indication text is not available for any of them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Clarification of the cancelled US licensing status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xarelto (rivaroxaban) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10db92f9-2300-4a80-836b-673e1ae91610) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

