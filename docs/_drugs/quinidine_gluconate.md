---
layout: default
title: Quinidine Gluconate
parent: Model Prediction Only (L5)
nav_order: 1286
evidence_level: L5
indication_count: 1
drugbank_id: DB00908
monitor_inn: "Quinidine"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-12-20
description: "Quinidine Gluconate: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). In the US: 16 FDA applications (2 active)"
---

# Quinidine Gluconate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Quinidine Gluconate: Nephrogenic syndrome of inappropriate antidiuresis
{: .text-alpha }

## One-Sentence Summary

Quinidine gluconate is a class Ia antiarrhythmic agent that is marketed in the United States.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis**,
but **no clinical trials and no publications** currently support this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9927 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 16) |
| Authorization Number | 16 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for quinidine gluconate: "In patients with malaria, quinidine acts primarily as an intra-erythrocytic schizonticide, with little effect upon sporozites or upon pre-erythrocytic parasites. Quinidine is gametocidal to Plasmodium vivax and P. malariae, but not to P. falciparum." ([DailyMed: quinidine gluconate prescribing information, Golden State Medical Supply](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ad2ad985-cca2-25b5-e053-2995a90a402f), label version 2024-08-27; accessed 2026-12-20.) Based on general pharmacology, quinidine is a class Ia antiarrhythmic that blocks sodium and potassium channels and has anticholinergic and alpha-blocking activity.

Nephrogenic syndrome of inappropriate antidiuresis (NSIAD) is caused by gain-of-function variants in the vasopressin V2 receptor gene (AVPR2, e.g. R137C/R137L) or, in some patients, activating variants in GNAS. These lead to constant water retention and low blood sodium even though vasopressin levels are suppressed.

Quinidine has no established action on the V2 receptor or its cAMP signalling. A possible link, such as an effect on downstream aquaporin-2 trafficking or ion transport, is speculative and not supported by any data compiled for this report. The high TxGNN score (0.9927) is the only support for this prediction.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The 16 US licences are all single-ingredient products; 2 are currently valid and 14 are cancelled. Up to 5 are listed below, with the valid ones first. No approved indication text is recorded for these licences.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA089338 | QUINIDINE GLUCONATE | SUN PHARM INDUSTRIES | Tablet, extended release; oral | Valid |
| ANDA212589 | QUINIDINE GLUCONATE | ADAPTIS | Tablet, extended release; oral | Valid |
| ANDA085978 | QUINACT | BAYER HLTHCARE | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA086099 | QUINACT | BAYER HLTHCARE | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA087448 | QUINATIME | WATSON LABS | Tablet, extended release; oral | Discontinued in Drugs@FDA |

Showing 5 of 16 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications and no plausible mechanistic link to the cause of NSIAD (a gain-of-function V2 receptor or GNAS defect). Evidence is at the model-prediction level only (L5).

**To proceed, the following is needed:**
- Mechanism of action data for quinidine gluconate
- Preclinical data testing whether quinidine affects V2 receptor, cAMP or aquaporin-2 signalling in NSIAD models
- Package insert warnings and contraindications, to allow safety screening
- Any case reports or studies in NSIAD patients

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not currently available for quinidine gluconate" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: quinidine gluconate prescribing information, Golden State Medical Supply](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ad2ad985-cca2-25b5-e053-2995a90a402f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

