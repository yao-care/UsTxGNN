---
layout: default
title: Histidine
parent: Model Prediction Only (L5)
nav_order: 770
evidence_level: L5
indication_count: 2
monitor_inn: "HISTIDINE"
predicted_indications: ["gastroparesis (disease)", "sclerosing cholangitis"]
last_modified_at: 2026-11-24
description: "Histidine: predicted new indication gastroparesis (disease) (evidence level L5). Approved use: Not available"
---

# Histidine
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

## Histidine: From an Unspecified Original Indication to gastroparesis (disease)
{: .text-alpha }

## One-Sentence Summary

Histidine is an essential amino acid. The U.S. product records compiled for this report include a liquid product, and no approved indication is listed.
The TxGNN model predicts it may be effective for **gastroparesis**, but **0 clinical trials** and only **1 loosely related publication** support this prediction. The evidence is model-prediction only.

<!-- review:begin us-lic-20261201s-histidine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only U.S. product record compiled for this report is a cancelled liquid product, and it lists no approved indication." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-histidine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (the single U.S. record has no approved indication text) |
| Predicted New Indication | Gastroparesis |
| TxGNN Prediction Score | 0.9955 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 4) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Histidine is an amino acid and the precursor of histamine, but no approved original indication is recorded, so no mechanistic bridge to gastroparesis can be drawn from the compiled data.

The one publication retrieved (PMID 42668409) describes gastric amyloid pathology and mucosal denervation in hereditary ATTR amyloidosis. It did not test histidine and shows no histidine-related mechanism in gastric motility. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No direct or plausible link between histidine and gastroparesis has been established.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42668409](https://pubmed.ncbi.nlm.nih.gov/42668409/) | 2026 | Preclinical/clinical mixed (patients and mice) | Amyloid | Describes gastric amyloid pathology and mucosal denervation in ATTRv amyloidosis with gastrointestinal autonomic dysfunction. Histidine was not tested. |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 63083-7410 | L-Histidine High 7410 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 50845-0278 | Vital Skin Hair Nails | Liddell Laboratories, Inc. | Spray | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 44911-0665 | Metabatone | Energique, Inc. | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 83027-0116 | Metab | Nutritional Specialties, Inc. | Spray | NDC listing, no FDA application (unapproved homeopathic) |

<!-- licenses:end -->

---

## Safety Considerations

- **Disease contraindication signals (knowledge-graph based, not from label text):** The TxGNN knowledge graph links histidine to contraindication with several conditions:
  - Kidney: kidney disease, chronic kidney disease, chronic renal failure, end-stage renal failure, nephrolithiasis (including the SLC26A1-related form), nephrocalcinosis, acute urate nephropathy, pyoureter
  - Calcium and phosphorus: hypercalcemia, humoral hypercalcemia of malignancy, sarcoidosis, phosphorus metabolism disease
  - Cardiac: heart disease, cardiovascular disease, digitalis poisoning, ventricular fibrillation
  - Metabolic: phenylketonuria, disorders of phenylalanine metabolism

Please refer to the package insert for further safety information. No drug interaction data were found.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials, the single publication does not involve histidine, and no mechanistic link is evident. The U.S. product records in the data compiled for this report carry no indication text.

<!-- review:begin us-lic-20261201s-histidine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The only U.S. product record is valid (the drug is marketed) and has no indication." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-histidine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data for histidine
- Package insert warnings and contraindications
- Evidence that histidine influences gastric motility, from preclinical or clinical studies
- A review of the knowledge-graph contraindications (renal, cardiac, calcium-related) against the likely gastroparesis population

---

## Supplementary Note: Second-Ranked Prediction (Sclerosing Cholangitis)

The second prediction, **sclerosing cholangitis** (TxGNN score 0.9927, evidence level L4), has 8 publications and no clinical trials.

- **Mechanism:** Histidine is the precursor of histamine via L-histidine decarboxylase. Preclinical studies show that mast cell-derived histamine drives biliary proliferation and fibrosis in primary sclerosing cholangitis models (PMIDs 27351144, 35799467, 32054995, 29601088).
- **Direction of effect:** Reducing histamine signaling was beneficial in these models. Supplemental histidine could therefore be neutral or potentially harmful, so the evidence does not support repurposing histidine for this condition.
- **Status:** Treat it as a research question only.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “only record, cancelled” → records include a liquid product | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “only record valid, marketed” → records carry no indication text | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

