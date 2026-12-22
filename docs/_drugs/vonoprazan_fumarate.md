---
layout: default
title: Vonoprazan Fumarate
parent: Model Prediction Only (L5)
nav_order: 1358
evidence_level: L5
indication_count: 8
drugbank_id: DB11739
monitor_inn: "Vonoprazan"
predicted_indications: ["peptic ulcer perforation", "hiatus hernia (disease)", "achlorhydria", "cascade stomach", "Dieulafoy lesion", "gastric dilatation", "pylorospasm", "hemorrhagic duodenitis"]
last_modified_at: 2026-12-19
description: "Vonoprazan Fumarate: predicted new indication Peptic ulcer perforation (evidence level L5). In the US: 4 FDA applications (4 active)"
---

# Vonoprazan Fumarate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Vonoprazan Fumarate: Peptic ulcer perforation
{: .text-alpha }

## One-Sentence Summary

Vonoprazan is a potassium-competitive acid blocker (P-CAB) that suppresses gastric acid secretion.
The TxGNN model predicts it may be relevant to **peptic ulcer perforation**, but **no clinical trials** and **3 publications** were found for this prediction, and none of them studies perforation itself.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Peptic ulcer perforation |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 4) |
| Number of FDA Applications | 4 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for vonoprazan fumarate: "Vonoprazan suppresses basal and stimulated gastric acid secretion at the secretory surface of the gastric parietal cell through inhibition of the H +, K + -ATPase enzyme system in a potassium-competitive manner. Because this enzyme is regarded as the acid (proton) pump within the parietal cell, vonoprazan has been characterized as a type of gastric proton-pump inhibitor, in that it blocks the final step of acid production." ([DailyMed: Voquezna (vonoprazan fumarate) prescribing information, Phathom Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0cc52ac5-77ec-4d66-a770-762a1a960914), label version 2026-07-16; accessed 2026-12-19.) Vonoprazan is known to be a potassium-competitive acid blocker (P-CAB) that provides strong, sustained suppression of gastric acid.

Acid suppression is a mainstay of peptic ulcer treatment and recurrence prevention, so a link between the drug and ulcer disease is plausible. However, perforation is an acute surgical complication. Acid suppression would be adjunctive at most (healing after repair, *H. pylori* eradication, preventing recurrence) and not a treatment for the perforation itself.

The retrieved literature supports vonoprazan in uncomplicated gastric and duodenal ulcer, not in perforation specifically. Because no cited study directly addresses peptic ulcer perforation, the evidence level is capped at L5 (model prediction only).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39294424](https://pubmed.ncbi.nlm.nih.gov/39294424/) | 2024 | Systematic review / meta-analysis | Digestive Diseases and Sciences | Compares vonoprazan with proton pump inhibitors for treating and preventing gastric and/or duodenal ulcers; efficacy in ulcer is described as still controversial. Does not address perforation. |
| [33620586](https://pubmed.ncbi.nlm.nih.gov/33620586/) | 2021 | Guideline | Journal of Gastroenterology | Japanese Society of Gastroenterology peptic ulcer guidelines (2020); cover bleeding ulcers, *H. pylori* eradication, drug-induced ulcers and surgical treatment. |
| [42635735](https://pubmed.ncbi.nlm.nih.gov/42635735/) | 2026 | Guideline | Journal of Gastroenterology | Fourth edition of the Japanese peptic ulcer guidelines; includes conservative therapy for perforation and stenosis. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA215151 | VOQUEZNA | PHATHOM | Tablet; oral | Valid |
| NDA218710 | VOQUEZNA | PHATHOM PHARMACEUTICALS INC | Tablet; oral | Valid |
| NDA215153 | VOQUEZNA DUAL PAK | PHATHOM | Capsule, tablet; oral | Valid |
| NDA215152 | VOQUEZNA TRIPLE PAK | PHATHOM | Capsule, tablet, tablet; oral | Valid |

<!-- licenses:end -->

Two further authorizations cover combination packs (VOQUEZNA DUAL PAK and VOQUEZNA TRIPLE PAK). They are not used here to describe the single-ingredient drug.

## Safety Considerations

Please refer to the package insert for safety information.

No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The model score is very high (0.9997), but no trial or publication directly studies vonoprazan in peptic ulcer perforation. Perforation is an acute surgical complication, and acid suppression would only play a supporting role after repair.

**To proceed, the following is needed:**
- Studies or trials that directly examine vonoprazan in patients with perforated peptic ulcer (for example, post-repair healing or recurrence prevention)
- Mechanism of action data from a curated source such as DrugBank
- Package insert warnings and contraindications from the FDA label
- A clear definition of the clinical question (adjunct after surgical repair vs. conservative management)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Voquezna (vonoprazan fumarate) prescribing information, Phathom Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0cc52ac5-77ec-4d66-a770-762a1a960914) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

