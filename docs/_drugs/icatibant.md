---
layout: default
title: Icatibant
parent: Model Prediction Only (L5)
nav_order: 785
evidence_level: L5
indication_count: 6
monitor_inn: "ICATIBANT"
predicted_indications: ["serpinopathy with toxic serpin polymerization", "pseudo-von Willebrand disease", "primary release disorder of platelets", "immune-mediated necrotizing myopathy", "antisynthetase syndrome", "Glanzmann thrombasthenia"]
last_modified_at: 2026-11-24
description: "Icatibant: predicted new indication Serpinopathy with toxic serpin polymerization (evidence level L5). In the US: 11 FDA applications (9 active)"
---

# Icatibant
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Icatibant: Serpinopathy with toxic serpin polymerization
{: .text-alpha }

## One-Sentence Summary

Icatibant is a bradykinin B2 receptor antagonist that has been marketed in the United States as an injectable product (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be relevant to **serpinopathy with toxic serpin polymerization**, with a score of 0.9999. **No clinical trials and no publications** currently support this prediction, so it remains a computational signal only.

<!-- review:begin us-lic-20261201m-icatibant-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Icatibant is a bradykinin B2 receptor antagonist that is marketed in the United States as an injectable product." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-icatibant-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Serpinopathy with toxic serpin polymerization |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 9 of 11) |
| Number of FDA Applications | 11 (active: 9) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for icatibant: "Icatibant is a competitive antagonist selective for the bradykinin B2 receptor, with an affinity similar to bradykinin. Hereditary angioedema is caused by an absence or dysfunction of C1-esterase-inhibitor, a key regulator of the Factor XII/kallikrein proteolytic cascade that leads to bradykinin production." ([DailyMed: Firazyr (icatibant acetate) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ed6657ca-ab68-477a-9968-e12dc928b540), label version 2025-07-07; accessed 2026-11-19.) From pharmacology records, icatibant is a peptide that acts on the bradykinin B1 and B2 receptors (genes BDKRB1 and BDKRB2). By blocking bradykinin signalling, it reduces the vascular leak and swelling driven by bradykinin.

The high score most likely reflects shared associations with the serpin protein family in the model's network of biological relationships. Toxic serpin polymerization, however, is a different type of problem: proteins misfold and aggregate. It is not primarily driven by bradykinin, and there is no clear reason why B2 receptor blockade would help. The score is therefore a computational prediction without clinical or literature support, and it should be treated as a hypothesis, not as a finding.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA208317 | ICATIBANT ACETATE | FRESENIUS KABI USA | Injectable; subcutaneous | Valid |
| ANDA210118 | ICATIBANT ACETATE | TEVA PHARMS USA | Injectable; subcutaneous | Valid |
| ANDA211021 | ICATIBANT ACETATE | JIANGSU HANSOH PHARM | Injectable; subcutaneous | Valid |
| ANDA211501 | ICATIBANT ACETATE | WILSHIRE PHARMS INC | Injectable; subcutaneous | Valid |
| ANDA212081 | ICATIBANT ACETATE | NANG KUANG PHARM CO | Injectable; subcutaneous | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Only the first 5 are listed here.

<!-- review:begin us-lic-20261105-icatibant-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 8 licences on record are valid. Only the first 5 are listed here." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-icatibant-1 -->

## Safety Considerations

- **Drug Interactions**: 12 interaction records were found. Ten ACE inhibitors are flagged at Moderate level: benazepril, captopril, enalapril, perindopril, trandolapril, moexipril, lisinopril, quinapril, ramipril and fosinopril. The remaining two records describe icatibant's pharmacological action on the B1 and B2 bradykinin receptors, not drug-drug interactions.

For warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting trials or publications, and no plausible mechanistic link between bradykinin B2 blockade and toxic serpin polymerization. Evidence is at the model-prediction-only level (L5).

**To proceed, the following is needed:**
- A mechanistic rationale showing how bradykinin signalling contributes to this disease
- Preclinical or published evidence directly studying icatibant in this condition
- Review of the full package insert for warnings and contraindications
- Confirmed mechanism of action data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 8 licences on record are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Firazyr (icatibant acetate) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ed6657ca-ab68-477a-9968-e12dc928b540) |
| 2026-12-01 | “Icatibant is a bradykinin B2 receptor antagonist that is marketed in t…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

