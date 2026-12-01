---
layout: default
title: Chlorthalidone
parent: Model Prediction Only (L5)
nav_order: 524
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Chlorthalidone: predicted new indication Primary hereditary glaucoma (evidence level L5). Approved use: Hypertensive disorder, hypertension, congestive heart failure"
monitor_inn: "CHLORTHALIDONE"
predicted_indications: ["primary hereditary glaucoma", "open-angle glaucoma", "malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome", "chronic pulmonary heart disease", "acute pulmonary heart disease", "congenital hypotrichosis milia"]
---

# Chlorthalidone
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

## Chlorthalidone: From Hypertension to Primary Hereditary Glaucoma
{: .text-alpha }

## One-Sentence Summary

Chlorthalidone is a thiazide-like diuretic originally used to treat hypertension and congestive heart failure.
The TxGNN model predicts it may be effective for **primary hereditary glaucoma**,
but **0 clinical trials** and **0 publications** currently support this prediction, so it rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertensive disorder, hypertension, congestive heart failure |
| Predicted New Indication | Primary hereditary glaucoma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 27 of 84) |
| Number of FDA Applications | 84 (active: 27) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for chlorthalidone: "Chlorthalidone is a long-acting oral diuretic with antihypertensive activity. The diuretic effects of chlorthalidone and the benzothiadiazine (thiazide) diuretics appear to arise from similar mechanisms and the maximal effect of chlorthalidone and the thiazides appear to be similar." ([DailyMed: Thalitone (chlorthalidone) prescribing information, Casper Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc5a0299-115b-4e60-bb3f-c75a95c51c15), label version 2026-06-25; accessed 2026-11-19.) Based on known information, chlorthalidone is a thiazide-like diuretic. Its efficacy in hypertension and congestive heart failure is established, and it acts mainly through fluid and electrolyte balance.

A link to intraocular pressure (for example, through changes in aqueous humor dynamics) is speculative and not supported by the data compiled for this report. Primary hereditary glaucoma is genetically driven, so a diuretic is unlikely to address the underlying cause. Systemic antihypertensives can also lower ocular perfusion pressure, which may be a concern in glaucoma.

The high TxGNN score (0.999) is a model output only. Among the other top-ranked predictions, the following are worth noting:

- **Chronic pulmonary heart disease** (score 0.9982, Evidence Level L4) is the only prediction with directly relevant literature. It is a plausible extension of chlorthalidone's use for congestive heart failure through diuretic volume reduction. The benefit would be symptomatic relief rather than disease modification.
- **Malignant hypertensive renal disease** and **malignant renovascular hypertension** largely overlap with the existing hypertension indication rather than representing a novel repurposing signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for primary hereditary glaucoma.

For reference, the literature linked to the related prediction of chronic pulmonary heart disease is:

<!-- review:begin us-lic-20261106-chlorthalidone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "A total of 9 licenses are listed, and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-chlorthalidone-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [5597001](https://pubmed.ncbi.nlm.nih.gov/5597001/) | 1967 | Clinical report (historical, likely uncontrolled) | La Clinica terapeutica | Diuretic therapy with chlorthalidone in congestive heart failure caused by chronic cor pulmonale |
| [28711447](https://pubmed.ncbi.nlm.nih.gov/28711447/) | 2017 | Review | JACC. Heart failure | Update on the transition from hypertension to heart failure (indirect relevance) |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA086831 | CHLORTHALIDONE | MYLAN | Tablet; oral | Valid |
| ANDA089286 | CHLORTHALIDONE | SUN PHARM INDUSTRIES | Tablet; oral | Valid |
| ANDA206904 | CHLORTHALIDONE | INGENUS PHARMS LLC | Tablet; oral | Valid |
| ANDA207204 | CHLORTHALIDONE | AMNEAL PHARMS CO | Tablet; oral | Valid |
| ANDA207222 | CHLORTHALIDONE | UMEDICA | Tablet; oral | Valid |

Showing 5 of 84 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications / conditions of concern (from a drug-disease knowledge graph, not label text)**: liver failure, kidney disease, anuria, gout and hyperuricemia, potassium deficiency, hypercalcemia, nephrocalcinosis, phosphorus metabolism disease, type 2 diabetes mellitus, systemic lupus erythematosus, asthma, pancreatitis, peptic ulcer disease, psoriasis, myocardial infarction, sudden cardiac arrest, epilepsy, anxiety and related disorders, and hemoglobinopathy.
- **Drug Interactions**: 100 interactions were found in total; the 20 retrieved include the following.
  - **Major**: cisapride, dolasetron.
  - **Moderate**: acarbose, metformin, alogliptin, albiglutide (glucose-lowering agents); hydrocortisone, dexamethasone, triamcinolone, beclomethasone (corticosteroids); amphotericin B; omeprazole, rabeprazole; bupropion; morphine; cholecalciferol.
  - **Minor**: doxycycline, hyoscyamine, atropine.

Please also refer to the package insert for full safety information, since label warnings and contraindications were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for primary hereditary glaucoma is supported only by a model score (Evidence Level L5). No trials or literature support it, and the mechanistic link is speculative.

<!-- review:begin us-lic-20261106-chlorthalidone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 9 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-chlorthalidone-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Preclinical or clinical evidence on intraocular pressure and aqueous humor effects
- An assessment of the risk that lower ocular perfusion pressure worsens glaucoma
- Consideration of chronic pulmonary heart disease as a better-supported research question, given its directly relevant (though dated) literature

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "A total of 9 licenses are listed, and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Thalitone (chlorthalidone) prescribing information, Casper Pharma LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc5a0299-115b-4e60-bb3f-c75a95c51c15) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

