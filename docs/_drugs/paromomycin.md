---
layout: default
title: Paromomycin
parent: Model Prediction Only (L5)
nav_order: 1016
evidence_level: L5
indication_count: 8
monitor_inn: "PAROMOMYCIN"
predicted_indications: ["idiopathic copper-associated cirrhosis", "hepatoportal sclerosis", "hepatopulmonary syndrome", "early-onset familial noncirrhotic portal hypertension", "primitive portal vein thrombosis", "hepatic porphyria", "acute urate nephropathy", "peritonitis"]
last_modified_at: 2026-11-12
description: "Paromomycin: predicted new indication Idiopathic copper-associated cirrhosis (evidence level L5). In the US: 5 FDA applications (1 active)"
---

# Paromomycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Paromomycin: Idiopathic copper-associated cirrhosis
{: .text-alpha }

## One-Sentence Summary

Paromomycin is an oral, poorly absorbed aminoglycoside antibiotic, originally linked to the treatment of hepatic coma and hepatic encephalopathy.
The TxGNN model predicts it may be effective for **idiopathic copper-associated cirrhosis**, but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction.
This is a computational prediction only, with no direct supporting evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Idiopathic copper-associated cirrhosis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 5) |
| Number of FDA Applications | 5 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of paromomycin as: Bacterial 70S ribosome inhibitor ([ChEMBL CHEMBL2206196 (paromomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2206196), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, paromomycin is an aminoglycoside that is poorly absorbed from the gut, so it acts mainly by reducing intestinal bacteria. This gut-decontaminating effect is the basis of its use in hepatic encephalopathy, where gut-derived toxins such as ammonia contribute to disease.

The predicted indication, idiopathic copper-associated cirrhosis, is a chronic liver disease. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No direct mechanistic connection to copper accumulation or copper-driven liver injury has been established. Any rationale would depend on speculative gut-liver axis modulation in chronic liver disease.

The same score (0.9990) was assigned to several other liver and portal conditions, such as hepatoportal sclerosis, hepatopulmonary syndrome, and portal vein thrombosis. This suggests the scores reflect network proximity to the original liver indications and are not specific to this disease.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for idiopathic copper-associated cirrhosis.

For context, the next-ranked prediction, peritonitis, has 16 associated publications. They cover amebiasis and Leishmania in vitro or formulation work, and none study peritonitis treatment, so they are not evidence for any liver indication.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065173 | PAROMOMYCIN SULFATE | HERITAGE | Capsule; oral | Valid |
| ANDA060521 | HUMATIN | PARKEDALE | Capsule; oral | Discontinued in Drugs@FDA |
| ANDA060522 | HUMATIN | PARKE DAVIS | Syrup; oral | Discontinued in Drugs@FDA |
| ANDA062310 | HUMATIN | KING PFIZER | Capsule; oral | Discontinued in Drugs@FDA |
| ANDA064171 | PAROMOMYCIN SULFATE | SUN PHARM INDS INC | Capsule; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): kidney disease, pyoureter, hearing loss disorder, and X-linked mixed deafness with perilymphatic gusher. These are consistent with the known nephrotoxicity and ototoxicity of aminoglycosides.
- **Drug Interactions**: 36 interactions were identified, including:
  - **Major**: neuromuscular blockers (cisatracurium, atracurium, doxacurium, metocurine, mivacurium) and live cholera vaccine (*Vibrio cholerae* CVD 103-HgR).
  - **Moderate**: proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, dexlansoprazole, rabeprazole), estrogens (ethinylestradiol, estradiol, mestranol), methotrexate, mycophenolate mofetil, picosulfuric acid, enflurane, and indium In-111 oxyquinoline.
  - **Minor**: digoxin.

Please refer to the package insert for the full warnings and contraindications. Label data was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature, and no established mechanistic link to copper-associated cirrhosis.

<!-- review:begin us-lic-20261031-paromomycin-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction rests only on a model score, with no clinical trials, no literature, and no established mechanistic link to copper-associated cirrhosis. The only US license is cancelled, and the label safety information is missing, which blocks safety screening." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-paromomycin-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data (e.g., from DrugBank)
- Preclinical or mechanistic evidence linking gut decontamination or the gut-liver axis to copper-associated liver injury
- Review of renal and hearing safety for any chronic liver disease population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and the label safety information is missing, which blocks safety screening" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2206196 (paromomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2206196) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

