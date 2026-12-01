---
layout: default
title: Phenoxybenzamine
parent: Model Prediction Only (L5)
nav_order: 1039
evidence_level: L5
indication_count: 2
monitor_inn: "PHENOXYBENZAMINE"
predicted_indications: ["primary hereditary glaucoma", "open-angle glaucoma"]
last_modified_at: 2026-11-24
description: "Phenoxybenzamine: predicted new indication Primary hereditary glaucoma (evidence level L5). In the US: 7 FDA applications (4 active)"
---

# Phenoxybenzamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Phenoxybenzamine: Primary hereditary glaucoma
{: .text-alpha }

## One-Sentence Summary

Phenoxybenzamine is an irreversible, non-selective alpha-adrenergic blocker, originally used for pheochromocytoma and related adrenal and paraganglioma tumours.
The TxGNN model predicts it may be effective for **Primary Hereditary Glaucoma** (and, as a second prediction, open-angle glaucoma),
but **no clinical trials and no publications** currently support this direction, so the prediction rests on the model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Primary hereditary glaucoma |
| TxGNN Prediction Score | 0.9955 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 7) |
| Number of FDA Applications | 7 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for phenoxybenzamine: "Phenoxybenzamine hydrochloride is a long-acting, adrenergic, alpha -receptor-blocking agent, which can produce and maintain “chemical sympathectomy” by oral administration. It increases blood flow to the skin, mucosa and abdominal viscera, and lowers both supine and erect blood pressures." ([DailyMed: phenoxybenzamine hydrochloride prescribing information, Amneal Pharmaceuticals NY LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0be6a394-cd10-42fc-97cf-ad53d81d8d93), label version 2026-07-03; accessed 2026-11-19.) Based on known pharmacology, phenoxybenzamine is an irreversible, non-selective alpha-adrenergic antagonist. Its use in pheochromocytoma is consistent with blocking catecholamine-driven vasoconstriction and hypertension.

In principle, alpha blockade could affect aqueous humor dynamics, for example through changes in ocular vascular tone or uveoscleral outflow. This gives a theoretical link to intraocular pressure regulation. Adrenergic modulation is a recognised route in glaucoma care: alpha-2 agonists such as brimonidine lower intraocular pressure.

However, the link is weak and speculative:
- Primary hereditary glaucoma (congenital and juvenile forms) is driven mainly by developmental or genetic defects of the trabecular meshwork and anterior chamber angle (for example, CYP1B1 or MYOC variants). Alpha blockade is not expected to correct these structural defects.
- For open-angle glaucoma, the second prediction (score 0.9948), the direction of effect is not established. Systemic alpha blockade may lower ocular perfusion pressure, which could be unfavourable for the optic nerve.
- Many established topical glaucoma therapies already exist, which limits the need for a systemic oral agent with significant side effects.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA204522 | PHENOXYBENZAMINE HYDROCHLORIDE | PH HEALTH | Capsule; oral | Valid |
| ANDA204551 | PHENOXYBENZAMINE HYDROCHLORIDE | RISING | Capsule; oral | Valid |
| ANDA212568 | PHENOXYBENZAMINE HYDROCHLORIDE | AMNEAL | Capsule; oral | Discontinued in Drugs@FDA |
| ANDA215042 | PHENOXYBENZAMINE HYDROCHLORIDE | NOVITIUM PHARMA | Capsule; oral | Valid |
| ANDA215600 | PHENOXYBENZAMINE HYDROCHLORIDE | AUROBINDO PHARMA | Capsule; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Availability of the drug in the US is therefore limited.

<!-- review:begin us-lic-20261106-phenoxybenzamine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All three licenses are for single-ingredient oral capsules, and all are cancelled. Availability of the drug in the US is therefore limited." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-phenoxybenzamine-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (model-derived, not from label text): kidney disease, pyoureter, hypotensive disorder, coronary artery disease.
- **Drug Interactions**: 32 interactions were identified, all of those listed at Moderate level (DDInter). Main examples include:
  - Opioids and related agents: morphine, codeine, hydrocodone, opium
  - SGLT2 inhibitors: canagliflozin, dapagliflozin, empagliflozin, ertugliflozin
  - Prostacyclin-pathway drugs: epoprostenol, iloprost, selexipag, treprostinil
  - Others: bupropion, dronabinol, nabilone, amifostine, promethazine, mepyramine, iobenguane (I-123), nitrous acid
- **Expected class effects** (general pharmacology, not from the compiled data): orthostatic hypotension, reflex tachycardia and nasal congestion are typical of systemic alpha blockade.

Official warnings and contraindications from the package insert were not available. Please refer to the package insert for complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model score, with no clinical trials or publications (Evidence Level L5). The mechanistic link is speculative, especially for a genetically driven condition such as primary hereditary glaucoma. In addition, systemic alpha blockade carries safety concerns.

<!-- review:begin us-lic-20261106-phenoxybenzamine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US (3 of 3 licenses valid) and systemic alpha blockade carries safety concerns." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-phenoxybenzamine-3 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism-of-action data
- Preclinical or literature evidence on the effect of phenoxybenzamine on intraocular pressure and aqueous humor dynamics
- Assessment of ocular perfusion risk and a feasibility review of the route of administration (for example, a topical ophthalmic formulation versus systemic oral use)
- Clarification of drug supply

<!-- review:begin us-lic-20261106-phenoxybenzamine-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of drug supply, given that the US market status is cancelled" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-phenoxybenzamine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All three licenses are for single-ingredient oral capsules, and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that the US market status is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(3 of 3 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: phenoxybenzamine hydrochloride prescribing information, Amneal Pharmaceuticals NY LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0be6a394-cd10-42fc-97cf-ad53d81d8d93) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

