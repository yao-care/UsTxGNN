---
layout: default
title: Homatropine Hydrobromide
parent: Model Prediction Only (L5)
nav_order: 795
evidence_level: L5
indication_count: 4
drugbank_id: DB11181
monitor_inn: "Homatropine"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "gastroduodenitis", "overactive bladder (disease)"]
last_modified_at: 2026-12-19
description: "Homatropine Hydrobromide: predicted new indication Cauda equina syndrome (evidence level L5). In the US: no FDA application or NDC listing in this data"
---

# Homatropine Hydrobromide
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

## Homatropine Hydrobromide: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Homatropine hydrobromide is an antimuscarinic (anticholinergic) drug. The TxGNN model predicts it may be effective for **cauda equina syndrome**, but the data compiled for this report contain **no clinical trials and no publications** supporting this prediction, so it rests on computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| US Market Status | Not marketed (no license on record) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. Homatropine is generally known as a competitive muscarinic receptor antagonist. Blocking these receptors can reduce involuntary contractions of the bladder detrusor muscle.

This gives a theoretical link to the bladder symptoms that can accompany cauda equina syndrome. However, cauda equina syndrome is a surgical emergency caused by compression of the nerve roots, and its treatment is decompression, not drug therapy. At most, an antimuscarinic could be considered for symptom management of the neurogenic bladder component, not for the underlying disease. The high TxGNN score is a computational prediction only.

### Other predictions listed for this drug

| Rank | Predicted Disease | TxGNN Score | Comment |
|------|------|------|------|
| 2 | obsolete neurogenic bladder (disease) | 0.9975 | Antimuscarinic class rationale is plausible. The disease term is obsolete in the ontology and needs mapping to a current term (neurogenic detrusor overactivity). Better-characterized alternatives exist. |
| 3 | gastroduodenitis | 0.9951 | Antimuscarinics reduce gastric acid secretion and GI spasm, but they have largely been replaced by proton pump inhibitors and H2 blockers. |
| 4 | overactive bladder (disease) | 0.9916 | Muscarinic antagonism underlies first-line therapy, so class-level plausibility is good. No homatropine-specific data on selectivity, dosing or tolerability. |

All of these have evidence level L5 and a Hold recommendation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report. Typical anticholinergic effects to keep in mind for any repurposing effort include dry mouth, constipation, cognitive effects and urinary retention.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no clinical trials or publications for cauda equina syndrome. The condition is treated surgically, and the drug is not currently marketed in the US.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking data gap for safety screening)
- Mechanism of action data from DrugBank
- Any preclinical or clinical evidence that homatropine affects neurogenic bladder symptoms
- A clear clinical rationale for a drug therapy role in cauda equina syndrome, given that treatment is decompression surgery
- If the bladder-related predictions are pursued, mapping the obsolete disease term to a current one and comparison with approved antimuscarinics
## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

