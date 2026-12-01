---
layout: default
title: Telmisartan
parent: Model Prediction Only (L5)
nav_order: 1206
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "TELMISARTAN"
predicted_indications: ["Prinzmetal angina", "brain stem infarction", "ABri amyloidosis", "cerebral artery occlusion", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant hypertensive renal disease", "intracerebral hemorrhage", "Braddock syndrome"]
description: "Telmisartan: predicted new indication Prinzmetal angina (evidence level L5). In the US: 36 FDA applications (22 active)"
---

# Telmisartan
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

## Telmisartan: Prinzmetal angina
{: .text-alpha }

## One-Sentence Summary

Telmisartan is an angiotensin receptor blocker, originally used to treat hypertension and to reduce stroke and cerebrovascular risk.
The TxGNN model ranks **Prinzmetal angina** as its top predicted new indication, but **no clinical trials and no publications** currently support this specific prediction.
The data compiled for this report show stronger support for two other candidates, **cerebral artery occlusion** (3 trials, 20 publications) and **intracerebral hemorrhage** (3 trials, 12 publications), which are discussed below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 (model prediction only) |
| US Market Status | Marketed (active FDA-approved applications: 22 of 36) |
| Number of FDA Applications | 36 (active: 22) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for telmisartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin-converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the reninangiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation, and renal reabsorption of sodium. […] Telmisartan blocks the vasoconstrictor and aldosterone-secreting effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in many tissues, such as vascular smooth muscle and the adrenal gland." ([DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10), label version 2026-11-02; accessed 2026-11-19.) Based on known pharmacology, telmisartan blocks the angiotensin II type 1 (AT1) receptor and has partial PPARgamma agonist activity. Its original use is blood pressure control, so a link to a disease of vascular tone such as Prinzmetal angina is plausible, but it is speculative and unsupported by any trial or publication provided.

Prinzmetal angina is a coronary vasospasm disorder. Vascular tone modulation through AT1 blockade is a conceivable connection to hypertension treatment, but the prediction currently rests on the model score alone.

Other predictions have more supporting data:
- **Cerebral artery occlusion** (score 0.9995): animal studies show telmisartan reduces infarct volume, oxidative stress and inflammation after middle cerebral artery occlusion. It sits close to the original stroke and cerebral infarction indications.
- **Intracerebral hemorrhage** (score 0.9993): blood pressure control is the main modifiable factor for preventing recurrence. The Phase 3 TRIDENT trial tested a single-pill combination of three low-dose antihypertensives, which cannot be attributed to telmisartan alone.

---

## Clinical Trial Evidence

No clinical trials are registered for the top-ranked indication, Prinzmetal angina. The tables below cover the two best-supported alternatives.

**Cerebral artery occlusion (Evidence Level L3)**

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01075698](https://clinicaltrials.gov/study/NCT01075698) | Phase 4 | Completed | 1228 | Open-label PROBE study of telmisartan vs. ordinary therapy in high-risk hypertensive patients, looking at biomarkers and cardiovascular events; no direct outcome in cerebral artery occlusion |
| [NCT03783754](https://clinicaltrials.gov/study/NCT03783754) | NA | Terminated | 4 | TRIDENT MRI sub-study; too small to be informative |
| [NCT03785067](https://clinicaltrials.gov/study/NCT03785067) | Phase 3 | Terminated | 1 | TRIDENT cognitive sub-study; no usable evidence |

**Intracerebral hemorrhage (Evidence Level L2)**

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02699645](https://clinicaltrials.gov/study/NCT02699645) | Phase 3 | Completed | 1671 | TRIDENT: fixed low-dose triple-pill BP lowering to prevent recurrent stroke after intracerebral hemorrhage; combination therapy, not telmisartan alone |
| [NCT03783754](https://clinicaltrials.gov/study/NCT03783754) | NA | Terminated | 4 | TRIDENT MRI sub-study; negligible evidential value |
| [NCT03785067](https://clinicaltrials.gov/study/NCT03785067) | Phase 3 | Terminated | 1 | TRIDENT cognitive sub-study; negligible evidential value |

---

## Literature Evidence

No publications are available for Prinzmetal angina. The tables below show the main publications for the two best-supported alternatives.

**Cerebral artery occlusion** (all preclinical; no clinical RCT evidence for this indication)

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19604102](https://pubmed.ncbi.nlm.nih.gov/19604102/) | 2009 | Preclinical (animal) | J Neurotrauma | Telmisartan reduced cerebral infarct volume and peri-infarct cPLA2 level in experimental stroke |
| [25245484](https://pubmed.ncbi.nlm.nih.gov/25245484/) | 2014 | Preclinical (animal) | J Stroke Cerebrovasc Dis | Telmisartan ameliorated inflammatory responses in rats after transient MCAO |
| [32992165](https://pubmed.ncbi.nlm.nih.gov/32992165/) | 2020 | Preclinical (mechanistic) | J Stroke Cerebrovasc Dis | PPARγ activation by telmisartan inhibited Egr-1 and benefited ischaemic brain injury |
| [24650592](https://pubmed.ncbi.nlm.nih.gov/24650592/) | 2014 | Preclinical (animal) | Pharmacol Biochem Behav | Non-hypotensive telmisartan plus nimodipine gave synergistic neuroprotection by lowering brain cytokines |
| [28699721](https://pubmed.ncbi.nlm.nih.gov/28699721/) | 2016 | Preclinical (animal) | Indian J Exp Biol | Pre- vs. post-ischemic telmisartan and nimodipine combination in cerebral ischemia |
| [21901125](https://pubmed.ncbi.nlm.nih.gov/21901125/) | 2011 | Preclinical (animal) | PLoS One | Telmisartan, ramipril and their combination compared in rat stroke prevention and neuroprotection models |
| [41341617](https://pubmed.ncbi.nlm.nih.gov/41341617/) | 2025 | Preclinical (animal) | Toxicol Rep | Telmisartan reduced cerebral ischemia-reperfusion neurotoxicity via the Nrf2/HO-1 pathway |

**Intracerebral hemorrhage**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42019018](https://pubmed.ncbi.nlm.nih.gov/42019018/) | 2026 | RCT (TRIDENT results) | N Engl J Med | Three low-dose antihypertensives in a single pill after intracerebral hemorrhage; the effect direction is not shown in the data provided |
| [34994269](https://pubmed.ncbi.nlm.nih.gov/34994269/) | 2022 | Trial design/protocol | Int J Stroke | TRIDENT rationale, design and progress |
| [27078703](https://pubmed.ncbi.nlm.nih.gov/27078703/) | 2016 | Preclinical (animal) | Neurol Res | Telmisartan ameliorated oxidative stress and subarachnoid haemorrhage-induced cerebral vasospasm |
| [17538008](https://pubmed.ncbi.nlm.nih.gov/17538008/) | 2007 | Preclinical (animal) | J Pharmacol Exp Ther | AT1 blockade with telmisartan reduced apoptosis, inflammation and oxidative stress in rats with ICH |

---

## US Market Information

The approved indication text is not available.

<!-- review:begin us-lic-20261106-telmisartan-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 10 records are cancelled generic (ANDA) tablet products, and the approved indication text is not available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-telmisartan-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078710 | TELMISARTAN | CHARTWELL RX | Tablet; oral | Valid |
| ANDA090032 | TELMISARTAN | GLENMARK PHARMS LTD | Tablet; oral | Valid |
| ANDA202130 | TELMISARTAN | ALEMBIC | Tablet; oral | Valid |
| ANDA202397 | TELMISARTAN | MYLAN | Tablet; oral | Valid |
| ANDA203171 | TELMISARTAN | TORRENT | Tablet; oral | Valid |

Showing 5 of 36 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindications in the knowledge graph** (not label text): liver failure, kidney disease, pancreatitis, liver disease, gallbladder disease, systemic lupus erythematosus, diabetes mellitus, diabetic ketoacidosis, hypotensive disorder, gout, anuria, hyperparathyroidism, hypercalcemia, hepatic encephalopathy, cholestasis, renal artery obstruction, and several others.
- **Drug Interactions** (100 interactions were found; examples):
  - **Major:** potassium citrate and potassium bicarbonate (risk of raised potassium).
  - **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), acetylsalicylic acid, morphine, bupropion, SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin), insulin, exenatide, and bowel-preparation agents.
- **Specific caution:** ARBs carry known risks in renovascular disease such as bilateral renal artery stenosis.

Please refer to the package insert for official warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, Prinzmetal angina, has only a model score (0.9998) with no trials or publications, so it is Level L5. Other candidates are better supported. Intracerebral hemorrhage has a Phase 3 trial, but it tested a triple combination. Cerebral artery occlusion is supported mainly by animal data. Neither can be attributed to telmisartan alone.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Any clinical or mechanistic evidence for Prinzmetal angina
- TRIDENT result details and any component-level analysis for intracerebral hemorrhage
- A clinical (not animal) study of telmisartan alone in cerebral artery occlusion
- A review of the regulatory position

<!-- review:begin us-lic-20261106-telmisartan-2 -->

> **Review correction (2026-12-01)**: Originally stated: "A review of the regulatory position, since the drug is marketed and 10 licenses are valid" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-telmisartan-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 10 records are cancelled generic (ANDA) tablet products, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "and 10 licenses are valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

