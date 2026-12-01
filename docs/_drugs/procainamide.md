---
layout: default
title: Procainamide
parent: Model Prediction Only (L5)
nav_order: 1085
evidence_level: L5
indication_count: 10
monitor_inn: "PROCAINAMIDE"
predicted_indications: ["Tourette syndrome", "hyperthyroidism", "Prinzmetal angina", "methemoglobinemia, alpha type", "methemoglobinemia", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta", "methemoglobin reductase deficiency", "rheumatoid arthritis"]
last_modified_at: 2026-11-20
description: "Procainamide: predicted new indication Tourette syndrome (evidence level L5). Approved use: Not stated in the available approval records (the drug is known as an…"
---

# Procainamide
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

## Procainamide: From Cardiac Arrhythmia to Tourette Syndrome
{: .text-alpha }

## One-Sentence Summary

Procainamide is a class Ia sodium channel blocker antiarrhythmic, and no approved indication text is available in the data compiled for this report.
The TxGNN model predicts it may be effective for **Tourette syndrome**, but there are **0 clinical trials** and **0 publications** supporting this prediction.
This is a model-only prediction with no actual supporting studies.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the available approval records (the drug is known as an antiarrhythmic) |
| Predicted New Indication | Tourette syndrome |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 78) |
| Number of FDA Applications | 78 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for procainamide: "Procainamide (PA) increases the effective refractory period of the atria, and to a lesser extent the bundle of His-Purkinje system and ventricles of the heart. It reduces impulse conduction velocity in the atria, His-Purkinje fibers, and ventricular muscle, but has variable effects on the atrioventricular (A-V) node, a direct slowing action and a weaker vagolytic effect which may speed A-V conduction slightly." ([DailyMed: procainamide hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1ec3b767-66bb-4634-877e-71f70d501da0), label version 2026-08-31; accessed 2026-11-19.) Based on general pharmacology, procainamide is a class Ia sodium channel blocker used for cardiac arrhythmias.

Nothing in its known pharmacology connects to the dopaminergic or cortico-striato-thalamo-cortical circuitry implicated in Tourette syndrome. The high TxGNN score (0.9946) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No credible mechanistic rationale supports it.

Other top-ranked predictions show the same pattern. Most are also L5 predictions with no plausible mechanism (e.g., methemoglobinemia, trichotillomania, nephrogenic syndrome of inappropriate antidiuresis). Hyperthyroidism and Prinzmetal angina have only tangential literature. Rheumatoid arthritis has literature that points toward harm, as described in the safety section.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for Tourette syndrome.

For context, literature was retrieved for other lower-ranked predictions, but it does not support efficacy:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2242063](https://pubmed.ncbi.nlm.nih.gov/2242063/) | 1990 | Cohort | Arthritis Rheum | Procainamide inhibits T cell DNA methylation and induces autoreactivity; impaired methylation also found in SLE and rheumatoid arthritis patients (rheumatoid arthritis prediction) |
| [1734911](https://pubmed.ncbi.nlm.nih.gov/1734911/) | 1992 | Cohort | Arthritis Rheum | 83% of 52 asymptomatic patients on procainamide developed antinuclear antibodies (rheumatoid arthritis prediction) |
| [15195196](https://pubmed.ncbi.nlm.nih.gov/15195196/) | 2004 | Review | Saudi Med J | Procainamide listed among drugs causing pulmonary fibrosis (rheumatoid arthritis prediction) |
| [15336799](https://pubmed.ncbi.nlm.nih.gov/15336799/) | 2004 | Review | Int J Cardiol | Acute ventricular rate control in atrial fibrillation and flutter (hyperthyroidism prediction; symptomatic relevance only) |
| [6977958](https://pubmed.ncbi.nlm.nih.gov/6977958/) | 1981 | Case report | Acta Cardiol | Torsades de pointes with variant angina was refractory to procainamide and responded to verapamil (Prinzmetal angina prediction) |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA088636 | PROCAINAMIDE HYDROCHLORIDE | INTL MEDICATION | Injectable; injection | Valid |
| ANDA089069 | PROCAINAMIDE HYDROCHLORIDE | HOSPIRA | Injectable; injection | Valid |
| ANDA206332 | PROCAINAMIDE HYDROCHLORIDE | NEXUS | Injectable; injection | Valid |
| ANDA218135 | PROCAINAMIDE HYDROCHLORIDE | GLAND | Injectable; injection | Valid |
| ANDA218674 | PROCAINAMIDE HYDROCHLORIDE | CAPLIN | Injectable; injection | Valid |

Showing 5 of 78 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for authoritative safety information.

- **Knowledge-graph contraindication signals** (from drug-disease contraindication edges, not label text):
  - Cardiac: long QT syndrome (including familial), torsades de pointes, atrioventricular block, hypotensive disorder, digitalis poisoning
  - Haematological: agranulocytosis, neutropenia (including multiple congenital forms), thrombocytopenia
  - Organ function: kidney disease, liver disease, gallbladder disease
  - Immune and neuromuscular: systemic lupus erythematosus (including pediatric), myasthenia gravis, neuromuscular junction disease
  - Other: potassium deficiency disease, pyoureter
- **Autoimmunity signal**: The retrieved literature consistently shows procainamide inducing antinuclear antibodies and drug-induced lupus. This argues against use in rheumatoid arthritis and other autoimmune conditions.
- **Drug interactions**: The interaction search returned 100 records; 20 are shown in the data. Major interactions include:
  - Clarithromycin
  - Levofloxacin
  - Dolasetron
  - Palonosetron
  - Eliglustat
  - Picosulfuric acid
  - Sodium sulfate
  - Polyethylene glycol (3350 with electrolytes)

  Moderate interactions include famotidine, ranitidine, cimetidine, metformin, loperamide, metoclopramide, and bisacodyl. Many of the major interactions likely relate to QT prolongation or electrolyte disturbance.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Tourette syndrome prediction rests solely on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials, no literature, and no plausible mechanism. Procainamide also carries significant safety signals (QT prolongation, blood dyscrasias, drug-induced lupus).

<!-- review:begin us-lic-20261106-procainamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Procainamide also carries significant safety signals (QT prolongation, blood dyscrasias, drug-induced lupus), and it is marketed in the US with 5 valid licenses of 5." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-procainamide-1 -->

**To proceed, the following is needed:**
- A documented mechanistic hypothesis linking sodium channel blockade to Tourette syndrome pathophysiology
- Preclinical or exploratory data supporting any effect on tic disorders
- Package insert warnings and contraindications, and approved indication text
- Mechanism of action data from DrugBank
- A risk-benefit analysis addressing proarrhythmic, haematological, and autoimmune risks, particularly in a younger Tourette population
- A review of the commercial availability of the drug

<!-- review:begin us-lic-20261106-procainamide-2 -->

> **Review correction (2026-12-01)**: Originally stated: "A review of the commercial availability of the drug, which is marketed in the US (5 valid licenses of 5)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-procainamide-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 5 valid licenses of 5" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "(5 valid licenses of 5)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: procainamide hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1ec3b767-66bb-4634-877e-71f70d501da0) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

