---
layout: default
title: Benzgalantamine
parent: Model Prediction Only (L5)
nav_order: 464
evidence_level: L5
indication_count: 9
drugbank_id: DB00674
monitor_inn: "Galantamine"
predicted_indications: ["psychogenic movement disorders", "chronic tic disorder", "primary orthostatic tremor", "benign shuddering attacks", "extrapyramidal and movement disease", "tremor-nystagmus-duodenal ulcer syndrome", "lingual-facial-buccal dyskinesia", "benign paroxysmal tonic upgaze of childhood with ataxia", "acute intermittent porphyria"]
last_modified_at: 2026-12-20
description: "Benzgalantamine: predicted new indication Psychogenic movement disorders (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Benzgalantamine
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

## Benzgalantamine: Psychogenic movement disorders
{: .text-alpha }

## One-Sentence Summary

Benzgalantamine is an oral, delayed-release prodrug of galantamine, a cholinesterase inhibitor. The TxGNN model predicts it may be useful for **psychogenic movement disorders**. The only supporting publication is **1 case report**, and it describes galantamine *causing* a movement disorder, not treating one. No clinical trials are registered.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Psychogenic movement disorders |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Authorization Number | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for benzgalantamine: "Although the etiology of cognitive impairment in Alzheimer's disease (AD) is not fully understood, it has been reported that acetylcholine-producing neurons degenerate in the brains of patients with Alzheimer's disease. The degree of this cholinergic loss has been correlated with degree of cognitive impairment and density of amyloid plaques (a neuropathological hallmark of Alzheimer's disease). […] Galantamine, a tertiary alkaloid, is a competitive and reversible inhibitor of acetylcholinesterase." ([DailyMed: galantamine prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56f365e5-0a23-4f69-e054-00144ff8d46c), label version 2026-12-03; accessed 2026-12-20.) Benzgalantamine is a prodrug of galantamine, an acetylcholinesterase inhibitor that also modulates nicotinic receptors. Such a drug could in theory shift the balance between cholinergic and dopaminergic signalling in the basal ganglia.

That theory does not clearly support benefit here. The only publication retrieved (PMID 18506913) reports Pisa syndrome, a sustained abnormal posture, induced by galantamine. Cholinergic excess has been proposed as a cause of such movement problems, which points toward harm rather than benefit. The high model score is therefore not backed by clinical data. No study directly examines galantamine or benzgalantamine in psychogenic movement disorders, so the evidence level is L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18506913](https://pubmed.ncbi.nlm.nih.gov/18506913/) | 2008 | Case report | International Journal of Geriatric Psychiatry | Galantamine-induced Pisa syndrome, with memantine discussed as an alternative. The drug caused a movement disorder; it was not used to treat one. No abstract was available. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA218549 | ZUNVEYL | ALPHA COGNITION | Tablet, delayed release; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

Package insert warnings, contraindications and drug interaction data are not available in the data compiled for this report. Please refer to the package insert for safety information.

One signal from the literature is relevant to this prediction. Galantamine has been linked to Pisa syndrome, a dystonic movement disorder, in a published case report (PMID 18506913).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The model score is very high, but the only available evidence is a case report of galantamine causing a movement disorder. No trials or direct studies support benefit in psychogenic movement disorders.

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are currently missing and block safety screening
- Detailed mechanism of action data
- Direct clinical or mechanistic evidence in psychogenic movement disorders
- A review of the cholinergic-excess risk for movement disorders before any further evaluation

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Currently, detailed mechanism of action data for benzgalantamine is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: galantamine prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56f365e5-0a23-4f69-e054-00144ff8d46c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

