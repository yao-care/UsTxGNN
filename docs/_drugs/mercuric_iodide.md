---
layout: default
title: Mercuric Iodide
parent: Model Prediction Only (L5)
nav_order: 902
evidence_level: L5
indication_count: 10
monitor_inn: "MERCURIC IODIDE"
predicted_indications: ["ventricular tachycardia", "obsolete bundle branch block", "multifocal atrial tachycardia (disease)", "His bundle tachycardia", "periodic paralysis with transient compartment-like syndrome", "arrhythmogenic right ventricular cardiomyopathy", "idiopathic neonatal atrial flutter", "incessant infant ventricular tachycardia", "catecholaminergic polymorphic ventricular tachycardia", "atrial fibrillation (disease)"]
last_modified_at: 2026-11-24
description: "Mercuric Iodide: predicted new indication Ventricular tachycardia (evidence level L5). Approved use: No approved indication text available"
---

# Mercuric Iodide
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

## Mercuric Iodide: From an Unspecified Original Indication to Ventricular Tachycardia
{: .text-alpha }

## One-Sentence Summary

Mercuric iodide is an inorganic mercury salt. Its U.S. records in the data compiled for this report include homeopathic pellet products, and no approved indication is documented.
The TxGNN model predicts it may be effective for **ventricular tachycardia**, but there are **0 clinical trials** and **0 publications** supporting this prediction.
It is a purely computational result, and mercury compounds are known to be cardiotoxic.

<!-- review:begin us-lic-20261201s-mercuric_iodide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only U.S. record is a cancelled homeopathic pellet product, and no approved indication is documented." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-mercuric_iodide-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | No approved indication text available |
| Predicted New Indication | Ventricular tachycardia |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 24) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Mercuric iodide is a toxic inorganic mercury salt with no known antiarrhythmic activity, and no approved indication is recorded for it, so its relationship to the predicted indication cannot be established.

The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Mercury compounds are generally associated with causing arrhythmia and cardiac toxicity rather than treating it. On the data compiled for this report, the prediction is not mechanistically supported.

Other top-ranked predictions are also cardiac rhythm or conduction disorders, and none has clinical or literature support:

| Rank | Predicted Disease | TxGNN Score | Evidence Level |
|-----|------|------|------|
| 2 | Bundle branch block (obsolete term) | 0.9999 | L5 |
| 3 | Multifocal atrial tachycardia | 0.9998 | L5 |
| 4 | His bundle tachycardia | 0.9998 | L5 |
| 5 | Periodic paralysis with transient compartment-like syndrome | 0.9998 | L5 |
| 6 | Arrhythmogenic right ventricular cardiomyopathy | 0.9998 | L5 |
| 7 | Idiopathic neonatal atrial flutter | 0.9997 | L5 |
| 8 | Incessant infant ventricular tachycardia | 0.9997 | L5 |
| 9 | Catecholaminergic polymorphic ventricular tachycardia | 0.9997 | L5 |
| 10 | Atrial fibrillation | 0.9996 | L5 |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0220-3401 | MERCURIUS IODATUS RUBER | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 0220-3403 | Mercurius iodatus ruber | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-2438 | Mercurius Iodatus Ruber | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-2439 | Mercurius Iodatus Ruber | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-2440 | Mercurius Iodatus Ruber | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: No interaction records were found.
- **Toxicity context**: Mercury compounds are recognized cardiac and neurotoxicants. Use in neonates and infants (as in ranks 7 and 8) is not defensible without evidence.

Please refer to the package insert for other safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is computational only (L5), with no clinical trials or publications. There is no documented mechanism, and mercury's known cardiotoxicity argues against use in arrhythmia. The risk-benefit profile is unfavorable.

<!-- review:begin us-lic-20261201s-mercuric_iodide-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There is no documented mechanism, the only U.S. license is cancelled, and mercury's known cardiotoxicity argues against use in arrhythmia." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-mercuric_iodide-2 -->

**To proceed, the following is needed:**
- Mechanism of action data (for example, from DrugBank)
- FDA package insert warnings and contraindications for a formal safety screen
- Preclinical evidence that the compound has any antiarrhythmic effect at non-toxic exposure
- Route and formulation compatibility assessment, which is currently pending
- Independent literature review confirming a plausible biological link before any further investment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “only record, cancelled” → records include homeopathic pellets | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “only license cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

