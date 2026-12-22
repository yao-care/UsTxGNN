---
layout: default
title: Doxylamine Succinate
parent: Model Prediction Only (L5)
nav_order: 642
evidence_level: L5
indication_count: 1
drugbank_id: DB00366
monitor_inn: "Doxylamine"
predicted_indications: ["nasal cavity disease"]
last_modified_at: 2026-12-19
description: "Doxylamine Succinate: predicted new indication Nasal cavity disease (evidence level L5). In the US: 16 FDA applications (8 active), plus 395 OTC monograph/unapproved NDC listings"
---

# Doxylamine Succinate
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

## Doxylamine Succinate: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Doxylamine succinate is a first-generation antihistamine that is marketed in the United States as a single-ingredient product and in combination with pyridoxine.
The TxGNN model predicts it may be useful for **nasal cavity disease**, but **no clinical trials and no publications** were found in the data compiled for this report to support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9936 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 16; OTC monograph / unapproved listings: 395) |
| Number of FDA Applications | 16 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of doxylamine succinate as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL1200392 (doxylamine succinate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200392), CC BY-SA 3.0; accessed 2026-12-19.) Based on drug class, doxylamine is a first-generation ethanolamine H1-receptor antagonist with strong anticholinergic activity.

Blocking histamine effects could reduce sneezing, itching and watery nasal discharge, and the anticholinergic action could dry nasal secretions. This makes symptom relief plausible in allergic or inflammatory rhinitis.

This reasoning comes from class pharmacology and the model score only, and it cannot be checked against drug-specific data. "Nasal cavity disease" is also a very broad term covering allergic rhinitis, sinusitis, polyps, tumours and structural disorders. An antihistamine would not be relevant to all of them. The prediction should therefore be treated as a hypothesis, not as an established use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040167 | DOXYLAMINE SUCCINATE | PERRIGO | Tablet; oral | Valid |
| ANDA040564 | DOXYLAMINE SUCCINATE | LNK | Tablet; oral | Valid |
| NDA018066 | UNISOM | CHATTEM | Tablet; oral | Valid |
| ANDA205811 | DOXYLAMINE SUCCINATE AND PYRIDOXINE HYDROCHLORIDE | ACTAVIS LABS FL INC | Tablet, delayed release; oral | Valid |
| ANDA208518 | DOXYLAMINE SUCCINATE AND PYRIDOXINE HYDROCHLORIDE | PH HEALTH | Tablet, delayed release; oral | Valid |

Showing 5 of 411 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Of 16 licences in the local records, 8 are valid (3 single-ingredient, 5 combination with pyridoxine) and 8 are cancelled. Only the single-ingredient licences are listed above; the combination licences describe the combination product and are not used here to characterise the single-ingredient drug.

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9936), but there are no clinical trials or publications on nasal cavity disease, so the evidence level is L5. The mechanistic argument rests on drug class only, and the disease term is too broad to judge.

**To proceed, the following is needed:**
- Narrow the target to a specific condition (for example, allergic rhinitis) and review clinical and literature evidence for it
- Mechanism of action data for doxylamine succinate
- FDA package insert warnings and contraindications for the single-ingredient products
- Consideration of the known sedating and anticholinergic effects of first-generation antihistamines when assessing benefit and risk

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200392 (doxylamine succinate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200392) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

