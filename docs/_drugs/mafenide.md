---
layout: default
title: Mafenide
parent: Model Prediction Only (L5)
nav_order: 881
evidence_level: L5
indication_count: 10
monitor_inn: "MAFENIDE"
predicted_indications: ["irritable bowel syndrome", "cauda equina syndrome", "panuveitis (disease)", "iris disease", "uveitis", "acne (disease)", "isolated iridoschisis", "abnormal pupillary function (disease)", "benign neoplasm of iris", "iris cancer"]
last_modified_at: 2026-11-20
description: "Mafenide: predicted new indication Irritable bowel syndrome (evidence level L5). Approved use: Not stated in the available regulatory data"
---

# Mafenide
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

## Mafenide: From Burn Wound Infection to Irritable Bowel Syndrome
{: .text-alpha }

## One-Sentence Summary

Mafenide is a topical sulfonamide antimicrobial, which has been sold in the US as a cream under the brand name Sulfamylon (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **irritable bowel syndrome**, but **no clinical trials and no publications** currently support this prediction.

<!-- review:begin us-lic-20261201m-mafenide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Mafenide is a topical sulfonamide antimicrobial, sold in the US as a cream under the brand name Sulfamylon." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-mafenide-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the available regulatory data (the license record has no indication text) |
| Predicted New Indication | Irritable bowel syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 4) |
| Number of FDA Applications | 4 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for mafenide: "SULFAMYLON Cream, applied topically produces a marked reduction in the bacterial population present in the avascular tissues of second- and third-degree burns. Reduction in bacterial growth after application of SULFAMYLON Cream has also been reported to permit spontaneous healing of deep partial-thickness burns, and thus prevent conversion of burn wounds from partial-thickness to full-thickness." ([DailyMed: Sulfamylon (mafenide acetate) prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=008eaa23-8f19-4e39-85ff-540c1c834a9e), label version 2023-07-03; accessed 2026-11-19.) Based on known information, mafenide is a topical sulfonamide antimicrobial and carbonic anhydrase inhibitor. It is a topical agent, and the data compiled for this report do not state its original indication.

No mechanistic link to irritable bowel syndrome has been established. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. A topical antimicrobial has no plausible rationale for a functional gut disorder, and the route of administration is also incompatible. The prediction should be treated as a weak, unsupported signal.

Other top-ranked predictions show the same pattern. These include cauda equina syndrome, panuveitis, iris disease, uveitis, acne and several iris-related conditions. Their scores are all between 0.9992 and 0.9997. Acne is the most biologically plausible, since mafenide is a topical antibacterial. Even so, it is not established against *Cutibacterium acnes* and carries pain, burning and metabolic acidosis concerns. Many of the ocular predictions appear to reflect similarities the model learned between related eye diseases, not drug-specific biology.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA016763 | SULFAMYLON | RISING | Cream; topical | Valid |
| ANDA201511 | MAFENIDE ACETATE | PH HEALTH | For solution; topical | Discontinued in Drugs@FDA |
| ANDA206716 | MAFENIDE ACETATE | INGENUS PHARMS LLC | For solution; topical | Discontinued in Drugs@FDA |
| NDA019832 | SULFAMYLON | MYLAN INSTITUTIONAL | For solution; topical | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from the TxGNN knowledge graph, not label text): kidney disease, pyoureter, acidosis disorder, metabolic acidosis, G6PD deficiency, glycogen storage disease, cystinuria, galactosemia, lung disease, and an obsolete rare pulmonary disease category.
- No drug interactions were found in the queried data.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no trials, no literature and no mechanistic rationale. This makes it poorly suited to a gastrointestinal indication.

<!-- review:begin us-lic-20261031-mafenide-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction rests only on a model score, with no trials, no literature and no mechanistic rationale. The only US license is cancelled, and mafenide is a topical product with notable tissue toxicity and metabolic acidosis risk." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-mafenide-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Any preclinical or clinical evidence linking mafenide to irritable bowel syndrome
- A route-of-administration assessment, since the US products in the FDA data are topical (cream and topical solution)
- If the team wants to pursue a more plausible direction, a separate assessment of acne, where a topical antibacterial rationale exists, compared with established alternatives

<!-- review:begin us-lic-20261201s-mafenide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "since only a topical cream has been marketed" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-mafenide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and mafenide is a topical product with notable tissue toxicity and metabolic acidosis risk" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sulfamylon (mafenide acetate) prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=008eaa23-8f19-4e39-85ff-540c1c834a9e) |
| 2026-12-01 | “only a topical cream marketed” → topical cream and solution in FDA data | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Mafenide is a topical sulfonamide antimicrobial, sold in the US as a c…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

