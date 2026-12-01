---
layout: default
title: Inclisiran
parent: Model Prediction Only (L5)
nav_order: 794
evidence_level: L5
indication_count: 9
monitor_inn: "INCLISIRAN"
predicted_indications: ["potassium deficiency disease", "esophageal disease", "atypical coarctation of aorta", "migraine disorder", "non-syndromic esophageal malformation", "migraine with brainstem aura", "aortic malformation", "esophageal ulcer", "Raynaud disease"]
last_modified_at: 2026-11-20
description: "Inclisiran: predicted new indication Potassium deficiency disease (evidence level L5). Approved use: Not recorded in the data compiled for this report"
---

# Inclisiran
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

## Inclisiran: From Hypercholesterolemia (Original Indication Not Recorded) to Potassium Deficiency Disease
{: .text-alpha }

## One-Sentence Summary

Inclisiran is a small interfering RNA (siRNA) that targets PCSK9 (US brand name LEQVIO). The TxGNN model (deep learning) predicts it may be effective for **potassium deficiency disease**, but **no clinical trials or publications** currently support this prediction. The score is a computational result from the TxGNN model only.

<!-- review:begin us-lic-20261201s-inclisiran-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Inclisiran is a small interfering RNA (siRNA) that targets PCSK9 and is marketed in the US under the brand name LEQVIO." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-inclisiran-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report |
| Predicted New Indication | Potassium deficiency disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for inclisiran: "Inclisiran is a double-stranded small interfering ribonucleic acid (siRNA), conjugated on the sense strand with triantennary N-Acetylgalactosamine (GalNAc) to facilitate uptake by hepatocytes. In hepatocytes, inclisiran utilizes the RNA interference mechanism and directs catalytic breakdown of mRNA for PCSK9." ([DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44), label version 2026-08-19; accessed 2026-11-19.) Based on known information, inclisiran is a PCSK9-targeting siRNA that lowers LDL-C by upregulating hepatic LDL receptors.

The prediction is difficult to justify mechanistically. There is no plausible link between hepatic PCSK9 silencing and potassium homeostasis. The very high TxGNN score (0.9993) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No trials or literature were found.

The other top-ranked predictions show the same pattern. These include esophageal disease, atypical coarctation of aorta, several migraine subtypes, esophageal malformation, esophageal ulcer, and Raynaud disease. All are Evidence Level L5 with a "Hold" recommendation.

## Clinical Trial Evidence

Currently no related clinical trials are registered for potassium deficiency disease.

For reference, two Phase 3 trials were mapped to a lower-ranked prediction (aortic malformation, rank 8). They appear to be pediatric familial hypercholesterolemia studies and are not direct evidence for that indication either. The mapping is likely an artifact of indication matching.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT06597019](https://clinicaltrials.gov/study/NCT06597019) | Phase 3 | Recruiting | 60 | Inclisiran vs placebo, then open-label, in children 6 to <12 years with heterozygous familial hypercholesterolemia |
| [NCT06597006](https://clinicaltrials.gov/study/NCT06597006) | Phase 3 | Recruiting | 9 | Inclisiran vs placebo, then open-label, in children 2 to <12 years with homozygous familial hypercholesterolemia |

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA214012 | LEQVIO | NOVARTIS | Solution; subcutaneous | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There is no mechanistic rationale, no relevant clinical trial, and no literature for potassium deficiency disease.

<!-- review:begin us-lic-20261201s-inclisiran-2 -->

> **Review correction (2026-12-01)**: Originally stated: "and no literature for potassium deficiency disease. The drug is marketed, with 1 valid licence of 1." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-inclisiran-2 -->

**To proceed, the following is needed:**
- Documented original indication and approved indication text from the FDA label
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data, to assess any biological link to potassium homeostasis
- Any preclinical or clinical evidence supporting the predicted indication
- Route compatibility assessment (currently pending)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44) |
| 2026-12-01 | “marketed under the brand name LEQVIO” → US brand name LEQVIO | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “marketed, 1 of 1 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

