---
layout: default
title: Omeprazole Magnesium
parent: Model Prediction Only (L5)
nav_order: 1142
evidence_level: L5
indication_count: 1
drugbank_id: DB00338
monitor_inn: "Omeprazole"
predicted_indications: ["duodenal obstruction"]
last_modified_at: 2026-12-20
description: "Omeprazole Magnesium: predicted new indication Duodenal obstruction (evidence level L5). In the US: 12 FDA applications (10 active), plus 1 OTC monograph/unapproved NDC listing"
---

# Omeprazole Magnesium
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

## Omeprazole Magnesium: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Omeprazole magnesium is a proton pump inhibitor that suppresses gastric acid secretion.
The TxGNN model predicts it may be useful for **duodenal obstruction**, but support is weak: **1 clinical trial** (terminated, only indirectly related) and **5 publications** (case reports, reviews and a small observational report) are listed, and none directly studies this disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 12; OTC monograph / unapproved listings: 1) |
| Authorization Number | 12 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for omeprazole magnesium: "Omeprazole belongs to a class of antisecretory compounds, the substituted benzimidazoles, that suppress gastric acid secretion by specific inhibition of the H + /K + ATPase enzyme system at the secretory surface of the gastric parietal cell. Because this enzyme system is regarded as the acid (proton) pump within the gastric mucosa, omeprazole has been characterized as a gastric acid-pump inhibitor, in that it blocks the final step of acid production." ([DailyMed: omeprazole prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=205652e1-7fbc-4b6a-bbd6-2fd346d812df), label version 2026-11-17; accessed 2026-12-20.) Omeprazole is generally known as a proton pump inhibitor, which reduces gastric acid secretion and promotes healing of acid-related ulcers.

A plausible link is limited to a subset of cases: when duodenal narrowing is caused by peptic ulcer disease, acid suppression may promote ulcer healing and reduce inflammatory swelling at the narrowed site. It would not be expected to help fixed fibrotic strictures, malignant obstruction, or Crohn's-related narrowing, which usually need endoscopic dilation or surgery. Any benefit is therefore indirect.

The high TxGNN score (0.9964) is a model output and does not replace clinical evidence.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00557921](https://clinicaltrials.gov/study/NCT00557921) | Phase 3 | Terminated | 5000 | COGENT-1: clopidogrel plus omeprazole (CGT-2168) vs clopidogrel to reduce upper gastrointestinal bleeding and symptomatic ulcer disease in patients on aspirin. Not about duodenal obstruction; terminated early. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9005711](https://pubmed.ncbi.nlm.nih.gov/9005711/) | 1996 | Review (case-based) | Acta Med Port | Gastroduodenal Crohn's disease with gastric outlet obstruction; prednisolone and omeprazole failed, surgery was needed. |
| [1475769](https://pubmed.ncbi.nlm.nih.gov/1475769/) | 1992 | Review | Ther Umsch | Diagnosis of peptic ulcer disease; mentions work-up of gastric outlet obstruction. |
| [7795284](https://pubmed.ncbi.nlm.nih.gov/7795284/) | 1995 | Observational (single case) | Ital J Gastroenterol | Duodenal bulb stenosis with ulcer; 4 months of omeprazole did not change the findings, but *H. pylori* eradication cured the ulcer and stenosis. |
| [9306611](https://pubmed.ncbi.nlm.nih.gov/9306611/) | 1997 | Case report | Surg Today | Duodenal Crohn's disease with persistent gastric outlet obstruction; surgical treatment. |
| [8165479](https://pubmed.ncbi.nlm.nih.gov/8165479/) | 1994 | Case report | Surg Endosc | Giant marginal ulcer after gastroenterostomy, with obstruction as a possible complication. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078878 | OMEPRAZOLE MAGNESIUM | DR REDDYS LABS LTD | Capsule, delayed release; oral | Valid |
| ANDA206582 | OMEPRAZOLE MAGNESIUM | P AND L | Tablet, delayed release; oral | Valid |
| ANDA206877 | OMEPRAZOLE MAGNESIUM | AUROBINDO PHARMA | Tablet, delayed release; oral | Valid |
| ANDA211732 | OMEPRAZOLE MAGNESIUM | HETERO LABS LTD III | Tablet, delayed release; oral | Valid |
| ANDA213201 | OMEPRAZOLE MAGNESIUM | AUROBINDO PHARMA LTD | Capsule, delayed release; oral | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No study in the compiled data directly addresses duodenal obstruction. The only trial is terminated and concerns GI bleeding prevention. The literature consists of case reports and reviews in which omeprazole alone did not resolve the obstruction. The high model score alone is not enough to proceed.

**To proceed, the following is needed:**
- Studies that directly evaluate omeprazole in duodenal obstruction, ideally limited to acid-peptic causes
- Detailed mechanism of action data
- Package insert warnings and contraindications for safety screening
- A clear definition of the target subgroup (e.g., peptic ulcer–related stenosis versus fibrotic or malignant obstruction)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: omeprazole prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=205652e1-7fbc-4b6a-bbd6-2fd346d812df) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

