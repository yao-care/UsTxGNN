---
layout: default
title: Phenazopyridine
parent: Model Prediction Only (L5)
nav_order: 1036
evidence_level: L5
indication_count: 1
monitor_inn: "PHENAZOPYRIDINE"
predicted_indications: ["bronchitis"]
last_modified_at: 2026-11-24
description: "Phenazopyridine: predicted new indication Bronchitis (evidence level L5). Approved use: Not available in the data compiled for this report"
---

# Phenazopyridine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Phenazopyridine: From Urinary Tract Pain Relief to Bronchitis
{: .text-alpha }

## One-Sentence Summary

Phenazopyridine is an oral urinary tract analgesic. The FDA applications compiled for this report are for tablets (other products are NDC listings without an FDA application), and they carry no stated indication text.
The TxGNN model predicts it may be effective for **bronchitis**, but this rests on a model score alone, with **0 clinical trials** and **0 publications** currently supporting the direction.

<!-- review:begin us-lic-20261124b-phenazopyridine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only US product record compiled for this report is a cancelled tablet, and it carries no stated indication text." Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-phenazopyridine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the license record has no indication text) |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9923 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 3; OTC monograph / unapproved listings: 117) |
| Number of FDA Applications | 3 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of phenazopyridine as: Sodium channel alpha subunit blocker ([ChEMBL CHEMBL1201022 (phenazopyridine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201022), CC BY-SA 3.0; accessed 2026-12-01.) Phenazopyridine is generally known as a urinary tract analgesic that acts locally on the urinary mucosa. The data compiled for this report documents no mechanism and no original indication.

Based on known pharmacology, there is no established link between a urinary mucosal analgesic and airway inflammation or infection in bronchitis. The high TxGNN score (0.9923) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. For context, the model ranked this prediction 16,929th, so the high score should be interpreted cautiously. No mechanistic hypothesis can be confirmed without further data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA013294 | AZO GANTANOL | ROCHE | Tablet; oral | Discontinued in Drugs@FDA |
| NDA019358 | AZO GANTRISIN | ROCHE | Tablet; oral | Discontinued in Drugs@FDA |
| NDA021105 | SULFAMETHOXAZOLE AND TRIMETHOPRIM AND PHENAZOPYRIDINE HYDROCHLORIDE | ABLE | Tablet; oral | Discontinued in Drugs@FDA |
| NDC 0363-7775 | Walgreens Urinary Pain Relief | Walgreens Co. | Tablet | NDC listing, no FDA application (unapproved drug other) |
| NDC 0363-7776 | Walgreens Maximum Strength Urinary Pain Relief | Walgreens | Tablet | NDC listing, no FDA application (unapproved drug other) |

Showing 5 of 120 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (knowledge-graph inferred, not label text)**: The TxGNN knowledge graph links phenazopyridine to contraindications in several disease areas. These are not drawn from a package insert and should be verified against the label:
  - Kidney and liver: kidney disease, pyoureter, liver disease, liver failure, hepatic coma, hepatic encephalopathy, gallbladder disease
  - Blood: hematologic disease, anemia (including macrocytic anemia), thrombocytopenia, neutropenia, agranulocytosis
  - Metabolic: inherited porphyria, porphyria, porphyrin metabolism disease
  - Cardiovascular and respiratory: hypertension, hypertensive disorder, coronary artery disease, COPD (including severe early onset), obstructive sleep apnea syndrome, sleep apnea syndrome, congenital central hypoventilation syndrome, Haddad syndrome
  - Other: benign prostatic hyperplasia, anxiety disorder, neurotic disorder, dysthymic disorder, substance abuse/dependence

  Several of these (COPD, sleep apnea, hypoventilation syndromes) are respiratory conditions, which warrants particular attention for a bronchitis indication.

- **Drug Interactions**: 24 interactions were identified in total, and 20 are detailed in the data compiled for this report.
  - **Major**: Nitrous acid, Leflunomide
  - **Moderate**:
    - Local anesthetics and cocaine: lidocaine (topical and ophthalmic), benzocaine, tetracaine (topical and ophthalmic), oxybuprocaine, cinchocaine, cocaine (nasal and topical)
    - Oncology and immunology agents: asparaginase Escherichia coli, pegaspargase, brentuximab vedotin, clofarabine, idelalisib, methotrexate
    - Others: naltrexone, interferon beta-1a, interferon beta-1b

Package insert warnings and contraindications were not available, so please refer to the package insert for authoritative safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature, and no documented mechanism linking the drug to bronchitis.

<!-- review:begin us-lic-20261031-phenazopyridine-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction rests only on a model score, with no clinical trials, no literature, and no documented mechanism linking the drug to bronchitis. The only US license on record is cancelled, and no label safety data were available." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-phenazopyridine-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the FDA, which is a blocking gap for safety screening
- Mechanism of action data (for example, from DrugBank) to test whether any biologically plausible link to bronchitis exists
- The original approved indication, confirmed from a current label
- A literature and trial search specific to phenazopyridine in respiratory conditions
- Route compatibility and similarity assessment between the original and predicted indications, which are still pending

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license on record is cancelled, and no label safety data were available" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Corrected: "The only US product record compiled for this report is a cancelled tablet, and it carries no stated indication text." | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201022 (phenazopyridine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201022) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

