---
layout: default
title: Dexbrompheniramine
parent: Model Prediction Only (L5)
nav_order: 591
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "DEXBROMPHENIRAMINE"
predicted_indications: ["recalcitrant atopic dermatitis", "IgE responsiveness, atopic", "nasal cavity disease", "acute laryngopharyngitis", "pharyngitis"]
description: "Dexbrompheniramine: predicted new indication Recalcitrant atopic dermatitis (evidence level L5). In the US: 8 FDA applications (0 active), plus 22 OTC monograph/unapproved NDC listings"
---

# Dexbrompheniramine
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

## Dexbrompheniramine: Recalcitrant atopic dermatitis
{: .text-alpha }

## One-Sentence Summary

Dexbrompheniramine is a first-generation H1-antihistamine, originally used for allergic and vasomotor rhinitis, allergic conjunctivitis, urticaria and angioedema.
Allergic urticaria is a subtype of an already established indication (urticaria), so this is not a true repurposing target.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Recalcitrant atopic dermatitis |
| TxGNN Prediction Score | 0.9964 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 8; OTC monograph / unapproved listings: 22) |
| Number of FDA Applications | 8 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dexbrompheniramine as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL1200638 (dexbrompheniramine maleate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200638), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, dexbrompheniramine is a first-generation H1-antihistamine. Its efficacy in histamine-mediated allergic conditions is established, and mechanistically H1-receptor blockade may be applicable to allergic urticaria.

Urticaria is already among the drug's original indications, so allergic urticaria largely overlaps with existing use. Blocking H1 receptors counters the histamine-driven wheal and flare that characterise the condition. The support is indirect (class effect plus overlap with the original indication), not drug-specific clinical data.

### Other Predicted Indications

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|------|
| 3 | Recalcitrant atopic dermatitis | 0.9964 | L5 | Benefit limited to sedation reducing night-time itch; disease is driven by IL-4/IL-13/IL-31 pathways that H1 blockade does not address |
| 4 | IgE responsiveness, atopic | 0.9963 | L5 | A trait rather than a treatable disease; symptomatic relief only |
| 5 | Nasal cavity disease | 0.9934 | L5 | Broad category; mostly overlaps with labeled rhinitis uses |
| 6 | Acute laryngopharyngitis | 0.9933 | L5 | Usually infectious; no clear mechanism, and anticholinergic drying could worsen throat irritation |
| 7 | Pharyngitis | 0.9923 | L5 | Mostly viral or bacterial; any benefit would be indirect |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA011814 | DISOMER | SCHERING | Syrup; oral | Discontinued in Drugs@FDA |
| ANDA070770 | DISOBROM | SANDOZ | Tablet, extended release; oral | Discontinued in Drugs@FDA |
| ANDA078648 | DEXBROMPHENIRAMINE MALEATE AND PSEUDOEPHEDRINE SULFATE | AVANTHI INC | Tablet, extended release; oral | Discontinued in Drugs@FDA |
| ANDA089116 | BROMPHERIL | COPLEY PHARM | Tablet, extended release; oral | Discontinued in Drugs@FDA |
| ANDA089139 | RESPORAL | PIONEER PHARMS | Tablet, extended release; oral | Discontinued in Drugs@FDA |

Showing 5 of 30 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level cautions (knowledge graph, not label text)**: The knowledge graph links the drug to contraindication or caution signals in many conditions, including:
  - Cardiovascular: hypertension, hypotension, coronary artery disease, myocardial infarction, atherosclerosis, sudden cardiac arrest, heart conduction disease
  - Hepatic, renal and digestive: liver failure/disease, kidney disease, pancreatitis, gallbladder disease, peptic ulcer disease, inflammatory bowel disease
  - Endocrine: hypothyroidism/myxedema, diabetes mellitus, diabetic ketoacidosis
  - Neurological and other: epilepsy, benign prostatic hyperplasia, ocular hypertension, hemoglobinopathy, substance abuse/dependence, pyoureter
- **Drug Interactions**: 100 interactions were identified, and 20 are listed in the data. Two are **Major**: potassium citrate and potassium chloride. The rest are **Moderate**, mainly additive anticholinergic or CNS/GI effects with agents such as atropine, hyoscyamine, scopolamine, glycopyrronium, dicyclomine, trospium, propantheline, loperamide, diphenoxylate, eluxadoline, morphine, dronabinol, nabilone and metoclopramide.

The package insert warnings and contraindications were not available. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted indication is largely a subtype of an existing labeled use, so it offers little true repurposing value. There are no trials or publications, only the model score and class-level mechanistic reasoning.

<!-- review:begin us-lic-20261031-dexbrompheniramine-1 -->

> **Review correction (2026-10-31)**: Originally stated: "There are no trials or publications, only the model score and class-level mechanistic reasoning. The only US license is cancelled, and label safety data is missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-dexbrompheniramine-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (blocking for safety screening)
- Mechanism of action data
- Drug-specific clinical or literature evidence for allergic urticaria and cold urticaria
- Comparison against newer non-sedating antihistamines
- Route compatibility assessment

<!-- review:begin us-lic-20261201s-dexbrompheniramine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Comparison against newer non-sedating antihistamines, given the drug's cancelled US market status" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-dexbrompheniramine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and label safety data is missing" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “given cancelled status” → premise removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200638 (dexbrompheniramine maleate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200638) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

