---
layout: default
title: Estrone
parent: Model Prediction Only (L5)
nav_order: 677
evidence_level: L5
indication_count: 2
monitor_inn: "ESTRONE"
predicted_indications: ["zinc, elevated plasma", "pyogenic arthritis-pyoderma gangrenosum-acne syndrome"]
last_modified_at: 2026-11-24
description: "Estrone: predicted new indication Zinc, elevated plasma (evidence level L5). Approved use: Acne"
---

# Estrone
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

## Estrone: zinc, elevated plasma
{: .text-alpha }

## One-Sentence Summary

Estrone is an estrogen, and the only original indication in the data compiled for this report is acne.
The TxGNN model predicts it may be relevant to **elevated plasma zinc**, but there are **0 clinical trials** and only **1 loosely related publication** behind this prediction.
The prediction rests on a computational score alone and has no direct clinical support.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acne |
| Predicted New Indication | Zinc, elevated plasma |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 5; OTC monograph / unapproved listings: 59) |
| Number of FDA Applications | 5 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of estrone as: Estrogen receptor alpha agonist ([ChEMBL CHEMBL1405 (estrone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1405), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, estrone is an estrogen. The prediction comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Whether and how it would affect plasma zinc has not been established.

The only retrieved publication (PMID 12081830) studied soy protein and isoflavone intake in perimenopausal women and measured iron indexes and antioxidant status. It did not test estrone and did not report plasma zinc. Any link would be indirect, for example through estrogen effects on trace metal metabolism, and is speculative. The high TxGNN score (0.9981) is a model output and should not be read as clinical validation.

A second predicted indication, pyogenic arthritis-pyoderma gangrenosum-acne (PAPA) syndrome (score 0.9930), also has no trials and no literature. It is an autoinflammatory disorder driven by excess IL-1beta, and no evidence connects estrone to that pathway. The score likely reflects network proximity through the acne association.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12081830](https://pubmed.ncbi.nlm.nih.gov/12081830/) | 2002 | Clinical study (dietary intervention) | The American Journal of Clinical Nutrition | Soy protein intake in perimenopausal women and its effect on iron indexes and total antioxidant status. It did not test estrone or measure plasma zinc, so relevance is indirect. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA083397 | ESTRONE | WATSON LABS | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA083488 | ESTROGENIC SUBSTANCE | WYETH AYERST | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA085237 | NATURAL ESTROGENIC SUBSTANCE-ESTRONE | WATSON LABS | Injectable; injection | Discontinued in Drugs@FDA |
| ANDA085239 | ESTRONE | DR REDDYS | Injectable; injection | Discontinued in Drugs@FDA |
| NDA003977 | THEELIN | PARKEDALE | Injectable; injection | Discontinued in Drugs@FDA |

Showing 5 of 64 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Other dosage forms recorded for estrone-containing products include liquid, spray, oral tablet and solution/drops.

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** Estrone is linked to possible contraindications in many conditions. Examples include:
  - Cardiovascular and metabolic: hypertension, diabetes mellitus, diabetic ketoacidosis, hyperglycemia, hypertriglyceridemia, hypercalcemia, nephrocalcinosis.
  - Hepatic and biliary: liver failure, liver disease, gallbladder disease, porphyria.
  - Endocrine: hypothyroidism.
  - Neurological and psychiatric: epilepsy, anxiety disorder, dysthymic disorder, focal hand dystonia, blepharospasm.
  - Immune and respiratory: systemic lupus erythematosus, asthma.
  
  These come from a network resource and need confirmation against official labelling.
- **Drug Interactions:** 100 interactions were recorded, and the 20 listed in the data are mostly moderate. Main examples:
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide.
  - Antidiabetic agents: metformin, acarbose, canagliflozin, dapagliflozin, empagliflozin, alogliptin, saxagliptin, albiglutide, dulaglutide, chlorpropamide.
  - Others: aprepitant, clarithromycin, calcitriol (topical), chenodeoxycholic acid.
  - Cimetidine is the one minor interaction listed.

Please refer to the package insert for full safety information, as no label warnings or contraindications were available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials, no direct literature, and no established mechanism. The sole publication is only tangentially related. In addition, label safety data are missing.

<!-- review:begin us-lic-20261201s-estrone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the product's US authorization is cancelled and label safety data are missing." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-estrone-1 -->

**To proceed, the following is needed:**
- Mechanism of action data for estrone, and any evidence linking estrogen activity to zinc homeostasis
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Evidence that elevated plasma zinc is a meaningful clinical target, and studies measuring zinc in estrogen-treated patients
- Clarification of the relationship between the original indication (acne) and the predicted indication
- Route and formulation compatibility assessment

<!-- review:begin us-lic-20261201s-estrone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Route and formulation compatibility assessment, given the cancelled US status" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-estrone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1405 (estrone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1405) |
| 2026-12-01 | “authorization cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “given cancelled status” → premise removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

