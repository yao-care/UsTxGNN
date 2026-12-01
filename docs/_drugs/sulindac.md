---
layout: default
title: Sulindac
parent: Model Prediction Only (L5)
nav_order: 1188
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "SULINDAC"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "brachyolmia", "myosclerosis", "pseudoachondroplasia", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "WHIM syndrome", "hypermobility of coccyx"]
description: "Sulindac: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the US: 14 FDA applications (6 active)"
---

# Sulindac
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

## Sulindac: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Sulindac is a nonsteroidal anti-inflammatory drug (NSAID) originally used for inflammatory and degenerative joint conditions such as rheumatoid arthritis, osteoarthritis, ankylosing spondylitis, gout, bursitis and tendinitis.
The TxGNN model predicts it may be effective for **acromesomelic dysplasia, Hunter-Thompson type**, but **no clinical trials and no publications** currently support this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 14) |
| Number of FDA Applications | 14 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulindac as: Cyclooxygenase inhibitor ([ChEMBL CHEMBL15770 (sulindac): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL15770), CC BY-SA 3.0; accessed 2026-11-19.) Based on general knowledge, sulindac is a cyclooxygenase (COX) inhibitor that reduces prostaglandin synthesis, and its efficacy in inflammatory joint disease is established.

The predicted disease is a rare skeletal dysplasia caused by loss-of-function mutations in CDMP1/GDF5, which disrupt BMP/GDF5 signaling during skeletal development. Sulindac's COX inhibition has no known link to this signaling defect. The very high TxGNN score (0.999) is therefore a model output only, likely reflecting network proximity to other skeletal and joint disease nodes rather than a mechanism-based rationale. At most, NSAIDs might relieve joint pain symptomatically, which is not disease-modifying repurposing.

The other top-ranked predictions show the same pattern. Most are rare congenital skeletal or developmental disorders (brachyolmia, pseudoachondroplasia, brachydactyly-syndactyly syndrome and others) with no supporting evidence. The most biologically coherent candidate is rheumatoid vasculitis (rank 9), an extra-articular complication of rheumatoid arthritis, but NSAIDs are generally not effective for vasculitis, and no evidence was provided for it either.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA071795 | SULINDAC | WATSON LABS | Tablet; oral | Valid |
| ANDA071891 | SULINDAC | WATSON LABS | Tablet; oral | Valid |
| ANDA072050 | SULINDAC | SUN PHARM INDUSTRIES | Tablet; oral | Valid |
| ANDA072051 | SULINDAC | SUN PHARM INDUSTRIES | Tablet; oral | Valid |
| ANDA072710 | SULINDAC | Epic Pharma, LLC | Tablet; oral | Valid |

Showing 5 of 14 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The only dosage form is oral tablet.

<!-- review:begin us-lic-20261106-sulindac-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All six records are cancelled; only the first five are shown. The only dosage form is oral tablet." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-sulindac-1 -->

## Safety Considerations

**Contraindications / cautions from the drug-disease knowledge graph** (these come from knowledge-graph relationships, not from package insert text):
- Cardiovascular: hypertension, congestive heart failure, myocardial infarction, coronary thrombosis, cardiovascular and heart disease
- Gastrointestinal: peptic ulcer disease (including active peptic ulcer disease), gallbladder disease
- Renal and urinary: kidney disease, nephrolithiasis, acute urate nephropathy
- Hepatic: liver disease
- Haematological: blood coagulation disease, anaemia, hemoglobinopathy
- Autoimmune and connective tissue: systemic lupus erythematosus (including paediatric), connective tissue disease
- Other: bone disease, cartilage disease, substance abuse/dependence

Several of these (bone and cartilage disease, connective tissue disease) overlap with the predicted skeletal indications and should be reviewed carefully.

**Drug Interactions** (a screening query returned 100 interactions; the main ones from the 20 listed are shown):
- **Moderate**: acetylsalicylic acid, corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), mesalazine, balsalazide, metformin, sulfonylureas (chlorpropamide, glimepiride), potassium citrate, potassium bicarbonate, and bowel-preparation agents (picosulfuric acid, polyethylene glycol with electrolytes, sodium sulfate)
- **Minor**: famotidine, ranitidine, cimetidine, linaclotide

Please refer to the package insert for full safety information, as label warnings were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model score.

**To proceed, the following is needed:**
- Mechanism of action data for sulindac and a credible biological rationale linking it to GDF5/BMP signaling or skeletal development
- Preclinical evidence (for example, cell or animal models of GDF5-related dysplasia)
- Package insert warnings and contraindications to complete safety screening
- Clarification of regulatory and commercial status

<!-- review:begin us-lic-20261106-sulindac-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of regulatory and commercial status, since the drug is marketed in the US with 6 of 6 licenses valid" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-sulindac-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All six records are cancelled; only the first five are shown" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 6 of 6 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available from the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL15770 (sulindac): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL15770) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

