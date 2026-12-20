---
layout: default
title: Hydroxyzine Pamoate
parent: Model Prediction Only (L5)
nav_order: 883
evidence_level: L5
indication_count: 1
drugbank_id: DB00557
monitor_inn: "Hydroxyzine"
predicted_indications: ["rosacea conjunctivitis"]
last_modified_at: 2026-12-20
description: "Hydroxyzine Pamoate: predicted new indication Rosacea conjunctivitis (evidence level L5). In the US: 37 FDA applications (7 active)"
---

# Hydroxyzine Pamoate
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

## Hydroxyzine Pamoate: Rosacea conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Hydroxyzine pamoate is an oral first-generation H1-receptor antihistamine marketed in the United States as capsules.
The TxGNN model predicts it may be effective for **rosacea conjunctivitis**, but **no clinical trials and no publications** were found to support this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 37) |
| Authorization Number | 37 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for hydroxyzine pamoate: "Hydroxyzine is not a cortical depressant, but its action may be due to a suppression of activity in certain key regions of the subcortical area of the central nervous system. Primary skeletal muscle relaxation has been demonstrated experimentally." ([DailyMed: hydroxyzine hydrochloride prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a87f476-1a2a-4199-8c0f-8d536b4932ce), label version 2026-12-01; accessed 2026-12-20.) Based on general pharmacology, hydroxyzine is a first-generation H1-receptor antagonist with anticholinergic and sedative properties. A plausible rationale is relief of itch and allergic-type inflammation on the ocular surface, which may overlap with some symptoms of ocular rosacea.

The fit is uncertain, however. Ocular rosacea is driven mainly by meibomian gland dysfunction, tear film instability, Demodex colonization and inflammatory pathways, and antihistamine activity does not clearly address these. The anticholinergic effect could also worsen dry eye, a major feature of ocular rosacea, so the mechanism may even be counterproductive.

The high TxGNN score (0.9970) is a computational prediction only. No clinical or literature evidence in the data compiled for this report supports it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Of the 37 US licences recorded for hydroxyzine pamoate, 7 are valid single-ingredient generic capsule licences and 30 are cancelled. The data compiled for this report carry no indication text for these licences.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040156 | HYDROXYZINE PAMOATE | IMPAX LABS INC | Capsule; oral | Valid |
| ANDA086183 | HYDROXYZINE PAMOATE | SANDOZ | Capsule; oral | Valid |
| ANDA087479 | HYDROXYZINE PAMOATE | SANDOZ | Capsule; oral | Valid |
| ANDA088487 | HYDROXYZINE PAMOATE | BARR LABS | Capsule; oral | Valid |
| ANDA088488 | HYDROXYZINE PAMOATE | BARR LABS | Capsule; oral | Valid |

Showing 5 of 37 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications (evidence level L5), the mechanism is undocumented, and the drug's anticholinergic effect could aggravate dry eye, a key feature of ocular rosacea. The high model score alone is not enough to justify moving forward.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the FDA label
- Mechanism of action data (for example from DrugBank) to test the mechanistic link
- Preclinical or clinical studies that directly examine hydroxyzine in ocular rosacea or rosacea conjunctivitis
- An assessment of dry-eye risk from anticholinergic activity in this population
- Confirmation of route compatibility, since ocular use would need a different formulation from the current oral capsules

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: hydroxyzine hydrochloride prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a87f476-1a2a-4199-8c0f-8d536b4932ce) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

