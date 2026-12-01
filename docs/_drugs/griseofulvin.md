---
layout: default
title: Griseofulvin
parent: Model Prediction Only (L5)
nav_order: 762
evidence_level: L5
indication_count: 5
monitor_inn: "GRISEOFULVIN"
predicted_indications: ["myiasis", "wound myiasis", "creeping myiasis", "furuncular myiasis", "echinococcus granulosus infectious disease"]
last_modified_at: 2026-11-24
description: "Griseofulvin: predicted new indication Myiasis (evidence level L5). In the US: 22 FDA applications (12 active)"
---

# Griseofulvin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Griseofulvin: Myiasis
{: .text-alpha }

## One-Sentence Summary

Griseofulvin is an oral antifungal originally used to treat dermatophyte (tinea) infections of the skin, scalp, nails and groin.
The TxGNN model predicts it may be effective for **myiasis**, but **0 clinical trials** and **0 publications** currently support this direction.
The prediction is model-only and should be treated as a hypothesis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Myiasis |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 22) |
| Number of FDA Applications | 22 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for griseofulvin: "The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. […] The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. Activity In Vivo Griseofulvin may be active against most strains of the following dermatophytes as described in the INDICATIONS AND USAGE section: Epidermophyton floccosum, Microsporum audouinii, Microsporum canis, Microsporum gypseum, Trichophyton crateriformis, Trichophyton gallinae, Trichophyton interdigitalis, Trichophyton megnini, Trichophyton mentagrophytes, Trichophyton rubrum, Trichophyton sulphureum, Trichophyton schoenleini, Trichophyton tonsurans and Trichophyton verrucosum." ([DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d), label version 2025-05-14; accessed 2026-11-19.) Based on general pharmacology, griseofulvin is a fungistatic agent that is understood to disrupt microtubule function and mitosis in fungal cells. Its efficacy in dermatophyte infections is established.

The link to myiasis is weak. Myiasis is an infestation of tissue by fly (Diptera) larvae, which is a parasitic rather than fungal condition. No established mechanism connects griseofulvin to larvicidal activity. Standard care is already in place: larval removal, and ivermectin in selected cases.

The nearly identical scores across the myiasis subtypes (wound, creeping and furuncular myiasis all score 0.9934) suggest the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The high score should therefore be read as a model-level association, not proof of plausibility.

**Other predictions in the list:**

| Rank | Predicted Indication | Score | Comment |
|------|------|------|------|
| 2 | Wound myiasis | 0.9934 | Likely inherited from the parent term "myiasis"; no evidence |
| 3 | Creeping myiasis | 0.9934 | Treated with ivermectin or albendazole; no antiparasitic mechanism for griseofulvin |
| 4 | Furuncular myiasis | 0.9934 | Managed by larval extraction or occlusion; no larvicidal mechanism |
| 5 | Echinococcus granulosus infection | 0.9932 | The most conceivable mechanistically (tubulin targeting, as with benzimidazoles), but no demonstrated anthelmintic activity |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Griseofulvin has been marketed in the US, and no approved-indication text was recorded (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-griseofulvin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Griseofulvin is marketed in the US, with 10 valid licenses, and no approved-indication text was recorded for them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-griseofulvin-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA060569 | FULVICIN-U/F | CHARTWELL RX | Tablet; oral | Valid |
| ANDA061996 | FULVICIN P/G 330 | CHARTWELL RX | Tablet; oral | Valid |
| ANDA065200 | GRISEOFULVIN | CHARTWELL RX | Suspension; oral | Valid |
| ANDA065354 | GRISEOFULVIN | CIPLA | Suspension; oral | Valid |
| ANDA065394 | GRISEOFULVIN | ACTAVIS MID ATLANTIC | Suspension; oral | Valid |

Showing 5 of 22 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Available dosage forms were oral tablets (including coated tablets) and suspensions.

<!-- review:begin us-lic-20261112-griseofulvin-1 -->

> **Review correction (2026-11-12)**: Originally stated: "The remaining five licences are also cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261112-griseofulvin-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): liver failure; porphyria (including inherited porphyria and porphyrin metabolism disease); systemic lupus erythematosus (including the paediatric form); substance abuse/dependence; and agranulocytosis and neutropenia (including cyclic hematopoiesis and congenital neutropenia syndromes).
- **Drug interactions:** The interaction screening returned 100 records. Most of those listed are of Moderate severity, with a few Minor. Notable moderate interactions include:
  - Anticoagulants and antiplatelets: warfarin, dicoumarol, apixaban, rivaroxaban, ticagrelor
  - Antidiabetic agents: saxagliptin, linagliptin, repaglinide
  - Antimalarials and antiparasitics: artemether, mefloquine, praziquantel
  - Others: aprepitant, rolapitant, eliglustat, naloxegol, nitisinone, fostamatinib, macimorelin
  - Minor: acetylsalicylic acid, liraglutide

Please refer to the package insert for label warnings and contraindications, as these were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5), with no trials or publications and no plausible mechanism for activity against fly larvae. Established treatments already exist. Label safety data are missing.

<!-- review:begin us-lic-20261106-griseofulvin-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 10 valid licenses, and label safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-griseofulvin-3 -->

**To proceed, the following is needed:**
- Mechanism of action data for griseofulvin and a documented mechanistic rationale for myiasis
- FDA package insert warnings and contraindications, needed for safety screening
- In vitro or animal data showing larvicidal activity (for myiasis), or protoscolicidal or cyst-model data (for echinococcosis, the most conceivable alternative)
- A review of whether the identical subtype scores reflect an ontology artefact
- Assessment of the formulation and route needed for any new indication

<!-- review:begin us-lic-20261106-griseofulvin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Assessment of the formulation and route needed for any new indication, including the implications of the cancelled US marketing status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-griseofulvin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "including the implications of the cancelled US marketing status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses for them" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-12 | Removed: "The remaining five licences are also cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

