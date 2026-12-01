---
layout: default
title: Ferumoxytol
parent: Model Prediction Only (L5)
nav_order: 703
evidence_level: L5
indication_count: 5
monitor_inn: "FERUMOXYTOL"
predicted_indications: ["non-syndromic esophageal malformation", "vitamin B12- and folate-independent constitutional megaloblastic anemia", "severe nonproliferative diabetic retinopathy", "esophageal ulcer", "esophageal disease"]
last_modified_at: 2026-11-24
description: "Ferumoxytol: predicted new indication Non-syndromic esophageal malformation (evidence level L5). In the US: 3 FDA applications (3 active)"
---

# Ferumoxytol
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

## Ferumoxytol: Non-syndromic esophageal malformation
{: .text-alpha }

## One-Sentence Summary

Ferumoxytol is an injectable iron oxide nanoparticle product that has been marketed in the United States under several authorizations (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **non-syndromic esophageal malformation**, but **no clinical trials and no publications** in the data compiled for this report address this disease, so the prediction rests on the model alone.

<!-- review:begin us-lic-20261201m-ferumoxytol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Ferumoxytol is an injectable iron oxide nanoparticle product marketed in the United States under several authorizations." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-ferumoxytol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Non-syndromic esophageal malformation |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 3) |
| Number of FDA Applications | 3 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ferumoxytol: "Feraheme consists of a superparamagnetic iron oxide that is coated with a carbohydrate shell, which helps to isolate the bioactive iron from plasma components until the iron-carbohydrate complex enters the reticuloendothelial system macrophages of the liver, spleen and bone marrow. The iron is released from the iron-carbohydrate complex within vesicles in the macrophages." ([DailyMed: Feraheme (ferumoxytol) prescribing information, AMAG Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=32b0e320-a739-11dc-a704-0002a5d5c51b), label version 2026-05-31; accessed 2026-11-19.) It is an iron oxide nanoparticle formulation given by injection.

No plausible mechanistic link to this prediction was identified. Congenital esophageal malformations are structural defects of development, and they are managed by surgical correction. An intravenous iron product would not be expected to change the anatomy of the esophagus. The very high score therefore looks like a statistical artifact of the model, probably driven by shared esophageal anatomy with other predicted diseases, rather than a biologically grounded signal.

No supporting trials or publications were found, so there is nothing to offset this lack of a mechanistic rationale.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA206604 | FERUMOXYTOL | SANDOZ | Solution; intravenous | Valid |
| NDA022180 | FERAHEME | AZURITY | Solution; intravenous | Valid |
| NDA219868 | FERABRIGHT | AZURITY | Solution; intravenous | Valid |

<!-- licenses:end -->

The current number and status of FDA applications and NDC listings for this drug are shown in the Quick Overview and in the table above.

<!-- review:begin us-lic-20261201s-ferumoxytol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three authorizations are currently valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-ferumoxytol-1 -->

## Safety Considerations

- **Drug Interactions** (5 interactions recorded; 1 major, 4 moderate):
  - **Major:** Dimercaprol
  - **Moderate:** Iron, ferrous fumarate, ferrous gluconate, chloramphenicol

Please refer to the package insert for warnings and contraindications. Label-based safety text was not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical or literature support and no plausible mechanism. A structural congenital defect is not expected to respond to an iron product. The high score alone is not enough to justify further development.

**To proceed, the following is needed:**
- Any preclinical or clinical evidence that directly studies this malformation with ferumoxytol
- A credible mechanistic hypothesis for how an iron oxide nanoparticle could affect esophageal development or repair
- Mechanism of action data and full package insert warnings and contraindications, to support a later safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available for ferumoxytol in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Feraheme (ferumoxytol) prescribing information, AMAG Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=32b0e320-a739-11dc-a704-0002a5d5c51b) |
| 2026-12-01 | “all three valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Ferumoxytol is an injectable iron oxide nanoparticle product marketed …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

