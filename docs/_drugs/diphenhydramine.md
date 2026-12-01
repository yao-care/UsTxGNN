---
layout: default
title: Diphenhydramine
parent: Model Prediction Only (L5)
nav_order: 612
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "DIPHENHYDRAMINE"
predicted_indications: ["rosacea conjunctivitis"]
description: "Diphenhydramine: predicted new indication Rosacea conjunctivitis (evidence level L5). In the US: 109 FDA applications (23 active), plus 989 OTC monograph/unapproved NDC listings"
---

# Diphenhydramine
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

## Diphenhydramine: Rosacea conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Diphenhydramine is a first-generation H1-receptor antagonist, originally used for allergic rhinitis, vasomotor rhinitis, several forms of allergic conjunctivitis, and insomnia.
The TxGNN model predicts it may be effective for **rosacea conjunctivitis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9920 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 109; OTC monograph / unapproved listings: 989) |
| Number of FDA Applications | 109 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for diphenhydramine: "Diphenhydramine hydrochloride is an antihistamine with anticholinergic (drying) and sedative side effects. Antihistamines appear to compete with histamine for cell receptor sites on effector cells. Diphenhydramine hydrochloride in the injectable form has a rapid onset of action." ([DailyMed: diphenhydramine hydrochloride prescribing information, Henry Schein, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af972e71-62ab-40c6-925a-cbcb4d6720a4), label version 2026-10-28; accessed 2026-11-19.) Based on known information, diphenhydramine is a first-generation H1-receptor antagonist. Its efficacy in allergic and atopic conjunctivitis is established, so a histamine-mediated component of ocular surface inflammation offers a plausible link to rosacea conjunctivitis.

However, the link is weak. Ocular rosacea is driven mainly by meibomian gland dysfunction, tear film instability, innate immune activation, Demodex colonization, and vascular dysregulation, not primarily by histamine. An antihistamine would likely provide at most symptomatic relief of itch or redness and would not be expected to affect the underlying disease.

Diphenhydramine's anticholinergic activity could also worsen dry eye, which is a core feature of ocular rosacea. The high TxGNN score (0.9920) is a computational prediction and is probably driven by the drug's links to other conjunctivitis subtypes rather than by rosacea-specific biology.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261105-diphenhydramine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All four authorizations are currently valid, and the drug is marketed." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-diphenhydramine-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040466 | DIPHENHYDRAMINE HYDROCHLORIDE | APP PHARMS | Injectable; injection | Valid |
| ANDA080817 | DIPHENHYDRAMINE HYDROCHLORIDE | WEST-WARD PHARMS INT | Injectable; injection | Valid |
| ANDA087513 | DIPHENHYDRAMINE HYDROCHLORIDE | PHARM ASSOC | Elixir; oral | Valid |
| ANDA091526 | DIPHENHYDRAMINE HYDROCHLORIDE PRESERVATIVE FREE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA205336 | DIPHENHYDRAMINE HYDROCHLORIDE | AVET LIFESCIENCES | Injectable; injection | Valid |

Showing 5 of 1098 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: The interaction screening completed and returned 100 interacting drugs; the 20 reviewed for this report are all Moderate or Major severity.
  - **Major**: Potassium citrate, Eliglustat
  - **Moderate (examples)**: Anticholinergics such as hyoscyamine, atropine, glycopyrronium, dicyclomine, and methscopolamine; CNS-active or opioid agents such as morphine, loperamide, dronabinol, and nabilone; and others such as bupropion, lorcaserin, and metoclopramide.
- **Clinical note**: Diphenhydramine's additive anticholinergic and sedative effects are relevant here, particularly because the anticholinergic effect could aggravate the dry eye that is typical of ocular rosacea.

For warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials or publications. The proposed mechanism (antihistamine action) does not address the main drivers of ocular rosacea, and the anticholinergic effect may worsen dry eye.

<!-- review:begin us-lic-20261106-diphenhydramine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 4 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-diphenhydramine-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (needed for any safety screening)
- Detailed mechanism of action data
- Literature review on antihistamine use in ocular rosacea and its effect on dry eye
- Preclinical or early clinical evidence of benefit in rosacea conjunctivitis
- Assessment of route compatibility (e.g., a topical ophthalmic formulation) and of the market and regulatory pathway given the cancelled authorizations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All four authorizations are currently valid, and the drug is marketed" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 4 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: diphenhydramine hydrochloride prescribing information, Henry Schein, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af972e71-62ab-40c6-925a-cbcb4d6720a4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

