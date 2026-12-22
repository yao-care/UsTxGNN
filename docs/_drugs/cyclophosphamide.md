---
layout: default
title: Cyclophosphamide
parent: Model Prediction Only (L5)
nav_order: 556
drugbank_id: DB00531
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "CYCLOPHOSPHAMIDE"
predicted_indications: ["vertebral anomalies and variable endocrine and T-cell dysfunction", "retroperitoneal neoplasm"]
description: "Cyclophosphamide: predicted new indication Vertebral anomalies and variable endocrine and T-cell dysfunction (evidence level L5). In the US: 32 FDA applications (23 active)"
---

# Cyclophosphamide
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

## Cyclophosphamide: Vertebral anomalies and variable endocrine and T-cell dysfunction
{: .text-alpha }

## One-Sentence Summary

Cyclophosphamide is an alkylating chemotherapy and immunosuppressive agent that has long been marketed in the United States.
The TxGNN model predicts it may be relevant to **vertebral anomalies and variable endocrine and T-cell dysfunction**, with a score of 0.9938.
**No clinical trials and no publications** support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Vertebral anomalies and variable endocrine and T-cell dysfunction |
| TxGNN Prediction Score | 0.9938 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 32) |
| Number of FDA Applications | 32 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for cyclophosphamide: "The mechanism of action has not been fully characterized. However, cross-linking of tumor cell DNA may be involved. The active alkylating metabolites of cyclophosphamide interfere with the growth of susceptible rapidly proliferating malignant cells." ([DailyMed: Frindovyx (cyclophosphamide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5ad8ea65-4c98-487a-9c8d-df778765ec5e), label version 2026-08-26; accessed 2026-11-19.) As a drug class, cyclophosphamide is a nitrogen mustard alkylating agent. It is activated in the liver and cross-links DNA, which kills rapidly dividing cells and suppresses lymphocytes.

The predicted condition is a rare syndrome that combines skeletal (vertebral) anomalies with endocrine abnormalities and T-cell dysfunction. No mechanistic link to cyclophosphamide is evident. In a condition that already involves impaired T-cell function, a lymphocyte-depleting drug could worsen the immune deficiency. The high model score is therefore not backed by biological reasoning or by any study, and it should be read as a computational hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Cyclophosphamide has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information). The list below shows 5 of them and may be partial.

<!-- review:begin us-lic-20261105-cyclophosphamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Cyclophosphamide is marketed in the United States. All 12 licences on record are currently valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-cyclophosphamide-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040745 | CYCLOPHOSPHAMIDE | BAXTER HLTHCARE | Injectable; injection | Valid |
| ANDA204555 | CYCLOPHOSPHAMIDE | HENGRUI PHARMA | Injectable; injection | Valid |
| ANDA209872 | CYCLOPHOSPHAMIDE | PHARMAZONE | Capsule; oral | Valid |
| ANDA210046 | CYCLOPHOSPHAMIDE | AMNEAL | Injectable; injection | Valid |
| ANDA210890 | CYCLOPHOSPHAMIDE | AMNEAL PHARMS | Capsule; oral | Valid |

Showing 5 of 32 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Myelosuppression Risk | High (leukopenia and neutropenia are expected; thrombocytopenia and anaemia can occur) |
| Emetogenicity Classification | Moderate, rising to high at high intravenous doses |
| Monitoring Items | CBC with differential, liver and renal function, electrolytes, urinalysis for haematuria (bladder toxicity) |
| Handling Protection | Yes; follow cytotoxic drug handling regulations. Please refer to the package insert for details. |

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 records. Most listed ones are Moderate, with a few Minor. Main examples:
  - Amphotericin B products (conventional, lipid complex, cholesteryl sulfate, liposomal): Moderate
  - Bupropion, aprepitant and metronidazole: Moderate
  - Sulfonylurea and related antidiabetic agents (glimepiride, glipizide, glyburide, chlorpropamide, acetohexamide, tolazamide, tolbutamide, nateglinide, repaglinide, troglitazone): Moderate
  - Nitisinone: Moderate
  - Levofloxacin and ondansetron: Minor

Warnings and contraindications from the package insert are not available in the data compiled for this report. Please refer to the package insert for them.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (evidence level L5). Cyclophosphamide's immune-suppressing action gives no clear mechanistic reason to expect benefit in a condition with T-cell dysfunction, and it could be harmful.

**To proceed, the following is needed:**
- Mechanism of action data and a documented biological rationale linking cyclophosphamide to this syndrome
- Any case-level or preclinical evidence in the predicted condition
- Package insert warnings and contraindications, to assess safety in patients with pre-existing immune deficiency

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "All 12 licences on record are currently valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data for cyclophosphamide are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Frindovyx (cyclophosphamide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5ad8ea65-4c98-487a-9c8d-df778765ec5e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

