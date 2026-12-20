---
layout: default
title: Ampicillin Trihydrate
parent: Model Prediction Only (L5)
nav_order: 342
evidence_level: L5
indication_count: 9
drugbank_id: DB00415
monitor_inn: "Ampicillin"
predicted_indications: ["laryngitis", "Ureaplasma urethritis", "chronic rhinosinusitis", "chronic ethmoidal sinusitis", "gingivitis", "paranasal sinus neoplasm (disease)", "bacterial arthritis", "conjunctivitis", "pericoronitis"]
last_modified_at: 2026-12-20
description: "Ampicillin Trihydrate: predicted new indication Laryngitis (evidence level L5). In the US: 57 FDA applications (29 active)"
---

# Ampicillin Trihydrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Ampicillin Trihydrate: Laryngitis
{: .text-alpha }

## One-Sentence Summary

Ampicillin trihydrate is a beta-lactam antibiotic that inhibits bacterial cell wall synthesis.
The TxGNN model predicts it may be useful for **laryngitis**, but **no clinical trials** are registered and the **19 publications** retrieved are indirect (case reports, historical reviews, veterinary and susceptibility studies), so the evidence for this specific use is weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Laryngitis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 29 of 57) |
| Authorization Number | 57 (active: 29) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ampicillin trihydrate: "Ampicillin is similar to penicillin in its bactericidal action against susceptible bacteria during the stage of active multiplication. It acts through the inhibition of cell wall biosynthesis that leads to the death of the bacteria." ([DailyMed: ampicillin prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4134cd79-c895-4e6e-b1d5-8e01c38bf2d1), label version 2026-07-27; accessed 2026-12-20.) Ampicillin belongs to the beta-lactam (aminopenicillin) class, which kills susceptible bacteria by blocking cell wall synthesis.

Mechanistically, bacterial infections of the larynx and supraglottis (epiglottitis, laryngeal abscess, deep neck infection) are plausible targets for such an antibiotic. However, most laryngitis is viral, where an antibacterial would not be expected to help. The retrieved literature does not show ampicillin-specific efficacy for laryngitis itself. It consists of case reports, historical reviews of epiglottitis, a veterinary series, and a retrospective study of perioperative antibiotic choice in laryngectomy. The high model score should therefore be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The retrieved papers relate to bacterial infections near the larynx, not to laryngitis treated with ampicillin in a controlled setting. A selection:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25944348](https://pubmed.ncbi.nlm.nih.gov/25944348/) | 2015 | Cohort | Otolaryngology–Head and Neck Surgery | Laryngectomy complications were associated with perioperative antibiotic choice (surgical site infection, wound dehiscence) |
| [3322611](https://pubmed.ncbi.nlm.nih.gov/3322611/) | 1987 | Cohort | Clinical Otolaryngology and Allied Sciences | 19 adult acute epiglottitis cases analysed for bacteriology and treatment principles |
| [35923122](https://pubmed.ncbi.nlm.nih.gov/35923122/) | 2023 | Case report/Review | Ann Otol Rhinol Laryngol | Spontaneous laryngeal abscess case in uncontrolled diabetes, with review of reported cases |
| [2603419](https://pubmed.ncbi.nlm.nih.gov/2603419/) | 1989 | Review | Western Journal of Medicine | 9 adults with acute epiglottitis; some intubated; initial misdiagnosis common |
| [3977063](https://pubmed.ncbi.nlm.nih.gov/3977063/) | 1985 | Review | Anaesthesia and Intensive Care | 161 children with epiglottitis; airway management and complications |
| [7010270](https://pubmed.ncbi.nlm.nih.gov/7010270/) | 1980 | Clinical series | Otolaryngology and Head and Neck Surgery | Pediatric epiglottitis with H. influenzae; ampicillin resistance in 18.7% of recent cases |
| [3290661](https://pubmed.ncbi.nlm.nih.gov/3290661/) | 1988 | Clinical series | Monatsschrift Kinderheilkunde | 27 children with epiglottitis; therapy changed as H. influenzae type b became ampicillin-resistant |
| [38145982](https://pubmed.ncbi.nlm.nih.gov/38145982/) | 2024 | Clinical study | Eur Arch Otorhinolaryngol | Microbiology and antibiotic selection in neck abscesses in diabetic patients |
| [41536375](https://pubmed.ncbi.nlm.nih.gov/41536375/) | 2025 | Case report | Cureus | Croup case in which the diagnosis had to be reconsidered |
| [35943934](https://pubmed.ncbi.nlm.nih.gov/35943934/) | 2022 | Veterinary case series | J Am Vet Med Assoc | Surgical treatment of deep neck infections in 19 dogs |

## US Market Information

The data compiled for this report list 57 US licences (ANDA and NDA records); the program-generated licence list covers all of them. Indication text is not recorded for these licences. Many are combination products with sulbactam, which do not describe how single-ingredient ampicillin is approved.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA061395 | AMPICILLIN SODIUM | SANDOZ | Injectable; injection | Valid |
| ANDA062719 | AMPICILLIN SODIUM | ACS DOBFAR SPA | Injectable; injection | Valid |
| ANDA062772 | AMPICILLIN SODIUM | HQ SPECLT PHARMA | Injectable; injection | Valid |
| ANDA062797 | AMPICILLIN SODIUM | ACS DOBFAR SPA | Injectable; injection | Valid |
| ANDA063142 | AMPICILLIN SODIUM | HQ SPECLT PHARMA | Injectable; injection | Valid |

Showing 5 of 57 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trials exist for this use, and no cited study directly evaluates ampicillin for laryngitis, so the evidence level is L5. The literature concerns related bacterial infections (epiglottitis, laryngeal abscess), and most laryngitis is viral, so a benefit from ampicillin is unproven.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Controlled clinical evidence showing ampicillin benefit in bacterial laryngitis, with a clear definition of the target population (bacterial versus viral)
- Consideration of local resistance patterns, such as ampicillin-resistant H. influenzae

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: ampicillin prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4134cd79-c895-4e6e-b1d5-8e01c38bf2d1) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

