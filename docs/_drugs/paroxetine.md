---
layout: default
title: Paroxetine
parent: Model Prediction Only (L5)
nav_order: 1017
drugbank_id: DB00715
evidence_level: L5
indication_count: 1
monitor_inn: "PAROXETINE"
predicted_indications: ["Ohdo syndrome and variants"]
last_modified_at: 2026-11-24
description: "Paroxetine: predicted new indication Ohdo syndrome and variants (evidence level L5). In the US: 35 FDA applications (23 active)"
---

# Paroxetine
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

## Paroxetine: Ohdo syndrome and variants
{: .text-alpha }

## One-Sentence Summary

Paroxetine is a selective serotonin reuptake inhibitor (SSRI) originally used for anxiety disorders, depression, post-traumatic stress disorder, social phobia and obsessive-compulsive disorder.
The TxGNN model predicts it may be effective for **Ohdo syndrome and variants**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ohdo syndrome and variants |
| TxGNN Prediction Score | 0.9911 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 35) |
| Number of FDA Applications | 35 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for paroxetine: "The mechanism of action of PAXIL CR in the treatment of major depressive disorder (MDD), panic disorder (PD), social anxiety disorder (SAD), and premenstrual dysphoric disorder (PMDD) is unknown, but is presumed to be linked to potentiation of serotonergic activity in the central nervous system resulting from inhibition of neuronal reuptake of serotonin (5-HT)." ([DailyMed: Paxil Cr (paroxetine hydrochloride) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=483bd97f-c4d0-4e23-aaa8-6334f4471e0c), label version 2026-09-30; accessed 2026-11-19.) Based on known information, paroxetine is an SSRI that blocks serotonin reuptake and has also been reported to inhibit GRK2. Its efficacy in depression and anxiety-spectrum disorders is established, but no mechanistic pathway linking it to Ohdo syndrome could be identified from the data compiled for this report.

Ohdo syndrome variants (for example Say-Barber-Biesecker-Young-Simpson syndrome, linked to KAT6B variants, and the Maat-Kievit-Brunner type) are rare neurodevelopmental disorders. They involve intellectual disability, blepharophimosis and hypotonia, and the underlying problem is a chromatin-regulation defect. Nothing in the available data suggests that paroxetine acts on this defect.

The high score most likely reflects proximity in the knowledge network, such as shared neurodevelopmental or psychiatric-symptom associations, rather than disease-modifying biology. At most, any benefit would be symptomatic, such as treating comorbid anxiety or depression, and would not change the underlying syndrome.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075356 | PAROXETINE HYDROCHLORIDE | APOTEX | Tablet; oral | Valid |
| ANDA076618 | PAROXETINE HYDROCHLORIDE | CHARTWELL RX | Tablet; oral | Valid |
| ANDA076968 | PAROXETINE HYDROCHLORIDE | OXFORD PHARMS | Tablet; oral | Valid |
| ANDA077584 | PAROXETINE HYDROCHLORIDE | ZYDUS PHARMS USA | Tablet; oral | Valid |
| ANDA077873 | PAROXETINE HYDROCHLORIDE | AUROBINDO PHARMA USA | Tablet, extended release; oral | Valid |

Showing 5 of 35 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for these.

- **Knowledge-graph contraindication associations** (not label text): epilepsy, bipolar disorder, major affective disorder, liver disease, gallbladder disease, blood coagulation disease, neuroleptic malignant syndrome, inappropriate ADH syndrome, nephrogenic syndrome of inappropriate antidiuresis, serotonin syndrome, drug-induced akathisia, and pathologic fracture (an obsolete term).
- **Drug interactions**: 100 interactions were identified. Examples of those rated Major:
  - Bupropion
  - Lorcaserin
  - Diethylpropion
  - Dolasetron
  - Eliglustat
  - Palonosetron
  - Phentermine

  Moderate interactions include:
  - Morphine
  - Acetylsalicylic acid (aspirin)
  - Cimetidine
  - Clarithromycin
  - Chlorpropamide
  - Glimepiride
  - Repaglinide

  Of these, aspirin may increase bleeding risk, and several others are serotonergic or affect CYP2D6 metabolism.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The recommendation rests only on a computational prediction score. There are no clinical trials or publications, and no plausible mechanistic link to Ohdo syndrome. The evidence level is L5.

<!-- review:begin us-lic-20261106-paroxetine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, paroxetine is currently marketed in the US, with 10 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-paroxetine-1 -->

**To proceed, the following is needed:**
- Mechanism of action data for paroxetine and a testable biological hypothesis connecting it to KAT6B or chromatin-regulation pathways
- Preclinical evidence in relevant disease models
- Package insert warnings and contraindications, which are a blocking gap for safety screening
- Confirmation of the current US regulatory and market status, and of the route and dosage-form requirements for the proposed use
- A clear definition of the intended benefit (for example, treating comorbid anxiety or depression versus modifying the disease)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Paxil Cr (paroxetine hydrochloride) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=483bd97f-c4d0-4e23-aaa8-6334f4471e0c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

