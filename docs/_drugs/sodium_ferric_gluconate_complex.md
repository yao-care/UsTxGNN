---
layout: default
title: Sodium Ferric Gluconate Complex
parent: Model Prediction Only (L5)
nav_order: 1169
evidence_level: L5
indication_count: 6
monitor_inn: "SODIUM FERRIC GLUCONATE COMPLEX"
predicted_indications: ["severe nonproliferative diabetic retinopathy", "diabetic retinopathy", "anaphylaxis", "bronchitis", "food-dependent exercise-induced anaphylaxis", "diabetic cataract"]
last_modified_at: 2026-11-20
description: "Sodium Ferric Gluconate Complex: predicted new indication Severe nonproliferative diabetic retinopathy (evidence level L5). Approved use: Iron deficiency anemia in chronic kidney disease"
---

# Sodium Ferric Gluconate Complex
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Sodium Ferric Gluconate Complex: From Iron Deficiency Anemia to Severe Nonproliferative Diabetic Retinopathy
{: .text-alpha }

## One-Sentence Summary

Sodium ferric gluconate complex is an intravenous iron replacement agent (Ferrlecit), used to treat iron deficiency, particularly in patients with chronic kidney disease.
The TxGNN model predicts it may be effective for **severe nonproliferative diabetic retinopathy**, but **no clinical trials and no publications** currently support this prediction.
It is a computational prediction only, and a plausible biological rationale is lacking.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Iron deficiency anemia in chronic kidney disease (inferred from the drug class and the linked trials; the US licence records contain no indication text) |
| Predicted New Indication | Severe nonproliferative diabetic retinopathy |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Number of FDA Applications | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for sodium ferric gluconate complex: "Ferrlecit is used to replete the body content of iron. Iron is critical for normal hemoglobin synthesis to maintain oxygen transport. Additionally, iron is necessary for metabolism and various enzymatic processes." ([DailyMed: Ferrlecit (sodium ferric gluconate complex) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b25b34ab-9cf1-4a2b-bdf2-5eaf66625999), label version 2025-10-07; accessed 2026-11-19.) Sodium ferric gluconate complex is an intravenous iron preparation that replenishes iron stores. Its role in iron deficiency anemia is established. Mechanistically, however, there is no known pathway linking it to diabetic retinopathy.

The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Iron is a pro-oxidant, and iron-catalyzed oxidative stress could plausibly worsen retinal vascular damage rather than improve it. A likely confounder is that many diabetic patients with chronic kidney disease receive IV iron to correct anemia, which could create a statistical link the model learned without any retinal effect.

Other predictions from the TxGNN model (deep learning) for this drug (diabetic retinopathy, diabetic cataract) share the same diabetic-complication area, which further suggests the scores may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for severe nonproliferative diabetic retinopathy.

Two trials were linked to the lower-ranked bronchitis prediction, but they concern iron deficiency in chronic kidney disease, not retinopathy, and are not evidence for this indication.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078215 | SODIUM FERRIC GLUCONATE COMPLEX IN SUCROSE | HIKMA | Injectable; injection | Valid |
| NDA020955 | FERRLECIT | SANOFI AVENTIS US | Injectable; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions** (5 found; severity from the DDInter database):
  - **Major**: Dimercaprol
  - **Moderate**: Iron, ferrous fumarate, ferrous gluconate, chloramphenicol

Published reports in the data compiled for this report also describe anaphylactoid and anaphylactic reactions to the drug, including in pregnancy. The risk appears lower than with iron dextran, but hypersensitivity remains a recognised concern.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score, with no trials, no literature, no known mechanism, and a plausible biological argument against benefit.

<!-- review:begin us-lic-20261201s-sodium_ferric_gluconate_complex-1 -->

> **Review correction (2026-12-01)**: Originally stated: "and a plausible biological argument against benefit. The drug is marketed in the US, with 2 valid licenses of 2." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-sodium_ferric_gluconate_complex-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Preclinical evidence on whether iron or iron complexes affect retinal vascular pathology
- Assessment of whether the association is confounded by diabetic CKD anemia
- Route and formulation feasibility for an ocular indication (only the injectable form exists, and it is intravenous)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ferrlecit (sodium ferric gluconate complex) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b25b34ab-9cf1-4a2b-bdf2-5eaf66625999) |
| 2026-12-01 | “marketed, 2 of 2 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

