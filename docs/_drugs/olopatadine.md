---
layout: default
title: Olopatadine
parent: Model Prediction Only (L5)
nav_order: 989
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-25
description: "Olopatadine: predicted new indication Rosacea conjunctivitis (evidence level L5). Approved use: Allergic rhinitis (also vasomotor rhinitis, atopic conjunctivitis…"
monitor_inn: "OLOPATADINE"
predicted_indications: ["rosacea conjunctivitis"]
---

# Olopatadine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Olopatadine: From Allergic Rhinitis to Rosacea Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Olopatadine was originally used to treat allergic conditions of the nose and eyes, such as allergic rhinitis and allergic, atopic, vernal and papillary conjunctivitis.
The TxGNN model predicts it may be effective for **rosacea conjunctivitis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Allergic rhinitis (also vasomotor rhinitis, atopic conjunctivitis, papillary conjunctivitis, vernal conjunctivitis) |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 27 of 35) |
| Number of FDA Applications | 35 (active: 27) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for olopatadine: "Olopatadine is a histamine H 1 receptor antagonist. The antihistaminic activity of olopatadine has been documented in isolated tissues, animal models, and humans." ([DailyMed: olopatadine hydrochloride prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3aa27224-7b72-38eb-0c21-b8d73525ee85), label version 2026-09-15; accessed 2026-11-19.) Based on general pharmacology, olopatadine is a histamine H1 receptor antagonist and mast cell stabilizer, and its efficacy in allergic eye and nose conditions is established.

Rosacea-associated conjunctivitis is driven mainly by meibomian gland dysfunction, tear film instability, and inflammation (for example IL-1, matrix metalloproteinases, Demodex mites and microbial factors), rather than primarily by histamine-mediated mast cell activation. A plausible link is shared ocular surface inflammation and possible mast cell involvement, which might relieve itching or redness.

This link is hypothetical and is not supported by the data compiled for this report. The very high TxGNN score (0.9941) is a computational prediction only and is not evidence of clinical efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Approved indication text is not available for these records. Five of the 12 are listed below.

<!-- review:begin us-lic-20261105-olopatadine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 12 authorizations are currently valid. Approved indication text is not available for these records." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-olopatadine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078350 | OLOPATADINE HYDROCHLORIDE | APOTEX | Solution/drops; ophthalmic | Valid |
| ANDA090848 | OLOPATADINE HYDROCHLORIDE | BARR LABS INC | Solution/drops; ophthalmic | Valid |
| ANDA090918 | OLOPATADINE HYDROCHLORIDE | APOTEX | Solution/drops; ophthalmic | Valid |
| ANDA091572 | OLOPATADINE HYDROCHLORIDE | APOTEX INC | Spray, metered; nasal | Valid |
| ANDA200810 | OLOPATADINE HYDROCHLORIDE | GLENMARK PHARMS | Solution/drops; ophthalmic | Valid |

Showing 5 of 35 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text)**: lower respiratory tract disease, paranasal sinus disease, nasal cavity disease, upper respiratory tract disease.
- **Drug Interactions**: 100 potential interactions were identified, but all main entries have an unspecified severity level. Examples include pantoprazole, doxycycline, clotrimazole, metformin, omeprazole, lansoprazole, cimetidine, triamcinolone, prednisone and simvastatin. Clinical significance cannot be judged from the available data.

Package insert warnings and contraindications were not available for this report; please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no registered clinical trials or publications (Evidence Level L5). The proposed mechanism is hypothetical, because rosacea conjunctivitis is not primarily histamine-driven. Package insert safety data are missing.

<!-- review:begin us-lic-20261106-olopatadine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 12 valid authorizations, but package insert safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-olopatadine-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications from FDA labelling (a blocking gap for safety screening)
- Detailed mechanism of action data (MOA) from DrugBank
- A literature and trial search for olopatadine in ocular rosacea or meibomian gland dysfunction
- Confirmation of the current US market and route availability for ophthalmic products
- Interaction severity levels for the key co-medications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 12 authorizations are currently valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 12 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: olopatadine hydrochloride prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3aa27224-7b72-38eb-0c21-b8d73525ee85) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

