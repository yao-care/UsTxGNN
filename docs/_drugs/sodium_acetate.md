---
layout: default
title: Sodium Acetate
parent: Model Prediction Only (L5)
nav_order: 1167
drugbank_id: DB09395
evidence_level: L5
indication_count: 10
monitor_inn: "Sodium acetate"
predicted_indications: ["congenital prothrombin deficiency", "epiglottitis", "urinary tract infection (disease)", "sclerosing cholangitis", "Ureaplasma urethritis", "gonococcal urethritis", "dyspepsia", "uterine inflammatory disease", "gastroparesis (disease)", "xanthogranulomatous pyelonephritis"]
last_modified_at: 2026-11-12
description: "Sodium Acetate: predicted new indication Congenital prothrombin deficiency (evidence level L5). Approved use: No approved indication text is available in the US licence records"
---

# Sodium Acetate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Sodium Acetate: From an Electrolyte/Alkalinizing Agent to Congenital Prothrombin Deficiency
{: .text-alpha }

## One-Sentence Summary

Sodium acetate is an electrolyte and alkalinizing agent, and a source of sodium. It is also used as an excipient or buffer in many other products.
The TxGNN model predicts it may be effective for **congenital prothrombin deficiency**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction.
The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | No approved indication text is available in the US licence records |
| Predicted New Indication | Congenital prothrombin deficiency |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 21 of 55; OTC monograph / unapproved listings: 13) |
| Number of FDA Applications | 55 (active: 21) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on general pharmacology, sodium acetate is an electrolyte source. Acetate is metabolised to bicarbonate, giving it an alkalinizing effect.

Congenital prothrombin deficiency is a monogenic coagulation disorder (F2 gene) that is treated by replacing the missing clotting factor. No plausible mechanistic link between sodium acetate and prothrombin function was identified. The high TxGNN score is most likely a TxGNN model (deep learning) artifact and is not supported by clinical or literature evidence.

The other top-ranked predictions are similarly weak, including epiglottitis, urinary tract infection, sclerosing cholangitis, Ureaplasma and gonococcal urethritis, dyspepsia, uterine inflammatory disease, gastroparesis and xanthogranulomatous pyelonephritis. Most are infections treated with antibiotics, which sodium acetate does not provide. The only speculative link is for urinary tract infection, where urine alkalinization could change urine pH. This is not an established therapy and may even favour some pathogens.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for congenital prothrombin deficiency.

Literature retrieved for lower-ranked predictions does not support a therapeutic role either. For dyspepsia and gastroparesis, the papers use acetate (e.g., the ¹³C-sodium acetate breath test) only as a diagnostic tracer for gastric emptying. They evaluate other agents (nizatidine, rikkunshi-to, maropitant) or are physiology studies, and none test sodium acetate as a treatment.

## US Market Information

The products below are those in the compiled data.

<!-- review:begin us-lic-20261105-sodium_acetate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 12 US licenses are valid and none has approved indication text. The products below are those in the compiled data, and many contain sodium acetate as a component or excipient rather than as the active ingredient." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-sodium_acetate-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA206687 | SODIUM ACETATE | FRESENIUS KABI USA | Solution; intravenous | Valid |
| ANDA214805 | SODIUM ACETATE | MILLA PHARMS | Solution; intravenous | Valid |
| ANDA216920 | SODIUM ACETATE | HIKMA | Solution; intravenous | Valid |
| ANDA218469 | SODIUM ACETATE | AMNEAL | Solution; intravenous | Valid |
| ANDA219826 | SODIUM ACETATE | SOMERSET THERAPS LLC | Solution; intravenous | Valid |

Showing 5 of 68 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 30 interactions were recorded. Those listed include the following:
  - Moderate: doxycycline, tetracycline, minocycline, acetylsalicylic acid, choline salicylate, ephedrine, pseudoephedrine, amphetamine, dextroamphetamine, benzphetamine, methenamine
  - Minor: chlorpropamide, tolazamide, glipizide, glyburide, acetohexamide, tolbutamide, memantine, methotrexate
- **Knowledge-graph contraindication signals** (from the TxGNN knowledge graph, not from label text):
  - Kidney disease: kidney disease, chronic kidney disease, chronic renal failure, end-stage renal failure, anuria, nephrolithiasis, nephrocalcinosis, acute urate nephropathy
  - Cardiac: heart disease, cardiovascular disease, atrioventricular block, ventricular fibrillation, digitalis poisoning
  - Metabolic: hypercalcemia, humoral hypercalcemia of malignancy, sarcoidosis, phosphorus metabolism disease, hypoaldosteronism, phenylketonuria and other disorders of phenylalanine metabolism
  - Neuromuscular: hyperkalemic periodic paralysis, periodic paralysis, myotonia congenita

Please refer to the package insert for label-based warnings and contraindications, as these were not available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no clinical trials or supporting literature and no plausible mechanistic link to prothrombin deficiency. Standard treatment is factor replacement.

<!-- review:begin us-lic-20261106-sodium_acetate-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Standard treatment is factor replacement, and the market status is cancelled only." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-sodium_acetate-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Any preclinical or mechanistic evidence linking acetate to coagulation
- Route compatibility and similarity-to-original-indication analyses
- A review of whether a higher-priority candidate indication should be pursued instead, since none of the top 10 predictions has supporting evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 12 US licenses are valid and none has approved indication text. , and many contain sodium acetate as a component or excipient rather tha" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "and the market status is cancelled only" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

