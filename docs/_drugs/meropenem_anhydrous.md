---
layout: default
title: Meropenem Anhydrous
parent: Model Prediction Only (L5)
nav_order: 1027
evidence_level: L5
indication_count: 7
drugbank_id: DB00760
monitor_inn: "Meropenem"
predicted_indications: ["bacterial arthritis", "epiglottitis", "laryngitis", "paratyphoid fever", "Lyme disease", "Ureaplasma urethritis", "gonococcal urethritis"]
last_modified_at: 2026-12-20
description: "Meropenem Anhydrous: predicted new indication Bacterial arthritis (evidence level L5). In the US: 17 FDA applications (13 active)"
---

# Meropenem Anhydrous
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Meropenem Anhydrous: Bacterial arthritis
{: .text-alpha }

## One-Sentence Summary

Meropenem is a broad-spectrum carbapenem antibiotic that blocks bacterial cell wall synthesis.
The TxGNN model predicts it may be useful for **bacterial arthritis**, with a score of 0.9992.
No clinical trials are registered for this use, and the **19 publications** retrieved are mostly case reports, reviews and laboratory studies, so the evidence is indirect.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bacterial arthritis |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 17) |
| Authorization Number | 17 (active: 13) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for meropenem anhydrous: "Meropenem is an antibacterial drug. […] The bactericidal activity of meropenem results from the inhibition of cell wall synthesis. Meropenem readily penetrates the cell wall of most gram-positive and gram-negative bacteria to bind penicillin-bindingprotein (PBP) targets." ([DailyMed: meropenem prescribing information, Savior Lifetec Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31dd2160-7dbd-51fa-e054-00144ff88e88), label version 2026-11-02; accessed 2026-12-20.) Based on general pharmacology, meropenem is a carbapenem that binds penicillin-binding proteins and inhibits bacterial cell wall synthesis. It is active against many gram-positive, gram-negative and anaerobic bacteria, including ESBL-producing Enterobacterales and *Burkholderia pseudomallei*.

These organisms can cause septic arthritis and osteoarticular infection, so an antibacterial rationale for bacterial arthritis is biologically plausible. The support is indirect, however. No trial specific to bacterial arthritis was found, and the approved indication text is not recorded in the local data, so the link between the drug's existing use and this new use cannot be assessed from the data.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The publications below are the most relevant items retrieved. None is a randomized trial of meropenem in bacterial arthritis.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35146367](https://pubmed.ncbi.nlm.nih.gov/35146367/) | 2021 | Retrospective cohort | Le infezioni in medicina | Characterizes patients with osteoarticular melioidosis, a rare bone and joint infection |
| [17433752](https://pubmed.ncbi.nlm.nih.gov/17433752/) | 2007 | Case report | Joint bone spine | Two immunocompromised adults with ESBL *Klebsiella pneumoniae* septic arthritis treated successfully with meropenem plus amikacin and arthroscopic washout |
| [39380073](https://pubmed.ncbi.nlm.nih.gov/39380073/) | 2024 | Case report | Journal of medical case reports | Disseminated melioidosis with septic arthritis, initially misdiagnosed as tuberculosis or other bacterial infection |
| [36678359](https://pubmed.ncbi.nlm.nih.gov/36678359/) | 2022 | Review | Pathogens | Compares antibiotic and phage therapy options for melioidosis |
| [11869242](https://pubmed.ncbi.nlm.nih.gov/11869242/) | 1997 | Review | Clinical microbiology and infection | Overview of sepsis therapy and definitions used in antibiotic trials |
| [36804370](https://pubmed.ncbi.nlm.nih.gov/36804370/) | 2023 | Review | International journal of antimicrobial agents | Off-label use versus formal recommendations of antibiotics for multidrug-resistant bacterial infections |
| [39681779](https://pubmed.ncbi.nlm.nih.gov/39681779/) | 2025 | Pharmacokinetic study | Clinical pharmacokinetics | Population pharmacokinetics of meropenem across the adult lifespan, with dosing regimens |
| [33857030](https://pubmed.ncbi.nlm.nih.gov/33857030/) | 2021 | In vitro study | Journal of Bone and Joint Surgery (Am) | Thermal stability and elution of amikacin, meropenem, minocycline and fosfomycin from bone cement |
| [38375100](https://pubmed.ncbi.nlm.nih.gov/38375100/) | 2024 | Case report | Infection and drug resistance | *Streptococcus suis* meningitis complicated by arthritis |
| [31484017](https://pubmed.ncbi.nlm.nih.gov/31484017/) | 2019 | Case report | Il Giornale di chirurgia | Sternoclavicular septic arthritis treated conservatively |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091404 | MEROPENEM | ACS DOBFAR | Injectable; injection | Valid |
| ANDA204139 | MEROPENEM | ACS DOBFAR SPA | Injectable; injection | Valid |
| ANDA205835 | MEROPENEM | EUGIA PHARMA | Injectable; injection | Valid |
| ANDA205883 | MEROPENEM | AMNEAL PHARMS | Injectable; injection | Valid |
| ANDA206086 | MEROPENEM | SAVIOR LIFETEC CORP | Injectable; injection | Valid |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The local data list 17 licences, of which 12 are valid single-ingredient licences, 1 is a valid combination product licence, and 4 are cancelled.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The biological rationale is reasonable, and a few case reports describe meropenem used in septic arthritis caused by resistant organisms. No clinical trial or study directly addresses bacterial arthritis, so the evidence for this specific use is weak despite the high prediction score.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for safety screening
- Mechanism of action data
- Studies of meropenem in bone and joint infection, including joint penetration data and comparison with standard agents
- A defined role for meropenem, for example as a reserve agent for resistant organisms, consistent with antimicrobial stewardship

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: meropenem prescribing information, Savior Lifetec Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31dd2160-7dbd-51fa-e054-00144ff88e88) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

