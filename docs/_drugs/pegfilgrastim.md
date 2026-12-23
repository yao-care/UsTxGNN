---
layout: default
title: Pegfilgrastim
parent: Model Prediction Only (L5)
nav_order: 1020
evidence_level: L5
indication_count: 2
monitor_inn: "PEGFILGRASTIM"
predicted_indications: ["severe nonproliferative diabetic retinopathy", "diabetic retinopathy"]
last_modified_at: 2026-12-23
description: "Pegfilgrastim: predicted new indication Severe nonproliferative diabetic retinopathy (evidence level L5). Approved use: Not stated in the compiled data (pegfilgrastim is generally known as…"
---

# Pegfilgrastim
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

## Pegfilgrastim: From Neutropenia Prevention to Severe Nonproliferative Diabetic Retinopathy
{: .text-alpha }

## One-Sentence Summary

Pegfilgrastim is a long-acting, PEGylated form of G-CSF that stimulates neutrophil production. The US approved-indication text was not available in the data compiled for this report.
The TxGNN model predicts it may be effective for **severe nonproliferative diabetic retinopathy** (and the broader **diabetic retinopathy**), but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the compiled data (pegfilgrastim is generally known as a neutrophil-stimulating agent) |
| Predicted New Indication | Severe nonproliferative diabetic retinopathy |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 (model prediction only) |
| US Market Status | Marketed (active FDA-approved applications: 10 of 10) |
| Number of FDA Applications | 10 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for pegfilgrastim: "Pegfilgrastim products are colony-stimulating factor that acts on hematopoietic cells by binding to specific cell surface receptors, thereby stimulating proliferation, differentiation, commitment, and end cell functional activation." ([DailyMed: Armlupeg (pegfilgrastim-unne) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c48fe1a7-63d7-4dce-bb53-a913cb0ade83), label version 2026-10-29; accessed 2026-11-19.) Based on general knowledge, pegfilgrastim is a PEGylated G-CSF analog that stimulates neutrophil production. No mechanistic link to diabetic retinopathy can be verified from the data compiled for this report.

One speculative argument is that G-CSF can mobilize bone marrow-derived progenitor cells, which might support vascular repair. The opposite is also plausible: G-CSF-driven neutrophil activation and inflammation could worsen retinal vascular pathology. The direction of effect is unknown.

The prediction comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The second predicted indication, diabetic retinopathy, is a broader parent of the severe NPDR entry and does not count as independent evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The current status of the US biologics licenses for pegfilgrastim is shown in the Quick Overview and in the table below, and the approved-indication text was not available for any of them.

<!-- review:begin us-lic-20261106-pegfilgrastim-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further licenses, NYVEPRIA (BLA761111, Pfizer) and STIMUFEND (BLA761173, Northstar Rx), are also cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-pegfilgrastim-1 -->

<!-- review:begin us-lic-20261124b-pegfilgrastim-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All seven US biologics licenses for pegfilgrastim are valid," Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-pegfilgrastim-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA125031 | NEULASTA | AMGEN | Syringe | Valid |
| BLA761039 | UDENYCA | COHERUS BIOSCIENCES INC | Injectable; injection | Valid |
| BLA761045 | ZIEXTENZO | SANDOZ INC | Injectable; injection | Valid |
| BLA761075 | FULPHILA | MYLAN GMBH | Injectable; injection | Valid |
| BLA761084 | FYLNETRA | KASHIV BIOSCIENCES LLC | Injectable; injection | Valid |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 potential interactions, all of the ones listed being Moderate severity. Examples include:
  - Chemotherapy and cytotoxic agents: paclitaxel, mercaptopurine, azacitidine, arsenic trioxide, trimetrexate, altretamine
  - Targeted and biologic agents: abemaciclib, acalabrutinib, avapritinib, alemtuzumab, aldesleukin, belantamab mafodotin
  - Radiopharmaceuticals: I-131 iobenguane, I-131 tositumomab, ibritumomab tiuxetan, fludeoxyglucose (18F)
  - Others: pegvaliase, levamisole

Package insert warnings and contraindications were not available in the compiled data. Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support is a very high model score (0.9989). There are no clinical trials or publications and no verifiable mechanism. G-CSF could plausibly help or harm in retinal vascular disease, so the direction of effect is unknown.

<!-- review:begin us-lic-20261106-pegfilgrastim-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no clinical trials or publications and no verifiable mechanism, although all seven US licenses are valid and the drug is marketed." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-pegfilgrastim-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A literature and trial search on G-CSF or progenitor cell mobilization in diabetic retinopathy, including any evidence of harm
- Preclinical evidence (e.g., diabetic retinopathy models) showing the direction of effect
- Assessment of route compatibility, since systemic injection would need to be justified against current ocular treatments

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Two further licenses, NYVEPRIA (BLA761111, Pfizer) and STIMUFEND (BLA761173, Northstar Rx), are also cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "all seven US licenses are valid and" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Armlupeg (pegfilgrastim-unne) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c48fe1a7-63d7-4dce-bb53-a913cb0ade83) |
| 2026-12-01 | Corrected: "All seven US biologics licenses for pegfilgrastim are valid," | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

