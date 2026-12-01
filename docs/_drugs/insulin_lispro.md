---
layout: default
title: Insulin Lispro
parent: Model Prediction Only (L5)
nav_order: 802
evidence_level: L5
indication_count: 9
monitor_inn: "Insulin lispro"
predicted_indications: ["autoimmune oophoritis", "thiamine-responsive dysfunction syndrome", "classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "drug-induced localized lipodystrophy", "pancreatic agenesis", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy"]
last_modified_at: 2026-11-24
description: "Insulin Lispro: predicted new indication Autoimmune oophoritis (evidence level L5). In the US: 6 FDA applications (6 active)"
---

# Insulin Lispro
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

## Insulin Lispro: Autoimmune oophoritis
{: .text-alpha }

## One-Sentence Summary

Insulin lispro is a rapid-acting insulin analog, originally used to control blood glucose in type 1 and type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **autoimmune oophoritis**, but **no clinical trials and no publications** currently support this prediction.
The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as shared autoimmune comorbidity with type 1 diabetes, rather than a true therapeutic mechanism or biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Autoimmune oophoritis |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 6) |
| Number of FDA Applications | 6 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for insulin lispro: "Regulation of glucose metabolism is the primary activity of insulins and insulin analogs, including insulin lispro products. Insulins lower blood glucose by stimulating peripheral glucose uptake by skeletal muscle and fat, and by inhibiting hepatic glucose production." ([DailyMed: Admelog (insulin lispro) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=12ec9e3f-e2ac-43a1-b334-8b6538cf2bb0), label version 2026-09-03; accessed 2026-11-19.) Based on general knowledge, insulin lispro is a rapid-acting insulin analog that acts on the insulin receptor to promote cellular glucose uptake. Its efficacy in diabetes mellitus is well established.

Autoimmune oophoritis is an immune-mediated ovarian disorder, often seen in autoimmune polyglandular syndromes that include type 1 diabetes. The high score (0.9978) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No direct mechanistic link is established: insulin would at most treat a coexisting diabetes, not the oophoritis itself. The prediction should therefore be read as an association signal, not as evidence of therapeutic benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for autoimmune oophoritis.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA020563 | HUMALOG KWIKPEN | LILLY | Injectable; injection | Valid |
| BLA205747 | HUMALOG KWIKPEN | ELI LILLY AND CO | Solution; subcutaneous | Valid |
| BLA209196 | ADMELOG | SANOFI-AVENTIS US | Solution; intravenous, subcutaneous | Valid |
| BLA761109 | LYUMJEV | ELI LILLY AND CO | Injectable; injection | Valid |
| BLA021017 | HUMALOG MIX 75/25 | LILLY | Injectable; injection | Valid |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Approved indication text was not available for these entries.

<!-- review:begin us-lic-20261106-insulin_lispro-1 -->

> **Review correction (2026-11-06)**: Originally stated: "One additional cancelled license (BLA761109, LYUMJEV, injection solution, A-S Medication Solutions) is also on record. Approved indication text was not available for these entries." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-insulin_lispro-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in total. Most of those reviewed are of moderate severity, and a few are minor. Examples include:
  - Beta-agonists and sympathomimetics (formoterol, salbutamol, epinephrine, phenylephrine, pseudoephedrine), which may alter glycaemic control
  - Corticosteroids (hydrocortisone)
  - Other antidiabetic agents (metformin, alogliptin, albiglutide)
  - Beta-blockers (acebutolol)
  - Hydrochlorothiazide, acetazolamide, estrogens/hormonal contraceptives (estradiol, ethinylestradiol, levonorgestrel), alpelisib, doxycycline and ethanol

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (evidence level L5), with no trials or literature for autoimmune oophoritis and no plausible direct mechanism. The high score likely reflects similarities the TxGNN model (deep learning) learned between related diseases, such as comorbidity with autoimmune diabetes.

<!-- review:begin us-lic-20261201s-insulin_lispro-1 -->

> **Review correction (2026-12-01)**: Originally stated: "such as comorbidity with autoimmune diabetes. The drug is marketed in the US, with 6 valid licenses on record." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-insulin_lispro-1 -->

**To proceed, the following is needed:**
- Mechanistic evidence showing insulin lispro could affect ovarian autoimmune pathology
- Clinical or observational data in autoimmune oophoritis
- Package insert warnings and contraindications, and mechanism of action data
- Confirmation of current US marketing status

**Other predictions reviewed (all Hold):** The remaining predictions are also unsupported or reflect existing diabetes care or adverse effects rather than new indications.
- Thiamine-responsive dysfunction syndrome (0.9937): insulin would only treat the diabetic component.
- Classic stiff person syndrome (0.9936) and focal stiff limb syndrome (0.9936): anti-GAD autoimmune comorbidity with type 1 diabetes.
- Opsismodysplasia (0.9934): only a hypothetical link through INPPL1/SHIP2 insulin signaling.
- Drug-induced localized lipodystrophy (0.9909): insulin injection is a known cause, not a treatment.
- Pancreatic agenesis (0.9909): insulin replacement is standard care but falls within the existing diabetes indication. The single review found (PMID 12150359, 2002) covers type 2 diabetes in general and is not specific to this condition.
- Centrifugal lipodystrophy (0.9904) and pressure-induced localized lipoatrophy (0.9903): no supporting evidence, and insulin injections are themselves associated with lipoatrophy.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "One additional cancelled license (BLA761109, LYUMJEV, injection solution, A-S Medication Solutions) is also on record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Admelog (insulin lispro) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=12ec9e3f-e2ac-43a1-b334-8b6538cf2bb0) |
| 2026-12-01 | “marketed, 6 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

