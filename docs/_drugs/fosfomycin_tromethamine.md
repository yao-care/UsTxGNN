---
layout: default
title: Fosfomycin Tromethamine
parent: Model Prediction Only (L5)
nav_order: 827
evidence_level: L5
indication_count: 8
drugbank_id: DB00828
monitor_inn: "Fosfomycin"
predicted_indications: ["uterine inflammatory disease", "xanthogranulomatous pyelonephritis", "epiglottitis", "urogenital tuberculosis", "laryngitis", "polyclonal hyperviscosity syndrome", "hyperamylasemia", "pyelitis"]
last_modified_at: 2026-12-20
description: "Fosfomycin Tromethamine: predicted new indication Uterine inflammatory disease (evidence level L5). In the US: 9 FDA applications (8 active)"
---

# Fosfomycin Tromethamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Fosfomycin Tromethamine: Uterine inflammatory disease
{: .text-alpha }

## One-Sentence Summary

Fosfomycin trometamol is an antibacterial that inhibits an early step of bacterial cell wall synthesis. The TxGNN model predicts it may be useful for **uterine inflammatory disease**, but the data compiled for this report contain **2 clinical trials** (both broad pediatric pharmacokinetic studies, not specific to this disease) and **1 publication** (on a urinary tract condition), so no study directly supports this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Uterine inflammatory disease |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 9) |
| Authorization Number | 9 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for fosfomycin tromethamine: "CONTEPO is an antibacterial drug. […] Fosfomycin is an epoxide antibacterial drug that disrupts bacterial cell wall synthesis by covalently binding and inhibiting phosphoenolpyruvate transferase (MurA), thereby blocking the synthesis of peptidoglycan. Fosfomycin is bactericidal against Enterobacterales." ([DailyMed: Contepo (fosfomycin disodium) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=855574f2-39f8-43bc-a3d2-79dbb578cb94), label version 2025-11-04; accessed 2026-12-20.) Based on general pharmacology, fosfomycin blocks MurA (UDP-N-acetylglucosamine enolpyruvyl transferase), the first committed step of bacterial peptidoglycan synthesis. It reaches high concentrations in urine, which explains its use in urinary tract infections.

In principle, an antibacterial with broad activity could be relevant to bacterial infections of the genital tract. However, there is no direct evidence for uterine disease. The two registered trials are pediatric pharmacokinetic studies of many understudied drugs and are not indication-specific. The one article concerns cystitis linked to dienogest in women with endometriosis, which is a urinary tract condition rather than uterine inflammation. The high score therefore should be read as a model output, not as clinical support.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01431326](https://clinicaltrials.gov/study/NCT01431326) | N/A | Completed | 3520 | Pharmacokinetics of understudied drugs given to children as standard of care; not specific to uterine inflammatory disease |
| [NCT04278404](https://clinicaltrials.gov/study/NCT04278404) | N/A | Active, not recruiting | 5000 | Pharmacokinetics, pharmacodynamics and safety of understudied drugs in children; not indication-specific |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35653789](https://pubmed.ncbi.nlm.nih.gov/35653789/) | 2022 | Prospective controlled study | Journal of Obstetrics and Gynaecology | Dienogest-related cystitis in women with endometriosis after laparoscopic surgery; a urinary tract condition, indirect to this prediction |

## US Market Information

Nine US authorizations are recorded for this drug, eight valid and one cancelled. Approved indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA210426 | FOSFOMYCIN TROMETHAMINE | NOVITIUM PHARMA | For solution; oral | Valid |
| ANDA211881 | FOSFOMYCIN TROMETHAMINE | CIPLA | For solution; oral | Valid |
| ANDA212548 | FOSFOMYCIN TROMETHAMINE | XIROMED | For solution; oral | Valid |
| ANDA214554 | FOSFOMYCIN TROMETHAMINE | ALKEM LABS LTD | For solution; oral | Valid |
| ANDA216600 | FOSFOMYCIN TROMETHAMINE | AMNEAL | For solution; oral | Valid |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. No cited trial or publication studies fosfomycin in uterine inflammatory disease, so the evidence level is L5. Uterine infections often involve polymicrobial and anaerobic pathogens, and the plausibility of urinary-concentrated fosfomycin for them is unproven.

**To proceed, the following is needed:**
- Clinical or microbiological studies of fosfomycin in uterine or genital tract infection, including tissue penetration data
- Mechanism of action data confirmed from a drug database
- Safety information from the current package insert (warnings, contraindications, interactions)
- Approved indication text from the local licence records

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Contepo (fosfomycin disodium) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=855574f2-39f8-43bc-a3d2-79dbb578cb94) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

