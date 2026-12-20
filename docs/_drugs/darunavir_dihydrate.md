---
layout: default
title: Darunavir Dihydrate
parent: Model Prediction Only (L5)
nav_order: 619
evidence_level: L5
indication_count: 4
drugbank_id: DB01264
monitor_inn: "Darunavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
last_modified_at: 2026-12-20
description: "Darunavir Dihydrate: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In the US: 16 FDA applications (15 active)"
---

# Darunavir Dihydrate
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

## Darunavir Dihydrate: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Darunavir dihydrate is an HIV-1 protease inhibitor that is marketed in the United States.
The TxGNN model predicts it may be relevant to **feline acquired immunodeficiency syndrome** (feline acquired immunodeficiency syndrome), but **no clinical trials and no publications** in the data compiled for this report directly study this disease.
This prediction rests on model output and a plausible mechanistic argument only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 15 of 16) |
| Authorization Number | 16 (active: 15) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for darunavir dihydrate: "Darunavir is an HIV-1 antiviral drug. […] Darunavir is an inhibitor of the HIV-1 protease. It selectively inhibits the cleavage of HIV-1 encoded Gag-Pol polyproteins in infected cells, thereby preventing the formation of mature virus particles." ([DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f), label version 2026-12-03; accessed 2026-12-20.) Darunavir is known to be an HIV-1 protease inhibitor, and it belongs to the class of antiretroviral drugs that block the viral protease needed to mature new virus particles.

Feline immunodeficiency virus (FIV) is a lentivirus related to HIV and also encodes a retroviral protease, so a mechanistic rationale is plausible. However, FIV protease differs from HIV-1 protease in substrate specificity and sensitivity to inhibitors. Nothing in the compiled data confirms that darunavir is active against it. The very high score likely reflects the closeness of lentiviral diseases in the model's network rather than direct evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for feline acquired immunodeficiency syndrome.

A separate, related prediction (simian immunodeficiency virus infection) has four preclinical macaque studies of combination antiretroviral therapy. These do not study feline immunodeficiency syndrome, do not isolate darunavir's contribution, and are therefore not counted as evidence for the main prediction.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA202073 | DARUNAVIR | LUPIN | Tablet; oral | Valid |
| ANDA202083 | DARUNAVIR | HETERO LABS LTD III | Tablet; oral | Valid |
| ANDA202136 | DARUNAVIR | MYLAN | Tablet; oral | Valid |
| ANDA206288 | DARUNAVIR | CIPLA | Tablet; oral | Valid |
| ANDA210677 | DARUNAVIR | AUROBINDO PHARMA LTD | Tablet; oral | Valid |

Showing 5 of 16 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Other generic single-ingredient licences and combination products are also on file; the full licence list is generated separately by the site program.

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no clinical trials and no publications on feline acquired immunodeficiency syndrome, so the evidence level is L5. The mechanistic link is plausible but unconfirmed, and any use would be veterinary rather than a human indication.

**To proceed, the following is needed:**
- In vitro data showing whether darunavir inhibits FIV protease and viral replication
- Detailed mechanism of action data
- Package insert warnings and contraindications for a safety review
- Pharmacokinetic and safety data in cats, if a veterinary direction is pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

