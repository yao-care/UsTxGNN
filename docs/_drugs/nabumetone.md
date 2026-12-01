---
layout: default
title: Nabumetone
parent: Model Prediction Only (L5)
nav_order: 949
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "NABUMETONE"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachyolmia", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "WHIM syndrome", "rheumatoid nodulosis"]
description: "Nabumetone: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the US: 15 FDA applications (8 active)"
---

# Nabumetone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Nabumetone: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Nabumetone is a nonsteroidal anti-inflammatory drug (NSAID) originally used to treat rheumatoid arthritis, osteoarthritis and other arthropathies.
The TxGNN model predicts it may be effective for **acromesomelic dysplasia, Hunter-Thompson type**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 15) |
| Number of FDA Applications | 15 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of nabumetone as: Cyclooxygenase-2 inhibitor ([ChEMBL CHEMBL1070 (nabumetone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1070), CC BY-SA 3.0; accessed 2026-11-19.) Nabumetone is known to be an NSAID and a prodrug of 6-MNA, a preferential COX-2 inhibitor. Its efficacy in rheumatoid arthritis and osteoarthritis comes from reducing prostaglandin-mediated inflammation and pain.

Acromesomelic dysplasia, Hunter-Thompson type, is a skeletal dysplasia caused by loss-of-function mutations in CDMP1/GDF5, which disrupt BMP signaling and cartilage formation. COX inhibition has no known corrective effect on this pathway. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. At most, an NSAID might relieve secondary joint pain, and no data support even that.

**Other predictions reviewed:** Among the top 10 predictions, the others are also weakly supported. Most are rare genetic or developmental disorders with no mechanistic link (brachyolmia, brachydactyly-syndactyly syndrome, WHIM syndrome and others). Two have class-level indirect support and are marked as research questions (evidence level L4):
- **Rheumatoid nodulosis**: related to rheumatoid arthritis, a labeled indication, so joint symptoms might be relieved, but the nodules themselves would not be treated.

Pseudoachondroplasia (rank 7) could involve palliative pain relief for early-onset osteoarthritis, but this is not disease-modifying and is unsupported by data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-nabumetone-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All four authorizations are for oral products and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nabumetone-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075280 | NABUMETONE | CHARTWELL RX | Tablet; oral | Valid |
| ANDA076009 | NABUMETONE | CHARTWELL MOLECULES | Tablet; oral | Valid |
| ANDA078420 | NABUMETONE | SCIEGEN PHARMS | Tablet; oral | Valid |
| ANDA078671 | NABUMETONE | INVAGEN PHARMS | Tablet; oral | Valid |
| ANDA090445 | NABUMETONE | ANNORA PHARMA | Tablet; oral | Valid |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (not label text):** hypertension and hypertensive disorders, kidney disease, liver disease, gallbladder disease, peptic ulcer disease (including active), substance abuse/dependence, blood coagulation disease, myocardial infarction, coronary thrombosis, hemoglobinopathy, cardiovascular disease and heart disease. These are consistent with the known risks of NSAIDs.
- **Drug Interactions:** The interaction query returned 100 records. Most of those shown are Moderate, and a few are Minor. The main ones are:
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide (Moderate)
  - Antidiabetic drugs: metformin, glimepiride, chlorpropamide (Moderate)
  - Aspirin (acetylsalicylic acid) (Moderate)
  - Mesalazine and balsalazide (Moderate)
  - Potassium citrate, potassium bicarbonate, sodium sulfate, picosulfuric acid, polyethylene glycol with electrolytes and vancomycin (Moderate)
  - Ranitidine, cimetidine and linaclotide (Minor)

Please refer to the package insert for the full warnings, as label warnings were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for acromesomelic dysplasia, Hunter-Thompson type, has no clinical trials or literature and no plausible mechanism (a BMP/GDF5 signaling defect that COX inhibition does not address). Evidence is model prediction only (L5).

<!-- review:begin us-lic-20261106-nabumetone-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 4 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nabumetone-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Preclinical or mechanistic evidence for any link between COX-2 inhibition and GDF5/BMP signaling or chondrogenesis
- If a symptom-focused route is pursued, shift attention to the L4 candidates (spondyloarthropathy, rheumatoid nodulosis) and look for nabumetone-specific studies
- Route and formulation compatibility assessment

<!-- review:begin us-lic-20261106-nabumetone-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Route and formulation compatibility assessment and clarification of the cancelled market status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nabumetone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All four authorizations are for oral products and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "and clarification of the cancelled market status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 4 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1070 (nabumetone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1070) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

