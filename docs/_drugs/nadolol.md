---
layout: default
title: Nadolol
parent: Model Prediction Only (L5)
nav_order: 950
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-20
monitor_inn: "NADOLOL"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
description: "Nadolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). In the US: 18 FDA applications (10 active)"
---

# Nadolol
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

## Nadolol: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Nadolol is a non-selective beta-blocker, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but **0 clinical trials** and **0 publications** currently support this specific prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 18) |
| Number of FDA Applications | 18 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for nadolol: "Nadolol is a nonselective beta-adrenergic receptor blocking agent. Clinical pharmacology studies have demonstrated beta-blocking activity by showing reduction in heart rate and cardiac output at rest and on exercise, reduction of systolic and diastolic blood pressure at rest and on exercise, inhibition of isoproterenol-induced tachycardia, and reduction of reflex orthostatic tachycardia." ([DailyMed: nadolol prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f11553f1-18ec-41b0-a7ad-1c9f21ef2c9f), label version 2026-09-07; accessed 2026-11-19.) Based on known information, nadolol is a non-selective beta-adrenergic blocker, its efficacy in hypertension is established, and mechanistically it may be applicable to hypertension-related end-organ disease. Beta-blockade also reduces renin release from the kidney, which is relevant when the renin-angiotensin system is activated.

Malignant hypertensive renal disease is a severe kidney complication of hypertension. The TxGNN model (deep learning) score of 0.9959 may reflect similarities the model learned between related diseases, not biological evidence.

There is an important clinical caveat. In malignant hypertension, acute management typically relies on parenteral agents, and an oral beta-blocker would be adjunctive at most. The prediction is therefore plausible but unproven.

Other predictions from the same model (all L5, all Hold):

| Predicted Indication | TxGNN Score | Evidence Available | Comment |
|------|------|------|------|
| Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9953 | 12 publications, all indirect (mostly preclinical) | No human evidence; beta-blockade may worsen bronchospasm and right ventricular function |
| Pulmonary hypertension with unclear multifactorial mechanism | 0.9953 | None | Beta-blockers are used cautiously in pulmonary hypertension |
| Braddock syndrome | 0.9943 | None | No mechanistic rationale; likely a TxGNN model (deep learning) artifact |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for malignant hypertensive renal disease.

For the third-ranked prediction (pulmonary hypertension owing to lung disease and/or hypoxia), 12 publications were retrieved, but they are indirect and predominantly preclinical:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6488695](https://pubmed.ncbi.nlm.nih.gov/6488695/) | 1984 | Preclinical (dog) | Clin Physiol Biochem | Chronic propranolol lowered pulmonary artery pressure in conscious dogs; nadolol had a similar effect on total pulmonary resistance |
| [39252618](https://pubmed.ncbi.nlm.nih.gov/39252618/) | 2025 | Preclinical (rat) | CNS Neurol Disord Drug Targets | Nadolol reduced brain-cell ferroptosis in a stroke model via the HOIL-1/IRP2 pathway (not pulmonary hypertension) |
| [25350545](https://pubmed.ncbi.nlm.nih.gov/25350545/) | 2014 | Preclinical (rat) | PLoS One | β2-adrenergic receptor-dependent attenuation of hypoxic pulmonary vasoconstriction in intermittent hypoxic rats |
| [2566504](https://pubmed.ncbi.nlm.nih.gov/2566504/) | 1989 | Preclinical | Eur J Pharmacol | Beta-blockers protected isolated guinea pig hearts from anoxia |
| [8729060](https://pubmed.ncbi.nlm.nih.gov/8729060/) | 1996 | Preclinical | J Mol Cell Cardiol | Nadolol was used in a study of hypoxia-induced action potential shortening in rabbit hearts |
| [24795691](https://pubmed.ncbi.nlm.nih.gov/24795691/) | 2014 | Preclinical (rat) | Front Neurol | β1-blockers lowered norepinephrine release via presynaptic β1-adrenoceptors |

The remaining retrieved papers cover myocardial ischemia and arrhythmia models and non-mammalian cardiovascular physiology, and do not address the predicted indication.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074172 | NADOLOL | RISING | Tablet; oral | Valid |
| ANDA074501 | NADOLOL | SANDOZ | Tablet; oral | Valid |
| ANDA201893 | NADOLOL | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA203455 | NADOLOL | INVAGEN PHARMS | Tablet; oral | Valid |
| ANDA207761 | NADOLOL | ZYDUS PHARMS | Tablet; oral | Valid |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

A sixth license (ANDA208832, Amneal Pharmaceuticals NY LLC, tablet) is also valid. The drug has been marketed (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-nadolol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Six valid licenses are currently on record, and the drug is marketed." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nadolol-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph** (these come from drug-disease relationship data, not from package insert text, and should be verified against the label):
- Cardiac and respiratory: atrioventricular block, pulmonary emphysema, bronchial disease
- Neuromuscular: myasthenia gravis (including adult-onset), neuromuscular junction disease
- Metabolic and endocrine: diabetes mellitus, diabetic ketoacidosis, hyperparathyroidism, hypercalcemia, potassium deficiency, gout, hyperuricemia
- Kidney and liver: kidney disease, anuria, liver disease, hepatic coma and encephalopathy, pancreatitis, gallbladder disease
- Other: systemic lupus erythematosus, anxiety and neurotic disorders, dysthymic disorder, neonatal jaundice

Kidney disease and anuria appear in this list, which is directly relevant to a renal indication and needs careful review.

**Drug Interactions:** 100 interactions were identified. Examples from the first 20 listed:
- **Major:** Epinephrine
- **Moderate:** hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone, atropine, hyoscyamine, methscopolamine, bupropion, morphine, canagliflozin, dapagliflozin, chlorpropamide, cimetidine, calcium acetate, calcium phosphate
- **Minor:** acetylsalicylic acid, clarithromycin, magnesium oxide

Package insert warnings were not available, so please refer to the package insert for the full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible but has no supporting trials or literature (L5). Acute management of malignant hypertension relies on other agents. Package insert safety data are also missing, and the knowledge graph flags kidney disease as a contraindication.

<!-- review:begin us-lic-20261106-nadolol-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Acute management of malignant hypertension relies on other agents, and nadolol is currently marketed in the US with 6 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nadolol-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Clinical evidence (trials, cohort studies or systematic reviews) of oral beta-blockers in malignant hypertensive nephropathy
- Clarification of the US regulatory status
- Safety assessment for renal impairment and for the pulmonary hypertension predictions

<!-- review:begin us-lic-20261106-nadolol-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the US regulatory status, given that the drug is marketed with 6 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nadolol-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "Six valid licenses are currently on record, and t" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 6 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that the drug is marketed with 6 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nadolol prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f11553f1-18ec-41b0-a7ad-1c9f21ef2c9f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

