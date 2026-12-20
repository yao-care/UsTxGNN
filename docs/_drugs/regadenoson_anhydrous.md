---
layout: default
title: Regadenoson Anhydrous
parent: Model Prediction Only (L5)
nav_order: 1301
evidence_level: L5
indication_count: 4
drugbank_id: DB06213
monitor_inn: "Regadenoson"
predicted_indications: ["anaphylaxis", "food-dependent exercise-induced anaphylaxis", "esotropia", "pseudoallergy"]
last_modified_at: 2026-12-20
description: "Regadenoson Anhydrous: predicted new indication Anaphylaxis (evidence level L5). In the US: 14 FDA applications (12 active)"
---

# Regadenoson Anhydrous
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Regadenoson Anhydrous: Anaphylaxis
{: .text-alpha }

## One-Sentence Summary

Regadenoson Anhydrous is a short-acting, single-bolus pharmacologic stress agent that is marketed in the United States.
The TxGNN model predicts it may be relevant to **anaphylaxis**, but **no clinical trials and no publications** were found to support this direction, so the prediction remains purely computational.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Anaphylaxis |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 14) |
| Authorization Number | 14 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for regadenoson anhydrous: "Regadenoson is a low affinity agonist (K i ≈ 1.3 µM) for the A 2A adenosine receptor, with at least 10-fold lower affinity for the A 1 adenosine receptor (K i > 16.5 µM), and weak, if any, affinity for the A 2B and A 3 adenosine receptors. Activation of the A 2A adenosine receptor by regadenoson produces coronary vasodilation and increases coronary blood flow (CBF)." ([DailyMed: Lexiscan (regadenoson) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=057289f4-2e18-4c1e-bed4-6c1858e2ef16), label version 2018-12-21; accessed 2026-12-20.) From the rationale prepared for this candidate, regadenoson is a selective A2A adenosine receptor agonist. A2A activation raises cAMP in mast cells and other immune cells and can suppress degranulation and release of inflammatory mediators, which gives a theoretical link to anaphylaxis, a mast cell-driven reaction.

This link is weak and in part contradictory. Adenosine signaling depends on context: A1 and A3 receptor activation can promote mast cell activation and bronchoconstriction. Regadenoson itself carries label warnings for hypersensitivity reactions, including anaphylaxis, and for bronchospasm, so the known safety signal runs opposite to the predicted benefit. The drug is also used as a single diagnostic bolus, which does not fit the treatment of an acute emergency such as anaphylaxis. The high score is a computational prediction only.

Other predictions generated for this drug (such as food-dependent exercise-induced anaphylaxis, esotropia and pseudoallergy) also lack any supporting studies and are not assessed further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The local data list 14 US licences for single-ingredient regadenoson solution, of which 12 are valid and 2 are cancelled. The list is complete. Approved-indication text was not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA207320 | REGADENOSON | GLAND | Solution; intravenous | Valid |
| ANDA207604 | REGADENOSON | APOTEX | Solution; intravenous | Valid |
| ANDA212806 | REGADENOSON | MEITHEAL | Solution; intravenous | Valid |
| ANDA213210 | REGADENOSON | DR REDDYS | Solution; intravenous | Valid |
| ANDA213236 | REGADENOSON | ACCORD HLTHCARE | Solution; intravenous | Valid |

Showing 5 of 14 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Other valid ANDAs belong to Accord Healthcare, IMS, Hospira, Hikma, Eugia Pharma, Baxter Healthcare and Indies Pharma. The Mylan (ANDA213856) and GE Healthcare (ANDA215955) licences are cancelled.

## Safety Considerations

Structured safety data (warnings, contraindications, drug interactions) were not available in the data compiled for this report. Please refer to the package insert for safety information.

Of note for this proposal, the rationale prepared for this candidate states that regadenoson labelling includes warnings for hypersensitivity reactions (including anaphylaxis), bronchospasm, and cardiovascular effects such as tachycardia, hypotension and arrhythmia risk. These are directly relevant to any use in anaphylaxis.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has only a model score behind it (Evidence Level L5), with no trials or publications. The known pharmacology and safety warnings point in the opposite direction of the predicted benefit, and a single-bolus diagnostic agent does not suit an acute emergency indication.

**To proceed, the following is needed:**
- Full package insert warnings and contraindications (currently a blocking data gap)
- Mechanism of action data to assess A2A versus A1/A3 effects on mast cells
- Preclinical evidence of mast cell inhibition or anaphylaxis models with regadenoson
- Any clinical or observational data in anaphylaxis, including hypersensitivity reports

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lexiscan (regadenoson) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=057289f4-2e18-4c1e-bed4-6c1858e2ef16) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

