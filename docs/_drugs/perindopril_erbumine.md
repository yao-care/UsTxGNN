---
layout: default
title: Perindopril Erbumine
parent: Model Prediction Only (L5)
nav_order: 1197
evidence_level: L5
indication_count: 4
drugbank_id: DB00790
monitor_inn: "Perindopril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome"]
last_modified_at: 2026-12-20
description: "Perindopril Erbumine: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the US: 6 FDA applications (1 active)"
---

# Perindopril Erbumine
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

## Perindopril Erbumine: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Perindopril erbumine is an oral angiotensin-converting enzyme (ACE) inhibitor marketed in the United States as tablets.
The TxGNN model predicts it may be useful for **malignant hypertensive renal disease**, with a score of 0.9977.
No clinical trials are registered for this disease, and the single linked publication does not study perindopril in it, so direct evidence is **very limited**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 6) |
| Authorization Number | 6 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for perindopril erbumine: "Perindopril erbumine is a pro-drug for perindoprilat, which inhibits ACE in human subjects and animals. The mechanism through which perindoprilat lowers blood pressure is believed to be primarily inhibition of ACE activity." ([DailyMed: perindopril erbumine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=87768fbf-7c63-47da-8925-0316f343d6ef), label version 2024-03-13; accessed 2026-12-20.) Perindopril is known as an ACE inhibitor, a class that blocks the renin-angiotensin-aldosterone system (RAAS). In hypertensive kidney disease, angiotensin II drives constriction of the kidney's blood vessels, high pressure inside the filtering units (glomeruli) and scarring, so RAAS blockade is biologically plausible.

The high TxGNN score is consistent with this plausibility. However, ACE inhibitors are already standard therapy for high blood pressure and hypertensive kidney damage, so this may be a class-expected use rather than true repurposing. The model score alone does not confirm benefit in the malignant form of the disease.

The only linked publication examines the function of a solitary kidney after nephrectomy for renal cancer. It does not test perindopril in malignant hypertensive renal disease, so it does not directly support this prediction.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36382821](https://pubmed.ncbi.nlm.nih.gov/36382821/) | 2022 | Cohort/Observational | Urologiia (Moscow) | Kidney function after nephrectomy for renal cancer; outcomes depend on both cancer survival and loss of renal function. Perindopril is not evaluated in the available abstract. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA079070 | PERINDOPRIL ERBUMINE | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA078138 | PERINDOPRIL ERBUMINE | ANI PHARMS | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA078263 | PERINDOPRIL ERBUMINE | LUPIN LTD | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA090072 | PERINDOPRIL ERBUMINE | HIKMA | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA090463 | PERINDOPRIL ERBUMINE | APOTEX | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score and a plausible RAAS-related mechanism, but no clinical trial and no publication directly studies perindopril in malignant hypertensive renal disease. The evidence level is therefore L5, and the use may overlap with what the ACE inhibitor class is already expected to do.

**To proceed, the following is needed:**
- Studies or trials that directly evaluate perindopril (or ACE inhibitors) in malignant hypertensive renal disease
- Package insert warnings and contraindications, which are currently missing
- Mechanism of action data for perindopril
- Clarification of whether this use is already covered by the standard hypertension indications of the ACE inhibitor class

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: perindopril erbumine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=87768fbf-7c63-47da-8925-0316f343d6ef) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

