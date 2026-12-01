---
layout: default
title: Clotrimazole
parent: Model Prediction Only (L5)
nav_order: 543
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "CLOTRIMAZOLE"
predicted_indications: ["acne (disease)", "postmenopausal atrophic vaginitis"]
description: "Clotrimazole: predicted new indication Acne (disease) (evidence level L5). In the US: 43 FDA applications (24 active), plus 195 OTC monograph/unapproved NDC listings"
---

# Clotrimazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Clotrimazole: Acne (disease)
{: .text-alpha }

## One-Sentence Summary

Clotrimazole is a topical azole antifungal that has been marketed in the United States as creams (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be useful for **acne (disease)**, but the evidence is thin: the only related study is **1 suspended clinical trial** of a three-drug combination cream, and **no publications** were found. The evidence level is **L5** (model prediction only).

<!-- review:begin us-lic-20261201m-clotrimazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clotrimazole is a topical azole antifungal marketed in the United States as creams." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-clotrimazole-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acne (disease) |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 24 of 43; OTC monograph / unapproved listings: 195) |
| Number of FDA Applications | 43 (active: 24) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for clotrimazole: "Clotrimazole is a broad-spectrum antifungal agent that inhibits the growth of pathogenic yeasts by altering the permeability of cell membranes. The action of clotrimazole is fungistatic at concentrations of drug up to 20 mcg/mL and may be fungicidal in vitro against Candida albicans and other species of the genus Candida at higher concentrations." ([DailyMed: clotrimazole prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=980736aa-751a-4642-ab85-a309435fd02f), label version 2025-03-27; accessed 2026-11-19.) Clotrimazole belongs to the azole antifungal class, which inhibits fungal CYP51 and so disrupts the fungal cell membrane. It also has some anti-inflammatory activity.

The suggested link to acne is indirect. Colonisation by *Malassezia* or *Candida* has been proposed as a contributor to acne-like folliculitis, so an antifungal could in theory help in that subset of cases. This is a hypothesis only. The one registered trial tested a fixed combination of beclomethasone, gentamicin and clotrimazole, so any effect cannot be attributed to clotrimazole alone.

The very high TxGNN score is not backed by clinical or published evidence and should be treated as a computational signal, not as proof of benefit.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01244256](https://clinicaltrials.gov/study/NCT01244256) | Phase 2/3 | Suspended | 80 | Compared a combination cream (beclomethasone 0.025% + gentamicin 0.1% + clotrimazole 1%) in contaminated dermatosis with bilateral symmetrical lesions. No results available; the combination design cannot isolate a clotrimazole effect. |

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA072640 | CLOTRIMAZOLE | SUN PHARMA CANADA | Cream; topical | Valid |
| ANDA072641 | CLOTRIMAZOLE | SUN PHARMA CANADA | Cream; vaginal | Valid |
| ANDA073306 | CLOTRIMAZOLE | TEVA | Solution; topical | Valid |
| ANDA074165 | CLOTRIMAZOLE | ENCUBE | Cream; vaginal | Valid |
| ANDA074580 | CLOTRIMAZOLE | SUN PHARMA CANADA | Solution; topical | Valid |

Showing 5 of 238 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The list may be partial.

<!-- review:begin us-lic-20261105-clotrimazole-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 4 listed licences are valid. The list may be partial." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-clotrimazole-1 -->

---

## Safety Considerations

Package insert warnings and contraindications are not available in the data compiled for this report; please refer to the package insert.

- **Drug Interactions**: 100 interactions were found in total. Examples by severity:
  - Major: fentanyl, alfentanil, amiodarone, hydrocodone
  - Moderate: abemaciclib, paclitaxel, acalabrutinib, nifedipine, levonorgestrel, estradiol, alprazolam, apixaban, aprepitant
  - Minor: dolutegravir, amphotericin B

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No completed study tests clotrimazole in acne. The only trial is a suspended study of a combination cream, and there is no published literature. The evidence level is L5, and the high TxGNN score alone does not justify moving forward.

**To proceed, the following is needed:**
- Controlled studies of clotrimazole alone in acne, or in acne-like folliculitis with confirmed *Malassezia* involvement
- Mechanism-of-action data to clarify how an antifungal could act in acne
- Package insert safety information (warnings and contraindications)
- Review of the drug interaction profile for the intended patient population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 4 listed licences are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: clotrimazole prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=980736aa-751a-4642-ab85-a309435fd02f) |
| 2026-12-01 | “Clotrimazole is a topical azole antifungal marketed in the United Stat…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

