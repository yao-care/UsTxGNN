---
layout: default
title: Lapatinib Ditosylate
parent: Model Prediction Only (L5)
nav_order: 945
evidence_level: L5
indication_count: 1
drugbank_id: DB01259
monitor_inn: "Lapatinib"
predicted_indications: ["dermatofibrosarcoma protuberans"]
last_modified_at: 2026-12-20
description: "Lapatinib Ditosylate: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). In the US: 3 FDA applications (3 active)"
---

# Lapatinib Ditosylate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Lapatinib Ditosylate: Dermatofibrosarcoma protuberans
{: .text-alpha }

> Note: per the report rules, the H1 title uses the local name followed by the English name; since the page language is English, the name is written once.

## One-Sentence Summary

Lapatinib ditosylate is an oral dual tyrosine kinase inhibitor targeting EGFR (ErbB1) and HER2 (ErbB2).
The TxGNN model predicts it may be effective for **dermatofibrosarcoma protuberans**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction remains a hypothesis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9930 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 3) |
| Authorization Number | 3 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lapatinib ditosylate: "Lapatinib is a 4-anilinoquinazoline kinase inhibitor of the intracellular tyrosine kinase domains of both Epidermal Growth Factor Receptor (EGFR [ErbB1]) and of Human Epidermal Receptor Type 2 (HER2 [ErbB2]) receptors (estimated K i app values of 3nM and 13nM, respectively) with a dissociation half-life of greater than or equal to 300 minutes. Lapatinib inhibits ErbB-driven tumor cell growth in vitro and in various animal models." ([DailyMed: Tykerb (lapatinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eee37f88-ec6a-4c30-b8aa-e2c71f93088c), label version 2026-01-27; accessed 2026-12-20.) Based on general pharmacology, lapatinib inhibits the receptor tyrosine kinases EGFR and HER2, which signal through downstream PI3K/AKT and MAPK pathways.

Dermatofibrosarcoma protuberans (DFSP) is driven mainly by the COL1A1-PDGFB fusion, which causes constitutive PDGFR-beta activation. The established targeted therapy for it is imatinib, a PDGFR inhibitor. Lapatinib is not a known direct PDGFR inhibitor.

A plausible but unverified connection is that lapatinib acts on overlapping receptor tyrosine kinase signaling downstream pathways, or on EGFR expression in tumor tissue. The high TxGNN score (0.9930) should be treated as a model-generated hypothesis, not as evidence of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203007 | LAPATINIB DITOSYLATE | NATCO PHARMA LTD | Tablet; oral | Valid |
| ANDA217968 | LAPATINIB DITOSYLATE | TEVA PHARMS USA INC | Tablet; oral | Valid |
| NDA022059 | TYKERB | NOVARTIS | Tablet; oral | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. No clinical trials or publications directly study lapatinib in dermatofibrosarcoma protuberans, and lapatinib is not a known PDGFR inhibitor, whereas the disease is driven by PDGFR-beta activation.

**To proceed, the following is needed:**
- Mechanism of action data confirming a link between EGFR/HER2 inhibition and DFSP biology
- Preclinical studies (e.g., DFSP cell-line or xenograft models) testing lapatinib
- Package insert warnings and contraindications for safety screening
- Comparison against the established standard of care, imatinib

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tykerb (lapatinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eee37f88-ec6a-4c30-b8aa-e2c71f93088c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

