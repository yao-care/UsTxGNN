---
layout: default
title: Edaravone
parent: Model Prediction Only (L5)
nav_order: 641
evidence_level: L5
indication_count: 2
monitor_inn: "EDARAVONE"
predicted_indications: ["heparin cofactor 2 deficiency", "factor 5 excess with spontaneous thrombosis"]
last_modified_at: 2026-12-23
description: "Edaravone: predicted new indication Heparin cofactor 2 deficiency (evidence level L5). In the US: 10 FDA applications (6 active)"
---

# Edaravone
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

## Edaravone: Heparin cofactor 2 deficiency
{: .text-alpha }

## One-Sentence Summary

Edaravone is a free radical scavenger originally used to treat acute ischemic stroke and amyotrophic lateral sclerosis (ALS).
The TxGNN model predicts it may be effective for **heparin cofactor 2 deficiency**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the computational model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heparin cofactor 2 deficiency |
| TxGNN Prediction Score | 0.9947 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 10) |
| Number of FDA Applications | 10 (active: 6) |
| Recommended Decision | Hold |

A second prediction, **factor 5 excess with spontaneous thrombosis** (score 0.9906), was also generated. It likewise has no supporting trials or literature and is discussed briefly below.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for edaravone: "The mechanism by which edaravone injection exert its therapeutic effect in patients with ALS is unknown." ([DailyMed: edaravone prescribing information, Piramal Critical Care Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19862ae9-d6e1-70e6-e063-6394a90ae749), label version 2025-10-07; accessed 2026-11-19.) Based on known information, edaravone is a free radical scavenger. In ischemic stroke and ALS, it is thought to reduce oxidative stress and endothelial injury.

Heparin cofactor 2 deficiency is a hereditary thrombophilia in which thrombin inhibition (dependent on dermatan sulfate) is reduced. A possible, but unproven, link is that antioxidant and endothelial-protective effects could limit vascular injury associated with thrombosis.

This link is weak. Edaravone does not act on the heparin cofactor 2 / thrombin axis, and no direct mechanistic or clinical data connect the two. The same applies to factor 5 excess with spontaneous thrombosis, a disorder driven by increased coagulation cascade activity (prothrombinase activity), which edaravone is not known to modulate. The high TxGNN scores should be read as computational predictions only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-edaravone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All four authorizations are injectable products and all are currently cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-edaravone-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA215508 | EDARAVONE | HIKMA | Solution; intravenous | Valid |
| ANDA216199 | EDARAVONE | GLAND | Solution; intravenous | Valid |
| ANDA216902 | EDARAVONE | SANDOZ | Solution; intravenous | Valid |
| ANDA218349 | EDARAVONE | ZYDUS PHARMS | Solution; intravenous | Valid |
| NDA215446 | RADICAVA ORS | SHIONOGI | Suspension; oral | Valid |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

No drug-drug interaction records were found, and no contraindication edges were identified in the knowledge graph.

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model score (0.9947), with no clinical trials, no publications, and no direct mechanistic link between edaravone and the heparin cofactor 2 / thrombin axis. In addition, package insert safety data could not be obtained.

<!-- review:begin us-lic-20261106-edaravone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US with all 4 of 4 authorizations valid, and package insert safety data could not be obtained." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-edaravone-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (obtained from the FDA website) to allow safety screening
- Detailed mechanism of action data (e.g., from DrugBank)
- Preclinical or mechanistic studies testing whether edaravone's antioxidant effects influence thrombosis in heparin cofactor 2 deficiency
- Clarification of the reasons for the cancelled US authorizations and the current availability of injectable products
- A route-compatibility assessment for the proposed new indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All four authorizations are injectable products and all are currently cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with all 4 of 4 authorizations valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: edaravone prescribing information, Piramal Critical Care Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19862ae9-d6e1-70e6-e063-6394a90ae749) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

