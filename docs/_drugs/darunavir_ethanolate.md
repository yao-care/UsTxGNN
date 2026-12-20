---
layout: default
title: Darunavir Ethanolate
parent: Model Prediction Only (L5)
nav_order: 620
evidence_level: L5
indication_count: 4
drugbank_id: DB01264
monitor_inn: "Darunavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
last_modified_at: 2026-12-20
description: "Darunavir Ethanolate: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Darunavir Ethanolate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Darunavir Ethanolate: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Darunavir ethanolate is an HIV-1 protease inhibitor that is marketed in the United States only as part of combination products.
The TxGNN model predicts it may be useful for **feline acquired immunodeficiency syndrome**, with a score of **0.9997**.
This is a model prediction only: **no clinical trials** and **no publications** in the compiled data address this disease directly.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Authorization Number | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for darunavir ethanolate: "Darunavir is an HIV-1 antiviral drug. […] Darunavir is an inhibitor of the HIV-1 protease. It selectively inhibits the cleavage of HIV-1 encoded Gag-Pol polyproteins in infected cells, thereby preventing the formation of mature virus particles." ([DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f), label version 2026-12-03; accessed 2026-12-20.) Based on what is known, darunavir is an HIV-1 protease inhibitor, a class of drugs that blocks the viral aspartyl protease needed to mature new virus particles.

Feline immunodeficiency virus (FIV), the cause of feline AIDS, also encodes an aspartyl protease, so a class-level rationale exists. However, FIV protease differs from HIV-1 protease in substrate specificity and in sensitivity to inhibitors, and darunavir is not known to be potent against it. The high score is a computational prediction and is not backed by any trial or publication in the compiled data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the main predicted indication.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA205395 | PREZCOBIX | JANSSEN PRODS | Tablet; oral | Valid |
| NDA220092 | PREZCOBIX PED | JANSSEN PRODS | Tablet, for suspension; oral | Valid |

<!-- licenses:end -->

Both records are combination products, so they do not describe how darunavir alone is approved or marketed. Both are currently valid.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications for feline AIDS, so the evidence level is L5. The class-level rationale (viral aspartyl protease) is plausible but unproven, because FIV protease differs from HIV-1 protease in its sensitivity to inhibitors.

**To proceed, the following is needed:**
- In vitro data showing darunavir inhibits FIV protease and viral replication
- Detailed mechanism-of-action data
- Package insert warnings and contraindications, which are currently missing from the compiled data
- Veterinary-specific pharmacokinetic and safety assessment, since the target species is feline

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for this drug is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

