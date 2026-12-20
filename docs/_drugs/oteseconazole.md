---
layout: default
title: Oteseconazole
parent: Model Prediction Only (L5)
nav_order: 1148
evidence_level: L5
indication_count: 2
drugbank_id: DB01127
monitor_inn: "Econazole"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-12-20
description: "Oteseconazole: predicted new indication Ectothrix infectious disease (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Oteseconazole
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

## Oteseconazole: Ectothrix infectious disease
{: .text-alpha }

## One-Sentence Summary

Oteseconazole is an oral tetrazole antifungal marketed in the United States.
The TxGNN model predicts it may be effective for **ectothrix infectious disease**, with a score of **0.9997**.
At present there are **no clinical trials** and **no publications** in the data compiled for this report that support this direction, so the prediction rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Authorization Number | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for oteseconazole: "Ecoza topical foam is an azole antifungal. […] Econazole nitrate, an azole antifungal agent, inhibits fungal cytochrome P-450-mediated 14 alpha-lanosterol demethylase enzyme. This enzyme functions to convert lanosterol to ergosterol. The accumulation of 14 alpha-methyl sterols correlates with the subsequent loss of ergosterol in the fungal cell wall and may be responsible for the fungistatic activity of econazole." ([DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577), label version 2023-12-04; accessed 2026-12-20.) Based on general knowledge of the drug class, oteseconazole is a tetrazole antifungal that selectively inhibits fungal CYP51 (lanosterol 14-alpha-demethylase), which blocks ergosterol synthesis in the fungal cell membrane.

Ectothrix infection is a dermatophyte infection in which fungi (for example, some Microsporum and Trichophyton species) invade the outside of the hair shaft. Because the causative organisms are fungi that depend on ergosterol, a CYP51-mediated mechanism is biologically plausible.

This link is an inference from class knowledge, not from the supplied data. The score is a model prediction only. Whether the drug reaches the hair shaft or hair follicle in useful concentrations, and whether it works in scalp ringworm (tinea capitis), has not been established.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA215888 | VIVJOA | MYCOVIA PHARMS | Capsule; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN score and a plausible antifungal mechanism. No clinical trials or publications address ectothrix infection directly, so the evidence level is L5.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications for safety screening
- Mechanism of action data confirmed from a primary source such as DrugBank
- Preclinical data on antifungal activity against ectothrix dermatophytes and on hair-shaft or follicular penetration
- Any clinical or observational studies in dermatophyte hair infections (tinea capitis)
- Assessment of route compatibility, since the only available form is an oral capsule

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

