---
layout: default
title: Metformin
parent: Model Prediction Only (L5)
nav_order: 905
evidence_level: L5
indication_count: 5
monitor_inn: "METFORMIN"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy"]
last_modified_at: 2026-12-01
description: "Metformin: predicted new indication Classic stiff person syndrome (evidence level L5). In the US: 190 FDA applications (116 active)"
---

# Metformin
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

## Metformin: Classic stiff person syndrome
{: .text-alpha }

## One-Sentence Summary

Metformin was originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **classic stiff person syndrome**, but this is a model prediction only, with **0 clinical trials** and **0 publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Classic stiff person syndrome |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 116 of 190) |
| Number of FDA Applications | 190 (active: 116) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for metformin: "Metformin is an antihyperglycemic agent which improves glucose tolerance in patients with type 2 diabetes mellitus, lowering both basal and postprandial plasma glucose. Metformin decreases hepatic glucose production, decreases intestinal absorption of glucose, and improves insulin sensitivity by increasing peripheral glucose uptake and utilization." ([DailyMed: Metformin Hydrochloride Er (metformin hydrochloride) prescribing information, Leading Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3dca884d-ec44-496f-9eeb-31fd8fa3f574), label version 2026-09-21; accessed 2026-11-19.) Based on known information, metformin is an established oral antidiabetic agent for type 2 diabetes, but no mechanism has been identified that addresses the neurological pathology of the predicted indication.

Stiff person syndrome is an autoimmune neurological disorder involving anti-GAD65 antibodies and impaired GABAergic signaling. One possible indirect link is that GAD-antibody autoimmunity co-occurs with type 1 and type 2 diabetes. This is speculative and does not suggest that metformin treats the neurological condition.

The same score (0.9945) was given to a closely related condition, focal stiff limb syndrome. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should therefore be read as a computational signal only.

**Other predicted indications (all L5, all Hold, no trials or literature):**

| Rank | Predicted Indication | TxGNN Score | Note |
|---|---|---|---|
| 2 | Focal stiff limb syndrome | 0.9945 | Variant of the stiff person spectrum; no plausible metformin mechanism identified |
| 3 | Opsismodysplasia | 0.9940 | INPPL1/SHIP2 and PI3K/AKT signaling; loose link to metformin's AMPK/mTOR effects, hypothetical only |
| 4 | Thiamine-responsive dysfunction syndrome | 0.9940 | Possible transporter overlap, unvalidated; standard treatment is thiamine, and the relationship could even be adverse |
| 5 | Drug-induced localized lipodystrophy | 0.9906 | Metformin has been studied in other lipodystrophy settings, but no evidence for the localized drug-induced form in the data |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug has been marketed, and the data compiled for this report contains no approved-indication text (current status: see the Quick Overview and the table under US Market Information). The five below are shown as examples.

<!-- review:begin us-lic-20261106-metformin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 14 valid authorizations, and the data compiled for this report contains no approved-indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-metformin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075965 | METFORMIN HYDROCHLORIDE | EPIC PHARMA LLC | Tablet; oral | Valid |
| ANDA075972 | METFORMIN HYDROCHLORIDE | CHARTWELL | Tablet; oral | Valid |
| ANDA075973 | METFORMIN HYDROCHLORIDE | MYLAN | Tablet; oral | Valid |
| ANDA076033 | METFORMIN HYDROCHLORIDE | PHARMAZONE | Tablet; oral | Valid |
| ANDA076269 | METFORMIN HYDROCHLORIDE | TEVA | Tablet, extended release; oral | Valid |

Showing 5 of 190 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All dosage forms are oral (tablet, film-coated tablet, and extended-release versions).

## Safety Considerations

- **Disease-level contraindication signals (from the knowledge graph, not label text):**
  - Liver failure and liver disease
  - Kidney disease
  - Congestive heart failure
  - Pancreatitis
  - Gallbladder disease
  - Pyoureter
  - Adrenocortical insufficiency
  - Thymus gland disease
  - Pituitary hormone deficiency conditions (hypopituitarism, Sheehan syndrome, growth hormone deficiencies, and related forms)
  - Hypogonadotropic hypogonadism conditions (including Kallmann syndrome)
- **Drug Interactions:** 100 interactions were found in total. Examples of those listed:
  - **Major:** Acetazolamide, Ethanol
  - **Moderate:** Dolutegravir, Abemaciclib, Phenylephrine, Ranitidine, Formoterol, Pseudoephedrine, Ketorolac, Nifedipine, Epinephrine, Ibuprofen, Ethinylestradiol, Hydrocortisone, Salbutamol, Hydrochlorothiazide, Acetohexamide
  - **Minor:** Acarbose, topical hydrocortisone, topical alclometasone

Please refer to the package insert for official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials or literature, and no plausible mechanistic link between metformin and stiff person syndrome has been established.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data for metformin
- A targeted literature and trial search for stiff person syndrome and metformin, including the neuroimmunological rationale
- Confirmation of current US marketing status
- Route and formulation compatibility assessment for the new indication

<!-- review:begin us-lic-20261106-metformin-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmation of current US marketing status, since the data lists 14 valid authorizations" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-metformin-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 14 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "since the data lists 14 valid authorizations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for metformin in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Metformin Hydrochloride Er (metformin hydrochloride) prescribing information, Leading Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3dca884d-ec44-496f-9eeb-31fd8fa3f574) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

