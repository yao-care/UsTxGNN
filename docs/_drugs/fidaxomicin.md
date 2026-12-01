---
layout: default
title: Fidaxomicin
parent: Model Prediction Only (L5)
nav_order: 706
evidence_level: L5
indication_count: 9
monitor_inn: "FIDAXOMICIN"
predicted_indications: ["staphylococcal scalded skin syndrome", "bullous impetigo", "inhalational botulism", "impetigo", "toxin-mediated infectious botulism", "vulvovaginal candidiasis", "hordeolum", "staphylococcus aureus pneumonia", "punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-11-24
description: "Fidaxomicin: predicted new indication Staphylococcal scalded skin syndrome (evidence level L5). In the US: 7 FDA applications (7 active)"
---

# Fidaxomicin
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

## Fidaxomicin: Staphylococcal scalded skin syndrome
{: .text-alpha }

## One-Sentence Summary

Fidaxomicin is a narrow-spectrum macrolide antibiotic, originally used to treat *Clostridium difficile* colitis and related Clostridium infections.
The TxGNN model predicts it may be effective for **staphylococcal scalded skin syndrome**,
but **no clinical trials and no publications** currently support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Staphylococcal scalded skin syndrome |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 7) |
| Number of FDA Applications | 7 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for fidaxomicin: "Fidaxomicin is an antibacterial drug. […] Fidaxomicin is a fermentation product obtained from the Actinomycete Dactylosporangium aurantiacum. Fidaxomicin is a macrolide antibacterial drug that inhibits RNA synthesis by binding to RNA polymerases. Fidaxomicin is bactericidal against C. difficile in vitro, and demonstrates a post-antibiotic effect vs. C. difficile of 6-10 hrs." ([DailyMed: Dificid (fidaxomicin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd966338-c820-4270-b704-09ef75fa3ceb), label version 2024-10-16; accessed 2026-11-19.) Fidaxomicin is generally known as a narrow-spectrum macrolide that inhibits bacterial RNA polymerase. It is active mainly against Gram-positive bacteria, and in vitro it shows some activity against certain *Staphylococcus aureus* strains. That in vitro activity is the main reason the model links it to staphylococcal diseases.

The link to the new indication is weak, for the following reasons:

- Staphylococcal scalded skin syndrome is driven by exfoliative toxins and is normally treated with systemic anti-staphylococcal antibiotics.
- Fidaxomicin has minimal systemic absorption. It stays in the gut, which suits colitis but not a skin and bloodstream condition.

The other predictions follow a similar pattern, with scores of 0.9902 to 0.9970. They include bullous impetigo, impetigo, inhalational botulism, toxin-mediated infectious botulism, vulvovaginal candidiasis, hordeolum, *S. aureus* pneumonia and punctate epithelial keratoconjunctivitis. Each has the same problems: poor systemic exposure, no suitable formulation, or established standard therapy. Vulvovaginal candidiasis is likely a model artifact, because fidaxomicin has no known antifungal activity. For botulism, antibiotics do not neutralize preformed toxin. None of these predictions has trial support.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature is linked to the top-ranked prediction. The only publication linked to any predicted indication (*S. aureus* pneumonia, rank 8) is a general review and does not show fidaxomicin efficacy for that condition.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31634096](https://pubmed.ncbi.nlm.nih.gov/31634096/) | 2019 | Review | Journal of Hospital Medicine | Hospital medicine literature update. It notes vancomycin or fidaxomicin as first-line treatment for *C. difficile* infection, with no evidence for staphylococcal disease. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA208443 | FIDAXOMICIN | ACTAVIS LABS FL | Tablet; oral | Valid |
| ANDA219559 | FIDAXOMICIN | APOTEX | Tablet; oral | Valid |
| ANDA219737 | FIDAXOMICIN | HIKMA | Tablet; oral | Valid |
| ANDA220374 | FIDAXOMICIN | TORRENT | Tablet; oral | Valid |
| ANDA220465 | FIDAXOMICIN | SANDOZ | Tablet; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 79 interactions were recorded; the first 20 are summarized here.
  - **Major**: Vibrio cholerae CVD 103-HgR live vaccine. The live vaccine may be less effective when given with an antibiotic.
  - **Moderate**: alpelisib, apalutamide, binimetinib, picosulfuric acid.
  - **Minor**: nifedipine, amiodarone, brigatinib, cabozantinib, capmatinib, diltiazem, spironolactone, clarithromycin, verapamil, cyclosporine, daclatasvir, dronedarone, erythromycin, elagolix, ivacaftor.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score, but no trials or supporting publications back it. Fidaxomicin's minimal systemic absorption conflicts with the nature of staphylococcal scalded skin syndrome, a toxin-mediated systemic disease with effective standard treatments.

<!-- review:begin us-lic-20261106-fidaxomicin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, and all 5 of its 5 licenses are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fidaxomicin-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (the missing safety data blocks safety screening)
- Detailed mechanism-of-action data
- Preclinical evidence that fidaxomicin can reach effective concentrations at the site of infection, such as skin or blood
- A feasibility assessment of a topical or systemic formulation, since only oral forms exist
- A review of whether other candidates, such as toxin-independent *S. aureus* infections or intestinal botulism colonization, have a better mechanistic fit

<!-- review:begin us-lic-20261106-fidaxomicin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "A feasibility assessment of a topical or systemic formulation, since only oral forms exist / Clarification of the cancelled US market status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fidaxomicin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Clarification of the cancelled US market status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "and all 5 of its 5 licenses are valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dificid (fidaxomicin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd966338-c820-4270-b704-09ef75fa3ceb) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

