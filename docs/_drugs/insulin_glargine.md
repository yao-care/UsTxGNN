---
layout: default
title: Insulin Glargine
parent: Model Prediction Only (L5)
nav_order: 799
evidence_level: L5
indication_count: 10
monitor_inn: "Insulin glargine"
predicted_indications: ["autoimmune oophoritis", "thiamine-responsive dysfunction syndrome", "focal stiff limb syndrome", "classic stiff person syndrome", "opsismodysplasia", "pancreatic agenesis", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy"]
last_modified_at: 2026-11-24
description: "Insulin Glargine: predicted new indication Autoimmune oophoritis (evidence level L5). In the US: 8 FDA applications (8 active), plus 1 OTC monograph/unapproved NDC listing"
---

# Insulin Glargine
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

## Insulin Glargine: Autoimmune oophoritis
{: .text-alpha }

## One-Sentence Summary

Insulin glargine is a long-acting insulin analog, originally used to treat type 1 and type 2 diabetes mellitus and diabetic ketoacidosis.
The TxGNN model predicts it may be effective for **autoimmune oophoritis**, but there are currently **0 clinical trials** and **0 publications** supporting this direction.
The prediction is a computational inference only, and it most likely reflects shared autoimmune biology, not a therapeutic effect.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Autoimmune oophoritis |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 8; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 8 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for insulin glargine: "The primary activity of insulin, including insulin glargine products, is regulation of glucose metabolism. Insulin and its analogs lower blood glucose by stimulating peripheral glucose uptake, especially by skeletal muscle and fat, and by inhibiting hepatic glucose production." ([DailyMed: Langlara (insulin glargine-aldy) prescribing information, Lanexa Biologics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5328761e-59d3-ca7a-e063-6394a90ae810), label version 2026-10-15; accessed 2026-11-19.) Based on known information, insulin glargine is a long-acting insulin analog that acts on the insulin receptor to regulate glucose metabolism. Its efficacy in diabetes is well established.

No direct mechanistic link to autoimmune oophoritis has been established. Autoimmune oophoritis is an immune-mediated ovarian disorder that is sometimes part of autoimmune polyendocrine syndromes, which also include type 1 diabetes. The connection is shared autoimmunity, not a therapeutic effect of insulin on ovarian pathology. The high TxGNN score (0.9988) is most likely driven by network proximity to autoimmune diabetes and not by a causal therapeutic rationale.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for autoimmune oophoritis.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA021081 | LANTUS SOLOSTAR | SANOFI AVENTIS US | Injectable; injection | Valid |
| BLA205692 | BASAGLAR | ELI LILLY AND CO | Solution; subcutaneous | Valid |
| BLA206538 | TOUJEO SOLOSTAR | SANOFI US SERVICES | Solution; subcutaneous | Valid |
| BLA210605 | SEMGLEE | MYLAN PHARMS INC | Injectable; injection | Valid |
| BLA761201 | SEMGLEE | MYLAN PHARMS INC | Injectable; injection | Valid |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in the data compiled for this report. Most of the ones listed are Moderate and a few are Minor; none are rated higher. Main examples:
  - Antidiabetic agents (additive glucose-lowering effects): metformin, pioglitazone, alogliptin, albiglutide
  - Sympathomimetics and bronchodilators: epinephrine, phenylephrine, pseudoephedrine, salbutamol, formoterol
  - Corticosteroids: hydrocortisone (Moderate), topical hydrocortisone and topical alclometasone (Minor)
  - Hormonal agents: estradiol, ethinylestradiol
  - Others: acebutolol, hydrochlorothiazide, acetazolamide, doxycycline, ethanol, alpelisib

For other safety information, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no clinical trials or publications for autoimmune oophoritis, and the likely driver is the shared autoimmune link with type 1 diabetes. In addition, the package insert safety data have not been retrieved.

<!-- review:begin us-lic-20261106-insulin_glargine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US with six valid licenses, and the package insert safety data have not been retrieved." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-insulin_glargine-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are blocking for safety screening
- Detailed mechanism of action data (MOA)
- Preclinical or clinical evidence that insulin glargine affects ovarian autoimmune pathology
- Confirmation of the current US regulatory status

<!-- review:begin us-lic-20261106-insulin_glargine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the current US regulatory status, since the drug is marketed with six valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-insulin_glargine-2 -->

## Other Predicted Indications (Reference)

The other top predictions are also computational only and are on Hold. None has clinical trial support.

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|------|
| 2 | Thiamine-responsive dysfunction syndrome | 0.9961 | L5 | Insulin treats only the diabetic component, already covered by the standard indication |
| 3 | Focal stiff limb syndrome | 0.9960 | L5 | Shared anti-GAD autoimmunity with type 1 diabetes, not a therapeutic mechanism |
| 4 | Classic stiff person syndrome | 0.9960 | L5 | Insulin would address only coexisting diabetes |
| 5 | Opsismodysplasia | 0.9959 | L5 | Plausible link through INPPL1 (SHIP2) in insulin signaling, hypothesis only |
| 6 | Pancreatic agenesis | 0.9943 | L5 | Insulin replacement is standard care, so this is not true repurposing; the 4 publications found are indirect |
| 7 | Drug-induced localized lipodystrophy | 0.9942 | L5 | Insulin injection can cause this condition, so the prediction is likely a false positive |
| 8 | Centrifugal lipodystrophy | 0.9939 | L5 | Speculative, no evidence |
| 9 | Pressure-induced localized lipoatrophy | 0.9938 | L5 | Insulin can itself cause lipoatrophy |
| 10 | Idiopathic localized lipodystrophy | 0.9934 | L5 | No mechanism or evidence |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with six valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with six valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Langlara (insulin glargine-aldy) prescribing information, Lanexa Biologics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5328761e-59d3-ca7a-e063-6394a90ae810) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

