---
layout: default
title: Meclizine
parent: Model Prediction Only (L5)
nav_order: 893
evidence_level: L5
indication_count: 6
monitor_inn: "MECLIZINE"
predicted_indications: ["allergic urticaria", "common cold", "nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "cold urticaria"]
last_modified_at: 2026-11-24
description: "Meclizine: predicted new indication Allergic urticaria (evidence level L5). Approved use: Central nervous system origin vertigo"
---

# Meclizine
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

## Meclizine: From Vertigo and Motion Sickness to Allergic Urticaria
{: .text-alpha }

## One-Sentence Summary

Meclizine is a first-generation antihistamine originally used to treat vertigo of central nervous system origin and motion sickness.
The TxGNN model predicts it may be effective for **allergic urticaria**, but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score and drug-class reasoning alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Central nervous system origin vertigo; motion sickness |
| Predicted New Indication | Allergic urticaria |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 38; OTC monograph / unapproved listings: 90) |
| Number of FDA Applications | 38 (active: 11) |
| Recommended Decision | Hold |

Other predicted indications, all also at L5 with a Hold recommendation:

| Rank | Predicted Indication | TxGNN Score |
|------|------|------|
| 2 | Common cold | 0.9949 |
| 3 | Nasal cavity disease | 0.9948 |
| 4 | Pharyngitis | 0.9945 |
| 5 | Acute laryngopharyngitis | 0.9937 |
| 6 | Cold urticaria | 0.9922 |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for meclizine: "The precise mechanism by which meclizine exerts its therapeutic effect is unknown but is presumed to involve antagonism of the histamine H1 receptor." ([DailyMed: Meclizine Hydrochloride (meclizine) prescribing information, St. Mary's Medical Park Pharmacy](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5d2ff762-041d-74ed-e063-6394a90ac588), label version 2026-10-06; accessed 2026-11-19.) Based on known information, meclizine is a first-generation H1-antihistamine with anticholinergic activity. Its efficacy in vertigo and motion sickness is established, and mechanistically, histamine-receptor blockade may be applicable to histamine-mediated conditions such as allergic urticaria.

The link between the original and new indications is indirect. Vertigo and motion sickness are treated mainly through central antihistaminic and anticholinergic effects, whereas urticaria is driven by histamine release in the skin. Both share the H1-receptor pathway, which is why the prediction is biologically plausible. However, this reasoning comes from drug class and the model prediction, not from drug-specific evidence.

There are also practical concerns. Established H1-antihistamines already exist for urticaria, including newer non-sedating agents that are generally preferred, so the added value of meclizine is unclear. For respiratory-tract predictions (common cold, pharyngitis, laryngopharyngitis, nasal cavity disease), any benefit would be symptomatic only, such as drying of secretions, and would not address the underlying cause.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

No approved indication text is recorded for any of them.

<!-- review:begin us-lic-20261106-meclizine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All seven licenses in the data compiled for this report are cancelled. No approved indication text is recorded for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-meclizine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040659 | MECLIZINE HYDROCHLORIDE | JUBILANT CADISTA | Tablet; oral | Valid |
| ANDA084092 | MECLIZINE HYDROCHLORIDE | QUAGEN | Tablet; oral | Valid |
| ANDA084843 | MECLIZINE HYDROCHLORIDE | SANDOZ | Tablet; oral | Valid |
| ANDA087128 | MECLIZINE HYDROCHLORIDE | PHARMAZONE | Tablet; oral | Valid |
| ANDA200294 | MECLIZINE HYDROCHLORIDE | EPIC PHARMA LLC | Tablet; oral | Valid |

Showing 5 of 128 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All available forms are oral.

<!-- review:begin us-lic-20261106-meclizine-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further cancelled licenses are not shown: M002 (Motion Sickness Relief, film-coated tablet) and ANDA040659 (Meclizine Hydrochloride, tablet). All available forms are oral." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-meclizine-2 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not label text)**: benign prostatic hyperplasia, angle-closure glaucoma, pyloric stenosis, and bladder neck obstruction. These are consistent with the drug's anticholinergic activity.
- **Drug Interactions**: 100 interactions were identified. The ones listed below are the most notable.
  - **Major**: potassium citrate and potassium chloride.
  - **Moderate**: anticholinergics (hyoscyamine, atropine, glycopyrronium, dicyclomine, trospium, clidinium, mepenzolate, methscopolamine), opioids (morphine, opium, loperamide), and others including metoclopramide, nabilone, eliglustat, eluxadoline, and glycerol phenylbutyrate. Additive anticholinergic and sedative effects are the main concern.

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction (score 0.9967) is supported only by class-level reasoning, with no clinical trials or publications for meclizine in this indication. Effective alternatives already exist for urticaria.

<!-- review:begin us-lic-20261106-meclizine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 7 valid licenses, and effective alternatives already exist for urticaria." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-meclizine-3 -->

**To proceed, the following is needed:**
- Literature and trial searches specific to meclizine in urticaria (and the other predicted indications)
- Mechanism of action data to support the mechanistic link
- Package insert warnings and contraindications for formal safety screening
- A comparison against established non-sedating antihistamines to show added value
- Assessment of the current US market and regulatory pathway

<!-- review:begin us-lic-20261106-meclizine-4 -->

> **Review correction (2026-12-01)**: Originally stated: "Assessment of the current US market and regulatory pathway, given that the drug is marketed with 7 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-meclizine-4 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All seven licenses in the data compiled for this report are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Two further cancelled licenses are not shown: M002 (Motion Sickness Relief, film-coated tablet) and ANDA040659 (Meclizine Hydrochloride, tab" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Meclizine Hydrochloride (meclizine) prescribing information, St. Mary's Medical Park Pharmacy](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5d2ff762-041d-74ed-e063-6394a90ac588) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

