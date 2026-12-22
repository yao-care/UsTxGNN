---
layout: default
title: Tubocurarine Chloride
parent: Model Prediction Only (L5)
nav_order: 1329
evidence_level: L5
indication_count: 1
drugbank_id: DB01199
monitor_inn: "Tubocurarine"
predicted_indications: ["irritable bowel syndrome"]
last_modified_at: 2026-12-19
description: "Tubocurarine Chloride: predicted new indication Irritable bowel syndrome (evidence level L5). In the US: 4 FDA applications (0 active), plus 6 OTC monograph/unapproved NDC listings"
---

# Tubocurarine Chloride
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

## Tubocurarine Chloride: Irritable bowel syndrome
{: .text-alpha }

## One-Sentence Summary

Tubocurarine chloride is a non-depolarizing neuromuscular blocker given by injection.
The TxGNN model predicts it may be relevant to **irritable bowel syndrome**,
but there are currently **no clinical trials** and **no publications** in the compiled data supporting this direction, so the prediction rests on the computational score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Irritable bowel syndrome |
| TxGNN Prediction Score | 0.9931 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 4; OTC monograph / unapproved listings: 6) |
| Number of FDA Applications | 4 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of tubocurarine chloride as: Muscle-type nicotinic acetylcholine receptor antagonist ([ChEMBL CHEMBL3989821 (tubocurarine chloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989821), CC BY-SA 3.0; accessed 2026-12-19.) From general pharmacology, tubocurarine competitively blocks nicotinic acetylcholine receptors at the motor endplate. It also has some ganglionic blocking activity and can release histamine.

A speculative link to irritable bowel syndrome would be modulation of cholinergic signaling in enteric neurons, or of gut motility through ganglionic nicotinic receptors. No mechanistic, preclinical or clinical data were found to support this idea, and the high score is a computational prediction only.

The drug's pharmacology also fits poorly with this condition. Systemic paralysis, low blood pressure from ganglionic blockade and histamine release, the need for ventilatory support, and parenteral-only administration are hard to justify for a chronic, functional, non-life-threatening condition such as irritable bowel syndrome.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA089442 | TUBOCURARINE CHLORIDE | QUAD PHARMS | Injectable; injection | Discontinued in Drugs@FDA |
| NDA005657 | TUBOCURARINE CHLORIDE | BRISTOL MYERS SQUIBB | Injectable; injection | Discontinued in Drugs@FDA |
| NDA006095 | TUBOCURARINE CHLORIDE | HOSPIRA | Injectable; injection | Discontinued in Drugs@FDA |
| NDA006325 | TUBOCURARINE CHLORIDE | LILLY | Injectable; injection | Discontinued in Drugs@FDA |
| NDC 0220-1619 | Curare | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (evidence level L5), and the drug's pharmacology is poorly aligned with a chronic functional gut condition. The high TxGNN score alone is not enough to proceed.

**To proceed, the following is needed:**
- Mechanism-of-action data for the drug
- Package insert warnings and contraindications, which are required for any safety screening
- Preclinical or clinical evidence that directly studies irritable bowel syndrome
- An assessment of route compatibility, since the drug is only available as an injection

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data for this drug is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3989821 (tubocurarine chloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989821) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

