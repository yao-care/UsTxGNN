---
layout: default
title: Luliconazole
parent: Model Prediction Only (L5)
nav_order: 876
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "LULICONAZOLE"
predicted_indications: ["endothrix infectious disease", "ectothrix infectious disease"]
description: "Luliconazole: predicted new indication Endothrix infectious disease (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Luliconazole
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

## Luliconazole: Endothrix infectious disease
{: .text-alpha }

## One-Sentence Summary

Luliconazole is a topical azole antifungal applied as a cream for skin fungal infections.
The TxGNN model predicts it may be useful for **endothrix infectious disease**, but there are currently **0 clinical trials** and **0 publications** supporting this direction, so it remains a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Endothrix infectious disease |
| TxGNN Prediction Score | 0.9910 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for luliconazole: "LUZU Cream, 1% is an azole antifungal. […] Luliconazole is an antifungal that belongs to the azole class. Although the exact mechanism of action against dermatophytes is unknown, luliconazole appears to inhibit ergosterol synthesis by inhibiting the enzyme lanosterol demethylase." ([DailyMed: Luzu (luliconazole) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7016010-ce43-4c09-8d21-aeb697ffed31), label version 2020-04-01; accessed 2026-11-19.) Based on its drug class, luliconazole is an azole antifungal with activity against dermatophytes, the fungi that cause superficial skin infections.

Endothrix infections are caused by dermatophytes that grow inside the hair shaft, for example *Trichophyton tonsurans*. Because luliconazole acts against dermatophytes in general, it is plausible that these organisms are susceptible. However, no trial or publication in the compiled data tests luliconazole in this setting, so the high score reflects a model prediction rather than demonstrated efficacy.

A practical caveat is that hair-shaft infections can be difficult to reach with a topical cream, and route compatibility has not yet been assessed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA204153 | LUZU | BAUSCH | Cream; topical | Valid |

<!-- licenses:end -->

The current number and status of FDA applications and NDC listings for this drug are shown in the Quick Overview and in the table above.

<!-- review:begin us-lic-20261201s-luliconazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The US market status is Marketed, with 1 valid licence in the local records." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-luliconazole-1 -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9910), but there are no clinical trials or publications for this disease, so the evidence level is L5 and the prediction is supported by the model only.

**To proceed, the following is needed:**
- Laboratory susceptibility data for luliconazole against endothrix dermatophytes
- Clinical or case-based evidence in hair-shaft (endothrix) infections
- Assessment of whether topical cream can adequately reach the infection site
- Package insert warnings and contraindications
- Mechanism of action data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US authorization is cancelled, and label safety information is missing, so the case is not strong enough to advance" | No longer present after the report was regenerated (2026-11-12: the report was regenerated in 2026-11 and no longer contains this statement; was: Corrected (revised 2026-11-24; earlier version kept in the record)) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Luzu (luliconazole) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7016010-ce43-4c09-8d21-aeb697ffed31) |
| 2026-12-01 | “Marketed, 1 valid licence” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

