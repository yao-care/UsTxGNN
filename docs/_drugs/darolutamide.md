---
layout: default
title: Darolutamide
parent: Model Prediction Only (L5)
nav_order: 571
evidence_level: L5
indication_count: 3
monitor_inn: "DAROLUTAMIDE"
predicted_indications: ["homozygous familial hypercholesterolemia", "multiple endocrine neoplasia", "HIV infectious disease"]
last_modified_at: 2026-11-20
description: "Darolutamide: predicted new indication Homozygous familial hypercholesterolemia (evidence level L5). Approved use: Not available in the data compiled for this report"
---

# Darolutamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Darolutamide: From Prostate Cancer (Original Indication Not Documented) to Homozygous Familial Hypercholesterolemia
{: .text-alpha }

## One-Sentence Summary

Darolutamide is a non-steroidal androgen receptor antagonist (US brand name NUBEQA). The indication text is not included in the data compiled for this report.
The TxGNN model predicts it may be effective for **homozygous familial hypercholesterolemia** (top-ranked prediction), but **0 clinical trials** and **0 publications** support this direction.
The evidence rests on the model score alone.

<!-- review:begin us-lic-20261201s-darolutamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Darolutamide is a non-steroidal androgen receptor antagonist marketed under the brand name NUBEQA." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-darolutamide-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Homozygous familial hypercholesterolemia |
| TxGNN Prediction Score | 0.9911 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for darolutamide: "Darolutamide is an androgen receptor (AR) inhibitor. Darolutamide competitively inhibits androgen binding, AR nuclear translocation, and AR-mediated transcription. A major metabolite, ketodarolutamide, exhibited similar in vitro activity to darolutamide." ([DailyMed: Nubeqa (darolutamide) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a7cb212-56e4-4b9d-a73d-bfee7fe4735e), label version 2026-09-28; accessed 2026-11-19.) Darolutamide is known to be a non-steroidal androgen receptor antagonist.

There is no established biological pathway linking androgen receptor blockade to the defective LDL receptor function that causes homozygous familial hypercholesterolemia. The high TxGNN score (0.9911) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The score is also not a strong discriminator here: this prediction ranks 19,390th overall, and the other top-ranked predictions have similar scores.

Two other predictions were also generated, both with equally weak support:
- **Multiple endocrine neoplasia** (score 0.9906, L4): The two linked trials concern prostate cancer settings, not MEN syndromes, so the link is indirect.
- **HIV infectious disease** (score 0.9904, L5): No recognized mechanism connects androgen receptor antagonism to HIV treatment.

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for homozygous familial hypercholesterolemia.

For reference, the second-ranked prediction (multiple endocrine neoplasia) has two loosely related trials, neither of which provides direct evidence:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT07795177](https://clinicaltrials.gov/study/NCT07795177) | Phase 2 | Not yet recruiting | 40 | Observational spatial multi-omics study to predict response to androgen deprivation plus second-generation endocrine agents in metastatic hormone-sensitive prostate cancer. Not specific to MEN, and no results. |
| [NCT03878524](https://clinicaltrials.gov/study/NCT03878524) | Phase 1 | Terminated | 2 | SMMART PRIME precision oncology platform trial. Not specific to MEN, and enrollment was too small to yield interpretable data. |

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA212099 | NUBEQA | BAYER HEALTHCARE | Tablet; oral | Valid |

<!-- licenses:end -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted/hormonal therapy (androgen receptor antagonist), not a conventional cytotoxic agent |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

---

## Safety Considerations

- **Drug Interactions**: 100 interactions were recorded. The 20 listed in the compiled data include:
  - **Major**: Dexamethasone, Eluxadoline, Rosuvastatin
  - **Moderate**: Clarithromycin, Empagliflozin, Glyburide, Glycerol phenylbutyrate, Metreleptin, Repaglinide, Rifaximin, Simvastatin, Sulfasalazine, Troglitazone, Cobicistat, Deferasirox, Eltrombopag, Lusutrombopag
  - **Minor**: Aprepitant, Cimetidine, Miconazole

  The statin interactions (rosuvastatin, simvastatin) are particularly relevant to the predicted hypercholesterolemia indication, because patients would likely be on lipid-lowering therapy. Cobicistat and clarithromycin interactions would also complicate use alongside antiretroviral regimens.

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature, and no plausible mechanism linking androgen receptor antagonism to homozygous familial hypercholesterolemia. The package insert safety data has not been obtained, which blocks safety screening.

<!-- review:begin us-lic-20261106-darolutamide-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US market status is also "Cancelled only", and the package insert safety data has not been obtained, which blocks safety screening." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-darolutamide-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data (for example, from DrugBank) to assess any biological link
- Approved indication text, to confirm the original indication
- Preclinical or mechanistic evidence linking androgen receptor signalling to LDL receptor function or lipid metabolism before any clinical investigation
- Review of the statin interactions if lipid-lowering use is ever pursued

<!-- review:begin us-lic-20261106-darolutamide-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Approved indication text, to confirm the original indication / Clarification of the cancelled NDA status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-darolutamide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "he US market status is also "Cancelled only", and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Clarification of the cancelled NDA status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nubeqa (darolutamide) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a7cb212-56e4-4b9d-a73d-bfee7fe4735e) |
| 2026-12-01 | “marketed under the brand name NUBEQA” → US brand name NUBEQA | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

