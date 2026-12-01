---
layout: default
title: Levodopa
parent: Model Prediction Only (L5)
nav_order: 854
evidence_level: L5
indication_count: 1
monitor_inn: "LEVODOPA"
predicted_indications: ["Rasmussen subacute encephalitis"]
last_modified_at: 2026-11-24
description: "Levodopa: predicted new indication Rasmussen subacute encephalitis (evidence level L5). Approved use: Parkinson disease and related parkinsonian syndromes"
---

# Levodopa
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

## Levodopa: From Parkinson Disease to Rasmussen Subacute Encephalitis
{: .text-alpha }

## One-Sentence Summary

Levodopa is a dopamine precursor, originally used to treat Parkinson disease and related parkinsonian syndromes.
The TxGNN model predicts it may be effective for **Rasmussen subacute encephalitis**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Parkinson disease and related parkinsonian syndromes |
| Predicted New Indication | Rasmussen subacute encephalitis |
| TxGNN Prediction Score | 0.9906 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 29 of 51; OTC monograph / unapproved listings: 19) |
| Number of FDA Applications | 51 (active: 29) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for levodopa: "Levodopa, the metabolic precursor of dopamine, crosses the blood-brain barrier and presumably is converted to dopamine in the brain. This is thought to be the mechanism whereby levodopa relieves symptoms of Parkinson's disease." ([DailyMed: Inbrija (levodopa) prescribing information, Merz Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=077c0f39-a3a2-4b2b-a184-09131889dcfb), label version 2026-07-20; accessed 2026-11-19.) Based on known information, levodopa is a dopamine precursor that acts on dopaminergic signaling in the nigrostriatal pathway. Its efficacy in Parkinson disease and related parkinsonian syndromes is established.

Rasmussen encephalitis is a rare, chronic, unilateral inflammatory brain disease. It is thought to be driven by T-cell-mediated (cytotoxic CD8+) neuroinflammation with astrocyte and neuronal loss. It presents with intractable focal seizures, progressive hemiparesis and cognitive decline. **No direct mechanistic link between the two has been established.**

Possible indirect overlap is limited to dopaminergic modulation of neuroinflammation, or to the treatment of secondary movement abnormalities such as hemiparkinsonism or dystonia. This is speculative and unsupported by data. The high score (0.9906) is likely driven by network proximity to the parkinsonism-related original indications (for example, hemiparkinsonism-hemiatrophy syndrome). It should not be read as clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The main ones are shown below.

<!-- review:begin us-lic-20261106-levodopa-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The data compiled for this report list 12 authorizations, all with cancelled status and no approved indication text. The main ones are shown below." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-levodopa-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA209184 | INBRIJA | MERZ | Powder; inhalation | Valid |
| ANDA073589 | CARBIDOPA AND LEVODOPA | DR REDDYS LABS SA | Tablet; oral | Valid |
| ANDA073607 | CARBIDOPA AND LEVODOPA | DR REDDYS LABS SA | Tablet; oral | Valid |
| ANDA073618 | CARBIDOPA AND LEVODOPA | DR REDDYS LABS SA | Tablet; oral | Valid |
| ANDA074260 | CARBIDOPA AND LEVODOPA | ACTAVIS ELIZABETH | Tablet; oral | Valid |

Showing 5 of 70 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for label safety information.

- **Disease-level contraindication signals (knowledge graph, not label text)**: The knowledge graph links levodopa to contraindications in several categories:
  - Cardiovascular: myocardial infarction, coronary thrombosis, sudden cardiac arrest, heart conduction disease, orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy
  - Psychiatric: psychotic disorder, schizophreniform disorder, schizoaffective disorder, mental disorder, anxiety disorder, neurotic disorder, dysthymic disorder
  - Glaucoma: open-angle and angle-closure glaucoma
  - Gastrointestinal and hepatic: peptic ulcer disease, gastric ulcer, liver disease, gallbladder disease, diarrheal disease
  - Other: epilepsy, drug-induced dyskinesia, kidney disease, diabetes mellitus, diabetic ketoacidosis, melanoma, hemoglobinopathy

  Epilepsy is particularly relevant here, because seizures are a core feature of Rasmussen encephalitis.
- **Drug Interactions** (100 interactions found; examples from the first 20 records returned):
  - Moderate: epinephrine, ephedrine, bupropion, metronidazole, pyridoxine, iron, metoclopramide, and anticholinergics (atropine, hyoscyamine, methscopolamine, glycopyrronium, dicyclomine, clidinium, mepenzolate)
  - Minor: antacids (aluminum hydroxide, calcium carbonate, magaldrate, magnesium carbonate, magnesium hydroxide, magnesium oxide)

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model (deep learning) score (L5). There are no registered clinical trials or publications, no established mechanistic link, and no mechanism-of-action data. Levodopa also carries a knowledge-graph contraindication signal for epilepsy, the main manifestation of Rasmussen encephalitis.

<!-- review:begin us-lic-20261106-levodopa-2 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US, with 12 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-levodopa-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism-of-action data for levodopa
- A literature and trial search on dopaminergic therapy in Rasmussen encephalitis, and on neuroinflammation more broadly
- Preclinical or mechanistic studies supporting a link to T-cell-mediated neuroinflammation
- Route and formulation compatibility assessment for the new indication
- Clarification of the current US market and regulatory status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The data compiled for this report list 12 authorizations, all with cancelled status and no approved indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 12 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Inbrija (levodopa) prescribing information, Merz Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=077c0f39-a3a2-4b2b-a184-09131889dcfb) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

