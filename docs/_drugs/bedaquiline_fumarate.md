---
layout: default
title: Bedaquiline Fumarate
parent: Model Prediction Only (L5)
nav_order: 438
evidence_level: L5
indication_count: 4
drugbank_id: DB08903
monitor_inn: "Bedaquiline"
predicted_indications: ["vulvovaginal candidiasis", "fascioliasis", "urea cycle disorder", "esophageal candidiasis"]
last_modified_at: 2026-12-19
description: "Bedaquiline Fumarate: predicted new indication Vulvovaginal candidiasis (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Bedaquiline Fumarate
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

## Bedaquiline Fumarate: Vulvovaginal candidiasis
{: .text-alpha }

Note: the page language is English, so the prediction name is written once below where required; the H1 follows the required format with the English name.

## One-Sentence Summary

Bedaquiline fumarate is an antimycobacterial drug that inhibits mycobacterial ATP synthase. The TxGNN model predicts it may be effective for **vulvovaginal candidiasis**, but **no clinical trials and no publications** were found in the data compiled for this report to support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Vulvovaginal candidiasis |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for bedaquiline fumarate: "Bedaquiline is a diarylquinoline antimycobacterial drug. […] SIRTURO is a diarylquinoline antimycobacterial drug that inhibits mycobacterial ATP (adenosine 5'- triphosphate) synthase, by binding to subunit c of the enzyme that is essential for the generation of energy in M. tuberculosis." ([DailyMed: Sirturo (bedaquiline fumarate) prescribing information, Janssen Products, LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1534c9ae-4948-4cf4-9f66-222a99db6d0e), label version 2025-10-17; accessed 2026-12-19.) Based on general knowledge, bedaquiline inhibits the c subunit of the F0 portion of mycobacterial ATP synthase, which is the basis of its antimycobacterial activity.

No established link to Candida species has been identified. Candida are fungi with a different ATP synthase and different susceptibility profiles, and effective approved antifungals (azoles, echinocandins) already exist. The high score (0.9988) is a model prediction only. Any antifungal activity would first need preclinical confirmation, so the mechanistic plausibility of this prediction cannot be verified from the available record.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA204384 | SIRTURO | JANSSEN THERAP | Tablet; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

Mechanism-based concerns noted in the compiled rationale for other predictions include hepatotoxicity and QT prolongation with chronic bedaquiline use; these should be verified against the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. No clinical trial or publication addresses vulvovaginal candidiasis, and there is no recognised mechanistic link between the drug's target and Candida. The evidence level is therefore L5.

**To proceed, the following is needed:**
- In vitro antifungal susceptibility testing of bedaquiline against Candida species
- Mechanism of action data to assess biological plausibility
- Full package insert warnings and contraindications for safety screening
- Preclinical efficacy data before any clinical development is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sirturo (bedaquiline fumarate) prescribing information, Janssen Products, LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1534c9ae-4948-4cf4-9f66-222a99db6d0e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

