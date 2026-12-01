---
layout: default
title: Etravirine
parent: Model Prediction Only (L5)
nav_order: 686
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "ETRAVIRINE"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "fibroma of prostate", "Brenner tumor", "benign reproductive system neoplasm", "benign prostate phyllodes tumor", "obsolete familial combined hyperlipidemia"]
description: "Etravirine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In the US: 4 FDA applications (4 active)"
---

# Etravirine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Etravirine: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Etravirine is a non-nucleoside reverse transcriptase inhibitor (NNRTI) originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction. The evidence rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 4) |
| Number of FDA Applications | 4 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for etravirine: "Etravirine is an antiretroviral drug. […] Etravirine is an NNRTI of HIV-1. Etravirine binds directly to reverse transcriptase (RT) and blocks the RNA-dependent and DNA-dependent DNA polymerase activities by causing a disruption of the enzyme's catalytic site. Etravirine does not inhibit the human DNA polymerases α, β, and γ." ([DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d), label version 2023-08-15; accessed 2026-11-19.) Based on known information, etravirine is an NNRTI that acts on HIV-1 reverse transcriptase, and its efficacy in HIV infection is established.

The predicted indication is feline acquired immunodeficiency syndrome. FIV is a lentivirus related to HIV, which is the likely source of the prediction. However, FIV reverse transcriptase is generally considered intrinsically resistant to NNRTIs, so the mechanistic basis is weak. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**Other predictions in the top 10**

- **Simian immunodeficiency virus infection (0.9998):** SIV, like HIV-2, is typically not susceptible to NNRTIs, so activity is mechanistically uncertain. There is one preclinical publication on nanoparticle antiretroviral combinations against HIV, which is only indirect evidence.
- They are extensions of the existing indication rather than true repurposing. Their literature is indirect (see below).
- **Neurodevelopmental disorder with ataxic gait, fibroma of prostate, Brenner tumor, benign reproductive system neoplasm, benign prostate phyllodes tumor, and obsolete familial combined hyperlipidemia:** No plausible mechanistic link was identified, and no trials or literature exist. These look like computational artifacts.

## Clinical Trial Evidence

Currently no related clinical trials registered for the top predicted indication or for any of the other nine predictions.

## Literature Evidence

No publications are available for the top predicted indication (feline AIDS). The publications below relate to lower-ranked predictions and provide only indirect support.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20587860](https://pubmed.ncbi.nlm.nih.gov/20587860/) | 2010 | Case series | Antiviral Therapy | Two cases of darunavir and etravirine, with or without raltegravir, used in pregnant, highly treatment-experienced women with HIV (congenital HIV) |
| [19290032](https://pubmed.ncbi.nlm.nih.gov/19290032/) | 2009 | Cohort | AIDS Reviews | Risk factors for gastrointestinal adverse events in treated and untreated HIV patients (AIDS-related complex) |
| [27067022](https://pubmed.ncbi.nlm.nih.gov/27067022/) | 2016 | Preclinical / in vitro | AIDS Research and Human Retroviruses | Novel L228I and Y232H reverse transcriptase mutations cause NNRTI resistance in combination (AIDS-related complex) |
| [26529558](https://pubmed.ncbi.nlm.nih.gov/26529558/) | 2015 | Preclinical / in vitro | Molecular Pharmaceutics | Nanoparticle-based antiretroviral combinations show synergistic inhibition of cell-free and cell-cell HIV transmission (SIV infection) |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA214196 | ETRAVIRINE | AMNEAL | Tablet; oral | Valid |
| ANDA215402 | ETRAVIRINE | PHARMOBEDIENT | Tablet; oral | Valid |
| ANDA219152 | ETRAVIRINE | BIONPHARMA | Tablet; oral | Valid |
| NDA022187 | INTELENCE | JANSSEN R AND D | Tablet; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from the TxGNN graph, not label text): chronic hepatitis C virus infection, hepatitis C virus infection, chronic hepatitis B virus infection, peripheral nervous system disease, and peripheral neuropathy.
- **Drug Interactions:** 100 interactions were found. Most of those listed are Moderate. The main ones include:
  - Acid suppressants: rabeprazole, omeprazole, cimetidine (ranitidine is Minor).
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone.
  - Antidiabetics: pioglitazone, saxagliptin, linagliptin, glimepiride, chlorpropamide.
  - Others: clarithromycin, aprepitant, metronidazole, dronabinol, eliglustat, naldemedine, naloxegol.

Please refer to the package insert for warnings and contraindications, as label data was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction (feline AIDS) has no clinical or literature support, and its mechanistic basis is weak because FIV reverse transcriptase is generally NNRTI-resistant.

<!-- review:begin us-lic-20261201s-etravirine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "is generally NNRTI-resistant. All four US licenses are valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-etravirine-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- In vitro activity data of etravirine against FIV reverse transcriptase before any further consideration
- If an HIV-related extension is of interest, controlled efficacy data for the perinatal and pediatric setting

<!-- review:begin us-lic-20261106-etravirine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "In vitro activity data of etravirine against FIV reverse transcriptase before any further consideration / Confirmation of why the US licenses were cancelled (commercial or safety reasons)" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-etravirine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Confirmation of why the US licenses were cancelled (commercial or safety reasons)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d) |
| 2026-12-01 | “all four valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

