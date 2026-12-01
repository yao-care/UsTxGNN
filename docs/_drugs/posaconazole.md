---
layout: default
title: Posaconazole
parent: Model Prediction Only (L5)
nav_order: 1065
evidence_level: L5
indication_count: 1
monitor_inn: "POSACONAZOLE"
predicted_indications: ["pneumocystosis"]
last_modified_at: 2026-11-20
description: "Posaconazole: predicted new indication Pneumocystosis (evidence level L5). Approved use: Chromomycosis, coccidioidomycosis, aspergillosis, candidiasis…"
---

# Posaconazole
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

## Posaconazole: From Invasive Fungal Infections to Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Posaconazole is a triazole antifungal originally used for fungal infections such as aspergillosis, candidiasis (including oral candidiasis), and histoplasmosis.
The TxGNN model predicts it may be effective for **Pneumocystosis**, but only **1 loosely related clinical trial** (which tests a different drug) and **5 general publications** (none directly testing posaconazole for this condition) are available, so the supporting evidence is very weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chromomycosis, coccidioidomycosis, aspergillosis, candidiasis, histoplasmosis, sporotrichosis, fusariosis, mycetoma and other fungal infections |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 26) |
| Number of FDA Applications | 26 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for posaconazole: "Posaconazole is an azole antifungal agent. […] Posaconazole blocks the synthesis of ergosterol, a key component of the fungal cell membrane, through the inhibition of cytochrome P-450 dependent enzyme lanosterol 14α-demethylase responsible for the conversion of lanosterol to ergosterol in the fungal cell membrane. This results in an accumulation of methylated sterol precursors and a depletion of ergosterol within the cell membrane thus weakening the structure and function of the fungal cell membrane." ([DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84), label version 2026-02-13; accessed 2026-11-19.) Based on general pharmacology, posaconazole is a triazole antifungal that inhibits fungal lanosterol 14-alpha-demethylase (CYP51), which blocks ergosterol synthesis. Its efficacy against several fungal infections is established.

The prediction is weak mechanistically. *Pneumocystis jirovecii* has cholesterol rather than ergosterol in its membranes, so azoles are generally considered ineffective against it. First-line therapy is trimethoprim-sulfamethoxazole. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04368559](https://clinicaltrials.gov/study/NCT04368559) | Phase 3 | Completed | 602 | Rezafungin (an echinocandin, not posaconazole) vs standard antimicrobial regimen for preventing invasive fungal disease in adults undergoing allogeneic blood and marrow transplantation. It provides no direct evidence for posaconazole. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26901377](https://pubmed.ncbi.nlm.nih.gov/26901377/) | 2016 | Review | Swiss Medical Weekly | Overview of invasive candidiasis, aspergillosis, cryptococcosis and Pneumocystis pneumonia. Notes that mould-active posaconazole prophylaxis reduced invasive fungal infections in high-risk haemato-oncological patients. |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clinical Pharmacokinetics | Penetration of antifungal and other anti-infective agents into pulmonary epithelial lining fluid. |
| [41232547](https://pubmed.ncbi.nlm.nih.gov/41232547/) | 2026 | Guideline | The Lancet Infectious Diseases | British Society for Medical Mycology 2025 update on diagnosing serious fungal diseases. |
| [41362140](https://pubmed.ncbi.nlm.nih.gov/41362140/) | 2025 | Guideline | Chinese Journal of Tuberculosis and Respiratory Diseases | 2025 Chinese guidelines for diagnosing and managing invasive pulmonary fungal diseases. |
| [35596686](https://pubmed.ncbi.nlm.nih.gov/35596686/) | 2022 | Cohort | Transplant Infectious Disease | Retrospective study of infectious complications in acute graft-versus-host disease after liver transplantation. |

None of these publications tests posaconazole for pneumocystosis.

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). The data compiled for this report contains no approved indication text. The main authorizations are:

<!-- review:begin us-lic-20261106-posaconazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 14 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-posaconazole-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA208768 | POSACONAZOLE | PH HEALTH | Solution; intravenous | Valid |
| ANDA208773 | POSACONAZOLE | HIKMA | Suspension; oral | Valid |
| ANDA209983 | POSACONAZOLE | FRESENIUS KABI USA | Solution; intravenous | Valid |
| ANDA211500 | POSACONAZOLE | MYLAN LABS LTD | Solution; intravenous | Valid |
| ANDA212226 | POSACONAZOLE | SPECGX LLC | Tablet, delayed release; oral | Valid |

Showing 5 of 26 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Available dosage forms include injectable, oral (delayed-release and coated tablets) and solution.

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified. The examples below are from the 20 that were itemized.
  - **Major**: loperamide, triamcinolone, budesonide
  - **Moderate** (examples): famotidine, ranitidine, cimetidine, omeprazole, rabeprazole, hydrocortisone, dexamethasone, betamethasone, aprepitant, clarithromycin, saxagliptin, bisacodyl

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score is not backed by a plausible mechanism, because *Pneumocystis* lacks ergosterol and azoles are generally ineffective against it. No trial or publication directly tests posaconazole for pneumocystosis, and the only trial found studies a different drug. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanism of action data, plus evidence that posaconazole has activity against *Pneumocystis*
- Preclinical or clinical studies of posaconazole in pneumocystosis, or a review of any posaconazole-containing prophylaxis trials that report *Pneumocystis* outcomes
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Confirmation of the regulatory status
- Comparison against trimethoprim-sulfamethoxazole, the standard of care

<!-- review:begin us-lic-20261106-posaconazole-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmation of the regulatory status of the 14 valid US licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-posaconazole-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 14 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "of the 14 valid US licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

