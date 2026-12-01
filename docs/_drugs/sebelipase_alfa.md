---
layout: default
title: Sebelipase Alfa
parent: Model Prediction Only (L5)
nav_order: 1146
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "SEBELIPASE ALFA"
predicted_indications: ["Scheie syndrome", "Hurler syndrome", "growth hormone insensitivity syndrome with immune dysregulation 2, autosomal dominant", "Gaucher disease", "lysosomal storage disease with skeletal involvement", "autosomal ichthyosis syndrome with fatal disease course", "Tay-Sachs disease", "benign neoplasm of adrenal gland"]
description: "Sebelipase Alfa: predicted new indication Scheie syndrome (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Sebelipase Alfa
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Sebelipase Alfa: Scheie syndrome
{: .text-alpha }

## One-Sentence Summary

Sebelipase alfa is a recombinant lysosomal acid lipase enzyme replacement therapy. The TxGNN model predicts it may be relevant to **Scheie syndrome**, but **no clinical trials and no publications** support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Scheie syndrome |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sebelipase alfa as: Cholesterol ester hydrolytic enzyme; Triglyceride hydrolytic enzyme ([ChEMBL CHEMBL3039537 (sebelipase alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3039537), CC BY-SA 3.0; accessed 2026-11-19.) Sebelipase alfa is a recombinant form of lysosomal acid lipase, an enzyme that breaks down cholesteryl esters and triglycerides inside lysosomes.

Scheie syndrome, the attenuated form of mucopolysaccharidosis type I, is caused by a deficiency of alpha-L-iduronidase. Sebelipase alfa does not supply this enzyme. Both conditions are lysosomal storage disorders, and the high score most likely reflects that shared disease-class proximity in the model rather than a true biological rationale. On the available information, a therapeutic link has not been established.

## Clinical Trial Evidence

Currently no related clinical trials registered for Scheie syndrome.

## Literature Evidence

Currently no related literature available for Scheie syndrome.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA125561 | KANUMA | ALEXION PHARM | Injectable; injection | Valid |

<!-- licenses:end -->

KANUMA is a single-ingredient injectable (manufacturer: Alexion Pharmaceuticals, Inc.); the current number and status of FDA applications and NDC listings for this drug are shown in the Quick Overview and in the table above.

<!-- review:begin us-lic-20261201s-sebelipase_alfa-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The one listed licence is valid, and the product is marketed as a single-ingredient injectable (manufacturer: Alexion Pharmaceuticals, Inc.)." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-sebelipase_alfa-1 -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications, and the biology does not fit: sebelipase alfa does not replace alpha-L-iduronidase, the enzyme missing in Scheie syndrome. The high score alone is not enough to justify moving forward.

**To proceed, the following is needed:**
- Preclinical evidence that lysosomal acid lipase replacement affects the pathology of Scheie syndrome
- Mechanism of action data for sebelipase alfa
- Package insert warnings and contraindications for safety screening
- Any clinical or literature evidence directly addressing Scheie syndrome

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3039537 (sebelipase alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3039537) |
| 2026-12-01 | “one licence valid, marketed” → injectable and holder kept; pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

