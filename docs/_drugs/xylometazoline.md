---
layout: default
title: Xylometazoline
parent: Moderate Evidence (L3-L4)
nav_order: 1299
evidence_level: L3
indication_count: 1
last_modified_at: 2026-11-24
description: "Xylometazoline: predicted new indication Nasal cavity disease (evidence level L3). Approved use: Pharyngitis, common cold"
monitor_inn: "XYLOMETAZOLINE"
predicted_indications: ["nasal cavity disease"]
---

# Xylometazoline
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **1** 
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

## Xylometazoline: From Pharyngitis and Common Cold to Nasal Cavity Disease
{: .text-alpha }

## One-Sentence Summary

Xylometazoline is a topical nasal decongestant, originally used for pharyngitis and the common cold.
The TxGNN model predicts it may be effective for **nasal cavity disease**,
with **0 registered clinical trials** and **6 publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pharyngitis, common cold |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L3 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of xylometazoline as: Adrenergic receptor alpha agonist ([ChEMBL CHEMBL1256400 (xylometazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256400), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, xylometazoline is an imidazoline sympathomimetic that acts as an alpha-adrenergic agonist. It constricts the blood vessels of the nasal mucosa, which reduces swelling and lowers nasal resistance. Pharmacology records list activity at alpha-2 adrenoceptor subtypes (2A, 2B, 2C), although affinity data at the human targets were not available to confirm a primary target.

The original indications, the common cold and pharyngitis, involve upper airway congestion. Nasal cavity disease with obstruction and mucosal swelling shares the same underlying problem, so a vasoconstrictor is mechanistically plausible. The high TxGNN score is a model prediction and does not by itself count as clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24158493](https://pubmed.ncbi.nlm.nih.gov/24158493/) | 2013 | RCT (double-blind, placebo-controlled) | JAMA Otolaryngol Head Neck Surg | Intranasal local anaesthetic plus decongestant spray before flexible nasendoscopy in children, compared with placebo |
| [22427029](https://pubmed.ncbi.nlm.nih.gov/22427029/) | 2013 | Randomized blinded study (100 patients) | Eur Arch Otorhinolaryngol | Cotton pledget packing versus topical spray for nasal preparation before endoscopy |
| [24023995](https://pubmed.ncbi.nlm.nih.gov/24023995/) | 2013 | Clinical study | Korean J Anesthesiol | Xylometazoline spray compared with epinephrine gauze packing for expanding the nasal cavity before nasotracheal intubation |
| [1281924](https://pubmed.ncbi.nlm.nih.gov/1281924/) | 1992 | Physiological study | Rhinology | Nasal airflow asymmetry in healthy subjects and in acute rhinitis from the common cold, and how xylometazoline affects it |
| [8740084](https://pubmed.ncbi.nlm.nih.gov/8740084/) | 1996 | Double-blind study | Arzneimittel-Forschung | Rhinomanometric comparison of tuaminoheptane plus N-acetyl-cysteine against xylometazoline and placebo in 18 healthy subjects |
| [34783482](https://pubmed.ncbi.nlm.nih.gov/34783482/) | 2021 | Review | Vestn Otorinolaringol | Nasal mucosa in the elderly and treatment approaches for inflammatory diseases of the nasal cavity and paranasal sinuses, including combined decongestant sprays |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 72988-0030 | Metarivin Soln. 0.1% | Lydia Co., Ltd. | Liquid | NDC listing, no FDA application (unapproved drug other) |

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** hypertension and hypertensive disorder, diabetes mellitus, diabetic ketoacidosis, heart disease, cardiovascular disease, hyperthyroidism, Graves disease and thyrotoxicosis. These are consistent with caution for sympathomimetic agents.
- **Pharmacological target interactions:** the compiled data list activity at alpha-1D, alpha-2A, alpha-2B and alpha-2C adrenoceptors and at TAAR4P (mouse). No drug-drug interactions with other medicines were recorded.

Please refer to the package insert for full safety information, as label warnings and contraindications were not available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible and the existing literature (mostly procedural nasal preparation and rhinomanometry studies) is consistent with a decongestant effect. Label safety data are also missing, which blocks the safety screening step.

<!-- review:begin us-lic-20261031-xylometazoline-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The mechanism is plausible and the existing literature (mostly procedural nasal preparation and rhinomanometry studies) is consistent with a decongestant effect. However, no clinical trials are registered, the evidence is largely indirect, and the only US licence is cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-xylometazoline-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap)
- Confirmed mechanism of action data (for example from DrugBank)
- Clarification of which specific nasal cavity disease conditions are targeted, and review of the full texts of the six publications for relevance
- Confirmation of the regulatory pathway
- A cardiovascular, diabetic and thyroid risk assessment for the flagged patient groups

<!-- review:begin us-lic-20261201s-xylometazoline-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the regulatory pathway, since the current US licence is cancelled" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-xylometazoline-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "However, no clinical trials are registered, the evidence is largely indirect, and the only US licence is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “licence cancelled” → premise removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1256400 (xylometazoline hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256400) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

