---
layout: default
title: Butenafine
parent: Model Prediction Only (L5)
nav_order: 481
evidence_level: L5
indication_count: 2
monitor_inn: "BUTENAFINE"
predicted_indications: ["endothrix infectious disease", "ectothrix infectious disease"]
last_modified_at: 2026-11-24
description: "Butenafine: predicted new indication endothrix infectious disease (evidence level L5). In the US: 5 FDA applications (3 active)"
---

# Butenafine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Butenafine: benzylamine antifungal (squalene epoxidase inhibitor) → endothrix infectious disease
{: .text-alpha }

## One-Sentence Summary

Butenafine is a topical benzylamine antifungal that has been available in the US as creams and a gel (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **endothrix infectious disease**.
There are currently **no registered clinical trials** and **no publications** supporting this prediction, so it rests on the model prediction alone.

<!-- review:begin us-lic-20261201m-butenafine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Butenafine is a topical benzylamine antifungal that is available in the US as creams and a gel." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-butenafine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | endothrix infectious disease |
| TxGNN Prediction Score | 0.9902 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 5) |
| Number of FDA Applications | 5 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of butenafine as: Squalene monooxygenase inhibitor ([ChEMBL CHEMBL1200397 (butenafine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200397), CC BY-SA 3.0; accessed 2026-12-01.) Butenafine belongs to the benzylamine class of antifungals, which act by inhibiting squalene epoxidase and so disrupting fungal cell membrane synthesis. Its efficacy against dermatophyte skin infections is the basis for the prediction.

Endothrix infections, such as those caused by *Trichophyton tonsurans*, are dermatophyte infections in which the fungus grows inside the hair shaft. Because the causative organisms are dermatophytes, an antifungal that targets squalene epoxidase is mechanistically plausible.

There is an important limitation. Topical butenafine penetrates the hair follicle poorly, and infections involving the hair shaft usually need systemic therapy. The prediction is therefore mechanistically reasonable but practically uncertain, and no study retrieved for this report tests it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The US products in the FDA data include topical creams. The local records do not include approved-indication text, and the record set may be partial.

<!-- review:begin us-lic-20261201s-butenafine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The available US products are topical: a cream and a gel. All are single-ingredient products." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-butenafine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA205181 | BUTENAFINE HYDROCHLORIDE | SUN PHARMA CANADA | Cream; topical | Valid |
| NDA020663 | MENTAX | MYLAN BERTEK | Cream; topical | Valid |
| NDA021307 | LOTRIMIN ULTRA | BAYER HEALTHCARE LLC | Cream; topical | Valid |
| NDA020524 | MENTAX | PHARMOBEDIENT | Cream; topical | Discontinued in Drugs@FDA |
| NDA021408 | MENTAX-TC | PHARMOBEDIENT | Cream; topical | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high (0.9902), but no trials or publications address this disease, so the evidence level is L5. Topical delivery may not reach infection inside the hair shaft, which weakens the practical case.

**To proceed, the following is needed:**
- Retrieve and review the package insert for warnings and contraindications.
- Obtain detailed mechanism of action data.
- Assess whether topical butenafine can reach the hair follicle and hair shaft, or whether a systemic route would be required.
- Search for preclinical, in vitro (e.g., activity against *Trichophyton tonsurans*) or clinical data in hair-shaft dermatophyte infections.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “cream and gel, all single-ingredient” → FDA data include topical creams | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Butenafine is a topical benzylamine antifungal that is available in th…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200397 (butenafine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200397) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

