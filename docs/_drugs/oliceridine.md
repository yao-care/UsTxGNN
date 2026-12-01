---
layout: default
title: Oliceridine
parent: Model Prediction Only (L5)
nav_order: 987
evidence_level: L5
indication_count: 4
monitor_inn: "OLICERIDINE"
predicted_indications: ["insomnia (disease)", "migraine disorder", "irritable bowel syndrome", "neurocirculatory asthenia"]
last_modified_at: 2026-11-24
description: "Oliceridine: predicted new indication Insomnia (evidence level L5). Approved use: Not stated in the data compiled for this report"
---

# Oliceridine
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

## Oliceridine: From Acute Pain Management to Insomnia
{: .text-alpha }

## One-Sentence Summary

Oliceridine is a G protein-biased mu-opioid receptor agonist given by injection, and it was developed for acute pain. The TxGNN model predicts it may be effective for **insomnia**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction is therefore based on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the US license record has no indication text) |
| Predicted New Indication | Insomnia |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| US Market Status | Not marketed (licenses canceled: 1 of 1) |
| Number of FDA Applications | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for oliceridine: "Oliceridine is a full opioid agonist and is relatively selective for the mu-opioid receptor. The principal therapeutic action of oliceridine is analgesia. Like all full opioid agonists, there is no ceiling effect to analgesia for oliceridine." ([DailyMed: Olinvyk (oliceridine) prescribing information, Trevena, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ce167984-8b9d-40b7-84ce-d0f33fff1eaa), label version 2025-12-31; accessed 2026-11-19.) Based on known information, oliceridine is a G protein-biased mu-opioid receptor agonist, and its use is in acute pain. Opioids can cause sedation, so a link to sleep is conceivable.

That link is weak. Opioids generally disrupt sleep architecture by reducing slow-wave and REM sleep. They also carry risks of tolerance, dependence, and respiratory depression. The high score (0.9979) is a TxGNN model (deep learning) prediction only. No clinical or mechanistic evidence supports it, and the link cannot be verified.

<!-- review:begin us-lic-20261201s-oliceridine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "and the link cannot be verified. The product's US market status is also "cancelled only"." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-oliceridine-1 -->

**Other predicted indications (all L5, Hold):**

| Rank | Predicted Indication | TxGNN Score | Assessment |
|------|------|------|------|
| 2 | Migraine disorder | 0.9916 | Opioids are sometimes used as rescue therapy, but guidelines generally discourage them because of medication-overuse headache, limited efficacy, and dependence risk. Any advantage of a biased agonist is speculative. |
| 3 | Irritable bowel syndrome | 0.9907 | Some class-level plausibility exists, since eluxadoline, a mixed opioid receptor modulator, is approved for IBS-D. However, oliceridine is a systemic IV agent, and opioid-induced constipation and GI dysfunction argue against its use. |
| 4 | Neurocirculatory asthenia | 0.9905 | This is a poorly defined functional or anxiety-related condition with no established opioid therapy and no supported mechanistic pathway. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA210730 | OLINVYK | TREVENA | Solution; intravenous | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

**Drug Interactions:** The interaction check returned 100 interacting drugs. The first 20 returned include the following.

- **Major:** alvimopan, bupropion, aprepitant, morphine, dexamethasone, lorcaserin, clarithromycin, dolasetron, eliglustat
- **Moderate:** famotidine, hyoscyamine, loperamide, atropine, bisacodyl, glycopyrronium, cimetidine, picosulfuric acid, polyethylene glycol (3350 with electrolytes), dicyclomine, dronabinol

Interactions with other opioids (morphine) and with CYP-affecting drugs (clarithromycin, bupropion) deserve particular attention. For other safety information, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All four predictions rest on model scores alone, with no registered trials and no publications. The mechanistic rationale is weak or contradicted for each one, for example opioid disruption of sleep and opioid-induced GI dysfunction. The safety and mechanism data are incomplete.

<!-- review:begin us-lic-20261201s-oliceridine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The only US license is cancelled, and the safety and mechanism data are incomplete." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-oliceridine-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data (MOA)
- Preclinical or observational evidence linking biased mu-opioid agonism to the predicted indication
- Review of the US status of NDA210730 and its implications for supply
- An assessment of whether an IV-only product can fit chronic or outpatient conditions such as insomnia, migraine, and IBS

<!-- review:begin us-lic-20261201s-oliceridine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Review of the cancelled status of NDA210730 and its implications for supply" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-oliceridine-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Olinvyk (oliceridine) prescribing information, Trevena, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ce167984-8b9d-40b7-84ce-d0f33fff1eaa) |
| 2026-12-01 | “cancelled only” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “only license cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “cancelled status” → US status | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

