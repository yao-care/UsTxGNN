---
layout: default
title: Sulconazole Nitrate
parent: Model Prediction Only (L5)
nav_order: 1240
evidence_level: L5
indication_count: 7
drugbank_id: DB06820
monitor_inn: "Sulconazole"
predicted_indications: ["post-bacterial disorder", "postinfectious vasculitis", "infective urethral stricture", "post-infectious syndrome", "Chagas cardiomyopathy", "infection-related hemolytic uremic syndrome", "drug-induced osteoporosis"]
last_modified_at: 2026-12-19
description: "Sulconazole Nitrate: predicted new indication Post-bacterial disorder (evidence level L5). In the US: 2 FDA applications (1 active)"
---

# Sulconazole Nitrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Sulconazole Nitrate: Post-bacterial disorder
{: .text-alpha }

## One-Sentence Summary

Sulconazole nitrate is a topical imidazole antifungal, marketed in the United States as a cream and a solution.
The TxGNN model predicts it may be relevant to **post-bacterial disorder**, with a score of 0.9946.
No clinical trials or publications currently support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Post-bacterial disorder |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 2) |
| Number of FDA Applications | 2 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for sulconazole nitrate: "Sulconazole nitrate is an imidazole derivative that inhibits the growth of the common pathogenic dermatophytes including Trichophyton rubrum, Trichophyton mentagrophytes, Epidermophyton floccosum, and Microsporum canis. It also inhibits the organism responsible for tinea versicolor, Malassezia furfur, and certain gram-positive bacteria." ([DailyMed: Exelderm (sulconazole nitrate) prescribing information, Journey Medical Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b73e83e-8d3c-4d96-b4f6-9f854430add8), label version 2026-06-08; accessed 2026-12-19.) Sulconazole is generally understood to be an azole antifungal that inhibits fungal ergosterol synthesis through lanosterol 14-alpha-demethylase.

No mechanistic link between this action and post-bacterial disorder has been established. Post-bacterial disorders are generally immune-mediated or sequelae conditions with no clear antifungal target. Sulconazole is applied to the skin and has minimal systemic exposure, which further weakens any plausible route to benefit. The prediction rests solely on the high TxGNN score of 0.9946, and the route-compatibility and similarity-to-original analyses have not yet been completed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA018737 | EXELDERM | JOURNEY | Cream; topical | Valid |
| NDA018738 | EXELDERM | JOURNEY | Solution; topical | Discontinued in Drugs@FDA |

<!-- licenses:end -->

Of the two licences, one is valid (cream) and one is cancelled (solution).

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or literature, no plausible mechanistic link, and the topical formulation is poorly suited to a systemic or post-infectious condition. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to assess any link to post-bacterial disorder
- FDA package insert warnings and contraindications, which are currently missing and block safety screening
- Any preclinical or clinical study that directly addresses post-bacterial disorder
- A route-compatibility assessment showing that a topical formulation could reach the relevant site of disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Currently, detailed mechanism of action data is not available in the compiled record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Exelderm (sulconazole nitrate) prescribing information, Journey Medical Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b73e83e-8d3c-4d96-b4f6-9f854430add8) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

