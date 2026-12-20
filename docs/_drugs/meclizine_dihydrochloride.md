---
layout: default
title: Meclizine Dihydrochloride
parent: Model Prediction Only (L5)
nav_order: 1013
evidence_level: L5
indication_count: 6
drugbank_id: DB00737
monitor_inn: "Meclizine"
predicted_indications: ["allergic urticaria", "common cold", "nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "cold urticaria"]
last_modified_at: 2026-12-20
description: "Meclizine Dihydrochloride: predicted new indication Allergic urticaria (evidence level L5). In the US: no FDA-approved application; 1 OTC monograph/unapproved NDC listing"
---

# Meclizine Dihydrochloride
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

## Meclizine Dihydrochloride: Allergic urticaria
{: .text-alpha }

## One-Sentence Summary

Meclizine dihydrochloride is a first-generation H1 antihistamine with anticholinergic activity. The TxGNN model predicts it may be effective for **allergic urticaria**, but **no clinical trials or publications** were found in the data compiled for this report, so the prediction rests on the model score and drug-class reasoning alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Allergic urticaria |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for meclizine dihydrochloride: "The precise mechanism by which meclizine exerts its therapeutic effect is unknown but is presumed to involve antagonism of the histamine H1 receptor." ([DailyMed: meclizine hydrochloride prescribing information, QPharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=18fe5e13-5583-45ee-ab6e-32e9af426bd8), label version 2026-11-11; accessed 2026-12-20.) Based on its drug class, meclizine is a first-generation H1 antihistamine with anticholinergic properties.

Allergic urticaria is driven by histamine released from mast cells, so blocking H1 receptors could plausibly reduce itching and wheals. This link is inferred from the drug class, not shown for meclizine itself. Other H1 antihistamines, particularly second-generation agents, already have established roles in urticaria. That limits the added value of repurposing meclizine, and its sedating and anticholinergic effects would need to be weighed against any benefit.

The other predictions in the data are listed below for context. All are L5 with no supporting studies.

| Predicted Disease | TxGNN Score |
|------|------|
| Common cold | 0.9949 |
| Nasal cavity disease | 0.9948 |
| Pharyngitis | 0.9945 |
| Acute laryngopharyngitis | 0.9937 |
| Cold urticaria | 0.9922 |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 63029-912 | DRAMAMINE | Medtech Products Inc. | Powder | NDC listing, no FDA application (OTC monograph drug) |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high (0.9967), but there is no clinical trial or published evidence for allergic urticaria, and the mechanism data are missing. Established alternatives already exist for this condition, so the case for repurposing is weak at this stage.

**To proceed, the following is needed:**
- Mechanism of action data for meclizine
- FDA package insert warnings and contraindications, to allow safety screening
- A literature and trial search specifically on meclizine or comparable first-generation antihistamines in urticaria
- A comparison of benefit against second-generation antihistamines, given the sedation and anticholinergic burden of meclizine
- Confirmation of route and formulation compatibility with the intended use

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for meclizine are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: meclizine hydrochloride prescribing information, QPharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=18fe5e13-5583-45ee-ab6e-32e9af426bd8) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

