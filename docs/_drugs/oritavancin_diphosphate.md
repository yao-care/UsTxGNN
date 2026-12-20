---
layout: default
title: Oritavancin Diphosphate
parent: Model Prediction Only (L5)
nav_order: 1145
evidence_level: L5
indication_count: 3
drugbank_id: DB04911
monitor_inn: "Oritavancin"
predicted_indications: ["Bacteroidaceae infectious disease", "ophthalmic herpes zoster", "Mycoplasma pneumoniae pneumonia"]
last_modified_at: 2026-12-20
description: "Oritavancin Diphosphate: predicted new indication Bacteroidaceae infectious disease (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Oritavancin Diphosphate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Oritavancin Diphosphate: Bacteroidaceae infectious disease
{: .text-alpha }

## One-Sentence Summary

Oritavancin diphosphate is an antibacterial lipoglycopeptide marketed in the United States.
The TxGNN model predicts it may be effective for **Bacteroidaceae infectious disease**, but **no clinical trials and no publications** were found to support this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bacteroidaceae infectious disease |
| TxGNN Prediction Score | 0.9948 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Authorization Number | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for oritavancin diphosphate: "Oritavancin is an antibacterial drug. […] Oritavancin has three mechanisms of action: (i) inhibition of the transglycosylation (polymerization) step of cell wall biosynthesis by binding to the stem peptide of peptidoglycan precursors; (ii) inhibition of the transpeptidation (crosslinking) step of cell wall biosynthesis by binding to the peptide bridging segments of the cell wall; and (iii) disruption of bacterial membrane integrity, leading to depolarization, permeabilization, and cell death. These multiple mechanisms contribute to the concentration-dependent bactericidal activity of oritavancin." ([DailyMed: Orbactiv (oritavancin) prescribing information, Melinta Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ff09a726-9f9b-4e30-b509-396781293220), label version 2026-09-15; accessed 2026-12-20.) Oritavancin is generally known as a lipoglycopeptide that inhibits bacterial cell wall synthesis and is active mainly against Gram-positive bacteria.

The predicted disease involves Bacteroidaceae, a family that includes Gram-negative anaerobes such as *Bacteroides* species. Glycopeptides generally have poor activity against Gram-negative organisms because they cannot readily cross the outer membrane. The high score (0.9948) is therefore a computational output only. It is not supported by the known mechanism, and the mechanistic link cannot be verified from the available data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA206334 | ORBACTIV | MELINTA THERAP | Powder; intravenous | Valid |
| NDA214155 | KIMYRSA | MELINTA THERAP | Powder; intravenous | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No warnings, contraindications or drug interaction records were available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications (Evidence Level L5). The known Gram-positive-focused mechanism of oritavancin conflicts with the Gram-negative anaerobic nature of the predicted target organisms, so the high score is not credible without further evidence.

**To proceed, the following is needed:**
- Mechanism of action data and the package insert warnings and contraindications
- In vitro susceptibility data of oritavancin against *Bacteroides* and related organisms
- Any preclinical or clinical studies directly addressing Bacteroidaceae infections

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Orbactiv (oritavancin) prescribing information, Melinta Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ff09a726-9f9b-4e30-b509-396781293220) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

