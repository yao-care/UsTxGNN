---
layout: default
title: Azithromycin Dihydrate
parent: Model Prediction Only (L5)
nav_order: 431
evidence_level: L5
indication_count: 10
drugbank_id: DB00207
monitor_inn: "Azithromycin"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "punctate epithelial keratoconjunctivitis", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague", "congenital hematological disorder"]
last_modified_at: 2026-12-19
description: "Azithromycin Dihydrate: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). In the US: 73 FDA applications (43 active)"
---

# Azithromycin Dihydrate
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

## Azithromycin Dihydrate: Polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Azithromycin dihydrate is a macrolide antibacterial with marketed single-ingredient products in the United States.
The TxGNN model predicts it may be effective for **polyclonal hyperviscosity syndrome**,
but **no clinical trials and no publications** were found for this disease, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 43 of 73) |
| Number of FDA Applications | 73 (active: 43) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for azithromycin dihydrate: "Azithromycin is a macrolide antibacterial drug. […] Azithromycin acts by binding to the 23S rRNA of the 50S ribosomal subunit of susceptible microorganisms inhibiting bacterial protein synthesis and impeding the assembly of the 50S ribosomal subunit." ([DailyMed: Zithromax (azithromycin dihydrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d24bacb-feff-4c6a-b8df-625e1435387a), label version 2026-09-09; accessed 2026-12-19.) Azithromycin is an antibacterial macrolide that also has recognized immunomodulatory properties.

Polyclonal hyperviscosity syndrome is caused by an excess of polyclonal immunoglobulins that thickens the blood. No known action of azithromycin, whether antibacterial or immunomodulatory, addresses this process, and no identifiable mechanistic link was found. The high model score (0.9981) is therefore best read as a likely computational artifact rather than a biologically grounded signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The licence records compiled for this report list 43 valid single-ingredient licences and 30 cancelled licences (one cancelled record is a combination pack). Products include the brand names Zithromax (tablet, for suspension) and Azasite (ophthalmic solution/drops), plus many generic tablets, oral suspensions and injectables. The records carry no indication text.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065179 | AZITHROMYCIN | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA065193 | AZITHROMYCIN | TEVA | Tablet; oral | Valid |
| ANDA065209 | AZITHROMYCIN | SANDOZ | Tablet; oral | Valid |
| ANDA065211 | AZITHROMYCIN | SANDOZ | Tablet; oral | Valid |
| ANDA065212 | AZITHROMYCIN | SANDOZ | Tablet; oral | Valid |

Showing 5 of 73 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications and no plausible mechanistic link to hyperviscosity caused by polyclonal immunoglobulin excess. Evidence stays at L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanism of action data and a documented biological rationale linking azithromycin to this condition
- Preclinical or clinical studies that directly address polyclonal hyperviscosity syndrome
- Package insert warnings and contraindications for a safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not currently available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zithromax (azithromycin dihydrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8d24bacb-feff-4c6a-b8df-625e1435387a) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

