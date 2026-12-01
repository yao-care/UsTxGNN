---
layout: default
title: Atezolizumab
parent: Model Prediction Only (L5)
nav_order: 423
evidence_level: L5
indication_count: 6
monitor_inn: "ATEZOLIZUMAB"
predicted_indications: ["uterine ligament adenocarcinoma", "endocervical carcinoma", "adenoid cystic carcinoma of the cervix uteri", "uterine ligament serous adenocarcinoma", "signet ring cell variant cervical mucinous adenocarcinoma", "intestinal variant cervical mucinous adenocarcinoma"]
last_modified_at: 2026-11-24
description: "Atezolizumab: predicted new indication Uterine ligament adenocarcinoma (evidence level L5). In the US: 3 FDA applications (3 active)"
---

# Atezolizumab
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

## Atezolizumab: PD-L1 inhibitor → uterine ligament adenocarcinoma
{: .text-alpha }

## One-Sentence Summary

Atezolizumab is a PD-L1–blocking antibody that has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be effective for **uterine ligament adenocarcinoma**, but **no clinical trials and no publications** were found for this specific disease, so the prediction rests on the model score alone.

<!-- review:begin us-lic-20261201m-atezolizumab-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Atezolizumab is a PD-L1–blocking antibody that is marketed in the United States." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-atezolizumab-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Uterine ligament adenocarcinoma |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 3) |
| Number of FDA Applications | 3 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for atezolizumab: "PD L1 may be expressed on tumor cells and/or tumor infiltrating immune cells and can contribute to the inhibition of the anti-tumor immune response in the tumor microenvironment. Binding of PD L1 to the PD 1 and B7.1 receptors found on T cells and antigen presenting cells suppresses cytotoxic T-cell activity, T-cell proliferation and cytokine production. […] Atezolizumab is a monoclonal antibody that binds to PD L1 and blocks its interactions with both PD 1 and B7.1 receptors." ([DailyMed: Tecentriq (atezolizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fa682c9-a312-4932-9831-f286908660ee), label version 2026-10-13; accessed 2026-11-19.) Based on general knowledge, atezolizumab is an antibody that blocks PD-L1, which can restore T-cell activity against tumour cells. A plausible link to this prediction would be PD-L1 expression in gynecologic adenocarcinomas.

This link is speculative. The score comes from the model only, and no study in the compiled data examines uterine ligament adenocarcinoma. Any rationale is extrapolated from immunotherapy experience in related gynecologic cancers and would need biomarker confirmation (for example, PD-L1 expression in the tumour) before it could be relied on.

## Clinical Trial Evidence

Currently no related clinical trials registered for uterine ligament adenocarcinoma.

For context only, two trials exist in a related disease, cervical cancer, but they do not study the predicted disease itself and do not change the evidence level:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02921269](https://clinicaltrials.gov/study/NCT02921269) | Phase 2 | Completed | 11 | Atezolizumab plus bevacizumab in recurrent, persistent or metastatic cervical cancer; very small, so efficacy evidence is limited |
| [NCT03738228](https://clinicaltrials.gov/study/NCT03738228) | Phase 1 | Completed | 40 | Atezolizumab as an immune primer and with extended-field chemoradiotherapy in node-positive locally advanced cervical cancer; safety and feasibility focus |

## Literature Evidence

Currently no related literature available for uterine ligament adenocarcinoma.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA761034 | TECENTRIQ | GENENTECH INC | Injectable; injection | Valid |
| BLA761041 | TECENTRIQ | GENENTECH INC | Injectable; injection | Valid |
| BLA761347 | TECENTRIQ HYBREZA | GENENTECH INC | Injectable; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 75 interactions were recorded. Examples include:
  - Major: adalimumab, baricitinib, BCG live vaccine (Tice substrain)
  - Moderate: corticosteroids (hydrocortisone, prednisone, dexamethasone, methylprednisolone and others), azathioprine, anakinra, alemtuzumab, roflumilast, and several vaccines

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high (0.9993), but no trial or publication directly studies uterine ligament adenocarcinoma, so the evidence level is L5 and the prediction remains hypothetical.

**To proceed, the following is needed:**
- Evidence that the disease is PD-L1 dependent, such as tumour PD-L1 expression data
- Mechanism of action data and a review of the package insert warnings and contraindications
- Any case series or early-phase studies in this rare gynecologic tumour
- A safety plan addressing interactions with immunosuppressants and live vaccines

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tecentriq (atezolizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fa682c9-a312-4932-9831-f286908660ee) |
| 2026-12-01 | “Atezolizumab is a PD-L1–blocking antibody that is marketed in the Unit…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

