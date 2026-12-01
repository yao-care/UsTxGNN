---
layout: default
title: Pioglitazone
parent: Model Prediction Only (L5)
nav_order: 1047
evidence_level: L5
indication_count: 9
monitor_inn: "PIOGLITAZONE"
predicted_indications: ["opsismodysplasia", "classic stiff person syndrome", "focal stiff limb syndrome", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
last_modified_at: 2026-11-24
description: "Pioglitazone: predicted new indication Opsismodysplasia (evidence level L5). In the US: 27 FDA applications (20 active)"
---

# Pioglitazone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Pioglitazone: Opsismodysplasia
{: .text-alpha }

## One-Sentence Summary

Pioglitazone is an oral insulin-sensitizing drug (a PPAR-gamma agonist) originally used to treat type 2 diabetes mellitus.
The TxGNN model (deep learning) predicts it may be effective for **Opsismodysplasia** (score 0.9959), but there are **0 clinical trials** and **0 publications** directly supporting this prediction. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Opsismodysplasia |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 27) |
| Number of FDA Applications | 27 (active: 20) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for pioglitazone: "ACTOS is a thiazolidinedione that depends on the presence of insulin for its mechanism of action. ACTOS decreases insulin resistance in the periphery and in the liver resulting in increased insulin-dependent glucose disposal and decreased hepatic glucose output. […] Pioglitazone is not an insulin secretagogue." ([DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c), label version 2025-03-28; accessed 2026-11-19.) Based on known information, pioglitazone is a PPAR-gamma agonist (thiazolidinedione class), its efficacy in type 2 diabetes is established, and its main effects are insulin sensitization and adipose tissue modulation.

Opsismodysplasia is a rare skeletal dysplasia caused by mutations in INPPL1 (SHIP2, a regulator of the PI3K pathway). Pioglitazone has no established mechanistic connection to this pathway, so any link is speculative. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions show the same pattern:
- **Stiff person syndrome (classic and focal variants, score 0.9950)**: a theoretical anti-inflammatory/immunomodulatory rationale. The identical scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
- **Localized lipodystrophies (scores 0.9918–0.9930)**: PPAR-gamma-driven adipogenesis makes a biological link plausible, but these are local tissue processes with no supporting data for systemic pioglitazone.
- **Thiamine-responsive dysfunction syndrome (0.9948)** and **pancreatic agenesis (0.9918)**: no clear mechanistic link. In pancreatic agenesis, insulin sensitizers depend on endogenous insulin and would not address the core deficit.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for opsismodysplasia.

(For the ninth-ranked prediction, pancreatic agenesis, seven publications were retrieved, but they concern PPAR agonists in type 2 diabetes or prediabetes and are indirect, not relevant to that disease.)

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076798 | PIOGLITAZONE HYDROCHLORIDE | CHARTWELL RX | Tablet; oral | Valid |
| ANDA077210 | PIOGLITAZONE HYDROCHLORIDE | TEVA PHARMS USA | Tablet; oral | Valid |
| ANDA078670 | PIOGLITAZONE HYDROCHLORIDE | AIPING PHARM INC | Tablet; oral | Valid |
| ANDA200044 | PIOGLITAZONE HYDROCHLORIDE | ACCORD HLTHCARE | Tablet; oral | Valid |
| ANDA200268 | PIOGLITAZONE HYDROCHLORIDE | AUROBINDO PHARMA LTD | Tablet; oral | Valid |

Showing 5 of 27 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Indication text was not available.

<!-- review:begin us-lic-20261106-pioglitazone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All six authorizations in the data compiled are listed as cancelled. Indication text was not available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-pioglitazone-1 -->

---

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (not label text): kidney disease, liver disease, gallbladder disease, congestive heart failure, adrenocortical insufficiency/Addison disease, thymus gland disease, infectious disease, and a large group of pituitary and gonadal deficiency conditions (hypopituitarism, growth hormone deficiency, hypogonadotropic hypogonadism, Kallmann syndrome, Sheehan syndrome, among others).
- **Drug Interactions**: 100 interactions were found. Examples among the entries reviewed:
  - Moderate: abiraterone, acetazolamide, hydrochlorothiazide, hydrocortisone, epinephrine, phenylephrine, pseudoephedrine, salbutamol, formoterol, alpelisib, ethanol, abametapir (topical), aloe vera leaf
  - Minor: nifedipine, ethinylestradiol, lipoic acid, topical corticosteroids (hydrocortisone, alclometasone, amcinonide), aminoglutethimide

Please refer to the package insert for label warnings, as these were not available in the data compiled.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications for opsismodysplasia, and no plausible mechanistic link to INPPL1/SHIP2 biology. Evidence level is L5.

<!-- review:begin us-lic-20261106-pioglitazone-3 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no clinical trials or publications for opsismodysplasia, no plausible mechanistic link to INPPL1/SHIP2 biology, and the drug is marketed in the US with 6 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-pioglitazone-3 -->

**To proceed, the following is needed:**
- Mechanism of action data (MOA) and a clear mechanistic hypothesis linking PPAR-gamma agonism to the INPPL1/PI3K pathway
- Preclinical evidence (cell or animal models of opsismodysplasia)
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Review of the current availability of the drug
- Consideration of better-supported alternatives among the other predictions (for example, the lipodystrophy indications), which would still require supporting data

<!-- review:begin us-lic-20261106-pioglitazone-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Review of the cancelled licensure status and the current availability of the drug" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-pioglitazone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All six authorizations in the data compiled are listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "the cancelled licensure status and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 6 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

