---
layout: default
title: Tenofovir Disoproxil Fumarate
parent: Model Prediction Only (L5)
nav_order: 1426
evidence_level: L5
indication_count: 3
drugbank_id: DB14126
monitor_inn: "Tenofovir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-12-20
description: "Tenofovir Disoproxil Fumarate: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In the US: 52 FDA applications (40 active)"
---

# Tenofovir Disoproxil Fumarate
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

## Tenofovir Disoproxil Fumarate: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Tenofovir disoproxil fumarate is a nucleotide reverse transcriptase inhibitor that is marketed in the United States as single-ingredient tablets and powder as well as in many combination products.
The TxGNN model predicts it may be relevant to **feline acquired immunodeficiency syndrome**, but support is limited to **2 veterinary publications** and **no registered clinical trials**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 40 of 52) |
| Authorization Number | 52 (active: 40) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for tenofovir disoproxil fumarate: "Tenofovir disoproxil fumarate is an antiviral drug. […] Tenofovir disoproxil fumarate is an acyclic nucleoside phosphonate diester analog of adenosine monophosphate. Tenofovir disoproxil fumarate requires initial diester hydrolysis for conversion to tenofovir and subsequent phosphorylations by cellular enzymes to form tenofovir diphosphate (TFV-DP), an obligate chain terminator." ([DailyMed: Viread (tenofovir disoproxil fumarate) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33fd6418-fbdc-42ca-a50d-ce2a476a5418), label version 2026-12-08; accessed 2026-12-20.) Based on what is known, tenofovir is a nucleotide analog that, once converted inside cells to tenofovir diphosphate, terminates the growing DNA chain made by viral reverse transcriptase.

Feline immunodeficiency virus (FIV) is a lentivirus, related to HIV, that causes an AIDS-like illness in cats. Its reverse transcriptase is susceptible to nucleotide analogs, which gives a plausible mechanistic basis for the prediction. The high TxGNN score mainly reflects the biological similarity of this condition to HIV, and it is not independent clinical validation.

The evidence is veterinary only. No human clinical trials address this condition, and it is not a human therapeutic indication.

The evidence level is set to L5 for a specific reason. One cited study tested a combination regimen (dolutegravir, tenofovir and emtricitabine) in FIV-infected cats. The other tested a related analog, (R)-9-(2-phosphonylmethoxypropyl)-2,6-diaminopurine. Neither tested tenofovir disoproxil fumarate on its own, and neither is a controlled trial of this drug.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37112803](https://pubmed.ncbi.nlm.nih.gov/37112803/) | 2023 | Cohort | Viruses | Evaluated pharmacokinetics and clinical outcomes of a combination regimen (dolutegravir, tenofovir, emtricitabine) in FIV-infected domestic cats, as no definitive therapy exists to improve clinical outcomes in FIV. |
| [24782459](https://pubmed.ncbi.nlm.nih.gov/24782459/) | 2015 | Cohort | Journal of Feline Medicine and Surgery | Reported treatment of naturally FIV-infected cats with a related tenofovir analog (PMPA-class compound); the authors note that antiviral drugs used experimentally in cats have caused serious adverse effects. |

## US Market Information

Of 52 licences in the local data, 40 are valid (13 single-ingredient and 27 combination) and 12 are cancelled. Approved indication text is not recorded for these licences. Main single-ingredient licences:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078800 | TENOFOVIR DISOPROXIL FUMARATE | CIPLA | Tablet; oral | Valid |
| ANDA079071 | TENOFOVIR DISOPROXIL FUMARATE | PHARMOBEDIENT | Tablet; oral | Valid |
| ANDA090636 | TENOFOVIR DISOPROXIL FUMARATE | HETERO LABS LTD III | Tablet; oral | Valid |
| ANDA090647 | TENOFOVIR DISOPROXIL FUMARATE | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA090742 | TENOFOVIR DISOPROXIL FUMARATE | STRIDES PHARMA | Tablet; oral | Valid |

Showing 5 of 52 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support is a computational prediction and two small veterinary studies that used a combination regimen or a related analog, not the drug alone. There is no human trial, and the prediction is a research question rather than a development opportunity.

**To proceed, the following is needed:**
- Veterinary studies of tenofovir disoproxil fumarate alone in FIV-infected cats, with efficacy and safety endpoints
- Mechanism of action data to support the mechanistic-link analysis
- Package insert warnings and contraindications for a safety screen
- Species-specific toxicity assessment, since earlier antiviral studies in cats reported serious adverse effects

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Viread (tenofovir disoproxil fumarate) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33fd6418-fbdc-42ca-a50d-ce2a476a5418) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

