---
layout: default
title: Nebivolol
parent: Model Prediction Only (L5)
nav_order: 958
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Nebivolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertensive disorder / hypertension"
monitor_inn: "NEBIVOLOL"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
---

# Nebivolol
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

## Nebivolol: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Nebivolol is a beta-blocker originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but **no clinical trials** and **no directly relevant publications** currently support this prediction, so it rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertensive disorder / hypertension |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 15 of 21) |
| Number of FDA Applications | 21 (active: 15) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for nebivolol: "The mechanism of action of the antihypertensive response of BYSTOLIC has not been definitively established. Possible factors that may be involved include: decreased heart rate, decreased myocardial contractility, diminution of tonic sympathetic outflow to the periphery from cerebral vasomotor centers, suppression of renin activity and vasodilation and decreased peripheral vascular resistance." ([DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8), label version 2024-08-01; accessed 2026-11-19.) Based on general pharmacological knowledge, nebivolol is a highly beta-1-selective blocker that also promotes endothelial nitric oxide-mediated vasodilation. Its efficacy in hypertension is established, and mechanistically it could plausibly lower blood pressure in hypertension with renal involvement.

Malignant hypertensive renal disease is a severe form of hypertension in which kidney damage accompanies very high blood pressure. The model's high score likely reflects its close proximity to the approved hypertension indication rather than independent evidence. Malignant hypertension is a hypertensive emergency, normally managed with titratable intravenous agents, whereas nebivolol is an oral tablet. Its suitability for this setting is therefore doubtful.

Other predictions for this drug share the same limitation:
- **Pulmonary hypertension** (score 0.9939, two related entries): the retrieved papers are mostly preclinical organ-protection studies, and none tests nebivolol in pulmonary hypertension. Beta-blockers also raise concern in this condition because of possible negative effects on right ventricular function.
- **Braddock syndrome** (score 0.9914): no evidence and no clear mechanistic rationale. It should be treated only as a hypothesis-generating signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for malignant hypertensive renal disease.

## US Market Information

Oral tablets only. The drug has been marketed, and no approved indication text is available (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-nebivolol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 11 valid licenses, and no approved indication text is available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nebivolol-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203659 | NEBIVOLOL HYDROCHLORIDE | ANI PHARMS | Tablet; oral | Valid |
| ANDA203821 | NEBIVOLOL HYDROCHLORIDE | GLENMARK PHARMS LTD | Tablet; oral | Valid |
| ANDA203825 | NEBIVOLOL HYDROCHLORIDE | HETERO LABS LTD III | Tablet; oral | Valid |
| ANDA203828 | NEBIVOLOL HYDROCHLORIDE | INDCHEMIE HEALTH | Tablet; oral | Valid |
| ANDA208717 | NEBIVOLOL HYDROCHLORIDE | CADILA PHARMS LTD | Tablet; oral | Valid |

Showing 5 of 21 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications / disease associations (from the knowledge graph, not label text):** liver failure, liver disease, gallbladder disease, diabetes mellitus, diabetic ketoacidosis, peripheral vascular disease, intermittent claudication, peripheral arterial disease, hypoglycemia, atrioventricular block, bronchial disease, sick sinus syndrome, familial sick sinus syndrome.
- **Drug Interactions:** 100 interactions were identified. Most of those shown are Moderate, for example epinephrine, hydrocortisone, dexamethasone, betamethasone, bupropion, morphine, canagliflozin, dapagliflozin and chlorpropamide. Minor examples include acetylsalicylic acid and magnesium oxide.

Package insert warnings and contraindications were not available, so please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score (Evidence Level L5), with no clinical trials or relevant publications. The score likely reflects similarity to the existing hypertension indication. The intended condition is an emergency setting where an oral beta-blocker is unlikely to be first-line.

<!-- review:begin us-lic-20261106-nebivolol-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The intended condition is an emergency setting where an oral beta-blocker is unlikely to be first-line, and the drug is marketed with 11 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nebivolol-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Clinical or observational evidence of nebivolol in malignant or renovascular hypertension with renal involvement
- Clinical rationale for oral nebivolol versus standard intravenous emergency therapy
- Clarification of the US regulatory and market status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 11 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

