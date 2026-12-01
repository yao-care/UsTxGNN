---
layout: default
title: Methocarbamol
parent: Model Prediction Only (L5)
nav_order: 909
evidence_level: L5
indication_count: 10
monitor_inn: "METHOCARBAMOL"
predicted_indications: ["cauda equina syndrome", "irritable bowel syndrome", "panuveitis (disease)", "anaphylaxis", "iris disease", "uveitis", "ventricular tachycardia", "food-dependent exercise-induced anaphylaxis", "conjunctivitis", "obsolete bundle branch block"]
last_modified_at: 2026-11-24
description: "Methocarbamol: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not listed in the data compiled for this report (methocarbamol is gen…"
---

# Methocarbamol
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

## Methocarbamol: From Muscle Spasm Relief to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Methocarbamol is a centrally acting skeletal muscle relaxant. The TxGNN model predicts it may be effective for **cauda equina syndrome**, but **0 clinical trials** and **0 publications** currently support this direction. This is a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the data compiled for this report (methocarbamol is generally known as a muscle relaxant for musculoskeletal conditions) |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 21 of 81) |
| Number of FDA Applications | 81 (active: 21) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for methocarbamol: "The mechanism of action of methocarbamol in humans has not been established, but may be due to general CNS depression. It has no direct action on the contractile mechanism of striated muscle, the motor end plate or the nerve fiber." ([DailyMed: Methocarbamol Tablets, Usp, 500 Mg (methocarbamol) prescribing information, Marlex Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2e38ac9-1cf3-14ca-e053-2a95a90a8522), label version 2026-11-06; accessed 2026-11-19.) Based on general knowledge, methocarbamol is a centrally acting skeletal muscle relaxant. A plausible link to cauda equina syndrome is symptomatic relief of muscle spasm or pain associated with nerve root compression.

This link is weak. Cauda equina syndrome is a surgical emergency caused by compression of the nerve roots. Methocarbamol would not treat that underlying compression, so at best it could serve as an adjunct for symptoms. No trials or literature in the data compiled for this report support the prediction.

The other top predictions (irritable bowel syndrome, panuveitis, anaphylaxis, iris disease, uveitis, ventricular tachycardia, food-dependent exercise-induced anaphylaxis, conjunctivitis, and an obsolete bundle branch block entry) also have scores between 0.9993 and 0.9998 and no clinical support. They show no clear mechanistic connection to a muscle relaxant. The high scores therefore should not be read as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for cauda equina syndrome.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040489 | METHOCARBAMOL | OXFORD PHARMS | Tablet; oral | Valid |
| ANDA086988 | METHOCARBAMOL | PRINSTON INC | Tablet; oral | Valid |
| ANDA086989 | Methocarbamol | Aphena Pharma Solutions - Tennessee, LLC | Tablet; oral | Valid |
| ANDA090200 | METHOCARBAMOL | HETERO LABS LTD III | Tablet; oral | Valid |
| ANDA200958 | METHOCARBAMOL | BOSTAL | Tablet; oral | Valid |

Showing 5 of 81 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Only the first five are shown above. Available forms include oral tablets (plain, coated and film coated) and an injectable solution.

<!-- review:begin us-lic-20261106-methocarbamol-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Eight licenses are recorded in total, and all are cancelled. Only the first five are shown above." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-methocarbamol-1 -->

## Safety Considerations

- **Disease-level contraindication signals (TxGNN model output, not label text):** The TxGNN model (deep learning) links methocarbamol to contraindications in epilepsy, kidney disease, liver disease, gallbladder disease, thrombocytopenia, peptic ulcer disease, gout, substance abuse/dependence, hemophilia, anemia, von Willebrand disease, Reye syndrome, Alzheimer disease, and cerebellar degeneration, among others. These may reflect similarities the model learned between related diseases, not biological evidence, and need confirmation against the official label.
- **Drug Interactions:** 100 interactions were found in total. The main **Major** interactions are with **morphine** (including liposomal morphine). **Moderate** interactions include dronabinol, nabilone, metoclopramide, opium, and sibutramine. These are consistent with additive central nervous system depression.

Please refer to the package insert for key warnings and label contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no clinical trials or supporting literature, and the mechanistic link is weak because cauda equina syndrome requires urgent surgical decompression. The label safety information could not be obtained.

<!-- review:begin us-lic-20261106-methocarbamol-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 8 valid licenses, and the label safety information could not be obtained." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-methocarbamol-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Preclinical or clinical evidence in nerve-root compression or cauda equina–related symptoms
- A clear definition of the intended role (symptomatic adjunct versus disease-modifying) and a review of the knowledge-graph contraindication signals, especially for patients with renal or liver disease and those taking opioids

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Eight licenses are recorded in total, and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 8 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Methocarbamol Tablets, Usp, 500 Mg (methocarbamol) prescribing information, Marlex Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2e38ac9-1cf3-14ca-e053-2a95a90a8522) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

