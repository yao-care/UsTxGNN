---
layout: default
title: Methoxy Polyethylene Glycol-Epoetin Beta
parent: Model Prediction Only (L5)
nav_order: 913
evidence_level: L5
indication_count: 7
monitor_inn: "METHOXY POLYETHYLENE GLYCOL-EPOETIN BETA"
predicted_indications: ["primary release disorder of platelets", "Glanzmann thrombasthenia", "pseudo-von Willebrand disease", "severe nonproliferative diabetic retinopathy", "heparin cofactor 2 deficiency", "antithrombin deficiency type 2", "factor 5 excess with spontaneous thrombosis"]
last_modified_at: 2026-11-20
description: "Methoxy Polyethylene Glycol-Epoetin Beta: predicted new indication Primary release disorder of platelets (evidence level L5). Approved use: Not listed in the compiled data"
---

# Methoxy Polyethylene Glycol-Epoetin Beta
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Methoxy Polyethylene Glycol-Epoetin Beta: From Anemia Management to Primary Release Disorder of Platelets
{: .text-alpha }

## One-Sentence Summary

Methoxy polyethylene glycol-epoetin beta (US brand name Mircera) is a long-acting erythropoiesis-stimulating agent (ESA), but the data compiled for this report do not list an approved indication.
The TxGNN model predicts it may be effective for **primary release disorder of platelets**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so it rests on a model prediction alone.

<!-- review:begin us-lic-20261201s-methoxy_polyethylene_glycol-epoetin_beta-1 -->

> **Review correction (2026-12-01)**: Originally stated: "(marketed as Mircera)" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-methoxy_polyethylene_glycol-epoetin_beta-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the compiled data |
| Predicted New Indication | Primary release disorder of platelets |
| TxGNN Prediction Score | 0.9936 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for methoxy polyethylene glycol-epoetin beta: "Mircera is an erythropoietin receptor activator with greater activity in vivo as well as increased half-life, in contrast to erythropoietin. A primary growth factor for erythroid development, erythropoietin is produced in the kidney and released into the bloodstream in response to hypoxia." ([DailyMed: Mircera (methoxy polyethylene glycol-epoetin beta) prescribing information, Vifor (International) Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=22c56f2a-f73c-60e7-e054-00144ff88e88), label version 2026-08-14; accessed 2026-11-19.) Based on general knowledge of the drug class, methoxy polyethylene glycol-epoetin beta is a long-acting ESA that acts on the erythropoietin receptor to stimulate red blood cell production.

The link to a platelet secretion defect is weak and indirect. ESAs have been reported to influence platelet reactivity and thrombotic risk, but this does not suggest therapeutic benefit in a platelet function disorder. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**Other predicted indications (all L5, all Hold, no trials or literature):**

| Rank | Predicted Indication | TxGNN Score | Comment |
|------|------|------|------|
| 2 | Glanzmann thrombasthenia | 0.9930 | Caused by an integrin αIIbβ3 defect, unrelated to erythropoietin receptor signaling |
| 3 | Pseudo-von Willebrand disease | 0.9925 | Caused by a gain-of-function GP1BA variant, with no established link to the erythropoietin pathway |
| 4 | Severe nonproliferative diabetic retinopathy | 0.9915 | Biologically plausible, but ESA exposure could promote retinal neovascularization, so this is a potential safety concern |
| 5 | Heparin cofactor 2 deficiency | 0.9910 | Prothrombotic condition; ESA thrombosis risk is undesirable |
| 6 | Antithrombin deficiency type 2 | 0.9907 | Prothrombotic condition; ESA thrombosis risk is a concern |
| 7 | Factor 5 excess with spontaneous thrombosis | 0.9904 | Hypercoagulable condition; the association more likely indicates risk than opportunity |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA125164 | MIRCERA | HOFFMAN-LA ROCHE | Solution; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

No drug interaction records were found, and no contraindications from the knowledge graph were identified. Based on general knowledge of the ESA class, thromboembolic risk is a concern, particularly for the predicted indications involving hypercoagulable states, and retinal neovascularization is a concern for diabetic retinopathy. These points are not drawn from the compiled data and require verification.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone, with no clinical or literature support. The proposed mechanistic links are weak, and several predicted indications are thrombotic conditions in which ESA thrombosis risk would be a safety concern.

<!-- review:begin us-lic-20261031-methoxy_polyethylene_glycol-epoetin_beta-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The proposed mechanistic links are weak, and several predicted indications are thrombotic conditions in which ESA thrombosis risk would be a safety concern. The only US license is cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-methoxy_polyethylene_glycol-epoetin_beta-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (blocking gap for safety screening)
- Mechanism of action data
- Original approved indication text
- Preclinical or mechanistic evidence for any predicted indication, with a prior safety review for the thrombotic and retinopathy candidates
- Clarification of the regulatory and supply status

<!-- review:begin us-lic-20261106-methoxy_polyethylene_glycol-epoetin_beta-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the regulatory and supply status given the cancelled license" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-methoxy_polyethylene_glycol-epoetin_beta-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given the cancelled license" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mircera (methoxy polyethylene glycol-epoetin beta) prescribing information, Vifor (International) Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=22c56f2a-f73c-60e7-e054-00144ff88e88) |
| 2026-12-01 | “marketed as Mircera” → US brand name Mircera | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

