---
layout: default
title: Deuruxolitinib
parent: Model Prediction Only (L5)
nav_order: 641
evidence_level: L5
indication_count: 10
drugbank_id: DB08877
monitor_inn: "Ruxolitinib"
predicted_indications: ["uterine corpus perivascular epithelioid cell tumor", "benign PEComa", "lymphangiomyoma", "lymphangioleiomyomatosis", "liposarcoma", "familial rhabdoid tumor", "lung PEComa", "ovarian myxoid liposarcoma", "acquired hemophagocytic lymphohistiocytosis associated with malignant disease", "hemophagocytic syndrome associated with an infection"]
last_modified_at: 2026-12-20
description: "Deuruxolitinib: predicted new indication Uterine corpus perivascular epithelioid cell tumor (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Deuruxolitinib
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

## Deuruxolitinib: Uterine corpus perivascular epithelioid cell tumor
{: .text-alpha }

## One-Sentence Summary

Deuruxolitinib is an oral deuterated JAK1/2 inhibitor. The TxGNN model predicts it may be relevant to **uterine corpus perivascular epithelioid cell tumor**, but **no clinical trials and no publications** directly study this disease, so the prediction rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Uterine corpus perivascular epithelioid cell tumor |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Authorization Number | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for deuruxolitinib: "Ruxolitinib, a kinase inhibitor, inhibits Janus Associated Kinases (JAKs), JAK1 and JAK2, which mediate the signaling of a number of cytokines and growth factors that are important for hematopoiesis and immune function. JAK signaling involves recruitment of STATs (signal transducers and activators of transcription) to cytokine receptors, activation, and subsequent localization of STATs to the nucleus leading to modulation of gene expression." ([DailyMed: Jakafi (ruxolitinib) prescribing information, Incyte Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f1c82580-87ae-11e0-bc84-0002a5d5c51b), label version 2026-07-20; accessed 2026-12-20.) Deuruxolitinib is a deuterated JAK1/2 inhibitor related to ruxolitinib, and it acts on JAK/STAT signaling.

The link to the predicted disease is weak. Perivascular epithelioid cell tumor (PEComa) biology is driven mainly by loss of TSC1/TSC2 and activation of the mTOR pathway (and by TFE3 rearrangements in a subset), not by JAK/STAT signaling. The high score (0.9973) is a network-based computational prediction only. No studies support a mechanistic connection, so this should be treated as a hypothesis with no supporting evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the predicted disease.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA217900 | LEQSELVI | SUN PHARM INDS INC | Tablet; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no trials or publications behind it, and the known biology of this tumor (mTOR-driven) does not point to JAK1/2 inhibition. The evidence level is L5, which does not justify further investment at this stage.

**To proceed, the following is needed:**
- Preclinical data showing JAK/STAT dependence in PEComa models
- Mechanism-of-action data for deuruxolitinib from a primary source
- Package insert warnings and contraindications for a safety review
- A comparison against the established mTOR-inhibitor standard of care

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jakafi (ruxolitinib) prescribing information, Incyte Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f1c82580-87ae-11e0-bc84-0002a5d5c51b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

