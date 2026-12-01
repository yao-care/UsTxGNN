---
layout: default
title: Trolamine Salicylate
parent: Model Prediction Only (L5)
nav_order: 1267
evidence_level: L5
indication_count: 10
monitor_inn: "TROLAMINE SALICYLATE"
predicted_indications: ["exostosis", "tendinitis", "idiopathic granulomatous myositis", "myositis fibrosa", "fibromyalgia", "inclusion body myositis", "exostoses, multiple,", "rheumatoid arthritis", "headache disorder", "gout"]
last_modified_at: 2026-11-24
description: "Trolamine Salicylate: predicted new indication Exostosis (evidence level L5). Approved use: Not stated in the data compiled for this report . The product names s…"
---

# Trolamine Salicylate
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

## Trolamine Salicylate: From Topical Pain Relief to Exostosis
{: .text-alpha }

## One-Sentence Summary

Trolamine salicylate is a topical salicylate used in over-the-counter pain relief creams. The TxGNN model predicts it may be effective for **exostosis**, with a very high computational score. However, there are currently **0 clinical trials** and **0 publications** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the approved indication text of all three licenses is empty). The product names suggest topical pain and arthritis relief. |
| Predicted New Indication | Exostosis |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 25) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available. Based on known information, trolamine salicylate is a topical salicylate with cyclooxygenase (COX) inhibiting analgesic and anti-inflammatory activity, and it has been marketed in creams for local muscle and joint pain.

Exostosis is a structural bony outgrowth. There is no plausible mechanism by which a topical NSAID-like agent would alter it. At most, the drug could relieve associated local pain. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. There is no supporting clinical or literature evidence, so the prediction is not considered mechanistically convincing.

Other predicted indications are more plausible on class-level reasoning, though they also lack any supporting evidence in the compiled data:

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|------|
| 2 | Tendinitis | 0.9970 | L5 | Symptomatic relief is plausible through prostaglandin inhibition. Worth investigating as a research question. |
| 8 | Rheumatoid arthritis | 0.9925 | L5 | Symptomatic pain relief in superficial joints is conceivable, not disease-modifying. Research question. |
| 5 | Fibromyalgia | 0.9959 | L5 | Centrally mediated pain, so limited benefit expected. |
| 9 | Headache disorder | 0.9923 | L5 | Limited systemic absorption from topical use. |
| 10 | Gout | 0.9918 | L5 | No urate-lowering effect. |
| 3, 4, 6 | Idiopathic granulomatous myositis, myositis fibrosa, inclusion body myositis | 0.9965, 0.9965, 0.9946 | L5 | No plausible disease-modifying role for a topical salicylate. |
| 7 | Multiple exostoses | 0.9943 | L5 | Genetic skeletal disorder (EXT1/EXT2) unrelated to salicylate pharmacology. |

The identical scores for idiopathic granulomatous myositis and myositis fibrosa (0.9965 each) suggest the TxGNN model (deep learning) learned similarities between these related diseases rather than disease-specific evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0225-0360 | MOBISYL | BF ASCHER AND CO INC | Cream | NDC listing, no FDA application (OTC monograph drug) |
| NDC 41167-0570 | Aspercreme Pain Relieving | Chattem, Inc. | Cream | NDC listing, no FDA application (OTC monograph drug) |
| NDC 41250-356 | Meijer Pain Relieving Balm Analgesic | Meijer Distribution, Inc | Cream | NDC listing, no FDA application (OTC monograph drug) |
| NDC 41250-418 | Meijer Analgesic with Aloe Topical Analgesic | Meijer Distribution, Inc | Cream | NDC listing, no FDA application (OTC monograph drug) |
| NDC 50804-207 | Arthritis Relief GoodSense | Geiss, Destin & Dunn, Inc | Cream | NDC listing, no FDA application (OTC monograph drug) |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The drug is also recorded in spray form.

<!-- review:begin us-lic-20261106-trolamine_salicylate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All three licenses are single-ingredient products and all are cancelled. The drug is also recorded in spray form." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-trolamine_salicylate-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

No drug-drug interaction records were found, and no contraindications were identified from the knowledge graph.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction (exostosis) rests only on a score from the TxGNN model (deep learning), with no clinical trials or literature and no plausible mechanistic link. In addition, the drug is marketed, but the safety label data are missing. Tendinitis and rheumatoid arthritis are more plausible symptomatic-relief directions but are also prediction-only at this stage.

<!-- review:begin us-lic-20261106-trolamine_salicylate-2 -->

> **Review correction (2026-11-06)**: Originally stated: "In addition, the drug is marketed with 3 valid licenses, but the safety label data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-trolamine_salicylate-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data, for example from DrugBank
- A literature and trial search for topical salicylates and NSAIDs in tendinopathy and inflammatory arthritis, as the more plausible alternatives
- Confirmation of the original approved indications and a review of the US regulatory status
- Route compatibility assessment between the available topical forms and the intended use

<!-- review:begin us-lic-20261201s-trolamine_salicylate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the original approved indications and a review of why the licenses were cancelled" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-trolamine_salicylate-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All three licenses are single-ingredient products and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "with 3 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “why the licenses were cancelled” → US regulatory status | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

