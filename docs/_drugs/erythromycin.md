---
layout: default
title: Erythromycin
parent: Model Prediction Only (L5)
nav_order: 669
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "ERYTHROMYCIN"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis", "lymphogranuloma venereum", "necrotizing ulcerative gingivitis"]
description: "Erythromycin: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). In the US: 130 FDA applications (32 active), plus 1 OTC monograph/unapproved NDC listing"
---

# Erythromycin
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

## Erythromycin: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Erythromycin is a macrolide antibiotic that has been marketed in the United States in oral, topical, and injectable forms (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **punctate epithelial keratoconjunctivitis**,
but there are currently **no registered clinical trials** and only **1 publication** (a pediatric management review) on this direction.

<!-- review:begin us-lic-20261201m-erythromycin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Erythromycin is a macrolide antibiotic marketed in the United States in oral, topical, and injectable forms." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-erythromycin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 32 of 130; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 130 (active: 32) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for erythromycin: "Erythromycin acts by inhibition of protein synthesis by binding 50S ribosomal subunits of susceptible organisms. It does not affect nucleic acid synthesis." ([DailyMed: Ery-Tab (erythromycin) prescribing information, Arbor Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fda44eb6-7901-4b80-ba0b-216f6cacf3fd), label version 2018-12-04; accessed 2026-11-19.) Based on general knowledge, erythromycin is a macrolide that blocks bacterial protein synthesis by binding the 50S ribosomal subunit. Macrolides are also reported to have anti-inflammatory effects.

The proposed link is indirect. Chronic inflammation of the eyelid and cornea in children often involves staphylococcal colonization and meibomian gland dysfunction, so an antibacterial and anti-inflammatory agent could plausibly help the ocular surface. However, the only supporting paper is a general review of diagnosis and management of chronic blepharokeratoconjunctivitis. It is not primary efficacy data, does not evaluate erythromycin for punctate epithelial keratoconjunctivitis, and the review's abstract does not describe a specific erythromycin finding.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11495307](https://pubmed.ncbi.nlm.nih.gov/11495307/) | 2001 | Review | Journal of Pediatric Ophthalmology and Strabismus | Describes the history, symptoms, clinical signs and treatment of chronic blepharokeratoconjunctivitis in children; no erythromycin-specific efficacy data |

## US Market Information

The approved-indication text is not recorded in the local data. Main authorizations:

<!-- review:begin us-lic-20261106-erythromycin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "At least 15 US licence records are listed, and the list may be partial. Of these, 14 are valid and 1 is cancelled. The approved-indication text is not recorded in the local data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-erythromycin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA061621 | ERYTHROMYCIN | CARNEGIE | Tablet; oral | Valid |
| ANDA061904 | ERYTHROMYCIN ETHYLSUCCINATE | CARNEGIE | Tablet; oral | Valid |
| ANDA061905 | E.E.S. 400 | PHARMOBEDIENT | Tablet; oral | Valid |
| ANDA062055 | ERYTHROMYCIN ETHYLSUCCINATE | ANI PHARMS | Granule; oral | Valid |
| ANDA062298 | ERY-TAB | PHARMOBEDIENT | Tablet, delayed release; oral | Discontinued in Drugs@FDA |

Showing 5 of 131 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the interaction database. Examples include two rated **Major**: loperamide and clarithromycin. Many rated Moderate, including famotidine, hydrocortisone, dexamethasone, pioglitazone, aprepitant, cimetidine, and budesonide.
- **Conditions flagged as contraindication-related in the compiled data (not label text)**: long QT syndrome and torsades de pointes, porphyria, kidney disease, liver disease, gallbladder disease, hematologic disease, Clostridium difficile colitis, myasthenia gravis, and hearing disorders, among others.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The model score is high (0.9989), but no clinical trial or publication directly studies erythromycin in punctate epithelial keratoconjunctivitis. The single supporting paper is a general pediatric review, so evidence remains at the model-prediction level.

**To proceed, the following is needed:**
- Studies that directly evaluate erythromycin (topical ophthalmic) in this disease
- Mechanism-of-action data and a clear rationale for ocular surface inflammation
- Package insert warnings and contraindications, particularly for ophthalmic use
- Review of QT-prolongation and interaction risks if systemic use is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "At least 15 US licence records are listed, and the list may be partial. Of these, 14 are valid and 1 is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ery-Tab (erythromycin) prescribing information, Arbor Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fda44eb6-7901-4b80-ba0b-216f6cacf3fd) |
| 2026-12-01 | “Erythromycin is a macrolide antibiotic marketed in the United States i…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

