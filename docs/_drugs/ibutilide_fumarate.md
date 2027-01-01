---
layout: default
title: Ibutilide Fumarate
parent: Model Prediction Only (L5)
nav_order: 809
evidence_level: L5
indication_count: 2
drugbank_id: DB00308
monitor_inn: "Ibutilide"
predicted_indications: ["rheumatoid arthritis", "nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-12-19
description: "Ibutilide Fumarate: predicted new indication Rheumatoid arthritis (evidence level L5). In the US: 5 FDA applications (2 active)"
---

# Ibutilide Fumarate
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

## Ibutilide Fumarate: Rheumatoid arthritis
{: .text-alpha }

## One-Sentence Summary

Ibutilide fumarate is an injectable antiarrhythmic drug that is marketed in the United States.
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but the data compiled for this report contain **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone.

<!-- review:begin us-lang-20270101-ibutilide_fumarate-1 -->

> **Review correction (2027-01-01)**: Originally stated: "The TxGNN model predicts it may be effective for **rheumatoid arthritis** (類風濕性關節炎), but the data compiled for this report contain **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone." Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-ibutilide_fumarate-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9931 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 5) |
| Number of FDA Applications | 5 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ibutilide fumarate: "CORVERT Injection prolongs action potential duration in isolated adult cardiac myocytes and increases both atrial and ventricular refractoriness in vivo, ie, class III electrophysiologic effects. Voltage clamp studies indicate that CORVERT, at nanomolar concentrations, delays repolarization by activation of a slow, inward current (predominantly sodium), rather than by blocking outward potassium currents, which is the mechanism by which most other class III antiarrhythmics act." ([DailyMed: Corvert (ibutilide fumarate) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2428969a-7431-4e94-9503-ad5c680e2ea4), label version 2024-01-25; accessed 2026-12-19.) Ibutilide is generally described as a class III antiarrhythmic that prolongs cardiac repolarization by blocking the delayed rectifier potassium current (IKr) and promoting a slow inward sodium current.

This is not an established anti-inflammatory or immunomodulatory mechanism, and no mechanistic link to rheumatoid arthritis can be established from the available data. The high TxGNN score (0.9931) is a computational prediction only, with no supporting trials or literature.

There is also a safety concern. Ibutilide is known for a boxed warning on proarrhythmia (torsades de pointes). That would be a significant problem for a chronic inflammatory condition, where long-term therapy and many concomitant medications are the norm.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA204146 | IBUTILIDE FUMARATE | AVET LIFESCIENCES | Injectable; injection | Valid |
| NDA020491 | CORVERT | PFIZER | Injectable; injection | Valid |
| ANDA090240 | IBUTILIDE FUMARATE | LUITPOLD | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA090643 | IBUTILIDE FUMARATE | PHARMOBEDIENT | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA090924 | IBUTILIDE FUMARATE | MYLAN INSTITUTIONAL | Injectable; injection | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. The package insert warnings and contraindications were not available in the data compiled for this report, and no drug interaction records were found.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications and no plausible mechanistic link, so the evidence level is L5. The proarrhythmia risk of ibutilide adds a serious safety hurdle for a chronic condition such as rheumatoid arthritis.

**To proceed, the following is needed:**
- Package insert warnings and contraindications to complete the safety screening
- Mechanism of action data
- Preclinical or mechanistic evidence that links ibutilide to inflammatory pathways in rheumatoid arthritis
- A safety rationale for long-term use given the proarrhythmia risk

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Corvert (ibutilide fumarate) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2428969a-7431-4e94-9503-ad5c680e2ea4) |
| 2027-01-01 | The TxGNN model predicts it may be effective for **rheumatoid arthritis** (類風濕性關節炎), but the data compiled for this report contain **no clinical trials** and **no publications** supporting this direction, so the prediction rests on the model alone. | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

