---
layout: default
title: Nitisinone
parent: Model Prediction Only (L5)
nav_order: 969
evidence_level: L5
indication_count: 10
monitor_inn: "NITISINONE"
predicted_indications: ["renal tubular acidosis", "galactosemia", "serpinopathy with toxic serpin polymerization", "C1 inhibitor deficiency", "glycogen storage disease", "adult polyglucosan body disease", "glycogen storage disease due to glucose-6-phosphatase deficiency", "Griscelli syndrome", "granulomatous disease, chronic, X-linked", "ermine phenotype"]
last_modified_at: 2026-11-24
description: "Nitisinone: predicted new indication Renal tubular acidosis (evidence level L5). Approved use: Tyrosinemia"
---

# Nitisinone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Nitisinone: From Tyrosinemia to Renal Tubular Acidosis
{: .text-alpha }

## One-Sentence Summary

Nitisinone is an HPPD inhibitor originally used to treat hereditary tyrosinemia.
The TxGNN model predicts it may be effective for **renal tubular acidosis**,
but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Tyrosinemia |
| Predicted New Indication | Renal tubular acidosis |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 7) |
| Number of FDA Applications | 7 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Nitisinone inhibits 4-hydroxyphenylpyruvate dioxygenase (HPPD), blocking tyrosine breakdown upstream of toxic metabolites such as fumarylacetoacetate and succinylacetone. This is how it treats hereditary tyrosinemia type 1.

Proximal renal tubular dysfunction (Fanconi-type) is a recognized feature of hereditary tyrosinemia type 1. This gives a plausible link between the original indication and renal tubular acidosis, because the kidney problem may arise through the underlying disease. However, no independent evidence supports nitisinone for renal tubular acidosis of other causes. The very high TxGNN score is a model output only and does not by itself show clinical benefit.

The data compiled for this report did not include a detailed mechanism-of-action entry from DrugBank, so the mechanistic discussion above relies on general pharmacological knowledge.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for renal tubular acidosis.

For context, the second-ranked prediction (galactosemia) and the fifth-ranked prediction (glycogen storage disease) are supported only by general reviews of pediatric inborn errors of metabolism with liver involvement. These reviews discuss the diseases together but do not report nitisinone use in them. The remaining top-10 predictions have no trials or literature and show no clear mechanistic link.

<!-- review:begin us-lic-20261106-nitisinone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "A sixth entry, ANDA212390 (Nitisinone, Analog Pharma, capsule), is also cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nitisinone-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA211041 | NITISINONE | NOVITIUM PHARMA | Capsule; oral | Valid |
| ANDA212390 | NITISINONE | MEDUNIK | Capsule; oral | Valid |
| ANDA216201 | NITISINONE | ETON | Capsule; oral | Valid |
| NDA021232 | ORFADIN | SWEDISH ORPHAN | Capsule; oral | Valid |
| NDA206356 | ORFADIN | SWEDISH ORPHAN | Suspension; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not from label text): kidney disease, pyoureter, thrombocytopenia, leukopenia, hypophosphatemia, and tyrosinemia. These should be verified against the official label. The kidney-related signal deserves particular attention given the predicted renal indication.
- **Drug Interactions**: 100 interactions were found in total. The sample reviewed was mostly Moderate, with one Minor. Notable moderate-level interacting drugs include:
  - Amiodarone
  - Amlodipine
  - Nifedipine
  - Ibuprofen
  - Dexamethasone
  - Pioglitazone
  - Isotretinoin
  - Abiraterone
  - Atazanavir
  - Apalutamide
  - Bicalutamide
  - Baricitinib
  - Aprepitant

  Minor: Armodafinil.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for renal tubular acidosis has a high model score but no clinical trials or publications. The mechanistic link is indirect (through Fanconi-type tubular dysfunction in tyrosinemia type 1). The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

<!-- review:begin us-lic-20261201s-nitisinone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "in tyrosinemia type 1). The drug is marketed with six valid US licenses." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-nitisinone-2 -->

**To proceed, the following is needed:**
- Retrieve and review the current FDA package insert (warnings and contraindications)
- Confirm the mechanism of action from DrugBank
- Literature search and preclinical or case-level evidence for nitisinone in renal tubular acidosis, separating tyrosinemia-related tubulopathy from other causes
- Clarify the regulatory and market status (current status shown in the Quick Overview and in the table under US Market Information)
- Review the kidney-disease contraindication signal and assess a safety monitoring plan

<!-- review:begin us-lic-20261201s-nitisinone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarify the regulatory and market status, since the drug is marketed with six valid US licenses" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-nitisinone-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "A sixth entry, ANDA212390 (Nitisinone, Analog Pharma, capsule), is also cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “marketed with six valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “six valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

