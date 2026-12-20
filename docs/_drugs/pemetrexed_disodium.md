---
layout: default
title: Pemetrexed Disodium
parent: Model Prediction Only (L5)
nav_order: 1186
evidence_level: L5
indication_count: 3
drugbank_id: DB00642
monitor_inn: "Pemetrexed"
predicted_indications: ["pleural adenomatoid tumor", "pericardium cancer", "iminoglycinuria"]
last_modified_at: 2026-12-20
description: "Pemetrexed Disodium: predicted new indication Pleural adenomatoid tumor (evidence level L5). In the US: 25 FDA applications (17 active)"
---

# Pemetrexed Disodium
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

## Pemetrexed Disodium: Pleural adenomatoid tumor
{: .text-alpha }

## One-Sentence Summary

Pemetrexed disodium is a multitargeted antifolate chemotherapy drug that is currently marketed in the United States.
The TxGNN model predicts it may be effective for **pleural adenomatoid tumor**, but **no clinical trials and no publications** were found for this specific disease, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural adenomatoid tumor |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 25) |
| Authorization Number | 25 (active: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for pemetrexed disodium: "Pemetrexed is a folate analog metabolic inhibitor that disrupts folate-dependent metabolic processes essential for cell replication. In vitro studies show that pemetrexed inhibits thymidylate synthase (TS), dihydrofolate reductase (DHFR), and glycinamide ribonucleotide formyltransferase (GARFT), which are folate-dependent enzymes involved in the de novo biosynthesis of thymidine and purine nucleotides." ([DailyMed: Pemfexy (pemetrexed) prescribing information, Acacia Pharma, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=caef07ce-066b-4c48-98dc-974b05ebbbe0), label version 2026-06-18; accessed 2026-12-20.) Pemetrexed is generally known as a multitargeted antifolate that inhibits thymidylate synthase, dihydrofolate reductase and glycinamide ribonucleotide formyltransferase, and it is established in malignant pleural mesothelioma.

A possible link is that adenomatoid tumors are of mesothelial origin, so the model may be picking up similarity to mesothelioma. However, adenomatoid tumors are benign, and there is little rationale for exposing patients to cytotoxic chemotherapy. The very high score (0.9999) is a computational output only and may reflect disease similarity rather than a genuine therapeutic opportunity.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The licence records compiled for this report list 25 single-ingredient products (17 valid, 8 cancelled), including the brand product ALIMTA (Lilly) and numerous generic powder and solution formulations. None of these records carries approved-indication text, so no indication is summarized here.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090384 | PEMETREXED DISODIUM | FRESENIUS KABI USA | Powder; intravenous | Valid |
| ANDA202596 | PEMETREXED DISODIUM | DR REDDYS | Powder; intravenous | Valid |
| ANDA203485 | PEMETREXED DISODIUM | ACCORD HLTHCARE | Powder; intravenous | Valid |
| ANDA203774 | PEMETREXED DISODIUM | APOTEX | Powder; intravenous | Valid |
| ANDA204890 | PEMETREXED DISODIUM | QILU PHARM HAINAN | Powder; intravenous | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antifolate class) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions (myelosuppression is generally a recognized concern for this class) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count, liver and renal function |
| Handling Protection | Follow cytotoxic drug handling regulations |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No trials or publications directly address pleural adenomatoid tumor, so the evidence level is L5 and the prediction is model-based only. Because the tumor is benign, the risk-benefit balance of a cytotoxic drug is unfavorable.

**To proceed, the following is needed:**
- Studies or case data directly addressing pemetrexed in adenomatoid tumors of the pleura
- Mechanism-of-action data for pemetrexed
- Package insert warnings and contraindications
- A clear clinical rationale for cytotoxic therapy in a benign tumor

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

