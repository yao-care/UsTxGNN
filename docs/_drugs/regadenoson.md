---
layout: default
title: Regadenoson
parent: Model Prediction Only (L5)
nav_order: 1114
drugbank_id: DB06213
evidence_level: L5
indication_count: 4
monitor_inn: "REGADENOSON"
predicted_indications: ["anaphylaxis", "food-dependent exercise-induced anaphylaxis", "esotropia", "pseudoallergy"]
last_modified_at: 2026-11-24
description: "Regadenoson: predicted new indication Anaphylaxis (evidence level L5). Approved use: Diagnostic agent for radionuclide myocardial perfusion imaging (MPI)"
---

# Regadenoson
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

## Regadenoson: From Diagnostic Pharmacologic Stress Agent to Anaphylaxis
{: .text-alpha }

## One-Sentence Summary

Regadenoson is a selective A2A adenosine receptor agonist, used as a diagnostic agent for radionuclide myocardial perfusion imaging (MPI).
The TxGNN model predicts it may be relevant to **anaphylaxis**, but **no clinical trials** and **no publications** currently support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Diagnostic agent for radionuclide myocardial perfusion imaging (MPI) (the data compiled for this report contains no approved-indication text on the licenses; this is taken from pharmacology data) |
| Predicted New Indication | Anaphylaxis |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 14) |
| Number of FDA Applications | 14 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Regadenoson is a selective A2A adenosine receptor agonist (it also binds A1, A2B and A3 receptors). According to the Mechanism of Action section of the FDA-approved prescribing information for regadenoson: "Regadenoson is a low affinity agonist (K i ≈ 1.3 µM) for the A 2A adenosine receptor, with at least 10-fold lower affinity for the A 1 adenosine receptor (K i > 16.5 µM), and weak, if any, affinity for the A 2B and A 3 adenosine receptors. Activation of the A 2A adenosine receptor by regadenoson produces coronary vasodilation and increases coronary blood flow (CBF)." ([DailyMed: Lexiscan (regadenoson) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=057289f4-2e18-4c1e-bed4-6c1858e2ef16), label version 2018-12-21; accessed 2026-11-19.) Receptor binding data confirm that it acts on adenosine receptors. In preclinical models, A2A signaling generally has anti-inflammatory and mast cell-stabilizing effects, which offers a theoretical link to allergic reactions.

However, the prediction is weak from a clinical standpoint. Regadenoson causes vasodilation and hypotension, whereas anaphylaxis requires rapid vasopressor support such as epinephrine. A vasodilator would be expected to worsen, not treat, anaphylactic shock. Regadenoson itself also carries rare hypersensitivity warnings. The high TxGNN score is a purely computational result and is not backed by any clinical or literature data.

**Other predictions in the list (all L5, all Hold):**

| Rank | Predicted Indication | TxGNN Score | Assessment |
|------|------|------|------|
| 2 | Food-dependent exercise-induced anaphylaxis | 0.9974 | The only plausible rationale is A2A modulation of mast cell activation. Its hemodynamic effects (vasodilation, tachycardia, hypotension) and use as a stress agent make it unsuitable for a condition triggered by exercise plus food. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |
| 3 | Esotropia | 0.9912 | No clear mechanistic link to ocular alignment disorders. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |
| 4 | Pseudoallergy | 0.9912 | A2A agonism could theoretically dampen mast cell degranulation, but this is speculative. Regadenoson's own flushing and hypersensitivity-like reactions argue for caution. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Approved-indication text is not available for any of them. The main authorizations are:

<!-- review:begin us-lic-20261105-regadenoson-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 12 licenses are valid. Approved-indication text is not available for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-regadenoson-1 -->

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

All products are injectable.

<!-- review:begin us-lic-20261106-regadenoson-3 -->

> **Review correction (2026-11-06)**: Originally stated: "The remaining seven ANDAs (International Medication Systems, Hikma, Baxter, Gland Pharma, Accord, Meitheal, Hospira) are also cancelled. All products are injectable." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-regadenoson-3 -->

## Safety Considerations

- **Disease contraindications from the knowledge graph** (these come from drug-disease contraindication edges in the TxGNN knowledge graph, not from label text). Listed conditions include:
  - Cardiovascular: hypertension, hypotensive disorder, aortic stenosis and related valve disease, mitral valve stenosis, atrioventricular block, sick sinus syndrome, coronary artery disease, pericarditis, pericardial effusion, carotid stenosis and carotid artery thrombosis, transient ischemic attack, vertebrobasilar insufficiency
  - Respiratory: asthma (including allergic and intrinsic forms), chronic obstructive pulmonary disease, bronchial disease
  - Neurological: epilepsy, autonomic nervous system disease, Horner syndrome
- **Drug Interactions** (10 records found):
  - Moderate-level interactions (DDInter) with caffeine, dipyridamole, dyphylline, theophylline, aminophylline and oxtriphylline. Methylxanthines and dipyridamole act on the adenosine pathway and may alter the effect of regadenoson.
  - Pharmacology data show binding to A1, A2A, A2B and A3 adenosine receptors.
- **Other considerations**: Regadenoson causes vasodilation, hypotension, tachycardia and flushing, and rare hypersensitivity reactions have been noted. These effects are especially relevant to anaphylaxis-related indications.

Please refer to the package insert for official warnings and contraindications, as label text was not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a computational score (L5). No trials or publications exist, and the drug's vasodilatory and hypotensive effects work against the treatment needs of anaphylaxis.

<!-- review:begin us-lic-20261105-regadenoson-2 -->

> **Review correction (2026-11-05)**: Originally stated: "No trials or publications exist, and the drug's vasodilatory and hypotensive effects work against the treatment needs of anaphylaxis. All 12 US licenses are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-regadenoson-2 -->

**To proceed, the following is needed:**
- Preclinical evidence that A2A agonism can control mast cell activation or anaphylaxis without causing harmful hypotension
- FDA package insert warnings and contraindications for formal safety screening
- Detailed mechanism-of-action data
- Clarification of the regulatory status of the US licenses (shown in the Quick Overview and in the table under US Market Information)
- Literature and trial searches that could support any of the four predicted indications

<!-- review:begin us-lic-20261201s-regadenoson-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory status of the 12 valid US licenses" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-regadenoson-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 12 licenses are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-05 | Removed: "All 12 US licenses are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "The remaining seven ANDAs (International Medication Systems, Hikma, Baxter, Gland Pharma, Accord, Meitheal, Hospira) are also cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action text is not available in the data compiled for this report, but r" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lexiscan (regadenoson) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=057289f4-2e18-4c1e-bed4-6c1858e2ef16) |
| 2026-12-01 | “12 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

