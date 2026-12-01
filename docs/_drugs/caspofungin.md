---
layout: default
title: Caspofungin
parent: Model Prediction Only (L5)
nav_order: 503
evidence_level: L5
indication_count: 1
monitor_inn: "CASPOFUNGIN"
predicted_indications: ["gastrin secretion abnormality"]
last_modified_at: 2026-11-24
description: "Caspofungin: predicted new indication gastrin secretion abnormality (evidence level L5). In the US: 9 FDA applications (4 active)"
---

# Caspofungin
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

## Caspofungin: Echinocandin antifungal (beta-(1,3)-D-glucan synthase inhibitor) → gastrin secretion abnormality
{: .text-alpha }

## One-Sentence Summary

Caspofungin is an echinocandin antifungal drug that has been marketed in the United States as injectable products (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be related to **gastrin secretion abnormality**, with a score of **0.9944**.
Currently there are **no clinical trials** and **no publications** in the compiled data supporting this direction, so it is a computational prediction only.

<!-- review:begin us-lic-20261201m-caspofungin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Caspofungin is an echinocandin antifungal drug marketed in the United States as injectable products." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-caspofungin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | gastrin secretion abnormality |
| TxGNN Prediction Score | 0.9944 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 9) |
| Number of FDA Applications | 9 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for caspofungin: "Caspofungin is an echinocandin antifungal drug. […] Caspofungin, an echinocandin, inhibits the synthesis of beta (1,3)-D-glucan, an essential component of the cell wall of susceptible Aspergillus species and Candida species. Beta (1,3)-D-glucan is not present in mammalian cells." ([DailyMed: Cancidas (caspofungin acetate) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bad23a6-09a6-4194-9182-093ed61bc71c), label version 2024-10-11; accessed 2026-11-19.) Caspofungin belongs to the echinocandin class, which is generally understood to inhibit beta-(1,3)-D-glucan synthase in the fungal cell wall.

No known pathway connects glucan synthase inhibition to gastrin regulation, G-cell function or gastric acid physiology. The high prediction score reflects a pattern found by the model, not a demonstrated biological link. Any connection, for example an indirect effect through changes in fungal or gut microbiota, would be speculative and would need independent validation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA207092 | CASPOFUNGIN ACETATE | GLAND | Powder; intravenous | Valid |
| ANDA211263 | CASPOFUNGIN ACETATE | AREVA PHARMS | Powder; intravenous | Valid |
| ANDA216506 | CASPOFUNGIN ACETATE | HANGZHOU ZHONGMEI | Powder; intravenous | Valid |
| NDA206110 | CASPOFUNGIN ACETATE | FRESENIUS KABI USA | Powder; intravenous | Valid |
| ANDA200833 | CASPOFUNGIN ACETATE | HENGRUI PHARMA | Powder; intravenous | Discontinued in Drugs@FDA |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 81 interactions were recorded. The main ones are:
  - **Major**: Dexamethasone
  - **Moderate**: Naltrexone
  - Other recorded interactions have an unclassified severity level, including calcitriol, pantoprazole, doxycycline, morphine, omeprazole, vancomycin, simvastatin, amphotericin B, prednisone, hydrocortisone and potassium chloride.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9944), but there are no clinical trials, no publications and no supported mechanistic link to gastrin secretion. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis connecting caspofungin to gastrin regulation, supported by preclinical data
- Mechanism of action data for the drug
- Package insert warnings and contraindications
- A literature and trial search to find any direct study of gastrin secretion abnormality
- Clarification of how the drug's injectable-only route fits a possible new use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cancidas (caspofungin acetate) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bad23a6-09a6-4194-9182-093ed61bc71c) |
| 2026-12-01 | “Caspofungin is an echinocandin antifungal drug marketed in the United …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

