---
layout: default
title: Tripelennamine
parent: Model Prediction Only (L5)
nav_order: 1265
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "TRIPELENNAMINE"
predicted_indications: ["nasal cavity disease", "recalcitrant atopic dermatitis"]
description: "Tripelennamine: predicted new indication Nasal cavity disease (evidence level L5). In the US: 14 FDA applications (0 active), plus 3 OTC monograph/unapproved NDC listings"
---

# Tripelennamine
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

## Tripelennamine: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Tripelennamine is a first-generation H1 antihistamine, originally used for allergic and vasomotor rhinitis, urticaria, angioedema, conjunctivitis, pharyngitis, and the common cold.
Currently there are **0 clinical trials** and **1 publication** (a 1954 clinical experience report on a combination preparation) supporting this direction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 14; OTC monograph / unapproved listings: 3) |
| Number of FDA Applications | 14 (active: 0) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of tripelennamine as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL1200769 (tripelennamine citrate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200769), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, tripelennamine is a first-generation H1 antihistamine. It blocks H1 receptors, which reduces histamine-mediated wheal and flare in the skin.

Urticaria is already among the drug's original indications. Allergic urticaria is a subtype of that labeled condition, so the mechanistic link is strong. The high TxGNN score most likely reflects this overlap, so the prediction should not be read as discovery of a truly new use.

Other predictions from the model are weaker:
- However, no drug-specific evidence exists, and current guidelines prefer second-generation non-sedating antihistamines.
- **Nasal cavity disease** (0.9959): the term is too broad, and it partly restates the existing rhinitis indications.
- Any benefit would be symptomatic relief, for example from anticholinergic drying effects.
- **Recalcitrant atopic dermatitis** (0.9911): histamine is not the main driver of this disease, so the mechanistic link is weak.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [13195608](https://pubmed.ncbi.nlm.nih.gov/13195608/) | 1954 | Clinical experience report | Schweizerische medizinische Wochenschrift | Experience with a new antiallergic combination preparation. No abstract is available, and the relevance has not been reviewed. |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA080713 | TRIPELENNAMINE HYDROCHLORIDE | WATSON LABS | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA080744 | TRIPELENNAMINE HYDROCHLORIDE | BARR | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA080785 | TRIPELENNAMINE HYDROCHLORIDE | IMPAX LABS | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA080790 | TRIPELENNAMINE HYDROCHLORIDE | WATSON LABS | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA083037 | TRIPELENNAMINE HYDROCHLORIDE | ANABOLIC | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Disease contraindications from the knowledge graph** (not label text): hypertension and hypertensive disorders, peptic ulcer disease, benign prostatic hyperplasia, ocular hypertension, angle-closure (closed-angle) glaucoma, hyperthyroidism (including Graves disease and thyrotoxicosis), and bladder neck obstruction. These are consistent with the anticholinergic and sympathomimetic-type cautions of first-generation antihistamines.
- **Drug Interactions**: 100 interactions were found. The listed ones are mainly Moderate.
  - **Major**: potassium citrate and potassium chloride.
  - **Moderate**, anticholinergics (additive effects): atropine, hyoscyamine, scopolamine, glycopyrronium, dicyclomine, trospium, propantheline, methscopolamine, mepenzolate, clidinium.
  - **Moderate**, others: opioids and related drugs (morphine, opium, loperamide, eluxadoline), cannabinoids (dronabinol, nabilone), and metoclopramide.

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for the full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no registered clinical trials and only a 1954 report with no abstract. As a result, the repurposing value is limited.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications. This is a blocking gap for safety screening.
- Mechanism of action data, for example from DrugBank.
- Drug-specific clinical evidence for allergic urticaria or cold urticaria, with comparison against second-generation antihistamines.
- A decision on the target indication, since the current ones overlap with existing uses or have a weak mechanistic link (nasal cavity disease, atopic dermatitis).
- A route and formulation plan (the US products and their current status are shown in the Quick Overview and in the table under US Market Information).

<!-- review:begin us-lic-20261201s-tripelennamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "A route and formulation plan, since the only past products were a topical cream and an oral liquid and are now cancelled." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-tripelennamine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “only cream and liquid, now cancelled” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200769 (tripelennamine citrate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200769) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

