---
layout: default
title: Safinamide Mesylate
parent: Model Prediction Only (L5)
nav_order: 1194
evidence_level: L5
indication_count: 3
drugbank_id: DB06654
monitor_inn: "Safinamide"
predicted_indications: ["Rasmussen subacute encephalitis", "myelitis", "PLA2G6-associated neurodegeneration"]
last_modified_at: 2026-12-19
description: "Safinamide Mesylate: predicted new indication Rasmussen subacute encephalitis (evidence level L5). In the US: 5 FDA applications (4 active)"
---

# Safinamide Mesylate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Safinamide Mesylate: Rasmussen subacute encephalitis
{: .text-alpha }

## One-Sentence Summary

Safinamide mesylate is a reversible MAO-B inhibitor that also blocks voltage-gated sodium channels and modulates glutamate release.
The TxGNN model predicts it may be effective for **Rasmussen subacute encephalitis**, but **no clinical trials and no publications** were found to support this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rasmussen subacute encephalitis |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 5) |
| Number of FDA Applications | 5 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for safinamide mesylate: "The precise mechanism by which XADAGO exerts its therapeutic effects in PD is unknown. XADAGO is an inhibitor of monoamine oxidase B (MAO-B). Inhibition of MAO-B activity, by blocking the catabolism of dopamine, is thought to result in an increase in dopamine levels and a subsequent increase in dopaminergic activity in the brain." ([DailyMed: Xadago (safinamide mesylate) prescribing information, MDD US Operations LLC, a subsidiary of Supernus Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c4d65f28-983f-42b4-bb23-023ae0fe81b2), label version 2026-10-05; accessed 2026-12-19.) Based on known pharmacology, safinamide inhibits MAO-B reversibly, blocks voltage-gated sodium channels and reduces glutamate release. These properties could plausibly relate to the seizure activity and excitotoxicity seen in Rasmussen encephalitis.

The link is weak, however. Rasmussen encephalitis is driven mainly by T-cell-mediated autoimmune inflammation of one cerebral hemisphere, and safinamide has no known immunomodulatory activity. At best it might ease symptoms such as seizures, and it would not address the underlying immune process. The high score (0.9963) is a computational prediction only and has not been validated by any study.

Two other diseases were also predicted by the model: myelitis (score 0.9946) and PLA2G6-associated neurodegeneration (score 0.9922). Neither has any supporting trial or publication either, and both remain at evidence level L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA215739 | SAFINAMIDE MESYLATE | PRINSTON | Tablet; oral | Valid |
| ANDA215913 | SAFINAMIDE MESYLATE | PHARMAZONE | Tablet; oral | Valid |
| ANDA215978 | SAFINAMIDE MESYLATE | MSN | Tablet; oral | Valid |
| NDA207145 | XADAGO | MDD US | Tablet; oral | Valid |
| ANDA215902 | SAFINAMIDE MESYLATE | AUROBINDO PHARMA | Tablet; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

Four of the five authorizations are valid; one (ANDA215902) is cancelled.

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. No clinical trial or publication directly studies safinamide in Rasmussen encephalitis, and the proposed mechanism does not address the autoimmune inflammation that drives the disease.

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are currently missing and block safety screening
- Detailed mechanism-of-action data from DrugBank
- Preclinical or clinical evidence that safinamide affects seizures or disease progression in Rasmussen encephalitis
- A review of whether the mechanism could add value alongside standard immunotherapy

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data for the original drug are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xadago (safinamide mesylate) prescribing information, MDD US Operations LLC, a subsidiary of Supernus Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c4d65f28-983f-42b4-bb23-023ae0fe81b2) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

