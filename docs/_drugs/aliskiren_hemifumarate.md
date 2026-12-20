---
layout: default
title: Aliskiren Hemifumarate
parent: Model Prediction Only (L5)
nav_order: 223
evidence_level: L5
indication_count: 6
drugbank_id: DB09026
monitor_inn: "Aliskiren"
predicted_indications: ["pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant hypertensive renal disease", "Braddock syndrome", "chronic pulmonary heart disease", "cerebrovascular disorder"]
last_modified_at: 2026-12-20
description: "Aliskiren Hemifumarate: predicted new indication Pulmonary hypertension owing to lung disease and/or hypoxia (evidence level L5). In the US: 7 FDA applications (2 active)"
---

# Aliskiren Hemifumarate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Aliskiren Hemifumarate: Pulmonary hypertension owing to lung disease and/or hypoxia
{: .text-alpha }

## One-Sentence Summary

Aliskiren hemifumarate is a direct renin inhibitor that blocks the first step of the renin-angiotensin system.
The TxGNN model predicts it may be useful for **pulmonary hypertension owing to lung disease and/or hypoxia**,
but the data compiled for this report contain **no clinical trials** and only **4 preclinical publications** for this disease, so the evidence is limited to model prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension owing to lung disease and/or hypoxia |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 7) |
| Authorization Number | 7 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for aliskiren hemifumarate: "Renin is secreted by the kidney in response to decreases in blood volume and renal perfusion. Renin cleaves angiotensinogen to form the inactive decapeptide angiotensin I (Ang I). Ang I is converted to the active octapeptide angiotensin II (Ang II) by ACE and non-ACE pathways." ([DailyMed: aliskiren prescribing information, Par Health USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f3fd2503-25ef-4660-a29a-f62c491e28fb), label version 2022-12-30; accessed 2026-12-20.) Based on known pharmacology, aliskiren is a direct renin inhibitor that suppresses the renin-angiotensin system (RAS) and reduces angiotensin II formation.

Intermittent hypoxia is reported to activate local and circulating RAS. In rats, angiotensin II drives sympathetic over-activity, and aliskiren attenuated atrial remodeling in a chronic intermittent hypoxia model. This offers a plausible, indirect link between RAS inhibition and hypoxia-related vascular and cardiac remodeling.

However, none of this work measured pulmonary vascular outcomes such as pulmonary artery pressure or pulmonary vascular resistance. The link to pulmonary hypertension therefore remains a hypothesis. Because no retrieved study directly addresses this disease, the evidence level is L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

All retrieved publications are preclinical and none studies pulmonary hypertension directly.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32982180](https://pubmed.ncbi.nlm.nih.gov/32982180/) | 2020 | Preclinical (rat in vivo) | Drug Des Devel Ther | Aliskiren and atrial remodeling in a rat chronic intermittent hypoxia model |
| [29645283](https://pubmed.ncbi.nlm.nih.gov/29645283/) | 2018 | Preclinical (rat in vivo) | J Physiol | Sympathoexcitation after intermittent hypoxia is mediated by circulating angiotensin II acting at the carotid body and subfornical organ |
| [39133776](https://pubmed.ncbi.nlm.nih.gov/39133776/) | 2024 | Preclinical (in vitro) | Am J Physiol Regul Integr Comp Physiol | Angiotensin II release from brain slices detected with sensor cells; relevant to brain RAS, not to the lung |
| [26502369](https://pubmed.ncbi.nlm.nih.gov/26502369/) | 2016 | Preclinical (in vitro/animal) | Transplantation | Calcineurin inhibitors upregulate local renin and VEGF in renal collecting ducts |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA206665 | ALISKIREN HEMIFUMARATE | PH HEALTH | Tablet; oral | Valid |
| NDA021985 | TEKTURNA | LXO IRELAND | Tablet; oral | Valid |
| NDA210709 | TEKTURNA | NODEN PHARMA | Capsule, pellet; oral | Discontinued in Drugs@FDA |
| NDA022107 | TEKTURNA HCT | NODEN PHARMA | Tablet; oral | Discontinued in Drugs@FDA |
| NDA022217 | VALTURNA | NOVARTIS | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

Literature in the compiled data notes that aliskiren combined with ACE inhibitors or ARBs in patients with type 2 diabetes (ALTITUDE trial) was associated with excess adverse events, including hyperkalemia, hypotension and renal concerns.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but no clinical trial or publication directly studies aliskiren in pulmonary hypertension. Only indirect, preclinical hypoxia and RAS data exist, so evidence is at L5.

**To proceed, the following is needed:**
- Preclinical testing in pulmonary hypertension models with pulmonary artery pressure and vascular resistance endpoints
- Mechanism of action data from DrugBank
- Package insert warnings and contraindications for safety screening
- A review of the dual RAS blockade risks (hyperkalemia, hypotension, renal effects) relevant to patients with lung disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: aliskiren prescribing information, Par Health USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f3fd2503-25ef-4660-a29a-f62c491e28fb) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

