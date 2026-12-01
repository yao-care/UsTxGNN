---
layout: default
title: Phentermine
parent: Model Prediction Only (L5)
nav_order: 1040
evidence_level: L5
indication_count: 4
monitor_inn: "PHENTERMINE"
predicted_indications: ["hypervitaminosis", "proximal 16p11.2 microdeletion syndrome", "obsolete hypertelorism (disease)", "frontorhiny"]
last_modified_at: 2026-11-24
description: "Phentermine: predicted new indication Hypervitaminosis (evidence level L5). In the US: 103 FDA applications (24 active)"
---

# Phentermine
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

## Phentermine: Hypervitaminosis
{: .text-alpha }

## One-Sentence Summary

Phentermine is a sympathomimetic appetite suppressant, originally used for obesity and related conditions (hypotensive disorder, monogenic obesity).
The TxGNN model predicts it may be effective for **Hypervitaminosis**,
but **0 clinical trials** and **0 publications** currently support this prediction, and no plausible pharmacological rationale has been identified.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypervitaminosis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 24 of 103) |
| Number of FDA Applications | 103 (active: 24) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for phentermine: "Phentermine is a sympathomimetic amine with pharmacologic activity similar to the prototype drugs of this class used in obesity, amphetamine (d- and dll-amphetamine). Drugs of this class used in obesity are commonly known as “anorectics” or “anorexigenics.” It has not been established that the primary action of such drugs in treating obesity is one of appetite suppression since other central nervous system actions, or metabolic effects, may also be involved." ([DailyMed: Lomaira (phentermine hydrochloride) prescribing information, Calvin Scott & Co., Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0718f0f3-77f2-45d7-be12-1ed718c8b806), label version 2026-05-21; accessed 2026-11-19.) Based on known information, phentermine is a sympathomimetic amine that promotes norepinephrine release and suppresses appetite. Its use in obesity is well established.

However, hypervitaminosis results from excess vitamin intake or accumulation, and appetite suppression does not address it. No plausible mechanistic link was identified. The high TxGNN score (0.9957) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should be treated as a hypothesis-generating signal only.

Other predictions from the model fall into two groups:
- **Proximal 16p11.2 microdeletion syndrome** (0.9949): This is an indirect and speculative link. The syndrome is associated with severe early-onset obesity, so symptomatic weight management is conceptually plausible, and this likely reflects the original monogenic obesity indication. The drug would treat only the obesity phenotype, not the underlying genetic disorder. Neurodevelopmental, cardiovascular and psychiatric comorbidities raise safety concerns for a stimulant.
- **Obsolete hypertelorism (disease)** (0.9941) and **frontorhiny** (0.9904): These are craniofacial structural anomalies with no mechanistic link. The first term is obsolete in the ontology, so its prediction may be an artifact.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Five of them are listed below.

<!-- review:begin us-lic-20261106-phentermine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 11 US authorizations for phentermine hydrochloride are cancelled, and no approved indication text is available for them. Five of them are listed below." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-phentermine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040190 | PHENTERMINE HYDROCHLORIDE | ELITE LABS INC | Tablet; oral | Valid |
| ANDA040377 | PHENTERMINE HYDROCHLORIDE | PRINSTON | Tablet; oral | Valid |
| ANDA040526 | PHENTERMINE HYDROCHLORIDE | SUN PHARM INDUSTRIES | Tablet; oral | Valid |
| ANDA040875 | PHENTERMINE HYDROCHLORIDE | KVK TECH | Capsule; oral | Valid |
| ANDA040876 | PHENTERMINE HYDROCHLORIDE | KVK TECH | Tablet; oral | Valid |

Showing 5 of 103 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text)**: Hypertension and hypertensive disorder, congestive heart failure, pulmonary hypertension, cardiovascular and heart disease, heart valve disease, heart conduction disease, sudden cardiac arrest, arteriosclerosis obliterans, psychotic and other mental disorders (schizophreniform and schizoaffective disorder), substance abuse/dependence, type 1 diabetes and diabetic ketoacidosis, glaucoma, hyperthyroidism (Graves disease, thyrotoxicosis), and preeclampsia.
- **Drug Interactions**: 100 interactions were found. Major interactions include **tramadol**, **bupropion** and **methylene blue**. Moderate interactions include other sympathomimetics (phenylephrine, pseudoephedrine, epinephrine, isometheptene), beta-agonists (salbutamol, formoterol, arformoterol), opioids (fentanyl, alfentanil), antidiabetic agents (metformin, pioglitazone, acarbose, alogliptin, albiglutide), amitriptyline, amifampridine and ethanol.

Please refer to the package insert for official warnings and contraindications, as label data was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no clinical trials or literature, and no plausible mechanism links appetite suppression to hypervitaminosis. Its cardiovascular and psychiatric safety profile adds further caution.

<!-- review:begin us-lic-20261106-phentermine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 11 valid licenses, and its cardiovascular and psychiatric safety profile adds further caution." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-phentermine-2 -->

**To proceed, the following is needed:**
- A documented mechanistic rationale for hypervitaminosis (or confirmation that the score only reflects similarities the TxGNN model learned between related diseases, not biological evidence)
- Mechanism of action data for phentermine
- FDA package insert warnings and contraindications for safety screening
- Any supporting preclinical or clinical evidence
- If the 16p11.2 microdeletion syndrome direction is pursued instead, a dedicated cardiovascular and neuropsychiatric safety assessment for a stimulant in that population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 11 US authorizations for phentermine hydrochloride are cancelled, and no approved indication text is available for them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 11 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lomaira (phentermine hydrochloride) prescribing information, Calvin Scott & Co., Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0718f0f3-77f2-45d7-be12-1ed718c8b806) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

