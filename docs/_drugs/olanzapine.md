---
layout: default
title: Olanzapine
parent: Model Prediction Only (L5)
nav_order: 985
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "OLANZAPINE"
predicted_indications: ["benign paroxysmal torticollis of infancy", "agoraphobia"]
description: "Olanzapine: predicted new indication Benign paroxysmal torticollis of infancy (evidence level L5). In the US: 57 FDA applications (43 active)"
---

# Olanzapine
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

## Olanzapine: Benign paroxysmal torticollis of infancy
{: .text-alpha }

## One-Sentence Summary

Olanzapine is an antipsychotic originally used for schizophrenia, bipolar disorder, depressive disorders and anxiety disorders.
The TxGNN model predicts it may be effective for **benign paroxysmal torticollis of infancy**, but there are **0 clinical trials** and **0 publications** supporting this prediction, so it rests on the model score alone.
Two other predictions, agoraphobia (6 publications) and dysthymic disorder (5 publications), have more supporting literature and are summarised in the closing section.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Benign paroxysmal torticollis of infancy |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 43 of 57) |
| Number of FDA Applications | 57 (active: 43) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for olanzapine: "The mechanism of action of olanzapine, in the listed indications, is unclear. However, the efficacy of olanzapine in schizophrenia could be mediated through a combination of dopamine and serotonin type 2 (5HT 2 ) antagonism." ([DailyMed: Weltruza (olanzapine) prescribing information, Teva Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a23e99c7-fb76-46d2-95af-e03d5a4d1f2c), label version 2026-10-26; accessed 2026-11-19.) Olanzapine is known as a multi-receptor antagonist (dopamine D2, serotonin 5-HT2A, histamine H1 and muscarinic receptors), but this was not confirmed in the data compiled for this report, so no mechanistic validation is possible here.

Benign paroxysmal torticollis of infancy is a rare, self-limiting childhood disorder. It is thought to belong to the migraine spectrum and has been linked to channelopathies (for example, CACNA1A). No established mechanistic link exists between olanzapine's receptor profile and this condition.

There is also a safety concern in the opposite direction. Antipsychotics can cause dystonic reactions and extrapyramidal effects, which could mimic or worsen torticollis in infants. The very high score (0.9954) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so it should be treated with caution.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

No approved-indication text was available.

<!-- review:begin us-lic-20261106-olanzapine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 10 US records are cancelled generic applications. No approved-indication text was available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-olanzapine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076133 | OLANZAPINE | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA076255 | OLANZAPINE | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA076534 | OLANZAPINE | DR REDDYS LABS LTD | Tablet, orally disintegrating; oral | Valid |
| ANDA077243 | OLANZAPINE | BARR LABS INC | Tablet, orally disintegrating; oral | Valid |
| ANDA078109 | OLANZAPINE | STRIDES PHARMA INTL | Tablet, orally disintegrating; oral | Valid |

Showing 5 of 57 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-related cautions (from the knowledge graph, not label text):** The knowledge graph links olanzapine to contraindication or caution signals in the following groups. This is not package-insert wording.
  - Cardiovascular and circulatory: orthostatic hypotension, postural orthostatic tachycardia syndrome, hypotensive disorder, multiple system atrophy, stroke and cerebrovascular disorders, cerebral infarction, myocardial infarction, coronary thrombosis
  - Metabolic: diabetes mellitus, hyperglycemia, diabetic ketoacidosis, hyperlipidemia, familial hyperlipidemia, hypertriglyceridemia, obesity disorders
  - Liver and gallbladder: liver failure, liver disease, cirrhosis, gallbladder disease
  - Blood: neutropenia, agranulocytosis, blood coagulation disease
  - Other: epilepsy, benign prostatic hyperplasia, female breast carcinoma, bipolar disorder and major affective disorder
- **Drug Interactions:** 100 interactions were found. The ones listed here are examples only.
  - Major: bupropion, morphine, potassium citrate
  - Moderate (examples): acarbose, famotidine, epinephrine, metformin, clarithromycin, atropine, loperamide
- **Specific concern for this prediction:** Risk of dystonic and extrapyramidal reactions in infants.

For package-insert warnings and contraindications, please refer to the current labelling, as these were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no clinical trials, no literature and no plausible mechanistic link. The condition affects infants, and the drug may cause dystonic reactions that could worsen the symptoms.

<!-- review:begin us-lic-20261106-olanzapine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is also currently marketed in the US, with 10 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-olanzapine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data for olanzapine, and any biological rationale linking it to this condition
- FDA package-insert warnings and contraindications, especially for paediatric use
- Any clinical or preclinical evidence in this condition (none was found)

**Note on the other predictions:**
- **Agoraphobia (score 0.9947, evidence level L3):** The evidence includes a 12-week open-label trial of olanzapine augmentation in SSRI-resistant panic disorder (31 patients; PMID 16415705), two case reports and two systematic reviews. There is no randomised evidence, and agoraphobia outcomes are not separated from panic disorder. This is best treated as a research question.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 10 US records are cancelled generic applications" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Weltruza (olanzapine) prescribing information, Teva Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a23e99c7-fb76-46d2-95af-e03d5a4d1f2c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

