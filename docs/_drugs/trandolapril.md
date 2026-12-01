---
layout: default
title: Trandolapril
parent: Model Prediction Only (L5)
nav_order: 1247
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Trandolapril: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension (hypertensive disorder)"
monitor_inn: "TRANDOLAPRIL"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "chronic pulmonary heart disease"]
---

# Trandolapril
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

## Trandolapril: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Trandolapril is an ACE inhibitor originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but currently there are **0 clinical trials** and **0 publications** directly supporting this prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (hypertensive disorder) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 13) |
| Number of FDA Applications | 13 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for trandolapril: "Trandolapril is deesterified to the diacid metabolite, trandolaprilat, which is approximately eight times more active as an inhibitor of ACE activity. ACE is a peptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor, angiotensin II." ([DailyMed: trandolapril prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8143a6cf-dadc-4ef7-a8db-d16d7150ad34), label version 2025-10-31; accessed 2026-11-19.) Based on general pharmacology, trandolapril is an angiotensin-converting enzyme (ACE) inhibitor. By blocking the renin-angiotensin-aldosterone system (RAAS), it lowers blood pressure and reduces pressure within the kidney's filtering units (intraglomerular pressure). This is biologically plausible for kidney injury caused by severe hypertension.

The predicted indication is closely related to the approved one. Malignant hypertensive renal disease is a kidney complication of severe hypertension, so this is more a subtype extension of the hypertension indication than true repurposing. The high prediction score (0.9992) is not backed by any trials or literature in the data compiled for this report.

Other predictions from the same model run include malignant renovascular hypertension, two forms of pulmonary hypertension, Braddock syndrome, and chronic pulmonary heart disease. All are rated L4–L5 and Hold. The pulmonary hypertension and chronic pulmonary heart disease predictions are supported only by indirect preclinical work (cardiac hypertrophy regression, hypoxia-induced coronary vasospasm, and vascular function in rats with chronic heart failure). Malignant renovascular hypertension is mechanistically relevant (renin-dependent), but carries a known risk of acute renal function decline in bilateral renal artery stenosis.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077522 | TRANDOLAPRIL | LUPIN | Tablet; oral | Valid |
| ANDA078438 | TRANDOLAPRIL | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA078508 | TRANDOLAPRIL | EPIC PHARMA | Tablet; oral | Valid |
| ANDA079135 | TRANDOLAPRIL AND VERAPAMIL HYDROCHLORIDE | GLENMARK PHARMS LTD | Tablet, extended release; oral | Valid |
| ANDA077256 | TRANDOLAPRIL | EPIC PHARMA LLC | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level cautions (from the knowledge graph, not label text)**: Trandolapril is linked to contraindication or caution signals for kidney disease, liver disease, angioedema (including hereditary and RAAS-blocker-induced forms), neutropenia/agranulocytosis, aortic stenosis, hypertrophic cardiomyopathy, renal artery obstruction, hypotensive disorder, heart failure, atrioventricular block, and ventricular tachycardia, among others. Kidney disease and renal artery obstruction are especially relevant to the predicted renal and renovascular indications.
- **Drug Interactions**: 100 interactions were found. Major-level interactions include **potassium citrate** and **potassium bicarbonate** (risk of hyperkalaemia). Moderate-level interactions include corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), antidiabetic agents (metformin, alogliptin, canagliflozin, dapagliflozin, empagliflozin, glimepiride, chlorpropamide), acetylsalicylic acid, morphine, bupropion, and dronabinol.

Please also refer to the package insert for official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. No clinical trials or literature were found for malignant hypertensive renal disease. Official label safety information has not yet been reviewed.

<!-- review:begin us-lic-20261106-trandolapril-2 -->

> **Review correction (2026-12-01)**: Originally stated: "No clinical trials or literature were found for malignant hypertensive renal disease, and the drug is marketed in the US with 3 of 3 licenses valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-trandolapril-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A literature and trial search specific to ACE inhibitors in malignant hypertensive nephropathy
- Assessment of renal safety, especially in renal artery stenosis, and hyperkalaemia monitoring

<!-- review:begin us-lic-20261106-trandolapril-1 -->

> **Review correction (2026-11-06)**: Originally stated: "A literature and trial search specific to ACE inhibitors in malignant hypertensive nephropathy / Clarification of the cancelled US market status, including whether the cancellations are commercial or safety-related" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-trandolapril-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Clarification of the cancelled US market status, including whether the cancellations are commercial or safety-related" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 3 of 3 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trandolapril prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8143a6cf-dadc-4ef7-a8db-d16d7150ad34) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

