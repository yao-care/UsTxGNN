---
layout: default
title: Lithium
parent: Model Prediction Only (L5)
nav_order: 893
evidence_level: L5
indication_count: 1
drugbank_id: DB14507
monitor_inn: "Lithium citrate"
predicted_indications: ["Malan overgrowth syndrome"]
last_modified_at: 2026-12-19
description: "Lithium: predicted new indication Malan overgrowth syndrome (evidence level L5). In the US: 5 FDA applications (3 active), plus 58 OTC monograph/unapproved NDC listings"
---

# Lithium
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Lithium: Malan overgrowth syndrome
{: .text-alpha }

## One-Sentence Summary

Lithium is a mood-stabilizing drug that is marketed in the United States as an oral syrup.
The TxGNN model predicts it may be effective for **Malan overgrowth syndrome**, but this is a computational prediction only: **no clinical trials and no publications** were found to support it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malan overgrowth syndrome |
| TxGNN Prediction Score | 0.9907 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 5; OTC monograph / unapproved listings: 58) |
| Number of FDA Applications | 5 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lithium: "The mechanism of action of lithium as a mood stabilizing agent is unknown." ([DailyMed: lithium prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=be1346df-4a39-45e8-874b-e2a496847fd5), label version 2026-10-23; accessed 2026-12-19.) The mechanistic reasoning below is a hypothesis and not a curated target profile.

Malan syndrome is caused by haploinsufficiency of the NFIX gene (deletions or loss-of-function variants). It produces overgrowth, intellectual disability and behavioral features. Lithium is generally known to inhibit glycogen synthase kinase-3 (GSK-3) and inositol monophosphatase, which modulates Wnt/beta-catenin signaling. This could intersect with neurodevelopmental and growth pathways that NFIX regulates.

However, no NFIX-specific action of lithium has been demonstrated. The high prediction score reflects a model output, not experimental or clinical confirmation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- review:begin us-moiety-20261223-lithium-1 -->

> **Review note (2026-12-23)**: This page covers the active moiety (lithium itself). The registration table below also lists products of its salts (lithium citrate, lithium chloride and lithium bromide), because the regulator records the salt while the drug identifier used to build this page is the moiety — the convention used by the FDA active moiety definition (21 CFR 314.3), WHO INN and the RxNorm ingredient (IN) level. Dosage form, approved use and elemental dose differ between salts, so read each product entry rather than treating the list as one product. Source: [FDA – Definitions, 21 CFR 314.3 (active moiety)](https://www.ecfr.gov/current/title-21/section-314.3); [WHO – International Nonproprietary Names (INN) for pharmaceutical substances](https://www.who.int/teams/health-product-and-policy-standards/inn).

<!-- review:end us-moiety-20261223-lithium-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA070755 | LITHIUM CITRATE | PAI HOLDINGS PHARM | Syrup; oral | Valid |
| ANDA217183 | LITHIUM CITRATE | SCIEGEN PHARMS | Syrup; oral | Valid |
| ANDA218036 | LITHIUM CITRATE | RUBICON RESEARCH | Syrup; oral | Valid |
| NDA017672 | LITHONATE | SOLVAY | Syrup; oral | Discontinued in Drugs@FDA |
| NDA018421 | LITHIUM CITRATE | HIKMA | Syrup; oral | Discontinued in Drugs@FDA |

Showing 5 of 63 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Of these five licences, three are valid and two are cancelled.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. No clinical trials or publications address Malan overgrowth syndrome, and the mechanistic link to NFIX is unvalidated. Lithium also has a narrow therapeutic window, and no safety data were available in the compiled data.

**To proceed, the following is needed:**
- Preclinical evidence, such as NFIX-deficient cell or animal models, testing lithium or GSK-3 inhibition
- Curated mechanism of action data for lithium
- Package insert warnings and contraindications, particularly for pediatric use and serum level monitoring
- Any case reports or early-phase studies in Malan syndrome

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data for lithium is not available in the data compiled for this report, so t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: lithium prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=be1346df-4a39-45e8-874b-e2a496847fd5) |
| 2026-12-23 | ## US Market Information | Annotated | [FDA – Definitions, 21 CFR 314.3 (active moiety)](https://www.ecfr.gov/current/title-21/section-314.3); [WHO – International Nonproprietary Names (INN) for pharmaceutical substances](https://www.who.int/teams/health-product-and-policy-standards/inn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

