---
layout: default
title: Potassium Bicarbonate
parent: Model Prediction Only (L5)
nav_order: 1067
evidence_level: L5
indication_count: 1
monitor_inn: "POTASSIUM BICARBONATE"
predicted_indications: ["gastroduodenitis"]
last_modified_at: 2026-11-24
description: "Potassium Bicarbonate: predicted new indication Gastroduodenitis (evidence level L5). In the US: no FDA-approved application; 10 OTC monograph/unapproved NDC listings"
---

# Potassium Bicarbonate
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

## Potassium Bicarbonate: Gastroduodenitis
{: .text-alpha }

## One-Sentence Summary

Potassium bicarbonate is an alkalinizing agent and potassium source, originally used for conditions such as potassium deficiency and acid-related upper gastrointestinal disorders (peptic ulcer disease, GERD, esophagitis, dyspepsia).
The TxGNN model predicts it may be effective for **gastroduodenitis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gastroduodenitis |
| TxGNN Prediction Score | 0.9972 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 10) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for potassium bicarbonate: "Intravenous sodium bicarbonate therapy increases plasma bicarbonate, buffers excess hydrogen ion concentration, raises blood pH." ([DailyMed: sodium bicarbonate prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b50c858a-00c8-4cb2-ad73-8797f19e656d), label version 2026-08-14; accessed 2026-11-19.) Based on known information, potassium bicarbonate is an alkalinizing agent and a potassium source. Its listed original indications include several upper gastrointestinal acid-related conditions, and mechanistically it may be applicable to gastroduodenitis.

Gastroduodenitis (inflammation of the stomach and duodenum) is closely related to peptic ulcer disease, GERD, esophagitis and dyspepsia. A plausible explanation is gastric acid neutralization. However, this is an inference by analogy and has not been verified by any trial or publication.

Because the predicted indication sits so close to the existing indications, it may represent an extension of the existing use rather than a true repurposing. No route-compatibility assessment is available; the only known formulation is an oral effervescent tablet.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0245-5326 | KLOR-Con/EF | Upsher-Smith Laboratories, Inc. | Tablet, effervescent | NDC listing, no FDA application (unapproved drug other) |
| NDC 51801-001 | Effer-K Orange | Nomax Inc. | Tablet, effervescent | NDC listing, no FDA application (unapproved drug other) |
| NDC 51801-005 | Effer-K Lemon Citrus | Nomax Inc. | Tablet, effervescent | NDC listing, no FDA application (unapproved drug other) |
| NDC 51801-006 | Effer-K Cherry Berry | Nomax Inc. | Tablet, effervescent | NDC listing, no FDA application (unapproved drug other) |
| NDC 51801-007 | Effer-K Unflavored | Nomax Inc. | Tablet, effervescent | NDC listing, no FDA application (unapproved drug other) |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (disease associations, not package insert text): congestive heart failure, anuria, atrioventricular block, hyperkalemic periodic paralysis, periodic paralysis, hypoaldosteronism, myotonia congenita. These are consistent with the risk of raising potassium levels.
- **Drug Interactions**: 59 interactions were identified. Of the 20 listed, the main ones are:
  - **Major**: ACE inhibitors (fosinopril, benazepril, captopril, enalapril), angiotensin receptor blockers (olmesartan, valsartan, azilsartan medoxomil, eprosartan), potassium-sparing diuretics and aldosterone antagonists (amiloride, spironolactone, eplerenone). These combinations can raise the risk of hyperkalemia.
  - **Moderate**: NSAIDs (ketorolac, ibuprofen, diclofenac, oxaprozin, bromfenac, diflunisal, etodolac), aliskiren, and drospirenone.

Please refer to the package insert for further safety information, such as warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score (0.9972) but no supporting clinical trials or literature (evidence level L5). There is no mechanism data, and the many interactions with hyperkalemia-related drugs need careful review.

<!-- review:begin us-lic-20261201s-potassium_bicarbonate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The US product is cancelled, there is no mechanism data, and the many interactions" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-potassium_bicarbonate-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (currently a blocking gap for safety screening)
- Detailed mechanism of action data (MOA)
- Literature and trial searches for potassium bicarbonate or alkalinizing agents in gastroduodenitis
- Assessment of whether gastroduodenitis is a true new indication or an extension of existing uses
- Review of the US regulatory status and the hyperkalemia-related interaction risk

<!-- review:begin us-lic-20261201s-potassium_bicarbonate-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Review of the cancelled market status and the hyperkalemia-related interaction risk" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-potassium_bicarbonate-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: sodium bicarbonate prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b50c858a-00c8-4cb2-ad73-8797f19e656d) |
| 2026-12-01 | “US product cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “cancelled market status” → US regulatory status | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

