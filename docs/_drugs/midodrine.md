---
layout: default
title: Midodrine
parent: Model Prediction Only (L5)
nav_order: 927
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "MIDODRINE"
predicted_indications: ["variably protease-sensitive prionopathy", "faciodigitogenital syndrome", "attention deficit-hyperactivity disorder", "hypotensive disorder", "attention deficit hyperactivity disorder, inattentive type", "sinoatrial node disease", "monogenic obesity", "specific developmental disorder", "obsolete hypertelorism (disease)", "sinoatrial block"]
description: "Midodrine: predicted new indication Variably protease-sensitive prionopathy (evidence level L5). In the US: 15 FDA applications (12 active)"
---

# Midodrine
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

## Midodrine: Variably protease-sensitive prionopathy
{: .text-alpha }

## One-Sentence Summary

Midodrine is an oral drug used to raise blood pressure in autonomic disorders such as orthostatic hypotension, postural orthostatic tachycardia syndrome (POTS) and multiple system atrophy.
The TxGNN model predicts it may be effective for **variably protease-sensitive prionopathy**, a rare prion disease.
This is a TxGNN model (deep learning) prediction only: **0 clinical trials** and **0 publications** currently support it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Variably protease-sensitive prionopathy |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 15) |
| Number of FDA Applications | 15 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for midodrine: "Midodrine hydrochloride forms an active metabolite, desglymidodrine, that is an alpha 1 -agonist, and exerts its actions via activation of the alpha-adrenergic receptors of the arteriolar and venous vasculature, producing an increase in vascular tone and elevation of blood pressure. Desglymidodrine does not stimulate cardiac beta-adrenergic receptors." ([DailyMed: midodrine hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6705af-bb72-4edb-863a-93a351bd6dba), label version 2026-11-12; accessed 2026-11-19.) Midodrine is known to be a peripherally acting alpha-1 adrenergic agonist. Its active metabolite, desglymidodrine, constricts arterioles and veins and raises blood pressure. This explains its use in orthostatic hypotension, POTS and autonomic failure in multiple system atrophy.

The link to a prion disorder is weak. No plausible mechanism connects alpha-1 agonism to modifying the course of a prion disease. At most, midodrine could treat autonomic symptoms such as low blood pressure on standing, and that would not be a repurposing claim for the underlying disease. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Among the top 10 predictions, only **hypotensive disorder** (rank 4) has meaningful support: a completed Phase 2 trial, NCT02893553, and many guideline and review articles. That indication is essentially on-label, so it is not true repurposing. Most of the other predictions (for example ADHD, monogenic obesity and sinoatrial node disease) have no evidence or a doubtful mechanism.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The records contain no approved-indication text.

<!-- review:begin us-lic-20261105-midodrine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 10 midodrine hydrochloride tablet authorizations are valid. The records contain no approved-indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-midodrine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076577 | MIDODRINE HYDROCHLORIDE | MYLAN PHARMS INC | Tablet; oral | Valid |
| ANDA076725 | ORVATEN | BEIJING YILING | Tablet; oral | Valid |
| ANDA077746 | MIDODRINE HYDROCHLORIDE | APOTEX | Tablet; oral | Valid |
| ANDA207169 | MIDODRINE HYDROCHLORIDE | PH HEALTH | Tablet; oral | Valid |
| ANDA207613 | MIDODRINE HYDROCHLORIDE | UNIQUE | Tablet; oral | Valid |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Conditions flagged as contraindications in the knowledge graph** (not taken from label text): adrenal gland pheochromocytoma, phaeochromocytoma, sympathetic paraganglioma, adrenal gland cancer, duodenum cancer, small intestine cancer, heart cancer, thyrotoxicosis, hyperthyroidism and Graves disease. These should be verified against the current package insert.
- **Drug Interactions**: 81 interactions are recorded. Most of those listed are Moderate, mainly with other sympathomimetics and appetite suppressants: epinephrine (including ophthalmic and topical forms), ephedrine (including nasal), isometheptene, phentermine, diethylpropion, mazindol and sibutramine. Other Moderate interactions include bupropion, lorcaserin, trospium, rolapitant and glycerol phenylbutyrate. Minor interactions include ranitidine, cimetidine and metformin.
- **Theoretical concern**: the pressor effect can cause reflex bradycardia, so use in conduction disorders such as sinoatrial node disease or sinoatrial block needs caution.

Please refer to the package insert for the full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for variably protease-sensitive prionopathy rests only on a TxGNN model (deep learning) score. There are no trials or publications, and no plausible mechanism links an alpha-1 agonist to a prion disease.

<!-- review:begin us-lic-20261106-midodrine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Midodrine is currently marketed in the US, with 10 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-midodrine-2 -->

**To proceed, the following is needed:**
- A mechanistic hypothesis and preclinical data showing that midodrine affects prion disease biology, not just autonomic symptoms
- Detailed mechanism-of-action data
- Package insert warnings and contraindications, to complete safety screening
- Verification of US availability and regulatory status
- Consideration of the better-supported **hypotensive disorder** prediction (rank 4, L2, Proceed with Guardrails) as a separate, largely on-label track. Its guardrails are supine hypertension risk and the drug-interaction burden.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 10 midodrine hydrochloride tablet authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: midodrine hydrochloride prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5a6705af-bb72-4edb-863a-93a351bd6dba) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

