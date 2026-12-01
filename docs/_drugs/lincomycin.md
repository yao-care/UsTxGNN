---
layout: default
title: Lincomycin
parent: Model Prediction Only (L5)
nav_order: 862
evidence_level: L5
indication_count: 3
monitor_inn: "LINCOMYCIN"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia"]
last_modified_at: 2026-11-24
description: "Lincomycin: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). In the US: 9 FDA applications (6 active)"
---

# Lincomycin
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

## Lincomycin: Polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Lincomycin is a lincosamide antibiotic, originally used to treat pneumococcal, staphylococcal and streptococcal infections.
The TxGNN model predicts it may be effective for **polyclonal hyperviscosity syndrome**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9914 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 9) |
| Number of FDA Applications | 9 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lincomycin: "Lincomycin inhibits bacterial protein synthesis by binding to the 23S RNA of the 50S subunit of the bacterial ribosome. Lincomycin is predominantly bacteriostatic in vitro." ([DailyMed: Lincocin (lincomycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c01906fa-2c73-4c13-9765-2fd06628d263), label version 2025-03-10; accessed 2026-11-19.) Based on general pharmacology, lincomycin is a lincosamide antibiotic that inhibits bacterial protein synthesis by binding the 50S ribosomal subunit. Its efficacy in gram-positive bacterial infections is established.

For the predicted indication, **no established mechanistic link was identified**. Polyclonal hyperviscosity syndrome arises from elevated serum immunoglobulins, for example in autoimmune disease or chronic infection. An antibacterial would not directly address this. Any benefit would at most be indirect, through treating an underlying infection.

The high TxGNN score (0.9914) is a TxGNN model (deep learning) prediction only. It is not supported by any trial or publication, and it should be treated as a hypothesis, not as evidence.

Two other predictions had the same pattern of no supporting evidence and no plausible mechanism:
- **Hyperamylasemia** (score 0.9914): lincomycin has no known action on amylase regulation, and antibiotics are occasionally associated with pancreatitis-related enzyme elevations, so the safety direction may be opposite to a benefit.
- **Congenital analbuminemia** (score 0.9906): this is a genetic disorder of albumin synthesis (ALB mutations) that a bacterial ribosome inhibitor would not correct.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-lincomycin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "One further licence (ANDA215082, Armas Pharmaceuticals, injection solution) is also cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lincomycin-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA201746 | LINCOMYCIN HYDROCHLORIDE | XGEN PHARMS | Injectable; injection | Valid |
| ANDA212770 | LINCOMYCIN HYDROCHLORIDE | QUAGEN | Injectable; injection | Valid |
| ANDA215082 | LINCOMYCIN HYDROCHLORIDE | MICRO LABS | Injectable; injection | Valid |
| ANDA215657 | LINCOMYCIN HYDROCHLORIDE | GLAND | Injectable; injection | Valid |
| ANDA216662 | LINCOMYCIN HYDROCHLORIDE | HAINAN POLY | Injectable; injection | Valid |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindication-related conditions (knowledge-graph data, not label text)**: liver failure, *Clostridium difficile* colitis, perinatal necrotizing enterocolitis, colitis, digestive system disease, and intestinal disease. This suggests caution in patients with gastrointestinal or hepatic disease.
- **Drug Interactions**: 21 interactions were recorded. Those rated Moderate:
  - Balsalazide
  - Picosulfuric acid
  - Attapulgite
  - Kaolin
  - Erythromycin
  - Ethinylestradiol

  Others have an unclassified severity, including warfarin, metformin, morphine, simvastatin, omeprazole, cimetidine, ranitidine, lidocaine and clotrimazole.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials, no literature and no plausible mechanistic link to the antibacterial action of lincomycin. In addition, the gastrointestinal contraindication signals (especially *C. difficile* colitis) add safety concerns.

**To proceed, the following is needed:**
- Official package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data for lincomycin
- A biological hypothesis connecting lincosamide pharmacology to immunoglobulin-driven hyperviscosity, followed by preclinical or observational evidence
- Clarification of the current regulatory and supply status

<!-- review:begin us-lic-20261106-lincomycin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the current regulatory and supply status, since the drug is marketed in the US with 6 valid licenses of 6" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lincomycin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "One further licence (ANDA215082, Armas Pharmaceuticals, injection solution) is also cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 6 valid licenses of 6" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lincocin (lincomycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c01906fa-2c73-4c13-9765-2fd06628d263) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

