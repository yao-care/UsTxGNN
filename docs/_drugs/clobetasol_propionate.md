---
layout: default
title: Clobetasol Propionate
parent: Model Prediction Only (L5)
nav_order: 537
evidence_level: L5
indication_count: 7
monitor_inn: "CLOBETASOL PROPIONATE"
predicted_indications: ["vulvar inverted follicular keratosis", "acrodermatitis chronica atrophicans", "exanthem (disease)", "acne keloid", "neonatal dermatomyositis", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "amyopathic dermatomyositis"]
last_modified_at: 2026-11-24
description: "Clobetasol Propionate: predicted new indication vulvar inverted follicular keratosis (evidence level L5). In the US: 100 FDA applications (57 active)"
---

# Clobetasol Propionate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Clobetasol Propionate: Potent topical corticosteroid (glucocorticoid receptor agonist) → vulvar inverted follicular keratosis
{: .text-alpha }

## One-Sentence Summary

Clobetasol propionate is a potent topical corticosteroid that acts on the glucocorticoid receptor and is used for inflammatory skin conditions.
The TxGNN model predicts it may be relevant for **vulvar inverted follicular keratosis**, but the data compiled for this report contain **no clinical trials and no publications** that study this disease, so the support is model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | vulvar inverted follicular keratosis |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 57 of 100) |
| Number of FDA Applications | 100 (active: 57) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Clobetasol propionate binds the glucocorticoid receptor (gene NR3C1), producing anti-inflammatory, immunosuppressive and antiproliferative effects. This description relies on the receptor-pharmacology record and general knowledge of the drug class. According to the Mechanism of Action section of the FDA-approved prescribing information for clobetasol propionate: "Like other topical corticosteroids, clobetasol propionate has anti-inflammatory, antipruritic, and vasoconstrictive properties. The mechanism of the anti-inflammatory activity of the topical steroids, in general, is unclear." ([DailyMed: Clobetasol Propionate (Emollient) (clobetasol propionate) prescribing information, The J. Molner Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=26ccb1d8-c466-e238-e063-6394a90a0069), label version 2026-11-10; accessed 2026-11-19.)

Inverted follicular keratosis is a benign epithelial lesion. Benign lesions of this kind are usually managed by excision or observation, so an anti-inflammatory treatment has no clear rationale. Clobetasol is already used for other vulvar skin conditions, which may partly explain the model's association, but no study links it to this specific lesion. The prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The compiled data show US licence records for single-ingredient clobetasol propionate products. The licence records list the following dosage forms: cream, gel, lotion, ointment, shampoo and solution. Approved-indication text is not recorded in the local data. Because the licence records carry conflicting status information, the status counts are not itemised here (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261124b-clobetasol_propionate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The compiled data show 18 US licence records for single-ingredient clobetasol propionate products, and the list may be partial." Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-clobetasol_propionate-1 -->

<!-- review:begin us-lic-20261201m-clobetasol_propionate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Because the licence records carry conflicting status information, the status counts are not itemised here; the overall market status is marketed." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-clobetasol_propionate-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074089 | CLOBETASOL PROPIONATE | COSETTE PHARMS NC | Ointment; topical | Valid |
| ANDA074248 | CLOBETASOL PROPIONATE | SUN PHARMA CANADA | Ointment; topical | Valid |
| ANDA074249 | CLOBETASOL PROPIONATE | SUN PHARMA CANADA | Cream; topical | Valid |
| ANDA074392 | CLOBETASOL PROPIONATE | FOUGERA PHARMS INC | Cream; topical | Valid |
| ANDA074407 | CLOBETASOL PROPIONATE | FOUGERA PHARMS | Ointment; topical | Valid |

Showing 5 of 100 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Warnings from related disease associations (not label text):** The data compiled for this report flag several conditions in which potent corticosteroids may be problematic, including hyperglycemia, diabetes mellitus, diabetic ketoacidosis, adrenocortical insufficiency, Addison disease, glaucoma, folliculitis, skin atrophy, seborrheic dermatitis, and peripheral vascular or arterial disease.
- **Drug interactions:** The only record is pharmacological binding to the glucocorticoid receptor; no drug–drug interactions are listed.

Please refer to the package insert for full safety information, including systemic absorption and HPA-axis suppression risks with potent topical steroids.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no trial or publication studies clobetasol in vulvar inverted follicular keratosis, and the lesion is benign and normally managed without anti-inflammatory therapy. The evidence level is therefore L5.

**To proceed, the following is needed:**
- Any case series or trial in vulvar inverted follicular keratosis, or a clear biological rationale for corticosteroid use in this lesion
- Package insert warnings and contraindications for formal safety screening
- Mechanism-of-action data and route-compatibility assessment for the vulvar site
- Confirmation of the status of the licence records

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action text is not available in the data compiled for this report, so this description relies on the receptor-pharmacology record and general knowledge of the drug class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Clobetasol Propionate (Emollient) (clobetasol propionate) prescribing information, The J. Molner Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=26ccb1d8-c466-e238-e063-6394a90a0069) |
| 2026-11-24 | Corrected: "The compiled data show 18 US licence records for single-ingredient clobetasol propionate products, and the list may be p" | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “Because the licence records carry conflicting status information, the …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

