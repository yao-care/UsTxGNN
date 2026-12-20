---
layout: default
title: Cefuroxime Axetil
parent: Model Prediction Only (L5)
nav_order: 541
evidence_level: L5
indication_count: 8
drugbank_id: DB01112
monitor_inn: "Cefuroxime"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "Peptostreptococcus infectious disease", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy"]
last_modified_at: 2026-12-20
description: "Cefuroxime Axetil: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). In the US: 13 FDA applications (4 active)"
---

# Cefuroxime Axetil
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

## Cefuroxime Axetil: Polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Cefuroxime axetil is an oral second-generation cephalosporin antibiotic that inhibits bacterial cell wall synthesis.
The TxGNN model predicts it may be relevant to **polyclonal hyperviscosity syndrome**, but **no clinical trials and no publications** support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 13) |
| Authorization Number | 13 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for cefuroxime axetil: "Cefuroxime is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis. Cefuroxime has activity in the presence of some beta-lactamases, both penicillinases and cephalosporinases, of Gram-negative and Gram-positive bacteria." ([DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c), label version 2025-03-27; accessed 2026-12-20.) Cefuroxime axetil is a prodrug of cefuroxime, a second-generation cephalosporin. Drugs in this class generally inhibit penicillin-binding proteins and block bacterial cell wall synthesis.

Polyclonal hyperviscosity syndrome is driven by elevated immunoglobulins in the blood. An antibacterial agent has no known target in that process. No plausible mechanistic link was identified, and the high score appears to be an artifact of the model's prediction method rather than a signal of real activity. No trials or publications address this disease, so the prediction stays unsupported.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065166 | CEFUROXIME AXETIL | CHARTWELL RX | Tablet; oral | Valid |
| ANDA065308 | CEFUROXIME AXETIL | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA065359 | CEFUROXIME AXETIL | ANDA REPOSITORY | Tablet; oral | Valid |
| ANDA065496 | CEFUROXIME AXETIL | ALKEM LABS LTD | Tablet; oral | Valid |
| ANDA065043 | CEFUROXIME AXETIL | RANBAXY LABS LTD | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Of the 13 records, 4 single-ingredient licences are valid and 9 are cancelled. The table shows the valid licences and one cancelled brand licence (CEFTIN, NDA050605).

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications and no plausible mechanistic link between an antibacterial cephalosporin and an immunoglobulin-driven viscosity disorder. The evidence is at the model-prediction level only (L5).

**To proceed, the following is needed:**
- Package insert warnings and contraindications for safety screening
- Mechanism of action data
- Any direct preclinical or clinical study of cefuroxime in polyclonal hyperviscosity syndrome, which would be required before reconsidering

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

