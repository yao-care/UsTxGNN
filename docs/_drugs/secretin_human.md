---
layout: default
title: Secretin Human
parent: Model Prediction Only (L5)
nav_order: 1149
evidence_level: L5
indication_count: 10
monitor_inn: "SECRETIN HUMAN"
predicted_indications: ["open-angle glaucoma", "primary hereditary glaucoma", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature"]
last_modified_at: 2026-11-24
description: "Secretin Human: predicted new indication Open-angle glaucoma (evidence level L5). Approved use: Not stated in the data compiled for this report"
---

# Secretin Human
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

## Human Secretin: From Pancreatic Diagnostic Use to Open-Angle Glaucoma
{: .text-alpha }

## One-Sentence Summary

Human secretin is a gastrointestinal peptide hormone given as an injectable product (US brand name ChiRhoStim). The TxGNN model predicts it may be effective for **open-angle glaucoma**, but **0 clinical trials** and **0 publications** currently support this prediction. It is a computational signal only.

<!-- review:begin us-lic-20261201s-secretin_human-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Human secretin is a gastrointestinal peptide hormone, marketed in the US as the injectable product ChiRhoStim." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-secretin_human-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report |
| Predicted New Indication | Open-angle glaucoma |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on general pharmacology, human secretin is a gastrointestinal peptide hormone that acts on secretin receptors (Gs-coupled, raising cAMP) in pancreatic ductal cells. No approved indication text was available in the data compiled for this report, so the relationship between the original use and glaucoma cannot be assessed.

The data do not establish a mechanistic link to open-angle glaucoma. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, and any ocular relevance would be speculative.

The other top predictions point the same way. They include other glaucoma types, hair disorders (hypotrichosis, alopecia, and also its opposite, hypertrichosis), and congenital malformation syndromes. This clustering suggests the model is capturing generic neighborhood effects rather than directional pharmacology. All ten top predictions have Evidence Level L5 and a "Hold" recommendation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA021256 | CHIRHOSTIM | CHIRHOCLIN | For solution; intravenous | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Disease associations from the knowledge graph (not label text)**: The TxGNN knowledge graph links human secretin with contraindication edges for pancreatitis, liver disease, fatty liver disease, gallbladder disease, asthma (including intrinsic and allergic asthma), and substance abuse/dependence.
- **Drug Interactions**: 10 interactions were found, all rated Minor. They involve anticholinergic and antispasmodic agents: hyoscyamine, atropine, glycopyrronium, clidinium, dicyclomine, mepenzolate, methscopolamine, propantheline, scopolamine, and belladonna.

Please refer to the package insert for label warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN score, with no clinical trials, no literature, and no mechanistic link in the available data.

<!-- review:begin us-lic-20261031-secretin_human-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction rests only on a TxGNN score, with no clinical trials, no literature, and no mechanistic link in the available data. The only US license is cancelled, and label safety information is missing, so the candidate cannot move to safety screening." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-secretin_human-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap)
- Mechanism of action data, for example from DrugBank
- Preclinical or mechanistic evidence connecting secretin signaling to intraocular pressure or optic nerve biology
- A route and formulation assessment, since the only known form is a systemic injection and the target is ocular
- Review of whether the lower-ranked predictions offer any better-supported direction

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and label safety information is missing, so the candidate cannot move to safety screening" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “marketed in the US as ChiRhoStim” → injectable, US brand name ChiRhoStim | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

