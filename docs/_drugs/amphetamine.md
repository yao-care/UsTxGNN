---
layout: default
title: Amphetamine
parent: Model Prediction Only (L5)
nav_order: 334
evidence_level: L5
indication_count: 5
monitor_inn: "AMPHETAMINE"
predicted_indications: ["faciodigitogenital syndrome", "chondromyxoid fibroma", "specific developmental disorder", "trichotillomania", "postural orthostatic tachycardia syndrome"]
last_modified_at: 2026-12-23
description: "Amphetamine: predicted new indication faciodigitogenital syndrome (evidence level L5). In the US: 70 FDA applications (47 active)"
---

# Amphetamine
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

## Amphetamine: CNS stimulant (monoamine releasing agent) → faciodigitogenital syndrome
{: .text-alpha }

## One-Sentence Summary

Amphetamine is a central nervous system stimulant that increases dopamine and noradrenaline signalling.
The TxGNN model predicts it may be relevant to **faciodigitogenital syndrome**, but **no clinical trials and no publications** were found for this disease, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | faciodigitogenital syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 47 of 70) |
| Number of FDA Applications | 70 (active: 47) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for amphetamine: "Amphetamines are non-catecholamine sympathomimetic amines with CNS stimulant activity. The mode of therapeutic action in ADHD is not known. Amphetamines are thought to block the reuptake of norepinephrine and dopamine into the presynaptic neuron and increase the release of these monoamines into the extraneuronal space." ([DailyMed: Adzenys Xr-Odt (amphetamine) prescribing information, Neos Therapeutics Brands, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c1179269-00b5-48ea-972d-31e614e99b7e), label version 2026-05-13; accessed 2026-11-19.) In general, amphetamine promotes release of dopamine and noradrenaline and blocks their reuptake in the brain.

Faciodigitogenital syndrome (Aarskog-Scott syndrome) is a rare X-linked developmental disorder linked to variants in the FGD1 gene. No established connection exists between amphetamine's monoamine mechanism and the core biology of this condition. Any benefit would at most be a speculative effect on associated attention or behavioural features, and nothing in the compiled data supports this. The high score should therefore be read as a computational signal only, not as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- review:begin us-lic-20261124b-amphetamine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Ten US records for single-ingredient amphetamine products are in the local data; the list may be partial." Removed: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-amphetamine-1 -->

 None carries approved-indication text, and the records are shown below as compiled.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA200166 | EVEKEO | AZURITY | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA209253 | AMPHETAMINE | ACTAVIS LABS FL INC | Tablet, orally disintegrating, extended release; oral | Valid |
| ANDA211139 | AMPHETAMINE SULFATE | AMNEAL PHARMS | Tablet; oral | Valid |
| ANDA211639 | AMPHETAMINE SULFATE | AUROLIFE PHARMA LLC | Tablet; oral | Valid |
| ANDA211861 | AMPHETAMINE SULFATE | PRINSTON | Tablet; oral | Valid |

Showing 5 of 70 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

Not applicable to this drug; section omitted.

## Safety Considerations

- **Drug Interactions**: 90 interactions are recorded. Major-level ones include **bupropion** and **fenfluramine**. Moderate-level ones include epinephrine, ephedrine, lorcaserin, isometheptene, eliglustat, and several proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, pantoprazole, rabeprazole, dexlansoprazole) and antacids (aluminium hydroxide, calcium carbonate, magnesium carbonate).
- Amphetamine can raise heart rate and blood pressure. Further package insert review is needed before any new use.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The score is very high (0.9997), but there are no trials or publications on faciodigitogenital syndrome and no plausible mechanistic link, so the evidence level is L5.

**To proceed, the following is needed:**
- A clear mechanistic rationale linking amphetamine to the pathology or symptoms of faciodigitogenital syndrome
- Any clinical or published evidence directly in this disease
- Mechanism-of-action data and the package insert warnings and contraindications
- A cardiovascular and abuse-potential risk assessment for the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data for amphetamine are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Adzenys Xr-Odt (amphetamine) prescribing information, Neos Therapeutics Brands, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c1179269-00b5-48ea-972d-31e614e99b7e) |
| 2026-11-24 | Removed: "Ten US records for single-ingredient amphetamine products are in the local data; the list may be partial." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

