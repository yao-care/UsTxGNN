---
layout: default
title: Econazole Nitrate
parent: Model Prediction Only (L5)
nav_order: 655
evidence_level: L5
indication_count: 2
drugbank_id: DB01127
monitor_inn: "Econazole"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-12-19
description: "Econazole Nitrate: predicted new indication Ectothrix infectious disease (evidence level L5). In the US: 7 FDA applications (5 active)"
---

# Econazole Nitrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Econazole Nitrate: imidazole antifungal → ectothrix infectious disease
{: .text-alpha }

<!-- review:begin us-fix-20261222-econazole_nitrate-1 -->

> **Review correction (2026-12-22)**: Originally stated: "## Econazole Nitrate: Ectothrix infectious disease {: .text-alpha } Note: the page language is English, so the name should be written once without parentheses per the rule. Corrected title below." Removed: a duplicate report title and its note left by a self-correction during generation; the correct title remains below. Model predictions are unchanged. Source: [TxGNN pharmacist report generation (page on this site)](https://ustxgnn.yao.care/drugs/econazole-nitrate/).

<!-- review:end us-fix-20261222-econazole_nitrate-1 -->

## One-Sentence Summary

Econazole nitrate is a topical imidazole antifungal. The TxGNN model predicts it may be effective for **ectothrix infectious disease**, but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 7) |
| Number of FDA Applications | 7 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for econazole nitrate: "Ecoza topical foam is an azole antifungal. […] Econazole nitrate, an azole antifungal agent, inhibits fungal cytochrome P-450-mediated 14 alpha-lanosterol demethylase enzyme. This enzyme functions to convert lanosterol to ergosterol. The accumulation of 14 alpha-methyl sterols correlates with the subsequent loss of ergosterol in the fungal cell wall and may be responsible for the fungistatic activity of econazole." ([DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577), label version 2023-12-04; accessed 2026-12-19.) Based on general knowledge of the class, econazole is an imidazole antifungal that inhibits fungal lanosterol 14-alpha-demethylase (CYP51). This blocks ergosterol synthesis and disrupts the fungal cell membrane.

Ectothrix infections are dermatophyte infections in which the fungus grows on the outside of the hair shaft (for example, certain Microsporum and Trichophyton species). Because dermatophytes are fungi that depend on ergosterol, an antifungal of this class is mechanistically plausible. Topical imidazoles also already have known dermatophyte activity, so this may reflect existing class-level use rather than true repurposing.

An important caveat is drug delivery. Hair-shaft infections such as tinea capitis generally require systemic therapy because topical agents penetrate hair follicles poorly. The available formulations here are topical (cream and foam), which limits how far the mechanistic argument carries.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076005 | ECONAZOLE NITRATE | SUN PHARMA CANADA | Cream; topical | Valid |
| ANDA076479 | ECONAZOLE NITRATE | PADAGIS ISRAEL | Cream; topical | Valid |
| ANDA076574 | ECONAZOLE NITRATE | ENCUBE | Cream; topical | Valid |
| ANDA210364 | ECONAZOLE NITRATE | AUROBINDO PHARMA USA | Cream; topical | Valid |
| NDA205175 | ECOZA | RESILIA PHARMS | Aerosol, foam; topical | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score (0.9997), but no clinical trials or publications address ectothrix infection directly, so the evidence level is L5. Poor penetration of topical agents into hair shafts further weakens the case.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for safety screening
- Mechanism-of-action data from a curated source
- Published or registered studies of econazole in ectothrix dermatophyte infection
- Confirmation of whether any labeled or guideline-supported use already exists
- Assessment of whether a topical formulation can reach the hair shaft, or whether systemic therapy is required

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577) |
| 2026-12-22 | Duplicate report title removed | Corrected | [TxGNN pharmacist report generation (page on this site)](https://ustxgnn.yao.care/drugs/econazole-nitrate/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

