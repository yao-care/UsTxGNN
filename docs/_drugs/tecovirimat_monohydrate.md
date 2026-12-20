---
layout: default
title: Tecovirimat Monohydrate
parent: Model Prediction Only (L5)
nav_order: 1419
evidence_level: L5
indication_count: 8
drugbank_id: DB12020
monitor_inn: "Tecovirimat"
predicted_indications: ["hordeolum", "vibrio infectious disease", "Klebsiella infectious disease", "noma", "lumpy skin disease", "idiopathic severe pneumococcemia", "coinfection", "phlebotomus fever"]
last_modified_at: 2026-12-20
description: "Tecovirimat Monohydrate: predicted new indication Hordeolum (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Tecovirimat Monohydrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Tecovirimat Monohydrate: Hordeolum
{: .text-alpha }

## One-Sentence Summary

Tecovirimat monohydrate is an antiviral that blocks the egress of orthopoxviruses from infected cells and is marketed in the United States.
The TxGNN model predicts it may be relevant to **hordeolum**, with a score of **0.9966**.
There are **no clinical trials** and **no publications** that study this disease, so the prediction rests on the model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hordeolum |
| TxGNN Prediction Score | 0.9966 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Authorization Number | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of tecovirimat monohydrate as: Envelope phospholipase OPG057 inhibitor ([ChEMBL CHEMBL1257073 (tecovirimat): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1257073), CC BY-SA 3.0; accessed 2026-12-20.) From general knowledge, tecovirimat targets the orthopoxvirus VP37 envelope protein and prevents viral egress from infected cells.

Hordeolum (a stye) is usually a bacterial infection of the eyelid glands, most often caused by *Staphylococcus aureus*. A drug that acts on an orthopoxvirus-specific protein has no known biological reason to work against a bacterial infection. No mechanistic link could be identified, and the high score appears to be a model artifact rather than a meaningful signal.

Other predictions for this drug (for example, several bacterial infections) show the same pattern: scores are high, but there is no supporting mechanism or study.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA208627 | TPOXX | SIGA TECHNOLOGIES | Capsule; oral | Valid |
| NDA214518 | TPOXX | SIGA TECHNOLOGIES | Solution; intravenous | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for hordeolum has no clinical or published support and no plausible mechanism, since tecovirimat acts on an orthopoxvirus target absent in bacteria. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanism of action data to allow a proper mechanistic review
- Package insert warnings and contraindications for a safety screen
- Any in vitro or clinical data directly studying hordeolum; without it, this prediction should not be pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1257073 (tecovirimat): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1257073) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

