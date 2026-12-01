---
layout: default
title: Risperidone
parent: Model Prediction Only (L5)
nav_order: 1128
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "RISPERIDONE"
predicted_indications: ["gaze palsy, familial horizontal, with progressive scoliosis", "amelocerebrohypohidrotic syndrome", "Phelan-McDermid syndrome", "trichotillomania"]
description: "Risperidone: predicted new indication Gaze palsy, familial horizontal, with progressive scoliosis (evidence level L5). In the US: 56 FDA applications (33 active)"
---

# Risperidone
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

## Risperidone: Gaze palsy, familial horizontal, with progressive scoliosis
{: .text-alpha }

## One-Sentence Summary

Risperidone is an atypical antipsychotic originally used for schizophrenia, bipolar disorder and autism-related irritability.
The TxGNN model predicts it may be effective for **familial horizontal gaze palsy with progressive scoliosis**, a rare genetic disorder.
This prediction currently has **0 clinical trials** and **0 publications** behind it, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gaze palsy, familial horizontal, with progressive scoliosis |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 33 of 56) |
| Number of FDA Applications | 56 (active: 33) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for risperidone: "The mechanism of action of risperidone in schizophrenia is unclear. The drug's therapeutic activity in schizophrenia could be mediated through a combination of dopamine Type 2 (D 2 ) and serotonin Type 2 (5HT 2 ) receptor antagonism." ([DailyMed: Risperdal (risperidone) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7e117c7e-02fc-4343-92a1-230061dfc5e0), label version 2026-10-23; accessed 2026-11-19.) Based on known information, risperidone is an atypical antipsychotic. Its efficacy in schizophrenia, bipolar disorder and autism-related irritability is established, and it is generally understood to act through dopamine D2 and serotonin 5-HT2A receptor antagonism.

The predicted condition is a rare genetic disorder (ROBO3-related) affecting eye movement and spine development. There is no plausible dopaminergic or serotonergic target that links it to risperidone. The high score (rank 6497 in the model's ranking) therefore looks like a computational artefact rather than a real pharmacological signal. No mechanistic link is supported by the data compiled for this report.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Indication text is not recorded. The five listed below are the main ones.

<!-- review:begin us-lic-20261106-risperidone-2 -->

> **Review correction (2026-11-06)**: Originally stated: "10 licenses are valid. Indication text is not recorded for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-risperidone-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076440 | RISPERIDONE | ANI PHARMS | Solution; oral | Valid |
| ANDA076879 | RISPERIDONE | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA077328 | RISPERIDONE | PHARMAZONE | Tablet, orally disintegrating; oral | Valid |
| ANDA077493 | RISPERIDONE | PRINSTON INC | Tablet; oral | Valid |
| ANDA077494 | RISPERIDONE | PH HEALTH | Tablet, orally disintegrating; oral | Valid |

Showing 5 of 56 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for them.

- **Contraindication signals from the knowledge graph** (these are not label text): cardiovascular and cerebrovascular conditions (myocardial infarction, stroke, heart conduction disease, sudden cardiac arrest, orthostatic or hypotensive disorders), metabolic conditions (diabetes mellitus, diabetic ketoacidosis, hyperglycemia, hyperlipidemia, obesity), blood disorders (neutropenia, agranulocytosis), liver and gallbladder disease, epilepsy, and female breast carcinoma.
- **Drug Interactions** (100 interactions found; the main ones are shown):
  - **Major:** bupropion, morphine.
  - **Moderate:** metformin, acarbose, alogliptin, albiglutide, canagliflozin, epinephrine, hydrocortisone, amphotericin B, atropine, hyoscyamine, glycopyrronium, loperamide, lorcaserin, bisacodyl, clidinium, famotidine.
  - **Minor:** ranitidine.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no clinical trials, no literature and no plausible mechanism. Evidence is at L5.

<!-- review:begin us-lic-20261106-risperidone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Evidence is at L5, and all US licenses for risperidone are currently cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-risperidone-1 -->

**To proceed, the following is needed:**
- A mechanistic rationale linking risperidone to ROBO3-related gaze palsy, or preclinical data supporting one.
- Detailed mechanism of action data (MOA).
- Label warnings and contraindications from the FDA package insert.
- Clarification of the regulatory status.
- Consideration of other predictions for this drug, which have more support in the data compiled for this report:
  - **Trichotillomania** has consistent case reports and case series (L3).

<!-- review:begin us-lic-20261106-risperidone-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory status, since the drug is marketed in the US with 10 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-risperidone-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "and all US licenses for risperidone are currently cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "10 licenses are valid. for any of them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Risperdal (risperidone) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7e117c7e-02fc-4343-92a1-230061dfc5e0) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

