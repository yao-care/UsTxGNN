---
layout: default
title: Protriptyline
parent: Model Prediction Only (L5)
nav_order: 1096
evidence_level: L5
indication_count: 5
monitor_inn: "PROTRIPTYLINE"
predicted_indications: ["attention deficit hyperactivity disorder, inattentive type", "specific developmental disorder", "attention deficit-hyperactivity disorder", "chondromyxoid fibroma", "faciodigitogenital syndrome"]
last_modified_at: 2026-11-12
description: "Protriptyline: predicted new indication Attention deficit hyperactivity disorder, inattentive type (evidence level L5). In the US: 6 FDA applications (2 active)"
---

# Protriptyline
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Protriptyline: Attention deficit hyperactivity disorder, inattentive type
{: .text-alpha }

## One-Sentence Summary

The TxGNN model predicts it may be effective for **attention deficit-hyperactivity disorder (ADHD)**, with **0 registered clinical trials** and **1 relevant publication** (a 1996 naturalistic study) currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Attention deficit hyperactivity disorder, inattentive type |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 6) |
| Number of FDA Applications | 6 (active: 2) |
| Recommended Decision | Hold |

**Note on the choice of indication:** The top-ranked prediction, ADHD inattentive type (score 0.9995), has no clinical trials or literature (L5). The report therefore focuses on the closely related general ADHD prediction (score 0.9977), which is the only prediction with direct supporting literature. The other predictions are summarised at the end of the report.

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of protriptyline as: Serotonin transporter inhibitor; Norepinephrine transporter inhibitor ([ChEMBL CHEMBL1200332 (protriptyline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200332), CC BY-SA 3.0; accessed 2026-12-01.) Based on general pharmacology, protriptyline is a tricyclic antidepressant that mainly inhibits norepinephrine reuptake, with weaker serotonin reuptake inhibition. This is background knowledge, not something confirmed by the compiled data.

Enhanced noradrenergic signalling in the prefrontal cortex is a plausible mechanism for improving attention-related symptoms. Other noradrenergic agents, including atomoxetine and other tricyclics such as desipramine, are used in ADHD. Anxiety and dysthymia also commonly co-occur with ADHD, which may partly explain the network proximity behind the prediction.

The evidence is limited. One uncontrolled observational study of protriptyline in children and adolescents with ADHD exists, and no registered clinical trials were found. The link is therefore mostly mechanistic inference.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [8936915](https://pubmed.ncbi.nlm.nih.gov/8936915/) | 1996 | Cohort (naturalistic) | J Am Acad Child Adolesc Psychiatry | Naturalistic assessment of protriptyline in children and adolescents with ADHD. The available abstract states only the study aim, so results cannot be summarised. |

Two other retrieved papers (PMIDs 19007502 and 22112053) are urine assay methods for guanfacine that used protriptyline only as an internal standard. They say nothing about protriptyline efficacy and are excluded.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090462 | PROTRIPTYLINE HYDROCHLORIDE | SIGMAPHARM LABS LLC | Tablet; oral | Valid |
| ANDA202220 | PROTRIPTYLINE HYDROCHLORIDE | EPIC PHARMA LLC | Tablet; oral | Valid |
| ANDA073644 | VIVACTIL | CHARTWELL RX | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA073645 | VIVACTIL | CHARTWELL RX | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA078913 | PROTRIPTYLINE HYDROCHLORIDE | HIKMA | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Any development would need a new supply or approval pathway.

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for label safety information.

- **Contraindications and cautions from the knowledge graph** (drug-disease links, not label text): epilepsy, bipolar disorder, major affective disorder, schizophrenia, liver disease, gallbladder disease, asthma, benign prostatic hyperplasia, hypotensive disorder, substance abuse/dependence, dementia, glaucoma (including angle-closure and ocular hypertension), hyperthyroidism (Graves disease, thyrotoxicosis), sudden cardiac arrest, heart conduction disease, and gastro-oesophageal conditions (reflux disease, oesophagitis, hiatus hernia).
- **Drug Interactions**: 100 interactions were recorded. Examples of **Major** interactions include epinephrine, bupropion, lorcaserin, potassium citrate, and dolasetron. **Moderate** interactions include famotidine, cimetidine, clarithromycin, morphine, loperamide, and several anticholinergics (atropine, hyoscyamine, glycopyrronium, dicyclomine).
- **Practical concern**: Tricyclic antidepressants are generally associated with anticholinergic effects, cardiac conduction effects, and toxicity in overdose. These are particularly important in children and adolescents, the main ADHD population, though this is general knowledge and not confirmed by the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support for ADHD is a single uncontrolled 1996 observational study and a mechanistic inference, with no registered trials. The decision stage remains at S0 (initial screening).

<!-- review:begin us-lic-20261106-protriptyline-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The only support for ADHD is a single uncontrolled 1996 observational study and a mechanistic inference, with no registered trials. Limited safety data, a heavy interaction burden, and cancelled-only US market status further limit feasibility." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-protriptyline-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Full text and results of the 1996 naturalistic study, plus a search for further observational or controlled studies
- A pediatric and adult safety assessment, including cardiac risk, against existing ADHD therapies
- A plan for drug supply and regulatory pathway

<!-- review:begin us-lic-20261106-protriptyline-2 -->

> **Review correction (2026-11-06)**: Originally stated: "A plan for drug supply and regulatory pathway, given that both US authorizations are cancelled" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-protriptyline-2 -->

## Other Predicted Indications (for reference)

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Comment |
|------|------|------|------|------|
| 1 | ADHD, inattentive type | 0.9995 | L5 | Mechanistic inference only; no trials or literature |
| 2 | Specific developmental disorder | 0.9991 | L5 | No clear mechanistic rationale; likely network proximity to ADHD |
| 5 | Faciodigitogenital syndrome | 0.9948 | L5 | No mechanistic rationale for this genetic condition; unsupported |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Limited safety data, a heavy interaction burden, and cancelled-only US market status further limit feasibility" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that both US authorizations are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200332 (protriptyline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200332) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

