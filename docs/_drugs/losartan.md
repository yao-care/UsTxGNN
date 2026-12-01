---
layout: default
title: Losartan
parent: Moderate Evidence (L3-L4)
nav_order: 872
evidence_level: L4
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "LOSARTAN"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "Prinzmetal angina", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "brain small vessel disease 1 with or without ocular anomalies"]
description: "Losartan: predicted new indication Malignant hypertensive renal disease (evidence level L4). In the US: 46 FDA applications (30 active)"
---

# Losartan
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **7** 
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

## Losartan: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Losartan is an angiotensin II receptor blocker (ARB) originally used to treat hypertension and diabetic nephropathy.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but the data compiled for this report show **0 clinical trials** and only **1 publication** (a preclinical animal study), so the prediction remains largely unvalidated.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L4 |
| US Market Status | Marketed (active FDA-approved applications: 30 of 46) |
| Number of FDA Applications | 46 (active: 30) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for losartan: "Angiotensin II [formed from angiotensin I in a reaction catalyzed by angiotensin converting enzyme (ACE, kininase II)] is a potent vasoconstrictor, the primary vasoactive hormone of the renin-angiotensin system, and an important component in the pathophysiology of hypertension. It also stimulates aldosterone secretion by the adrenal cortex. […] Losartan and its principal active metabolite block the vasoconstrictor and aldosterone-secreting effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor found in many tissues, (e.g., vascular smooth muscle, adrenal gland)." ([DailyMed: Losartan Potassium 50 Mg (losartan potassium) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=498f26a1-5030-4f9b-9599-07d50e912d41), label version 2026-09-15; accessed 2026-11-19.) Based on known pharmacology, losartan blocks the angiotensin II type 1 (AT1) receptor, and its efficacy in hypertension and diabetic nephropathy is established.

Malignant hypertensive renal disease is a severe kidney injury caused by extremely high blood pressure. Angiotensin II and NF-κB signaling are implicated in its pathology. A 2019 rat model study of malignant hypertensive nephrosclerosis supports this angle. The link is therefore mechanistically plausible, since the new indication overlaps with the drug's known blood-pressure and kidney-protective effects.

However, the high TxGNN score is a model prediction only. No human clinical evidence exists for this specific population.

Other predictions for this drug are weaker or more speculative:

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Note |
|---|---|---|---|---|
| 3 | Pulmonary hypertension, unclear multifactorial mechanism | 0.9971 | L5 | No trials or literature |
| 4 | Pulmonary hypertension owing to lung disease/hypoxia | 0.9971 | L5 | Mostly hypoxia physiology; one human study showed no effect on altitude sickness |
| 5 | Braddock syndrome | 0.9961 | L5 | No trials or literature |
| 6 | Prinzmetal angina | 0.9945 | L5 | No trials or literature |
| 7 | Familial hematuria-retinal arteriolar tortuosity-contractures syndrome | 0.9939 | L5 | No trials or literature |
| 8 | Brain small vessel disease 1 | 0.9937 | L5 | Preclinical and indirect clinical data; a research question |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30809002](https://pubmed.ncbi.nlm.nih.gov/30809002/) | 2019 | Preclinical (animal model) | Hypertension Research | Angiotensin II and NF-κB signaling contribute to renal injury in a rat model of malignant hypertensive nephrosclerosis (uninephrectomy plus salt overload) |

## US Market Information

No approved indication text is available in the compiled data.

<!-- review:begin us-lic-20261106-losartan-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Nine valid licenses are listed below, and no approved indication text is available in the compiled data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-losartan-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077424 | LOSARTAN POTASSIUM | CHARTWELL RX | Tablet; oral | Valid |
| ANDA078232 | LOSARTAN POTASSIUM | LUPIN LTD | Tablet; oral | Valid |
| ANDA078243 | LOSARTAN POTASSIUM | ZYDUS PHARMS USA INC | Tablet; oral | Valid |
| ANDA090083 | LOSARTAN POTASSIUM | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA090382 | LOSARTAN POTASSIUM | STRIDES PHARMA | Tablet; oral | Valid |

Showing 5 of 46 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** pancreatitis, liver disease, gallbladder disease, systemic lupus erythematosus, diabetes mellitus, diabetic ketoacidosis, hypotensive disorder, hepatic coma/encephalopathy, anuria, gout, hypercalcemia, renal artery obstruction, and impaired renal function. These come from a model knowledge graph and should be verified against the package insert.
- **Drug Interactions (100 interactions found; examples shown):**
  - **Major:** potassium citrate and potassium bicarbonate (risk of hyperkalaemia)
  - **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin), insulins, acetylsalicylic acid, morphine, bupropion, aprepitant, dronabinol
- **Special caution for this indication:** ARBs can reduce renal function in bilateral renal artery stenosis, which is relevant to renovascular forms of malignant hypertension.

Please refer to the package insert for label warnings, as these were not available in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support for malignant hypertensive renal disease is a high TxGNN score and one preclinical rat study. No human trials exist, and the label safety information was not obtained, so the evidence is insufficient to advance.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- Clinical data in patients with malignant hypertensive nephrosclerosis, such as retrospective cohorts or a pilot trial
- Safety assessment of ARB use in renovascular disease, particularly bilateral renal artery stenosis
- Confirmation of current US marketing status

<!-- review:begin us-lic-20261106-losartan-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of current US marketing status, since the drug is marketed with nine valid licenses in the compiled data" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-losartan-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "ine valid licenses are listed below, and n" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with nine valid licenses in the compiled data" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Losartan Potassium 50 Mg (losartan potassium) prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=498f26a1-5030-4f9b-9599-07d50e912d41) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

