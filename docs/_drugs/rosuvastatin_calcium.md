---
layout: default
title: Rosuvastatin Calcium
parent: Model Prediction Only (L5)
nav_order: 1329
evidence_level: L5
indication_count: 6
drugbank_id: DB01098
monitor_inn: "Rosuvastatin"
predicted_indications: ["cholesterol-ester transfer protein deficiency", "brain stem infarction", "HIV infectious disease", "hypoalphalipoproteinemia", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "ABri amyloidosis"]
last_modified_at: 2026-12-20
description: "Rosuvastatin Calcium: predicted new indication Cholesterol-ester transfer protein deficiency (evidence level L5). In the US: 32 FDA applications (20 active)"
---

# Rosuvastatin Calcium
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

## Rosuvastatin Calcium: Cholesterol-ester transfer protein deficiency
{: .text-alpha }

## One-Sentence Summary

Rosuvastatin calcium is a statin-class cholesterol-lowering drug that works by inhibiting HMG-CoA reductase.
The TxGNN model predicts it may be relevant to **cholesterol-ester transfer protein deficiency**,
but **no clinical trials and no publications** currently support this specific prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cholesterol-ester transfer protein deficiency |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 32) |
| Authorization Number | 32 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for rosuvastatin calcium: "CRESTOR is an inhibitor of HMG‑CoA reductase, the rate-limiting enzyme that converts 3‑hydroxy‑3‑methylglutaryl coenzyme A to mevalonate, a precursor of cholesterol." ([DailyMed: Crestor (rosuvastatin) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=325a5d0e-9a72-4015-9fcd-1655fb504cee), label version 2026-09-23; accessed 2026-12-20.) Based on what is known, rosuvastatin belongs to the statin class, which lowers LDL cholesterol by inhibiting HMG-CoA reductase, so a link to lipid pathways is plausible.

Cholesterol-ester transfer protein (CETP) deficiency is a genetic cause of high HDL cholesterol and altered lipoprotein metabolism. That shares the lipid-metabolism pathway with rosuvastatin, which is the basis for the model's prediction. However, CETP deficiency is typically not a condition that requires LDL-lowering treatment, so the clinical rationale for treating it is unclear. This is a pathway-level association, not evidence of benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Rosuvastatin calcium has 32 US authorizations on record, 20 of which are currently valid and 12 cancelled. Main authorizations:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA079167 | ROSUVASTATIN CALCIUM | WATSON LABS INC | Tablet; oral | Valid |
| ANDA079168 | ROSUVASTATIN CALCIUM | CHARTWELL RX | Tablet; oral | Valid |
| ANDA079170 | ROSUVASTATIN CALCIUM | AUROBINDO PHARMA LTD | Tablet; oral | Valid |
| ANDA079172 | ROSUVASTATIN CALCIUM | GLENMARK SPECLT | Tablet; oral | Valid |
| ANDA201619 | ROSUVASTATIN CALCIUM | TORRENT | Tablet; oral | Valid |

Showing 5 of 32 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications, and the evidence level is L5 (model prediction only). In addition, CETP deficiency does not usually call for LDL-lowering therapy, so the clinical case for treatment is unclear.

**To proceed, the following is needed:**
- Clinical or observational evidence that rosuvastatin benefits people with CETP deficiency
- A clear clinical rationale for treatment in this condition
- Detailed mechanism-of-action data
- Package insert warnings and contraindications for a safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Crestor (rosuvastatin) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=325a5d0e-9a72-4015-9fcd-1655fb504cee) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

