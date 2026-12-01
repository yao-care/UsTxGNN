---
layout: default
title: Methylprednisolone
parent: Model Prediction Only (L5)
nav_order: 917
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "METHYLPREDNISOLONE"
predicted_indications: ["alopecia mucinosa", "telogen effluvium", "Quinquaud's folliculitis decalvans", "alopecia antibody deficiency", "hereditary hypotrichosis with recurrent skin vesicles", "alopecia-intellectual disability-hypergonadotropic hypogonadism syndrome", "atrichia with papular lesions", "alopecia universalis onychodystrophy vitiligo"]
description: "Methylprednisolone: predicted new indication Alopecia mucinosa (evidence level L5). In the US: 99 FDA applications (28 active), plus 2 OTC monograph/unapproved NDC listings"
---

# Methylprednisolone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Methylprednisolone: Alopecia mucinosa
{: .text-alpha }

## One-Sentence Summary

Methylprednisolone is a synthetic corticosteroid with anti-inflammatory and immunosuppressive activity, which has been marketed in the United States in oral and injectable forms (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **alopecia mucinosa**, but **no clinical trials and no publications** on this disease were found, so the prediction rests on the model score alone.

<!-- review:begin us-lic-20261201m-methylprednisolone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Methylprednisolone is a synthetic corticosteroid with anti-inflammatory and immunosuppressive activity, marketed in the United States in oral and injectable forms." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-methylprednisolone-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alopecia mucinosa |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 28 of 99; OTC monograph / unapproved listings: 2) |
| Number of FDA Applications | 99 (active: 28) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for methylprednisolone: "Naturally occurring glucocorticoids (hydrocortisone and cortisone), which also have salt-retaining properties, are used as replacement therapy in adrenocortical deficiency states. Their synthetic analogs are primarily used for their potent anti-inflammatory effects in disorders of many organ systems." ([DailyMed: methylprednisolone prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97256c7e-5694-4148-926f-594b9d5c34f4), label version 2026-07-01; accessed 2026-11-19.) Methylprednisolone belongs to the glucocorticoid class, which broadly suppresses inflammatory and immune responses. That is the general reason it could be considered for inflammatory skin and hair-follicle disorders.

Alopecia mucinosa is an inflammatory condition of the hair follicle. The model's score likely reflects shared inflammatory follicular pathology with conditions the drug is already used for. This link is computational only. No trial or publication was found to confirm that methylprednisolone benefits patients with this disease. Any mechanistic argument therefore remains a hypothesis.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The list below may be partial.

<!-- review:begin us-lic-20261106-methylprednisolone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Of the 8 licence records in the local data, 7 are valid and 1 is cancelled. The list below may be partial." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-methylprednisolone-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040183 | METHYLPREDNISOLONE | PH HEALTH | Tablet; oral | Valid |
| ANDA040189 | METHYLPREDNISOLONE | JUBILANT CADISTA | Tablet; oral | Valid |
| ANDA040194 | METHYLPREDNISOLONE | SANDOZ | Tablet; oral | Valid |
| ANDA040232 | METHYLPREDNISOLONE | WATSON LABS | Tablet; oral | Valid |
| ANDA040557 | METHYLPREDNISOLONE ACETATE | EMERGE BIOSCIENCE | Injectable; injection | Valid |

Showing 5 of 101 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Available routes are injectable (suspension) and oral (tablet). The approved indication text is not recorded in the local data.

---

## Safety Considerations

- **Drug Interactions** (100 interactions recorded; main examples):
  - **Major:** bupropion, clarithromycin.
  - **Moderate:** antidiabetic agents (metformin, pioglitazone, acarbose, alogliptin, canagliflozin, dapagliflozin, empagliflozin, saxagliptin, chlorpropamide, and GLP-1 agonists such as albiglutide and dulaglutide), amphotericin B, aprepitant, acetylsalicylic acid, bisacodyl and picosulfuric acid.
  - **Minor:** zinc sulfate.

  The antidiabetic interactions are consistent with the glucocorticoid effect of raising blood glucose.

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9999), but there are no clinical trials or publications on alopecia mucinosa, and no mechanism-of-action data. The evidence level is L5, which is not enough to justify moving forward.

**To proceed, the following is needed:**
- A systematic literature search, including case reports and case series, for glucocorticoid use in alopecia mucinosa
- Mechanism-of-action data for methylprednisolone and a clearer mechanistic link to follicular mucinosis
- Review of the package insert for warnings and contraindications, especially for long-term or repeated use
- A plan for exposure route and dose (oral, injectable or intralesional) and for monitoring glucocorticoid adverse effects, such as blood glucose and blood pressure
- If the evidence review is supportive, a small exploratory study before any larger investment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Of the 8 licence records in the local data, 7 are valid and 1 is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: methylprednisolone prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97256c7e-5694-4148-926f-594b9d5c34f4) |
| 2026-12-01 | “Methylprednisolone is a synthetic corticosteroid with anti-inflammator…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

