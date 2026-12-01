---
layout: default
title: Carbinoxamine
parent: Model Prediction Only (L5)
nav_order: 496
evidence_level: L5
indication_count: 5
monitor_inn: "CARBINOXAMINE"
predicted_indications: ["nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "recalcitrant atopic dermatitis", "IgE responsiveness, atopic"]
last_modified_at: 2026-11-24
description: "Carbinoxamine: predicted new indication nasal cavity disease (evidence level L5). In the US: 13 FDA applications (6 active)"
---

# Carbinoxamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Carbinoxamine: First-generation H1 antihistamine → nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Carbinoxamine is a first-generation H1 antihistamine with anticholinergic activity, which has been marketed in the United States as single-ingredient oral products (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **nasal cavity disease**, with a score of 0.9988.
**No clinical trials and no publications** were found for this prediction, so the support is indirect and based on the model alone.

<!-- review:begin us-lic-20261201m-carbinoxamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Carbinoxamine is a first-generation H1 antihistamine with anticholinergic activity, marketed in the United States as single-ingredient oral products." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-carbinoxamine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | nasal cavity disease |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 13) |
| Number of FDA Applications | 13 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for carbinoxamine: "Carbinoxamine maleate, an ethanolamine derivative, is an antihistamine with anticholinergic (drying) and sedative properties. Carbinoxamine appears to compete with histamine (type H1) for receptor sites on effector cells in the gastrointestinal tract, blood vessels and respiratory tract." ([DailyMed: Carbzah (carbinoxamine maleate) prescribing information, IPG Pharmaceuticals, inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a845fc15-c675-4e33-840c-6a74e79d0ced), label version 2026-10-05; accessed 2026-11-19.) Carbinoxamine belongs to the class of first-generation H1 antihistamines. Such drugs block histamine at H1 receptors and also have anticholinergic effects, which reduce sneezing and watery nasal discharge.

"Nasal cavity disease" is a very broad category. A symptomatic benefit on nasal discharge and sneezing is plausible for allergic or vasomotor nasal conditions. However, the term is too non-specific to support a distinct repurposing claim. The link is indirect and inferred from the drug's class effects, not from any study of this disease.

Because no trial or publication in the data compiled for this report directly studies nasal cavity disease, the evidence level is set to L5, even though the model's internal rationale rated it L4.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040458 | CARBINOXAMINE MALEATE | GENUS | Solution; oral | Valid |
| ANDA040639 | CARBINOXAMINE MALEATE | STRIDES PHARMA INTL | Tablet; oral | Valid |
| ANDA090756 | CARBINOXAMINE MALEATE | MISSION PHARMACAL | Tablet; oral | Valid |
| ANDA207484 | CARBINOXAMINE MALEATE | PHARMOBEDIENT | Tablet; oral | Valid |
| ANDA215476 | CARBINOXAMINE MALEATE | LEADING | Tablet; oral | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in total. Major-level interactions include **potassium chloride** and **potassium citrate**. Moderate-level interactions include other anticholinergic drugs (atropine, hyoscyamine, glycopyrronium, dicyclomine, scopolamine, propantheline) and opioids or central nervous system–active drugs (morphine, loperamide, opium, dronabinol, nabilone). Additive anticholinergic and sedative effects are the main concern.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9988), but no trials or publications address nasal cavity disease. The category is also too broad to define a specific repurposing question.

**To proceed, the following is needed:**
- A more specific target condition (for example, a defined type of rhinitis) in place of the broad "nasal cavity disease" category
- Clinical or literature evidence studying carbinoxamine directly in that condition
- Mechanism of action data
- Package insert warnings and contraindications for safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Carbzah (carbinoxamine maleate) prescribing information, IPG Pharmaceuticals, inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a845fc15-c675-4e33-840c-6a74e79d0ced) |
| 2026-12-01 | “Carbinoxamine is a first-generation H1 antihistamine with anticholiner…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

