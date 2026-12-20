---
layout: default
title: Iobenguane I-123
parent: Model Prediction Only (L5)
nav_order: 909
evidence_level: L5
indication_count: 4
drugbank_id: DB06704
monitor_inn: "Iobenguane"
predicted_indications: ["hypotensive disorder", "multiple system atrophy", "variably protease-sensitive prionopathy", "postural orthostatic tachycardia syndrome"]
last_modified_at: 2026-12-20
description: "Iobenguane I-123: predicted new indication Hypotensive disorder (evidence level L5). In the US: 2 FDA applications (1 active)"
---

# Iobenguane I-123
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

## Iobenguane I-123: Hypotensive disorder
{: .text-alpha }

## One-Sentence Summary

Iobenguane I-123 is a radiolabeled norepinephrine analog used as a diagnostic imaging agent.
The TxGNN model predicts a link to **hypotensive disorder**, but there are **no registered clinical trials** and only **2 indirect publications** (both reviews), so the evidence is weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotensive disorder |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 2) |
| Authorization Number | 2 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for iobenguane i-123: "Iobenguane is similar in structure to the antihypertensive drug guanethedine and to the neurotransmitter norepinephrine (NE). Iobenguane is, therefore, largely subject to the same uptake and accumulation pathways as NE. Iobenguane is taken up by the NE transporter in adrenergic nerve terminals and stored in the presynaptic storage vesicles." ([DailyMed: Adreview (iobenguane i-123) prescribing information, Medi-Physics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c89d3ecc-4f4c-4566-8808-79152344194d), label version 2024-01-10; accessed 2026-12-20.) Based on general knowledge, iobenguane (MIBG) is a norepinephrine analog taken up by the norepinephrine transporter into sympathetic nerve terminals. The I-123 form is an imaging tracer. It has no pressor or blood-pressure-raising activity and is not expected to treat low blood pressure.

The only plausible connection is diagnostic. Scintigraphy with this tracer can assess cardiac sympathetic innervation, which may help distinguish neurogenic orthostatic hypotension from other causes. The high TxGNN score most likely reflects proximity to adrenergic pathways in the model's network, not a therapeutic effect.

The two retrieved publications are indirect: one review on orthostatic hypotension in Parkinson's disease and one on the surgical management of pheochromocytoma, where hemodynamic instability is a concern. Neither studies this drug in hypotensive disorder. Because no cited study directly addresses the predicted disease, the evidence level is L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11482743](https://pubmed.ncbi.nlm.nih.gov/11482743/) | 2001 | Review | Drugs & Aging | Pathophysiology and management of orthostatic hypotension in Parkinson's disease; dopaminergic drugs and autonomic failure both contribute. Indirect support only. |
| [2666677](https://pubmed.ncbi.nlm.nih.gov/2666677/) | 1989 | Review | Journal of the National Medical Association | Advances in surgical management of pheochromocytoma, including diagnosis and perioperative monitoring. Indirect support only. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA022290 | ADREVIEW | GE HEALTHCARE | Solution; intravenous | Valid |
| ANDA213637 | IOBENGUANE I-123 | BWXT MEDCL | Solution; intravenous | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score and two indirect reviews. The drug is a diagnostic tracer with no therapeutic action on blood pressure, so any role in hypotensive disorder would be diagnostic rather than a treatment.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications
- Mechanism of action data (e.g., from DrugBank)
- Dedicated diagnostic-accuracy studies of cardiac MIBG imaging in neurogenic orthostatic hypotension
- Clarification of whether a diagnostic-use claim, rather than a therapeutic one, is the intended goal

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Adreview (iobenguane i-123) prescribing information, Medi-Physics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c89d3ecc-4f4c-4566-8808-79152344194d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

