---
layout: default
title: Erdafitinib
parent: Model Prediction Only (L5)
nav_order: 665
evidence_level: L5
indication_count: 6
monitor_inn: "ERDAFITINIB"
predicted_indications: ["pulmonary hypertension", "kyphoscoliotic heart disease", "amenorrhea (disease)", "rheumatoid arthritis", "amyotrophic lateral sclerosis", "brachydactyly-syndactyly syndrome"]
last_modified_at: 2026-11-20
description: "Erdafitinib: predicted new indication Pulmonary hypertension (evidence level L5). Approved use: Not available in the data compiled for this report"
---

# Erdafitinib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Erdafitinib: From an Unspecified Original Indication to Pulmonary Hypertension
{: .text-alpha }

## One-Sentence Summary

Erdafitinib is an oral pan-FGFR (FGFR1-4) tyrosine kinase inhibitor that has been sold in the US as BALVERSA, and the data compiled for this report do not state its original approved indication (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **pulmonary hypertension**, but there are **0 clinical trials** and **0 publications** supporting this direction.
This is a computational prediction only, so the evidence is very weak.

<!-- review:begin us-lic-20261201m-erdafitinib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Erdafitinib is an oral pan-FGFR (FGFR1-4) tyrosine kinase inhibitor sold in the US as BALVERSA, and the data compiled for this report do not state its original approved indication." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-erdafitinib-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9938 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for erdafitinib: "Erdafitinib is a kinase inhibitor that binds to and inhibits enzymatic activity of FGFR1, FGFR2, FGFR3 and FGFR4 based on in vitro data. Erdafitinib inhibited FGFR phosphorylation and signaling and decreased cell viability in cell lines expressing FGFR genetic alterations, including point mutations, amplifications, and fusions." ([DailyMed: Balversa (erdafitinib) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2a8aa5c0-6c92-4566-8c45-e8f4d1fc20ee), label version 2025-10-24; accessed 2026-11-19.) Erdafitinib is known to be a pan-FGFR tyrosine kinase inhibitor. FGF/FGFR signaling has been implicated in pulmonary vascular remodeling and smooth muscle proliferation, so a biologically plausible link to pulmonary hypertension exists, but it has not been validated.

The original indication text was empty in the compiled data, so the relationship between the original and the predicted indication cannot be assessed. The high TxGNN score (0.9938) is a model output and not evidence of efficacy.

There is also a safety concern. FGFR inhibition is associated with hyperphosphatemia and ocular toxicity, and these would need careful evaluation in a vascular disease setting.

Other top-ranked predictions are even weaker: kyphoscoliotic heart disease, amenorrhea, amyotrophic lateral sclerosis and brachydactyly-syndactyly syndrome have no clear mechanistic rationale or supporting studies. Rheumatoid arthritis has a plausible but preclinical-level rationale, and its only retrieved publication is a general kinase inhibitor review with no RA-specific data on erdafitinib.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for pulmonary hypertension.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA212018 | BALVERSA | JANSSEN BIOTECH | Tablet; oral | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (FGFR tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions. Serum phosphate and eye examinations are relevant to the FGFR inhibitor class. |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

- **Drug Interactions**: The interaction screening completed with 100 interactions recorded. The first 20 are shown in the compiled data, and these include the following.
  - **Major**: cholecalciferol, calcifediol, calcitriol, dexamethasone, clarithromycin, calcium phosphate, calcium acetate, magnesium oxide, magnesium sulfate, magnesium chloride
  - **Moderate**: metformin, loperamide, saxagliptin, linagliptin, empagliflozin, eliglustat, naldemedine, naloxegol, prucalopride, rifaximin

Label warnings and contraindications were not available in the compiled data. Please refer to the package insert for them.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a computational score, with no clinical trials or relevant literature, and the evidence level is L5. Safety screening cannot proceed without the package insert.

<!-- review:begin us-lic-20261031-erdafitinib-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction rests only on a computational score, with no clinical trials or relevant literature, and the evidence level is L5. The only US license is cancelled, and the label warnings and original indication data are missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-erdafitinib-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap)
- Mechanism of action data from DrugBank
- The original approved indication text
- Preclinical evidence for FGFR inhibition in pulmonary vascular remodeling
- Assessment of the safety risks of FGFR inhibition (hyperphosphatemia, ocular toxicity) in a vascular disease setting

<!-- review:begin us-lic-20261106-erdafitinib-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Assessment of the safety risks of FGFR inhibition (hyperphosphatemia, ocular toxicity) in a vascular disease setting / Clarification of the cancelled US market status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-erdafitinib-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and the label warnings and original indication data are missing" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Clarification of the cancelled US market status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Balversa (erdafitinib) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2a8aa5c0-6c92-4566-8c45-e8f4d1fc20ee) |
| 2026-12-01 | “Erdafitinib is an oral pan-FGFR (FGFR1-4) tyrosine kinase inhibitor so…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

