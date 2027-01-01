---
layout: default
title: Modafinil
parent: Model Prediction Only (L5)
nav_order: 938
evidence_level: L5
indication_count: 1
monitor_inn: "MODAFINIL"
predicted_indications: ["insomnia (disease)"]
last_modified_at: 2026-11-24
description: "Modafinil: predicted new indication insomnia (disease) (evidence level L5). In the US: 11 FDA applications (8 active)"
---

# Modafinil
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

## Modafinil: insomnia (disease)
{: .text-alpha }

<!-- review:begin us-lang-20270101-modafinil-2 -->

> **Review correction (2027-01-01)**: Originally stated: "## Modafinil: 失眠 (insomnia (disease))" Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-modafinil-2 -->

## One-Sentence Summary

Modafinil is a wake-promoting agent that is mainly used to reduce excessive daytime sleepiness. The TxGNN model predicts it may be relevant to **insomnia (disease)**, but no study with posted results directly supports this. The evidence level is **L5 (model prediction only)**, and the mechanism argues against benefit, because a wake-promoting drug could make insomnia worse.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | insomnia (disease) |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 11) |
| Number of FDA Applications | 11 (active: 8) |
| Recommended Decision | Hold |

<!-- review:begin us-lang-20270101-modafinil-3 -->

> **Review correction (2027-01-01)**: Originally stated: "Predicted New Indication / 失眠 (insomnia (disease))" Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-modafinil-3 -->

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for modafinil: "The mechanism(s) through which modafinil promotes wakefulness is unknown. Modafinil has wake-promoting actions similar to sympathomimetic agents including amphetamine and methylphenidate, although the pharmacologic profile is not identical to that of the sympathomimetic amines." ([DailyMed: Provigil (modafinil) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0391f182-1958-9fef-a944-53b229ce99e7), label version 2026-09-16; accessed 2026-11-19.) Modafinil is generally understood to be a wake-promoting agent. It inhibits the dopamine transporter and modulates histaminergic, orexinergic and glutamatergic wake circuits. Its established role is to counteract daytime sleepiness, not to start or consolidate sleep.

The high score (0.9985) most likely reflects the drug's closeness to sleep-wake disorders in the model's network, such as narcolepsy, shift work disorder and sleep disturbance in neurological disease. It does not show a plausible therapeutic effect on insomnia itself. A drug that promotes wakefulness could plausibly worsen insomnia, so the mechanistic link is weak. Any real benefit would more likely be limited to daytime sleepiness or to sleep/wake problems secondary to another condition, such as Parkinson's disease.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00124384](https://clinicaltrials.gov/study/NCT00124384) | Phase 4 | Completed | 40 | Modafinil alone or with cognitive behavioural therapy for insomnia, assessing daytime functioning and insomnia severity in primary insomnia. No results are available in the data, so efficacy cannot be confirmed. |
| [NCT00626210](https://clinicaltrials.gov/study/NCT00626210) | Phase 4 | Terminated | 2 | Modafinil for sleep/wake disturbances in older adults. Stopped after only 2 participants, so there are no interpretable data. |

## Literature Evidence

None of the publications below studies modafinil in insomnia directly. They concern related conditions: daytime sleepiness, fatigue, narcolepsy, shift work disorder and Parkinson's disease.

<!-- review:begin us-lic-20261106-modafinil-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The list may be partial; 7 valid single-ingredient licences are recorded, all for oral tablets." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-modafinil-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24312590](https://pubmed.ncbi.nlm.nih.gov/24312590/) | 2013 | Systematic review/meta-analysis | PLoS One | Efficacy and safety of modafinil for fatigue and excessive daytime sleepiness in neurological disorders; earlier trials gave inconsistent results. |
| [18729534](https://pubmed.ncbi.nlm.nih.gov/18729534/) | 2008 | Review | Drugs | Evidence-based review of approved and investigational uses of modafinil, based on randomized placebo-controlled trials. |
| [27010071](https://pubmed.ncbi.nlm.nih.gov/27010071/) | 2016 | Systematic review/meta-analysis | Parkinsonism & Related Disorders | Drug treatments for daytime sleepiness and sleep disorders in Parkinson's disease. |
| [22021174](https://pubmed.ncbi.nlm.nih.gov/22021174/) | 2011 | Review | Movement Disorders | Evidence-based review of treatments for non-motor symptoms of Parkinson's disease. |
| [17181377](https://pubmed.ncbi.nlm.nih.gov/17181377/) | 2006 | Review | Drugs | Burden of shift work sleep disorder and approaches to management. |
| [17060310](https://pubmed.ncbi.nlm.nih.gov/17060310/) | 2006 | Case series | Am J Hosp Palliat Care | Modafinil reduced fatigue in Charcot-Marie-Tooth disease type 1A. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077667 | MODAFINIL | APOTEX | Tablet; oral | Valid |
| ANDA078963 | MODAFINIL | ORBION PHARMS | Tablet; oral | Valid |
| ANDA202566 | MODAFINIL | AUROBINDO PHARMA LTD | Tablet; oral | Valid |
| ANDA202700 | MODAFINIL | ALEMBIC | Tablet; oral | Valid |
| ANDA207196 | MODAFINIL | APPCO | Tablet; oral | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the interaction database searched. Examples at Moderate level include rabeprazole, omeprazole, esomeprazole, dexamethasone, eliglustat, linagliptin and cisapride. Many others, such as hydrocortisone, pioglitazone, aprepitant, cimetidine and clarithromycin, are Minor.

For warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The evidence level is L5. The only completed trial in primary insomnia (NCT00124384) has no posted results, and the other cited studies concern daytime sleepiness or fatigue, not insomnia. Modafinil's wake-promoting mechanism also argues against a benefit in insomnia.

**To proceed, the following is needed:**
- Results from NCT00124384, or a new controlled trial in insomnia
- Detailed mechanism of action data, and an assessment of whether wake promotion could worsen insomnia
- Warnings and contraindications from the package insert, for a formal safety screen

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The list may be partial; 7 valid single-ingredient licences are recorded, all for oral tablets" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Provigil (modafinil) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0391f182-1958-9fef-a944-53b229ce99e7) |
| 2027-01-01 | 失眠 (insomnia (disease)) (evidence level L5). In the US: 11 FDA applications (8 active)" | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |
| 2027-01-01 | ## Modafinil: 失眠 (insomnia (disease)) | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |
| 2027-01-01 | Predicted New Indication / 失眠 (insomnia (disease)) | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

