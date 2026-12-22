---
layout: default
title: Mupirocin
parent: Model Prediction Only (L5)
nav_order: 945
drugbank_id: DB00410
evidence_level: L5
indication_count: 2
monitor_inn: "MUPIROCIN"
predicted_indications: ["pleural empyema (disease)", "punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-11-24
description: "Mupirocin: predicted new indication Pleural empyema (evidence level L5). Approved use: Impetigo, bullous impetigo"
---

# Mupirocin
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

## Mupirocin: From Impetigo to Pleural Empyema
{: .text-alpha }

## One-Sentence Summary

Mupirocin is a topical antibiotic originally used to treat impetigo and bullous impetigo.
The TxGNN model predicts it may be effective for **pleural empyema**,
but currently **0 clinical trials** and **0 publications** support this direction, so this is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Impetigo, bullous impetigo |
| Predicted New Indication | Pleural empyema |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 17) |
| Number of FDA Applications | 17 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for mupirocin: "Mupirocin is an RNA synthetase inhibitor antibacterial. […] Mupirocin inhibits bacterial protein synthesis by reversibly and specifically binding to bacterial isoleucyl-transfer RNA (tRNA) synthetase. Mupirocin is bactericidal at concentrations achieved by topical administration." ([DailyMed: Pirnuo (mupirocin) prescribing information, Glenmark Pharmaceuticals Inc., USA](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89c43f7b-1a88-45bf-a356-07518d4e7870), label version 2020-03-20; accessed 2026-11-19.) Based on known pharmacology, mupirocin inhibits bacterial isoleucyl-tRNA synthetase and is active against *Staphylococcus aureus* (including MRSA) and many streptococci. These organisms are common causes of pleural empyema, which gives a plausible antibacterial rationale linking the original skin infection indication to the predicted one.

However, the practical link is weak. Mupirocin is a topical agent with negligible systemic bioavailability because it is rapidly metabolized to inactive monic acid. It cannot reach therapeutic concentrations in the pleural space by either topical or systemic routes. Standard care for empyema (drainage plus systemic antibiotics) is well established, so the prediction has no realistic translational pathway.

The model's second-ranked prediction, punctate epithelial keratoconjunctivitis (score 0.9910), is also weak. That condition is often viral (e.g., adenovirus) or non-bacterial, and mupirocin has no antiviral activity. The commercial ointment is also not designed for ophthalmic use. Both predictions are at the L5 level and have been given a Hold recommendation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261106-mupirocin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All five authorizations are single-ingredient ointments and all are cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-mupirocin-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065085 | MUPIROCIN | TEVA | Ointment; topical | Valid |
| ANDA065123 | MUPIROCIN | PADAGIS ISRAEL | Ointment; topical | Valid |
| ANDA065170 | MUPIROCIN | SUN PHARMA CANADA | Ointment; topical | Valid |
| ANDA065192 | MUPIROCIN | FOUGERA PHARMS | Ointment; topical | Valid |
| ANDA090480 | MUPIROCIN | GLENMARK PHARMS | Ointment; topical | Valid |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level contraindication signal (knowledge graph, not label text)**: dermatitis.
- **Drug Interactions**: The interaction screen returned 100 potential interacting drugs, but none has a severity grading (all "Unknown"). Examples include calcitriol, clotrimazole, morphine, metformin, pantoprazole, omeprazole, vancomycin, prednisone, simvastatin and rosuvastatin. These entries should not be read as confirmed clinically significant interactions. Given mupirocin's minimal systemic absorption, their relevance is likely limited, but this has not been verified.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests solely on a model score, with no clinical trials or literature behind it. Mupirocin's topical-only exposure and rapid inactivation make therapeutic levels in the pleural space implausible, and effective standard treatment already exists.

<!-- review:begin us-lic-20261106-mupirocin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 5 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-mupirocin-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- Evidence that a clinically relevant pleural or ocular exposure can be achieved, which would likely require a new formulation or route
- Any preclinical or clinical data supporting activity in pleural empyema
- For the ocular prediction, confirmation of a bacterial etiology and an ophthalmic-suitable formulation

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All five authorizations are single-ingredient ointments and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 5 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Pirnuo (mupirocin) prescribing information, Glenmark Pharmaceuticals Inc., USA](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89c43f7b-1a88-45bf-a356-07518d4e7870) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

