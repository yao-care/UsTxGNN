---
layout: default
title: Pemetrexed Monohydrate
parent: Model Prediction Only (L5)
nav_order: 1187
evidence_level: L5
indication_count: 3
drugbank_id: DB00642
monitor_inn: "Pemetrexed"
predicted_indications: ["pleural adenomatoid tumor", "pericardium cancer", "iminoglycinuria"]
last_modified_at: 2026-12-20
description: "Pemetrexed Monohydrate: predicted new indication Pleural adenomatoid tumor (evidence level L5). In the US: 30 FDA applications (22 active)"
---

# Pemetrexed Monohydrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Pemetrexed Monohydrate: Pleural adenomatoid tumor
{: .text-alpha }

## One-Sentence Summary

Pemetrexed monohydrate is a multi-targeted antifolate chemotherapy drug that blocks folate-dependent enzymes in rapidly dividing cells.
The TxGNN model predicts it may be effective for **pleural adenomatoid tumor**, but this is a model prediction only, with **0 clinical trials** and **0 publications** found for this disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural adenomatoid tumor |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 22 of 30) |
| Authorization Number | 30 (active: 22) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for pemetrexed monohydrate: "Pemetrexed is a folate analog metabolic inhibitor that disrupts folate-dependent metabolic processes essential for cell replication. In vitro studies show that pemetrexed inhibits thymidylate synthase (TS), dihydrofolate reductase (DHFR), and glycinamide ribonucleotide formyltransferase (GARFT), which are folate-dependent enzymes involved in the de novo biosynthesis of thymidine and purine nucleotides." ([DailyMed: Pemfexy (pemetrexed) prescribing information, Acacia Pharma, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=caef07ce-066b-4c48-98dc-974b05ebbbe0), label version 2026-06-18; accessed 2026-12-20.) Based on general pharmacology, pemetrexed inhibits thymidylate synthase, dihydrofolate reductase (DHFR) and glycinamide ribonucleotide formyltransferase (GARFT). These enzymes support nucleotide synthesis, so the drug acts mainly on rapidly proliferating cells.

The model's link is probably driven by similarity to malignant pleural mesothelioma, a disease in which pemetrexed is a standard therapy. However, adenomatoid tumors are benign lesions derived from mesothelial cells and are usually managed by surgical excision. A cytotoxic antifolate therefore has no clear rationale for this condition. The score of 0.9999 reflects model output only and is not supported by any trial or publication.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The product list below is a selection from the local licence records. Indication text is not recorded for these licences.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090384 | PEMETREXED DISODIUM | FRESENIUS KABI USA | Powder; intravenous | Valid |
| ANDA202596 | PEMETREXED DISODIUM | DR REDDYS | Powder; intravenous | Valid |
| ANDA203485 | PEMETREXED DISODIUM | ACCORD HLTHCARE | Powder; intravenous | Valid |
| ANDA203774 | PEMETREXED DISODIUM | APOTEX | Powder; intravenous | Valid |
| ANDA204890 | PEMETREXED DISODIUM | QILU PHARM HAINAN | Powder; intravenous | Valid |

Showing 5 of 30 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antifolate class) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count, liver and renal function (general practice for cytotoxic agents) |
| Handling Protection | Follow cytotoxic drug handling regulations |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone, with no trials or publications studying pleural adenomatoid tumor. The disease is benign and normally treated surgically, so exposing patients to a cytotoxic drug is not justified at present.

**To proceed, the following is needed:**
- Any direct clinical or preclinical evidence in adenomatoid tumors of the pleura
- A clear biological rationale showing that folate-pathway inhibition is relevant to this benign lesion
- Mechanism of action data and package insert safety information (warnings and contraindications)
- A risk-benefit assessment against surgical excision, the usual management

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Pemfexy (pemetrexed) prescribing information, Acacia Pharma, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=caef07ce-066b-4c48-98dc-974b05ebbbe0) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

