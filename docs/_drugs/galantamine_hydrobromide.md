---
layout: default
title: Galantamine Hydrobromide
parent: Model Prediction Only (L5)
nav_order: 765
evidence_level: L5
indication_count: 9
drugbank_id: DB00674
monitor_inn: "Galantamine"
predicted_indications: ["psychogenic movement disorders", "chronic tic disorder", "primary orthostatic tremor", "benign shuddering attacks", "extrapyramidal and movement disease", "tremor-nystagmus-duodenal ulcer syndrome", "lingual-facial-buccal dyskinesia", "benign paroxysmal tonic upgaze of childhood with ataxia", "acute intermittent porphyria"]
last_modified_at: 2026-12-19
description: "Galantamine Hydrobromide: predicted new indication Psychogenic movement disorders (evidence level L5). In the US: 22 FDA applications (11 active)"
---

# Galantamine Hydrobromide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Galantamine Hydrobromide: Psychogenic movement disorders
{: .text-alpha }

## One-Sentence Summary

Galantamine hydrobromide is a cholinesterase inhibitor with a long record of use in dementia-related care.
The TxGNN model predicts it may be effective for **psychogenic movement disorders**, but the data compiled for this report contain **no clinical trials** and **1 publication** for this disease, and that publication is a case report of a drug-induced movement problem (Pisa syndrome), not a treatment benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Psychogenic movement disorders |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 22) |
| Number of FDA Applications | 22 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for galantamine hydrobromide: "Although the etiology of cognitive impairment in Alzheimer's disease (AD) is not fully understood, it has been reported that acetylcholine-producing neurons degenerate in the brains of patients with Alzheimer's disease. The degree of this cholinergic loss has been correlated with degree of cognitive impairment and density of amyloid plaques (a neuropathological hallmark of Alzheimer's disease). […] Galantamine, a tertiary alkaloid, is a competitive and reversible inhibitor of acetylcholinesterase." ([DailyMed: galantamine prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56f365e5-0a23-4f69-e054-00144ff8d46c), label version 2026-12-03; accessed 2026-12-19.) Galantamine is generally classed as a cholinesterase inhibitor, and the supplied rationale notes that it may also modulate nicotinic receptors. Cholinergic signalling is involved in movement control, which is the only conceivable reason a model might link the drug to movement disorders.

The supporting evidence does not back this link. The only publication tied to this prediction (PMID 18506913) describes galantamine *inducing* Pisa syndrome, with memantine used as an alternative. That is an adverse-effect signal, not a therapeutic one. Cholinesterase inhibition is more likely to cause or worsen abnormal movements than to treat psychogenic ones. The high score of 0.9990 is therefore not corroborated by any clinical or mechanistic evidence in the data compiled for this report.

Other predictions in the same list include chronic tic disorder, primary orthostatic tremor and others. None of these has trials or literature supporting it, and they are not assessed further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18506913](https://pubmed.ncbi.nlm.nih.gov/18506913/) | 2008 | Case report | International Journal of Geriatric Psychiatry | Galantamine-induced Pisa syndrome; memantine proposed as an alternative. This is an adverse-effect report and does not study psychogenic movement disorders. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077589 | GALANTAMINE HYDROBROMIDE | SANDOZ | Tablet; oral | Valid |
| ANDA077593 | GALANTAMINE HYDROBROMIDE | PHARMAZONE | Tablet; oral | Valid |
| ANDA077604 | GALANTAMINE HYDROBROMIDE | YABAO PHARM | Tablet; oral | Valid |
| ANDA077605 | GALANTAMINE HYDROBROMIDE | BARR | Tablet; oral | Valid |
| ANDA078185 | GALANTAMINE HYDROBROMIDE | HIKMA | Solution; oral | Valid |

Showing 5 of 22 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The data show 22 single-ingredient licences, of which 11 are valid and 11 cancelled.

## Safety Considerations

Please refer to the package insert for safety information.

The literature compiled for this report does flag movement-related adverse effects of cholinesterase inhibitors, including galantamine (for example Pisa syndrome). This is directly relevant to any use in movement disorders.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. The single linked publication is a case report of galantamine causing a movement abnormality, and no trials exist for this disease. Under the evidence rules this stays at L5.

**To proceed, the following is needed:**
- Mechanism of action data and a clear mechanistic argument for psychogenic movement disorders
- Package insert warnings and contraindications, which are currently missing
- Any direct clinical or preclinical study of galantamine in psychogenic movement disorders
- A review of the movement-disorder adverse-event signals (Pisa syndrome) before any further development

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: galantamine prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56f365e5-0a23-4f69-e054-00144ff8d46c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

