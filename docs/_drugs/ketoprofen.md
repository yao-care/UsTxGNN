---
layout: default
title: Ketoprofen
parent: Model Prediction Only (L5)
nav_order: 826
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "KETOPROFEN"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "WHIM syndrome", "juvenile arthritis due to defect in LACC1"]
description: "Ketoprofen: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the US: 15 FDA applications (3 active)"
---

# Ketoprofen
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

## Ketoprofen: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Ketoprofen is a nonsteroidal anti-inflammatory drug (NSAID), originally used for rheumatoid arthritis, osteoarthritis, and other arthropathies.
The TxGNN model predicts it may be effective for **acromesomelic dysplasia, Hunter-Thompson type**, but there are currently **0 clinical trials** and **0 publications** supporting this direction.
The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 15) |
| Number of FDA Applications | 15 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for ketoprofen: "In anti-inflammatory models ketoprofen has been shown to have inhibitory effects on prostaglandin and leukotriene synthesis, to have antibradykinin activity, as well as to have lysosomal membrane-stabilizing action. However, its mode of action, like that of other non-steroidal anti-inflammatory drugs, is not fully understood." ([DailyMed: Orudis (ketoprofen) prescribing information, Allegis Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=47d0b808-7142-c7a9-e063-6394a90a6e0d), label version 2026-01-07; accessed 2026-11-19.) Based on known information, ketoprofen is a cyclooxygenase (COX) inhibitor of the NSAID class with analgesic and anti-inflammatory activity. Its efficacy in arthritic conditions is established.

For the top prediction, however, **no credible mechanistic link was identified**. Acromesomelic dysplasia, Hunter-Thompson type, is a rare genetic skeletal dysplasia caused by loss-of-function variants in CDMP1/GDF5, which affects bone growth. Ketoprofen has no known effect on GDF5/BMP signaling. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions are mostly skeletal or developmental genetic disorders (e.g., brachyolmia, pseudoachondroplasia, brachydactyly-syndactyly syndrome) and show the same pattern. Only a few have an indirect, symptom-level rationale:
- **Juvenile arthritis due to LACC1 defect** (rank 10): NSAIDs may relieve symptoms, but they do not address the underlying autoinflammatory defect.
- **Pseudoachondroplasia** (rank 7): NSAIDs could provide supportive pain relief for secondary joint degeneration, not disease modification.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-ketoprofen-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Both products are oral formulations, and neither has a currently valid license." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ketoprofen-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA073516 | KETOPROFEN | TEVA | Capsule; oral | Valid |
| ANDA074014 | KETOPROFEN | MISEMER | Capsule; oral | Valid |
| ANDA075679 | KETOPROFEN | MYLAN | Capsule, extended release; oral | Valid |
| ANDA073515 | KETOPROFEN | TEVA | Capsule; oral | Discontinued in Drugs@FDA |
| ANDA073517 | KETOPROFEN | TEVA | Capsule; oral | Discontinued in Drugs@FDA |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level cautions (from the knowledge graph, not label text)**: Ketoprofen is linked to contraindication or caution signals in the following conditions:
  - Cardiovascular: hypertension and hypertensive disorder, myocardial infarction, coronary thrombosis, heart disease, cardiovascular disease
  - Gastrointestinal: peptic ulcer disease, active peptic ulcer disease
  - Organ function: liver failure, kidney disease, pyoureter
  - Haematological: blood coagulation disease, hemoglobinopathy
- **Drug Interactions**: The interaction screening returned 100 records; 20 are shown in the data compiled for this report.
  - **Moderate**: corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), aspirin (acetylsalicylic acid), metformin, sulfonylureas (glimepiride, chlorpropamide), mesalazine and balsalazide, naltrexone, potassium citrate and potassium bicarbonate, picosulfuric acid, and polyethylene glycol (3350 with electrolytes)
  - **Minor**: H2 blockers (famotidine, ranitidine, cimetidine) and linaclotide

Please refer to the package insert for the complete label warnings and contraindications, which are not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction has no clinical trials, no literature, and no credible mechanistic link (Evidence Level L5). Ketoprofen has no known effect on the GDF5 pathway underlying this disease.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (required before any safety screening)
- Detailed mechanism of action data (MOA)
- Preclinical or mechanistic evidence for a link between COX inhibition and GDF5/BMP signaling or the disease phenotype
- If a repurposing direction is pursued, consider the lower-ranked, mechanistically more plausible symptom-management candidates (spondyloarthropathy, juvenile arthritis) as research questions, supported by a literature and trial search for ketoprofen or NSAID-class evidence
- A review of regulatory and commercial feasibility

<!-- review:begin us-lic-20261106-ketoprofen-2 -->

> **Review correction (2026-12-01)**: Originally stated: "A review of regulatory and commercial feasibility, given that the drug is currently marketed in the US (2 of 2 licenses valid)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ketoprofen-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Both products are oral formulations, and neither has a currently valid license" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(2 of 2 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Orudis (ketoprofen) prescribing information, Allegis Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=47d0b808-7142-c7a9-e063-6394a90a6e0d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

