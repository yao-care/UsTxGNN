---
layout: default
title: Tasimelteon
parent: Model Prediction Only (L5)
nav_order: 1201
evidence_level: L5
indication_count: 9
monitor_inn: "TASIMELTEON"
predicted_indications: ["bilateral parasagittal parieto-occipital polymicrogyria", "insomnia (disease)", "amyotrophic lateral sclerosis", "endogenous depression", "axial spondylometaphyseal dysplasia", "monomelic amyotrophy", "lower motor neuron syndrome with late-adult onset", "Mills syndrome", "amyotrohpic lateral sclerosis type 22"]
last_modified_at: 2026-11-24
description: "Tasimelteon: predicted new indication Bilateral parasagittal parieto-occipital polymicrogyria (evidence level L5). Approved use: Non-24-hour sleep-wake syndrome"
---

# Tasimelteon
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

## Tasimelteon: From Non-24-Hour Sleep-Wake Syndrome to Bilateral Parasagittal Parieto-Occipital Polymicrogyria
{: .text-alpha }

## One-Sentence Summary

Tasimelteon is a melatonin receptor agonist, originally used to treat non-24-hour sleep-wake syndrome.
The TxGNN model predicts it may be effective for **bilateral parasagittal parieto-occipital polymicrogyria**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction, so it rests on computational inference alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-24-hour sleep-wake syndrome |
| Predicted New Indication | Bilateral parasagittal parieto-occipital polymicrogyria |
| TxGNN Prediction Score | 0.9948 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 5) |
| Number of FDA Applications | 5 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for tasimelteon: "The mechanism by which tasimelteon exerts its therapeutic effect in patients with Non-24 or nighttime sleep disturbances in SMS is unclear. However, tasimelteon is an agonist at melatonin MT 1 and MT 2 receptors which are thought to be involved in the control of circadian rhythms." ([DailyMed: Hetlioz (tasimelteon) prescribing information, Vanda Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ca4a9b63-708e-49e9-8f9b-010625443b90), label version 2026-08-04; accessed 2026-11-19.) Tasimelteon is known to be a dual agonist of the MT1 and MT2 melatonin receptors. These receptors regulate circadian rhythm and sleep timing, which is the basis for its use in non-24-hour sleep-wake syndrome.

No mechanistic link to the predicted indication could be identified. Polymicrogyria is a cortical malformation of developmental origin, and the circadian and sleep effects of MT1/MT2 agonism have no clear connection to it. The high score (0.9948) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No trials or literature support it. It should be treated as a hypothesis-generating signal rather than a rationale for development.

<!-- review:begin us-lic-20261201s-tasimelteon-2 -->

> **Review correction (2026-12-01)**: Originally stated: "not biological evidence. All US authorizations are also currently valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-tasimelteon-2 -->

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The compiled data does not list approved indication text for any of the authorizations; the current number and status of FDA applications and NDC listings for this drug are shown in the Quick Overview and in the table below.

<!-- review:begin us-lic-20261201s-tasimelteon-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All five authorizations are valid, and the compiled data does not list approved indication text for any of them." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-tasimelteon-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA211601 | TASIMELTEON | TEVA PHARMS USA INC | Capsule; oral | Valid |
| ANDA211607 | TASIMELTEON | APOTEX | Capsule; oral | Valid |
| ANDA211654 | TASIMELTEON | MSN | Capsule; oral | Valid |
| NDA205677 | HETLIOZ | VANDA PHARMS INC | Capsule; oral | Valid |
| NDA214517 | HETLIOZ LQ | VANDA PHARMS INC | Suspension; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 99 interactions are recorded. The most significant are:
  - **Major**: Morphine, Morphine (liposomal)
  - **Moderate** (examples): Aprepitant, Omeprazole, Dexamethasone, Cimetidine, Clarithromycin, Miconazole, Clotrimazole, Metoclopramide, Dronabinol, Nabilone, Opium, Diphenoxylate, Difenoxin, Obeticholic acid, Metreleptin, Sibutramine, Troglitazone, Ethanol

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials, no literature, and no identifiable mechanistic link. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**To proceed, the following is needed:**
- A plausible biological rationale connecting MT1/MT2 agonism to cortical malformation
- Preclinical or mechanistic studies in a relevant model
- Package insert warnings and contraindications, which are missing from the compiled data
- Detailed mechanism of action data from DrugBank
- Clarification of the regulatory status

<!-- review:begin us-lic-20261106-tasimelteon-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the regulatory status of the cancelled US authorizations" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tasimelteon-1 -->

**Note:** Among the other predictions for this drug, **insomnia** has the strongest support. It has a Phase 3, double-blind, placebo-controlled pediatric trial ([NCT06953869](https://clinicaltrials.gov/study/NCT06953869), 420 participants, currently recruiting, no results yet) and a clear mechanistic link through circadian sleep regulation. It would be a more suitable candidate for a dedicated evaluation than the indication assessed here.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "of the cancelled US authorizations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Hetlioz (tasimelteon) prescribing information, Vanda Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ca4a9b63-708e-49e9-8f9b-010625443b90) |
| 2026-12-01 | “all five valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “all currently valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

