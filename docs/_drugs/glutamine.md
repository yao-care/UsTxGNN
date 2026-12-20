---
layout: default
title: Glutamine
parent: Model Prediction Only (L5)
nav_order: 850
evidence_level: L5
indication_count: 10
drugbank_id: DB00130
monitor_inn: "L-Glutamine"
predicted_indications: ["drug-induced osteoporosis", "hemorrhagic disease of newborn", "dermatitis", "acrodermatitis chronica atrophicans", "neonatal dermatomyositis", "acne keloid", "severe nonproliferative diabetic retinopathy", "hydroa vacciniforme, familial", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "amyopathic dermatomyositis"]
last_modified_at: 2026-12-20
description: "Glutamine: predicted new indication Drug-induced osteoporosis (evidence level L5). In the US: no FDA-approved application; 14 OTC monograph/unapproved NDC listings"
---

# Glutamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Glutamine: Drug-induced osteoporosis
{: .text-alpha }

## One-Sentence Summary

Glutamine is an amino acid that is marketed in the United States in several non-tablet forms (liquid, solution and spray).
The TxGNN model predicts it may be useful for **drug-induced osteoporosis**, but **no clinical trials and no publications** were found for this disease, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 14) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for glutamine: "The mechanism of action of the amino acid L-glutamine in treating sickle cell disease (SCD) is not fully understood. Oxidative stress phenomena are involved in the pathophysiology of SCD. Sickle red blood cells (RBCs) are more susceptible to oxidative damage than normal RBCs, which may contribute to the chronic hemolysis and vaso-occlusive events associated with SCD." ([DailyMed: l-glutamine prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4d99b233-992f-4adb-aaab-ef0021a3807f), label version 2026-06-10; accessed 2026-12-20.) The prediction cannot be tied to a specific pharmacological pathway. The TxGNN score is very high (0.9998), but a score is only a model output and is not evidence of efficacy.

No mechanistic link between glutamine and drug-induced osteoporosis could be established from the data compiled for this report. Without trials, publications or mechanism data, any argument for this indication would be speculation. The prediction should be treated as a hypothesis to test, not as a supported use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Glutamine products are listed in the US in the following forms: liquid, solution and spray. No individual licence records were available in the data compiled for this report, so no product table is shown.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 63083-7406 | L-Glutamine High 7406 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 63083-6012 | Metab 6012 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 58264-0076 | D-76 | DNA Labs, Inc. | Solution | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 43853-0099 | AKSO N2 Youth Complex Essence | HEALWAY | Spray | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 63083-9307 | Uric Acid Combination 9307 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 14 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no clinical trials, no literature and no mechanistic data for drug-induced osteoporosis. The evidence level is L5 (model prediction only), which is not enough to justify moving forward.

**To proceed, the following is needed:**
- Mechanism of action data for glutamine (for example from DrugBank) and an assessment of a plausible link to bone metabolism
- Published preclinical or clinical studies that directly address drug-induced osteoporosis
- FDA package insert warnings and contraindications, which are currently missing and block safety screening
- Confirmation of the routes and dosage forms needed for this indication compared with those currently marketed

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not currently available for glutamine, so t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: l-glutamine prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4d99b233-992f-4adb-aaab-ef0021a3807f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

