---
layout: default
title: Plazomicin
parent: Model Prediction Only (L5)
nav_order: 1054
evidence_level: L5
indication_count: 7
monitor_inn: "PLAZOMICIN"
predicted_indications: ["gonococcal urethritis", "Ureaplasma urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis", "hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia"]
last_modified_at: 2026-11-20
description: "Plazomicin: predicted new indication Gonococcal urethritis (evidence level L5). Approved use: Urinary tract infection"
---

# Plazomicin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Plazomicin: From Urinary Tract Infection to Gonococcal Urethritis
{: .text-alpha }

## One-Sentence Summary

Plazomicin is an aminoglycoside antibiotic, originally used to treat urinary tract infections.
The TxGNN model predicts it may be effective for **gonococcal urethritis**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection |
| Predicted New Indication | Gonococcal urethritis |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| US Market Status | Not marketed (licenses canceled: 1 of 1) |
| Number of FDA Applications | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for plazomicin: "ZEMDRI is an antibacterial drug. […] Plazomicin is an aminoglycoside that acts by binding to bacterial 30S ribosomal subunit, thereby inhibiting protein synthesis. Plazomicin has concentration-dependent bactericidal activity as measured by time kill studies." ([DailyMed: Zemdri (Plazomicin) (plazomicin) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eccf9fd9-53ac-4252-a106-5567b3a82a70), label version 2024-12-20; accessed 2026-11-19.) Based on known information, plazomicin belongs to the aminoglycoside class, which acts against many Gram-negative bacteria, including Enterobacterales. Its efficacy in urinary tract infection is the basis of its original use.

*Neisseria gonorrhoeae* is also a Gram-negative pathogen, and other aminoglycosides (e.g., gentamicin) have been used in gonorrhea treatment. This gives the prediction a plausible antibacterial link. However, plazomicin has not been established for gonococcal infection, and current standard-of-care options are well defined. The high score (0.9964) comes from the TxGNN model (deep learning) and is a computational output only; it may reflect similarities the model learned between related diseases, not biological evidence. Its current US status is shown in the Quick Overview and in the table under US Market Information.

<!-- review:begin us-lic-20261031-plazomicin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is currently marketed in the US (1 valid licence of 1)." Removed: its description of the US products did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-plazomicin-1 -->

Other predicted indications are weaker still. The closest to the approved use is xanthogranulomatous pyelonephritis (a Gram-negative-associated condition usually managed surgically, with antibiotics as an adjunct). Ureaplasma urethritis is unlikely to respond because Ureaplasma lacks a cell wall and aminoglycosides are not reliable against it. Hyperamylasemia, polyclonal hyperviscosity syndrome and congenital analbuminemia have no plausible antibacterial mechanism; their scores from the TxGNN model (deep learning) may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA210303 | ZEMDRI | CIPLA USA | Solution; intravenous | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 70 interactions were identified in total. Those listed below are from the first 20 records reviewed.
  - **Major**: Magnesium sulfate, Mannitol
  - **Moderate**: Amphotericin B (including lipid complex, cholesteryl sulfate and liposomal forms), other aminoglycosides and related antibiotics (kanamycin, neomycin, neomycin topical, vancomycin), proton pump inhibitors (rabeprazole, omeprazole, lansoprazole, dexlansoprazole, pantoprazole), aminosalicylates (mesalazine, balsalazide, olsalazine), acetylsalicylic acid, picosulfuric acid
- **Class considerations**: Aminoglycoside nephrotoxicity and ototoxicity are class concerns. The interaction list above is consistent with this (combinations with other nephrotoxic or ototoxic agents). Please refer to the package insert for full safety information, including warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications (evidence level L5). Although there is a plausible antibacterial link for gonococcal urethritis, standard-of-care options are well established. The remaining predicted indications lack a credible mechanism.

<!-- review:begin us-lic-20261201s-plazomicin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "standard-of-care options are well established, and the product's US authorization is cancelled." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-plazomicin-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (required before any safety screening)
- Mechanism of action data
- In vitro susceptibility data for *N. gonorrhoeae* and comparison with current standard-of-care agents
- Any clinical or observational evidence in gonococcal urethritis
- Assessment of the feasibility of reintroducing or re-licensing the product, given its current US status (shown in the Quick Overview and in the table under US Market Information)

<!-- review:begin us-lic-20261201s-plazomicin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Assessment of the feasibility of reintroducing or re-licensing the product, given the cancelled US status" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-plazomicin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "The drug i curre t marketed in the (1 v lid e ce" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zemdri (Plazomicin) (plazomicin) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eccf9fd9-53ac-4252-a106-5567b3a82a70) |
| 2026-12-01 | “authorization cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “given cancelled status” → given current status (pointer) | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

