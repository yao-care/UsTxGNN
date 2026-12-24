---
layout: default
title: Amlodipine
parent: Model Prediction Only (L5)
nav_order: 329
drugbank_id: DB00381
evidence_level: L5
indication_count: 9
last_modified_at: 2026-12-23
description: "Amlodipine: predicted new indication Brain stem infarction (evidence level L5). Approved use: Hypertension (also stroke, cerebral infarction, Prinzmetal angina)"
monitor_inn: "AMLODIPINE"
predicted_indications: ["brain stem infarction", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "cerebral artery occlusion", "Braddock syndrome", "MRI defined brain infarct", "ABri amyloidosis", "intracerebral hemorrhage"]
---

# Amlodipine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Amlodipine: From Hypertension to Brain Stem Infarction
{: .text-alpha }

## One-Sentence Summary

Amlodipine is a calcium channel blocker originally used to treat hypertension and related cerebrovascular conditions, including stroke and cerebral infarction. The TxGNN model predicts it may be effective for **brain stem infarction**, but **no clinical trials and no publications** specific to this indication were found, so the prediction rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (also stroke, cerebral infarction, Prinzmetal angina) |
| Predicted New Indication | Brain stem infarction |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 67 of 116) |
| Number of FDA Applications | 116 (active: 67) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for amlodipine: "Amlodipine is a dihydropyridine calcium antagonist (calcium ion antagonist or slow-channel blocker) that inhibits the transmembrane influx of calcium ions into vascular smooth muscle and cardiac muscle. Experimental data suggest that amlodipine binds to both dihydropyridine and nondihydropyridine binding sites." ([DailyMed: Sdamlo (amlodipine) prescribing information, Pangea Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=886a7f97-60a4-4206-a6c7-5206069ed487), label version 2026-09-28; accessed 2026-11-19.) Based on known information, amlodipine is a dihydropyridine L-type calcium channel blocker. Its efficacy in hypertension is established, and it is already linked to stroke and cerebral infarction through blood pressure control and a possible neuroprotective effect.

Brain stem infarction is an anatomical subtype of the cerebral infarction family. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence for this subtype. Mechanistically, lowering blood pressure and blocking calcium channels could help in ischemic stroke generally, but nothing in the data compiled for this report addresses brain stem infarction specifically.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Other Predicted Indications Worth Noting

The data compiled for this report contain stronger evidence for other predictions than for the top-ranked one. These are shown for context only.

| Predicted Indication | TxGNN Score | Evidence Level | Key Evidence | Recommendation |
|------|------|------|------|------|
| Intracerebral hemorrhage | 0.9979 | L1 | TRIDENT (NCT02699645): completed Phase 3 RCT, n=1671, testing a triple low-dose antihypertensive pill that includes amlodipine; results published in 2026 ([PMID 42019018](https://pubmed.ncbi.nlm.nih.gov/42019018/)) | Proceed with Guardrails |
| Cerebral artery occlusion | 0.9989 | L3 | Rodent stroke models show reduced infarct size with amlodipine; the related clinical sub-studies were terminated with 1 to 4 participants | Research question |
| Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9991 | L5 | Mostly indirect preclinical work and case reports. Vasodilation may worsen ventilation-perfusion matching, so there is a safety concern | Hold |

The intracerebral hemorrhage result concerns amlodipine as one component of a combination pill. Its independent contribution cannot be separated from the other two drugs.

---

## US Market Information

The five main ones are shown below. Approved indication text was not available for these entries.

<!-- review:begin us-lic-20261105-amlodipine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 11 listed authorizations are valid. The five main ones are shown below." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-amlodipine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076692 | AMLODIPINE BESYLATE | CHARTWELL RX | Tablet; oral | Valid |
| ANDA076719 | AMLODIPINE BESYLATE | MACLEODS PHARMS | Tablet; oral | Valid |
| ANDA076846 | AMLODIPINE BESYLATE | TEVA | Tablet; oral | Valid |
| ANDA077073 | AMLODIPINE BESYLATE | CIPLA | Tablet; oral | Valid |
| ANDA077955 | AMLODIPINE BESYLATE | INVAGEN PHARMS | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 116 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

Label-based warnings and contraindications were not available. Please refer to the package insert for safety information.

- **Conditions flagged in the knowledge graph (not label text)**: the TxGNN knowledge graph links amlodipine to the following contraindicated or caution-needed conditions, and these should be verified against the label:
  - Liver failure and liver disease
  - Kidney disease
  - Angioedema (including hereditary and RAAS-blocker-induced forms)
  - Hypotensive disorders
  - Pancreatitis
  - Diabetes mellitus and diabetic ketoacidosis
  - Hypothyroidism
  - Systemic lupus erythematosus
  - Myopathy
  - Neutropenia and agranulocytosis
- **Drug interactions**: 100 interactions were found, and the 20 reviewed are all rated Moderate. Examples include corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide), aspirin, aprepitant, bupropion, clarithromycin, clotrimazole, calcium salts, and the SGLT2 inhibitors canagliflozin and dapagliflozin.
- **Literature signals**: case reports describe amlodipine overdose with non-cardiogenic pulmonary edema, amlodipine-associated angioedema, and hypoxia during one-lung ventilation.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for brain stem infarction rests only on the TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications for this subtype.

<!-- review:begin us-lic-20261106-amlodipine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 11 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-amlodipine-2 -->

**To proceed, the following is needed:**
- Clinical or observational evidence specific to brain stem infarction
- Mechanism of action data and a clearer link between amlodipine and posterior circulation stroke
- The FDA package insert warnings and contraindications, which are currently missing
- Consideration of intracerebral hemorrhage as a more evidence-supported repurposing direction, noting that the TRIDENT evidence applies to a combination regimen and requires hypotension monitoring

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 11 listed authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sdamlo (amlodipine) prescribing information, Pangea Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=886a7f97-60a4-4206-a6c7-5206069ed487) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

