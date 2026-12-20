---
layout: default
title: Methenamine Hippurate
parent: Model Prediction Only (L5)
nav_order: 1033
evidence_level: L5
indication_count: 4
drugbank_id: DB06799
monitor_inn: "Methenamine"
predicted_indications: ["gonococcal urethritis", "Ureaplasma urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis"]
last_modified_at: 2026-12-20
description: "Methenamine Hippurate: predicted new indication Gonococcal urethritis (evidence level L5). In the US: 8 FDA applications (7 active)"
---

# Methenamine Hippurate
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

## Methenamine Hippurate: Gonococcal urethritis
{: .text-alpha }

## One-Sentence Summary

Methenamine hippurate is a urinary antiseptic that releases formaldehyde in acidic urine.
The TxGNN model predicts it may be effective for **gonococcal urethritis**, with a score of **0.9979**.
No clinical trials or publications directly support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gonococcal urethritis |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 8) |
| Authorization Number | 8 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for methenamine hippurate: "Microbiology: Methenamine hippurate tablets has antibacterial activity because the methenamine component is hydrolyzed to formaldehyde in acid urine. Hippuric acid, the other component, has some antibacterial activity and also acts to keep the urine acid." ([DailyMed: methenamine hippurate prescribing information, Jubilant Cadista Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4263d826-7de2-4011-b8ec-ba1f5222f0e6), label version 2026-02-03; accessed 2026-12-20.) From general pharmacology, methenamine hippurate is a urinary antiseptic: in acidic urine (pH below 6) it is hydrolyzed to formaldehyde, which is nonspecifically bactericidal.

The mechanistic link to gonococcal urethritis is plausible but weak. *Neisseria gonorrhoeae* infects the urethral mucosa and underlying tissue, while formaldehyde exposure from urine is brief and confined to the urinary lumen. Gonorrhea also requires systemic antibiotics with proven efficacy, such as ceftriaxone. The high score (0.9979) is a computational prediction and is not backed by any trial or publication.

Other predictions generated for this drug (Ureaplasma urethritis, uterine inflammatory disease, xanthogranulomatous pyelonephritis) have the same limitation: weak mechanistic fit and no supporting clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for gonococcal urethritis.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA205661 | METHENAMINE HIPPURATE | AUROBINDO PHARMA LTD | Tablet; oral | Valid |
| ANDA210068 | METHENAMINE HIPPURATE | INGENUS PHARMS LLC | Tablet; oral | Valid |
| ANDA212172 | METHENAMINE HIPPURATE | MICRO LABS | Tablet; oral | Valid |
| ANDA217675 | METHENAMINE HIPPURATE | JUBILANT CADISTA | Tablet; oral | Valid |
| ANDA219661 | METHENAMINE HIPPURATE | ZYDUS LIFESCIENCES | Tablet; oral | Valid |

Showing 5 of 8 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Seven of the eight licences are valid and one is cancelled. All products are oral tablets.

## Safety Considerations

Please refer to the package insert for safety information. No drug interactions were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no direct clinical or literature support (Evidence Level L5). The mechanism is weak for a tissue-based infection like gonococcal urethritis, where systemic antibiotics are the established treatment.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Preclinical or clinical evidence that methenamine-derived formaldehyde has activity against *N. gonorrhoeae* at urethral sites
- Comparison against standard systemic therapy to justify any further development

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: methenamine hippurate prescribing information, Jubilant Cadista Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4263d826-7de2-4011-b8ec-ba1f5222f0e6) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

