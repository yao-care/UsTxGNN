---
layout: default
title: Nitrogen
parent: Model Prediction Only (L5)
nav_order: 972
evidence_level: L5
indication_count: 4
monitor_inn: "NITROGEN"
predicted_indications: ["16q24.1 microdeletion syndrome", "primary interstitial lung disease specific to childhood", "isolated pulmonary capillaritis", "congenital pulmonary lymphangiectasia"]
last_modified_at: 2026-11-12
description: "Nitrogen: predicted new indication 16q24.1 microdeletion syndrome (evidence level L5). In the US: 16 FDA applications (16 active), plus 9 OTC monograph/unapproved NDC listings"
---

# Nitrogen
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

## Nitrogen: 16q24.1 microdeletion syndrome
{: .text-alpha }

## One-Sentence Summary

Nitrogen is a medical gas that is associated with congenital alveolar capillary dysplasia and persistent fetal circulation syndrome.
The TxGNN model predicts it may be effective for **16q24.1 microdeletion syndrome**,
but there are currently **0 clinical trials** and **0 publications** supporting this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | 16q24.1 microdeletion syndrome |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 16 of 16; OTC monograph / unapproved listings: 9) |
| Number of FDA Applications | 16 (active: 16) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Nitrogen is an inert gas used in medical gas mixtures, for example to dilute oxygen or to adjust inspired oxygen levels. No disease-modifying pharmacology is established for it.

The predicted disease, 16q24.1 microdeletion syndrome, involves the FOXF1 gene and its regulatory region. It is the genetic cause of alveolar capillary dysplasia with misalignment of pulmonary veins (ACDMPV). The high score (0.9973) comes from the TxGNN model (deep learning) and most likely reflects similarities the model learned between related diseases, not a new mechanism or biological evidence.

Nitrogen could at most play a supportive role in respiratory management, such as modulating pulmonary vascular resistance through hypoxic gas mixtures. It does not correct the underlying genetic defect.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-nitrogen-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Nine US authorizations are valid and the drug is marketed, but none carries approved indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nitrogen-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA205738 | NITROGEN, NF | AIR LIQUIDE LARGE INDUSTRIES US LP | Gas; inhalation | Valid |
| NDA205766 | NITROGEN, NF | LINDE NORTH AMERICA INC | Gas; inhalation | Valid |
| NDA205805 | NITROGEN, NF | NORCO INC | Gas; inhalation | Valid |
| NDA205816 | NITROGEN, NF | LINDE GAS PUERTO RICO INC | Gas; inhalation | Valid |
| NDA205829 | NITROGEN, NF | AIR LIQUIDE AMERICA LP | Gas; inhalation | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindications** (from drug-disease contraindication edges, not label text): methemoglobinemia, sulfhemoglobinemia, heart failure.
- **Drug Interactions**: No interactions were found in the data compiled for this report.

Please refer to the package insert for further safety information.

## Other Predicted Indications

The model also ranked three further predictions. All have Evidence Level L5, no trials, no publications, and a Hold recommendation.

| Predicted Indication | TxGNN Score | Assessment |
|------|------|------|
| Primary interstitial lung disease specific to childhood | 0.9972 | No direct mechanistic link. Nitrogen is inert, and any role would be limited to gas-mixture supportive care. |
| Isolated pulmonary capillaritis | 0.9972 | This is an immune-mediated vasculopathy treated with immunosuppression. Nitrogen has no anti-inflammatory or immunomodulatory mechanism. |
| Congenital pulmonary lymphangiectasia | 0.9968 | This is a developmental lymphatic disorder. Overlap is limited to neonatal respiratory support, which does not treat the underlying abnormality. |

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on the TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications and no mechanism of action data. Nitrogen is an inert gas and cannot correct the FOXF1-related genetic defect.

<!-- review:begin us-lic-20261106-nitrogen-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed with 9 valid US authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nitrogen-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are required before any safety screening
- Mechanism of action data
- A literature and trial search on nitrogen or hypoxic gas mixtures in ACDMPV and related neonatal pulmonary conditions
- Clarification of whether the original indications come from labelled use
- A route and formulation compatibility assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Nine US authorizations are valid and the drug is marketed, but none carries approved indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 9 valid US authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

