---
layout: default
title: Esomeprazole Strontium
parent: Model Prediction Only (L5)
nav_order: 754
evidence_level: L5
indication_count: 1
drugbank_id: DB00338
monitor_inn: "Omeprazole"
predicted_indications: ["duodenal obstruction"]
last_modified_at: 2026-12-20
description: "Esomeprazole Strontium: predicted new indication Duodenal obstruction (evidence level L5). In the US: 1 FDA application (0 active)"
---

# Esomeprazole Strontium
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

## Esomeprazole Strontium: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Esomeprazole strontium is a proton pump inhibitor that suppresses gastric acid secretion.
The TxGNN model predicts it may be relevant to **duodenal obstruction**, but the supporting evidence is thin: **1 clinical trial** (terminated, not directly about this condition) and **5 publications** (case reports, reviews and a small cohort) are linked to this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| US Market Status | Not marketed (licenses canceled: 1 of 1) |
| Authorization Number | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for esomeprazole strontium: "Omeprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the H + /K + ATPase enzyme system at the secretory surface of the gastric parietal cell. Because this enzyme system is regarded as the acid (proton) pump within the gastric mucosa, omeprazole has been characterized as a gastric acid-pump inhibitor, in that it blocks the final step of acid production." ([DailyMed: omeprazole prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=205652e1-7fbc-4b6a-bbd6-2fd346d812df), label version 2026-11-17; accessed 2026-12-20.) Esomeprazole is known as a proton pump inhibitor, so it lowers gastric acid output.

A plausible link exists only when duodenal obstruction (stenosis) is secondary to peptic ulcer disease. In that setting, acid suppression may help ulcers heal and reduce inflammatory swelling that narrows the lumen. Obstruction caused by fibrosis, mechanical problems, Crohn's disease or malignancy would not be expected to respond to acid suppression alone.

The high score of 0.9964 is a model output only. No cited study directly tests this drug in duodenal obstruction, and the local product record is cancelled, which further weakens any development rationale.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00557921](https://clinicaltrials.gov/study/NCT00557921) | Phase 3 | Terminated | 5000 | COGENT-1: clopidogrel plus omeprazole vs clopidogrel alone to reduce upper gastrointestinal bleeding and symptomatic ulcer disease in patients also taking aspirin. It does not study duodenal obstruction, and it involves omeprazole rather than esomeprazole. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1475769](https://pubmed.ncbi.nlm.nih.gov/1475769/) | 1992 | Review | Therapeutische Umschau | Diagnosis of peptic ulcer disease; notes imaging for substantial gastric outlet obstruction |
| [9005711](https://pubmed.ncbi.nlm.nih.gov/9005711/) | 1996 | Review | Acta medica portuguesa | Gastroduodenal Crohn's disease with outlet obstruction; omeprazole and prednisolone failed, surgery was needed |
| [7795284](https://pubmed.ncbi.nlm.nih.gov/7795284/) | 1995 | Cohort | The Italian journal of gastroenterology | Duodenal bulb stenosis with ulcer in a teenager; omeprazole alone did not help, while H. pylori eradication cured ulcer and stenosis |
| [9306611](https://pubmed.ncbi.nlm.nih.gov/9306611/) | 1997 | Case report | Surgery today | Duodenal Crohn's disease with persistent gastric outlet obstruction, treated surgically |
| [8165479](https://pubmed.ncbi.nlm.nih.gov/8165479/) | 1994 | Case report | Surgical endoscopy | Giant marginal ulcer after gastroenterostomy, with obstruction among its complications |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA202342 | ESOMEPRAZOLE STRONTIUM | BELCHER | Capsule, delayed release; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no cited study directly tests esomeprazole in duodenal obstruction. The one trial is terminated and addresses a different question, and the literature consists of case reports and reviews in which acid suppression did not resolve the obstruction. The only local product record is cancelled.

**To proceed, the following is needed:**
- Package insert warnings and contraindications
- Mechanism-of-action data
- Studies directly testing acid suppression in ulcer-related duodenal obstruction
- Confirmation of the actual condition studied in NCT00557921
- Assessment of whether the cancelled product status limits development

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: omeprazole prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=205652e1-7fbc-4b6a-bbd6-2fd346d812df) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

