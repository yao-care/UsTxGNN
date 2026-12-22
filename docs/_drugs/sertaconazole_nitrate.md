---
layout: default
title: Sertaconazole Nitrate
parent: Model Prediction Only (L5)
nav_order: 1210
evidence_level: L5
indication_count: 2
drugbank_id: DB01153
monitor_inn: "Sertaconazole"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-12-19
description: "Sertaconazole Nitrate: predicted new indication Ectothrix infectious disease (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Sertaconazole Nitrate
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

## Sertaconazole Nitrate: Ectothrix infectious disease
{: .text-alpha }

## One-Sentence Summary

Sertaconazole nitrate is a topical imidazole antifungal. The TxGNN model predicts it may be useful for **ectothrix infectious disease**, with a score of 0.9959. No clinical trials or publications were found in the data compiled for this report, so the prediction rests on the model output and general knowledge of the drug class.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for sertaconazole nitrate: "Sertaconazole nitrate is an azole antifungal. […] Sertaconazole, an azole antifungal agent, inhibits fungal cytochrome P-450-mediated 14 alpha-lanosterol demethylase enzyme. This enzyme functions to convert lanosterol to ergosterol. Ergosterol is a key component of fungal cell membranes and lack of this component leads to fungal cell injury by leakage of key constituents in the cytoplasm from the cell." ([DailyMed: Ertaczo (sertaconazole nitrate) prescribing information, Coral Way Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c6fa8dc4-2620-474e-a9b4-6657d9cbfa96), label version 2026-11-17; accessed 2026-12-19.) Based on general knowledge of the drug class, sertaconazole is an imidazole antifungal that inhibits fungal lanosterol 14-alpha-demethylase, an enzyme needed for ergosterol synthesis. Its benzothiophene ring may also add direct membrane-disrupting effects. Because ergosterol is essential to fungal cell membranes, this mechanism is biologically relevant to dermatophytes.

Ectothrix infections are dermatophyte infections in which fungal spores form on the outside of the hair shaft (for example, some Microsporum and Trichophyton species). The antifungal mechanism is therefore plausible for this condition. However, this link rests on class-level knowledge and not on supplied data. The high TxGNN score is a computational prediction only.

An important limitation is penetration. Infections of the hair shaft and follicle, such as tinea capitis, are usually treated with systemic therapy because topical agents penetrate poorly. Sertaconazole is available here only as a topical cream, and none of the supplied evidence addresses follicle or hair shaft penetration.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA021385 | ERTACZO | LACER PHARMA | Cream; topical | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies this drug for ectothrix infectious disease, so the evidence level is L5 and the prediction is model-based only. The drug is topical-only, and poor penetration into the hair shaft is a notable concern.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Studies or preclinical data on penetration into the hair follicle and shaft
- Any clinical or in vitro evidence of activity against ectothrix dermatophytes

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ertaczo (sertaconazole nitrate) prescribing information, Coral Way Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c6fa8dc4-2620-474e-a9b4-6657d9cbfa96) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

