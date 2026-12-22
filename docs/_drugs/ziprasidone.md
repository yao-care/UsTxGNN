---
layout: default
title: Ziprasidone
parent: Model Prediction Only (L5)
nav_order: 1310
drugbank_id: DB00246
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "ZIPRASIDONE"
predicted_indications: ["trichotillomania", "hydranencephaly (disease)", "congenital disorder of glycosylation with defective fucosylation", "myopia X-linked", "retinal dystrophy with or without extraocular anomalies", "Tourette syndrome", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "myopia 26, X-linked, female-limited", "syndromic myopia"]
description: "Ziprasidone: predicted new indication Trichotillomania (evidence level L5). In the US: 15 FDA applications (12 active)"
---

# Ziprasidone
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

## Ziprasidone: Trichotillomania
{: .text-alpha }

## One-Sentence Summary

Ziprasidone is an atypical antipsychotic that has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **Trichotillomania** (score 0.9983).
No clinical trials and no publications on this specific condition were found, so the prediction currently rests on the model alone (**0 clinical trials**, **0 publications**).

<!-- review:begin us-lic-20261201m-ziprasidone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Ziprasidone is an atypical antipsychotic that is currently marketed in the United States." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-ziprasidone-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trichotillomania |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 15) |
| Number of FDA Applications | 15 (active: 12) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ziprasidone: "The mechanism of action of ziprasidone in the treatment of the listed indications could be mediated through a combination of dopamine type 2 (D 2 ) and serotonin type 2 (5HT 2 ) antagonism." ([DailyMed: Ziprasidone Mesylate 20 Mg/Ml (ziprasidone mesylate) prescribing information, Armas Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c5c27f0f-4e45-4bca-bb9a-2d3f1c243348), label version 2026-09-18; accessed 2026-11-19.) Ziprasidone is generally described as an atypical antipsychotic that blocks dopamine D2 and serotonin 5-HT2A receptors. One literature source also describes it as a 5-HT1A agonist.

A plausible hypothesis is that this receptor profile could modulate compulsive and habitual behaviours such as repetitive hair pulling. This is a hypothesis only. No trial or publication in the compiled data tests ziprasidone in trichotillomania, so the link is not supported by direct evidence. The high model score shows that the prediction is strong computationally, but it does not show clinical benefit.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The approved indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077561 | ZIPRASIDONE HYDROCHLORIDE | APOTEX | Capsule; oral | Valid |
| ANDA077562 | ZIPRASIDONE HYDROCHLORIDE | SANDOZ INC | Capsule; oral | Valid |
| ANDA077565 | ZIPRASIDONE HYDROCHLORIDE | DR REDDYS LABS INC | Capsule; oral | Valid |
| ANDA090348 | ZIPRASIDONE HYDROCHLORIDE | CHARTWELL RX | Capsule; oral | Valid |
| ANDA204117 | ZIPRASIDONE HYDROCHLORIDE | AUROBINDO PHARMA | Capsule; oral | Valid |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Both oral (capsule) and injectable forms are present among the licences.

---

## Safety Considerations

- **Drug Interactions**: 100 interaction records were retrieved, and the first 20 were reviewed. Interactions rated **Major** include:
  - Hydrocortisone
  - Amphotericin B (including the lipid complex)
  - Bupropion
  - Morphine

  Moderate interactions include several antidiabetic agents (metformin, pioglitazone, alogliptin, albiglutide, acarbose), anticholinergics (atropine, hyoscyamine, glycopyrronium), epinephrine and famotidine.

For warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but there are no clinical trials or publications on trichotillomania. The evidence level is therefore L5, and the case rests on a mechanistic hypothesis alone.

**To proceed, the following is needed:**
- A systematic search for studies of ziprasidone or related antipsychotics in trichotillomania and other repetitive-behaviour disorders
- Detailed mechanism of action data
- Package insert warnings and contraindications, including cardiac (QT) safety
- Safety review of the major drug interactions listed above
- If supportive evidence emerges, a small controlled pilot study with a defined safety monitoring plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ziprasidone Mesylate 20 Mg/Ml (ziprasidone mesylate) prescribing information, Armas Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c5c27f0f-4e45-4bca-bb9a-2d3f1c243348) |
| 2026-12-01 | “Ziprasidone is an atypical antipsychotic that is currently marketed in…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

