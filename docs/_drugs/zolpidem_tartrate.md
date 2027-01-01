---
layout: default
title: Zolpidem Tartrate
parent: Model Prediction Only (L5)
nav_order: 1376
evidence_level: L5
indication_count: 2
drugbank_id: DB00425
monitor_inn: "Zolpidem"
predicted_indications: ["benign paroxysmal torticollis of infancy", "agoraphobia"]
last_modified_at: 2026-12-19
description: "Zolpidem Tartrate: predicted new indication Benign paroxysmal torticollis of infancy (evidence level L5). In the US: 43 FDA applications (18 active)"
---

# Zolpidem Tartrate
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

## Zolpidem Tartrate: Benign paroxysmal torticollis of infancy
{: .text-alpha }

## One-Sentence Summary

Zolpidem tartrate is a sedative-hypnotic that acts on GABA-A receptors and is marketed in the United States in several oral and other dosage forms.
The TxGNN model predicts it may be useful for **benign paroxysmal torticollis of infancy**,
but the data compiled for this report contain **no clinical trials and no publications** supporting this direction.

<!-- review:begin us-lang-20270101-zolpidem_tartrate-1 -->

> **Review correction (2027-01-01)**: Originally stated: "The TxGNN model predicts it may be useful for **良性陣發性斜頸 (benign paroxysmal torticollis of infancy)**," Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-zolpidem_tartrate-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Benign paroxysmal torticollis of infancy |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 18 of 43) |
| Number of FDA Applications | 43 (active: 18) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for zolpidem tartrate: "Zolpidem is a GABA A receptor positive modulator presumed to exert its therapeutic effects in the short-term treatment of insomnia through binding to the benzodiazepine site of α1 subunit containing GABA A receptors, increasing the frequency of chloride channel opening resulting in the inhibition of neuronal excitation." ([DailyMed: Ambien Cr (zolpidem tartrate) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d934da3-bd77-4470-e063-6294a90a64f5), label version 2025-02-07; accessed 2026-12-19.) Based on general pharmacology, zolpidem is a positive allosteric modulator of the GABA-A receptor with selectivity for the alpha-1 subunit, and it is used as a sedative-hypnotic.

Benign paroxysmal torticollis of infancy is a self-limited childhood disorder that belongs to the migraine spectrum and has been linked to channelopathies such as CACNA1A. It usually resolves by early childhood without treatment. No supporting mechanistic link between a GABAergic hypnotic and this condition could be identified, so any rationale is speculative.

The high TxGNN score is a computational prediction only and is not corroborated by trials or literature. Safety is also a major concern: zolpidem is not approved for pediatric use and carries risks of complex sleep behaviors and central nervous system depression in infants.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The local records list 43 licences: 18 are valid single-ingredient licences and 25 are cancelled. Main valid products:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077214 | ZOLPIDEM TARTRATE | PHARMAZONE | Tablet; oral | Valid |
| ANDA077322 | ZOLPIDEM TARTRATE | SANDOZ | Tablet; oral | Valid |
| ANDA077388 | ZOLPIDEM TARTRATE | CHARTWELL MOLECULAR | Tablet; oral | Valid |
| ANDA077903 | ZOLPIDEM TARTRATE | TORRENT PHARMS | Tablet; oral | Valid |
| ANDA078413 | ZOLPIDEM TARTRATE | AUROBINDO PHARMA | Tablet; oral | Valid |

Showing 5 of 43 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials or publications and no identified mechanistic link. Zolpidem's lack of pediatric approval and its sedative risks in infants add substantial concern for a self-limited condition.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological link to this disorder
- Preclinical or clinical evidence that directly studies this disease
- Package insert warnings and contraindications, with a pediatric safety assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ambien Cr (zolpidem tartrate) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d934da3-bd77-4470-e063-6294a90a64f5) |
| 2027-01-01 | The TxGNN model predicts it may be useful for **良性陣發性斜頸 (benign paroxysmal torticollis of infancy)**, | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

