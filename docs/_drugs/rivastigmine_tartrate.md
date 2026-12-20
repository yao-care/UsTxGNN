---
layout: default
title: Rivastigmine Tartrate
parent: Model Prediction Only (L5)
nav_order: 1321
evidence_level: L5
indication_count: 1
drugbank_id: DB00989
monitor_inn: "Rivastigmine"
predicted_indications: ["glaucoma"]
last_modified_at: 2026-12-20
description: "Rivastigmine Tartrate: predicted new indication Glaucoma (evidence level L5). In the US: 12 FDA applications (8 active)"
---

# Rivastigmine Tartrate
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

## Rivastigmine Tartrate: Glaucoma
{: .text-alpha }

## One-Sentence Summary

Rivastigmine tartrate is a cholinesterase inhibitor that is marketed in the United States as single-ingredient capsule and solution products.
The TxGNN model predicts it may be effective for **glaucoma**, but the supporting evidence is limited to **0 clinical trials** and **3 publications** (one animal study and two reviews), so this remains an early-stage hypothesis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Glaucoma |
| TxGNN Prediction Score | 0.9927 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 12) |
| Authorization Number | 12 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for rivastigmine tartrate: "Although the precise mechanism of action of rivastigmine is unknown, it is thought to exert its therapeutic effect by enhancing cholinergic function. This is accomplished by increasing the concentration of acetylcholine through reversible inhibition of its hydrolysis by cholinesterase." ([DailyMed: rivastigmine tartrate prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=39aadc39-0f4f-44f7-88de-83a0ea2ac332), label version 2026-11-23; accessed 2026-12-20.) Based on general drug-class knowledge, rivastigmine is a pseudo-irreversible inhibitor of acetylcholinesterase (and butyrylcholinesterase). Inhibiting these enzymes raises acetylcholine levels and prolongs cholinergic stimulation.

In the eye, cholinergic stimulation of the ciliary muscle and trabecular meshwork increases aqueous humor outflow and lowers intraocular pressure (IOP). Miotic agents such as pilocarpine and physostigmine work in a similar way. This gives the glaucoma prediction a plausible mechanistic basis.

The evidence is still thin. A 2000 rabbit study reported that topical rivastigmine lowered IOP in normotensive animals, and reviews discuss cholinergic agents and cholinesterase inhibitors in IOP control. No human efficacy or safety data in glaucoma were found. The high TxGNN score is a computational prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10673128](https://pubmed.ncbi.nlm.nih.gov/10673128/) | 2000 | Preclinical animal study (rabbit, topical) | J Ocul Pharmacol Ther | Topical rivastigmine, a selective acetylcholinesterase inhibitor, lowered intraocular pressure in normotensive rabbits |
| [39130374](https://pubmed.ncbi.nlm.nih.gov/39130374/) | 2024 | Review | Front Mol Biosci | Reviews cholinergic agents for IOP reduction using systems genetics, molecular modeling and in vivo perspectives; notes systemic cholinergic adverse effects limit current M3 agonists |
| [27967267](https://pubmed.ncbi.nlm.nih.gov/27967267/) | 2017 | Review | Expert Opin Ther Pat | Patent review of acetylcholinesterase inhibitors and reactivators; mentions mild AChE inhibition as therapeutically relevant in Alzheimer's disease, myasthenia gravis and glaucoma |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077129 | RIVASTIGMINE TARTRATE | WATSON LABS | Capsule; oral | Valid |
| ANDA077130 | RIVASTIGMINE TARTRATE | DR REDDYS LABS INC | Capsule; oral | Valid |
| ANDA090879 | RIVASTIGMINE TARTRATE | ORBION PHARMS | Capsule; oral | Valid |
| ANDA091689 | RIVASTIGMINE TARTRATE | ALEMBIC PHARMS LTD | Capsule; oral | Valid |
| ANDA203148 | RIVASTIGMINE TARTRATE | MACLEODS PHARMS LTD | Capsule; oral | Valid |

Showing 5 of 12 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. Ocular safety of topical or ocular use (for example miosis, ciliary spasm, and possible effects with chronic use) and the systemic tolerability of the existing formulations have not been addressed by the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support for glaucoma is one rabbit study and two reviews, with no human data and no registered trials. The high TxGNN score is not enough on its own to justify moving forward.

**To proceed, the following is needed:**
- Mechanism of action data from a curated source such as DrugBank
- Package insert warnings and contraindications
- Ocular formulation and route feasibility, since the marketed products are oral or systemic
- Further preclinical work on IOP lowering and ocular safety, followed by early human studies if results are favorable

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: rivastigmine tartrate prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=39aadc39-0f4f-44f7-88de-83a0ea2ac332) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

