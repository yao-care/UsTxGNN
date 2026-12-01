---
layout: default
title: Voxelotor
parent: Model Prediction Only (L5)
nav_order: 1297
evidence_level: L5
indication_count: 7
monitor_inn: "VOXELOTOR"
predicted_indications: ["hereditary thrombocytopenia with normal platelets", "marcothrombocytopenia with mitral valve insufficiency", "dense granule disease", "transient neonatal thrombocytopenia", "thrombocytopenia", "acquired monoclonal Ig light chain-associated Fanconi syndrome", "primary release disorder of platelets"]
last_modified_at: 2026-11-20
description: "Voxelotor: predicted new indication Hereditary thrombocytopenia with normal platelets (evidence level L5). In the US: 2 FDA applications (0 active)"
---

# Voxelotor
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

## Voxelotor: Hereditary thrombocytopenia with normal platelets
{: .text-alpha }

## One-Sentence Summary

Voxelotor was originally used to treat sickle cell anemia. Any link to hereditary persistence of fetal hemoglobin comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
The TxGNN model predicts it may be effective for **hereditary thrombocytopenia with normal platelets**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hereditary thrombocytopenia with normal platelets |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 |
| US Market Status | Not marketed (licenses canceled: 2 of 2) |
| Number of FDA Applications | 2 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for voxelotor: "Voxelotor is a hemoglobin S (HbS) polymerization inhibitor that binds to HbS with a 1:1 stoichiometry and exhibits preferential partitioning to red blood cells (RBCs). By increasing the affinity of Hb for oxygen, voxelotor demonstrates dose-dependent inhibition of HbS polymerization." ([DailyMed: Oxbryta (voxelotor) prescribing information, Global Blood Therapeutics, Inc, A subsidiary of Pfizer Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c557fac-29ec-483f-b691-8a935d4decc3), label version 2023-12-26; accessed 2026-11-19.) Voxelotor is generally known as a hemoglobin S polymerization inhibitor that increases hemoglobin-oxygen affinity, which is the basis of its use in sickle cell anemia.

That mechanism acts on red blood cells. There is no evident connection to platelet production or function, which is the area affected by the predicted indication. Because no mechanistic bridge can be verified, the high score (0.9958) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The same pattern appears across the other predictions: six more platelet-related or unrelated conditions (such as macrothrombocytopenia with mitral valve insufficiency, dense granule disease, transient neonatal thrombocytopenia, thrombocytopenia, primary release disorder of platelets, and light chain-associated Fanconi syndrome) have scores between 0.9900 and 0.9958. None has any trial or publication support.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA213137 | OXBRYTA | GLOBAL BLOOD THERAPS | Tablet; oral | Discontinued in Drugs@FDA |
| NDA216157 | OXBRYTA | GLOBAL BLOOD THERAPS | Tablet, for suspension; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

The current US status, shown in the Quick Overview and in the table above, bears on the practical feasibility of any repurposing effort.

<!-- review:begin us-lic-20261201s-voxelotor-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both authorizations are cancelled, so there is currently no actively marketed voxelotor product in the US. This limits the practical feasibility of any repurposing effort." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-voxelotor-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query returned 100 records. Among those listed, the following are **Major**:
  - Dexamethasone
  - Clarithromycin
  - Eliglustat
  - Naloxegol

  Many others are **Moderate**, including hydrocortisone, prednisone, betamethasone, budesonide, triamcinolone, aprepitant, saxagliptin, naldemedine, nitisinone, repaglinide, simvastatin, and tinidazole. Corticosteroids are a prominent group among these interactions.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a TxGNN model (deep learning) score.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to test whether any biological bridge to platelet disorders exists
- Package insert warnings and contraindications, which are required before any safety screening
- Preclinical or literature evidence linking voxelotor to platelet production or function
- Clarification of the reasons for the cancellation of the US authorizations and of the regulatory path to supply the drug for any new study

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Oxbryta (voxelotor) prescribing information, Global Blood Therapeutics, Inc, A subsidiary of Pfizer Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c557fac-29ec-483f-b691-8a935d4decc3) |
| 2026-12-01 | “both cancelled, none marketed” → current status (pointer) bears on feasibility | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

