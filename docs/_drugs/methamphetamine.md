---
layout: default
title: Methamphetamine
parent: Model Prediction Only (L5)
nav_order: 1031
evidence_level: L5
indication_count: 5
drugbank_id: DB00182
monitor_inn: "Amphetamine"
predicted_indications: ["faciodigitogenital syndrome", "chondromyxoid fibroma", "specific developmental disorder", "trichotillomania", "postural orthostatic tachycardia syndrome"]
last_modified_at: 2026-12-20
description: "Methamphetamine: predicted new indication Faciodigitogenital syndrome (evidence level L5). In the US: 7 FDA applications (3 active)"
---

# Methamphetamine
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

## Methamphetamine: Faciodigitogenital syndrome
{: .text-alpha }

## One-Sentence Summary

Methamphetamine is an oral central nervous system stimulant that is currently marketed in the United States.
The TxGNN model predicts it may be effective for **faciodigitogenital syndrome**, but **no clinical trials and no publications** were found for this disease, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Faciodigitogenital syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 7) |
| Authorization Number | 7 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for methamphetamine: "Amphetamines are non-catecholamine sympathomimetic amines with CNS stimulant activity. The mode of therapeutic action in ADHD is not known. Amphetamines are thought to block the reuptake of norepinephrine and dopamine into the presynaptic neuron and increase the release of these monoamines into the extraneuronal space." ([DailyMed: Adzenys Xr-Odt (amphetamine) prescribing information, Neos Therapeutics Brands, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c1179269-00b5-48ea-972d-31e614e99b7e), label version 2026-05-13; accessed 2026-12-20.) Methamphetamine is generally understood as a stimulant that increases the release of monoamines such as dopamine and norepinephrine.

Faciodigitogenital syndrome (Aarskog-Scott syndrome) is an X-linked developmental disorder caused by FGD1 mutations that affect skeletal and genital development. No mechanistic link between methamphetamine's monoamine-releasing action and this pathophysiology was identified. The high score of 0.9997 is a model output only, and nothing in the compiled data supports it. This prediction should be treated as a weak, unsupported signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091189 | METHAMPHETAMINE HYDROCHLORIDE | DR REDDYS LABS SA | Tablet; oral | Valid |
| ANDA203846 | METHAMPHETAMINE HYDROCHLORIDE | HIKMA | Tablet; oral | Valid |
| NDA005378 | DESOXYN | AJENAT PHARMS | Tablet; oral | Valid |
| ANDA040529 | METHAMPHETAMINE HYDROCHLORIDE | ABLE | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA083889 | METHAMPEX | TEVA | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Three of the seven records are currently valid, and the other four are cancelled. All are single-ingredient oral tablets.

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has the highest score but no clinical trials, no literature and no identifiable mechanistic link, so the evidence level is L5. Methamphetamine's stimulant effects on sympathetic and dopaminergic systems also give no reason to expect benefit in a skeletal and genital developmental disorder.

**To proceed, the following is needed:**
- Mechanism-of-action data and a plausible biological link to FGD1-related pathology
- Any preclinical or clinical study that directly addresses faciodigitogenital syndrome
- FDA package insert warnings and contraindications, which are currently missing and block safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for methamphetamine are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Adzenys Xr-Odt (amphetamine) prescribing information, Neos Therapeutics Brands, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c1179269-00b5-48ea-972d-31e614e99b7e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

