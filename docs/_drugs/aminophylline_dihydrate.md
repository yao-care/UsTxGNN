---
layout: default
title: Aminophylline Dihydrate
parent: Moderate Evidence (L3-L4)
nav_order: 324
evidence_level: L3
indication_count: 9
drugbank_id: DB01223
monitor_inn: "Aminophylline"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "ulerythema ophryogenesis", "Prinzmetal angina", "pulmonary hypertension", "sciatic neuropathy", "hyperthyroidism", "kyphoscoliotic heart disease"]
last_modified_at: 2026-12-19
description: "Aminophylline Dihydrate: predicted new indication Migraine disorder (evidence level L3). In the US: 66 FDA applications (1 active)"
---

# Aminophylline Dihydrate
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **9** 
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

## Aminophylline Dihydrate: Migraine disorder
{: .text-alpha }

## One-Sentence Summary

Aminophylline dihydrate is a methylxanthine drug marketed in the United States in injectable, tablet, solution and other forms.
The TxGNN model predicts it may be useful for **migraine disorder**, with a score of 0.9988.
Support is thin: there are **no registered clinical trials** for this disease and **4 publications**, of which only one is a review directly on aminophylline in pain and migraine, and the rest are case reports or historical articles.

<!-- review:begin us-lang-20270101-aminophylline_dihydrate-1 -->

> **Review correction (2027-01-01)**: Originally stated: "The TxGNN model predicts it may be useful for **偏頭痛 (migraine disorder)**, with a score of 0.9988." Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-aminophylline_dihydrate-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L3 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 66) |
| Number of FDA Applications | 66 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for aminophylline dihydrate: "Theophylline has two distinct actions in the airways of patients with reversible obstruction; smooth muscle relaxation (i.e., bronchodilation) and suppression of the response of the airways to stimuli (i.e., nonbronchodilator prophylactic effects)." ([DailyMed: aminophylline prescribing information, Medical Purchasing Solutions, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=52bbc6cd-4baf-7859-e063-6394a90ac87d), label version 2026-05-26; accessed 2026-12-19.) Based on general pharmacology, aminophylline is a non-selective adenosine receptor antagonist and phosphodiesterase inhibitor.

Adenosine signaling has been linked to trigeminovascular activation and pain modulation. A 2023 review proposes that migraine may involve impaired brain energy metabolism with pathologically high adenosine levels, and that adenosine antagonism with aminophylline could relieve pain, particularly post-dural headache. A case report of hemiplegic migraine triggered by regadenoson (an adenosine A2A agonist) is consistent with adenosine involvement, and a 1995 case report describes "myocardial migraine" attributed to excessive adenosine effect.

This reasoning is hypothesis-generating. It rests on a narrative review and case-level observations, not on controlled studies of aminophylline in migraine patients.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38059379](https://pubmed.ncbi.nlm.nih.gov/38059379/) | 2023 | Review | Pain Management | Proposes that migraine may be driven by high adenosine and impaired brain energy metabolism; aminophylline as an adenosine antagonist may relieve pain, especially post-dural headache |
| [34308528](https://pubmed.ncbi.nlm.nih.gov/34308528/) | 2022 | Case report | J Nucl Cardiol | Hemiplegic migraine episode triggered by regadenoson, suggesting adenosine involvement; methylxanthines such as aminophylline are used to reverse its adverse effects |
| [7728647](https://pubmed.ncbi.nlm.nih.gov/7728647/) | 1995 | Case report | Can J Cardiol | Patient with syndrome X attributed to excessive adenosine effect ("myocardial migraine" without ischemia) |
| [14168418](https://pubmed.ncbi.nlm.nih.gov/14168418/) | 1964 | Historical article | Aggiornamenti clinicoterapeutici | Historical article on headaches; no abstract available |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA087242 | AMINOPHYLLINE | HOSPIRA | Injectable; injection | Valid |
| ANDA081142 | AMINOPHYLLINE | TEVA PARENTERAL | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA084530 | AMINOPHYLLINE | VALE | Tablet, delayed release; oral | Discontinued in Drugs@FDA |
| ANDA084531 | AMINOPHYLLINE | VALE | Tablet, delayed release; oral | Discontinued in Drugs@FDA |
| ANDA084533 | AMINOPHYLLINE | PAL PAK | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 66 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Of 66 licences on record, 1 single-ingredient licence is valid (the injectable product above) and 65 are cancelled.

## Safety Considerations

Please refer to the package insert for safety information. No warning, contraindication or drug-interaction data were available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, and there is a plausible adenosine-based mechanism. However, no clinical trial and no controlled study directly tests aminophylline in migraine, and the literature is one review plus case reports and a historical article. Safety data from the package insert are also missing, so the work cannot move forward yet.

**To proceed, the following is needed:**
- Package insert warnings, contraindications and interaction data (currently missing and blocking)
- Mechanism-of-action data from a curated source such as DrugBank
- Controlled or at least well-designed observational studies of aminophylline in migraine, including post-dural puncture headache as a related setting
- Route and dose assessment, since the only currently valid US licence is an injectable product

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: aminophylline prescribing information, Medical Purchasing Solutions, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=52bbc6cd-4baf-7859-e063-6394a90ac87d) |
| 2027-01-01 | The TxGNN model predicts it may be useful for **偏頭痛 (migraine disorder)**, with a score of 0.9988. | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

