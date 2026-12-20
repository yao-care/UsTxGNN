---
layout: default
title: Miconazole Nitrate
parent: Model Prediction Only (L5)
nav_order: 1056
evidence_level: L5
indication_count: 1
drugbank_id: DB01110
monitor_inn: "Miconazole"
predicted_indications: ["acne (disease)"]
last_modified_at: 2026-12-20
description: "Miconazole Nitrate: predicted new indication Acne (disease) (evidence level L5). In the US: 31 FDA applications (20 active), plus 202 OTC monograph/unapproved NDC listings"
---

# Miconazole Nitrate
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

## Miconazole Nitrate: Acne (disease)
{: .text-alpha }

## One-Sentence Summary

Miconazole nitrate is a long-established imidazole antifungal marketed in the United States mainly as topical and vaginal products. The TxGNN model predicts it may be useful for **acne (disease)**, but the data compiled for this report contain **no registered clinical trials** and **4 publications**, none of which is a controlled study in acne vulgaris.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acne (disease) |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 31; OTC monograph / unapproved listings: 202) |
| Authorization Number | 31 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of miconazole nitrate as: Cytochrome P450 51 inhibitor ([ChEMBL CHEMBL91 (miconazole): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL91), CC BY-SA 3.0; accessed 2026-12-20.) Based on general knowledge, miconazole is an imidazole antifungal that inhibits fungal ergosterol synthesis through blockade of lanosterol 14-alpha-demethylase (CYP51). It also shows activity against some Gram-positive bacteria.

Two plausible links to acne have been proposed. First, an in vitro study found that azole antifungals, which include imidazoles, are active against *Propionibacterium acnes* (*Cutibacterium acnes*), the bacterium implicated in acne vulgaris. Second, miconazole acts against *Malassezia* (*Pityrosporum*) yeasts, which cause a folliculitis that is often mistaken for acne. A review also describes anti-inflammatory effects of miconazole on skin, which might matter for inflammatory lesions.

These links are suggestive only. *Malassezia* folliculitis is a different condition from acne vulgaris, so results in that setting should not be assumed to carry over. The high TxGNN score is a computational output and does not replace clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15536660](https://pubmed.ncbi.nlm.nih.gov/15536660/) | 2004 | Clinical study (split-face) | Skin Research and Technology | Split-face clinical and bioinstrumental assessment in mild inflammatory catamenial acne, a small comparative study; the abstract available here does not report results |
| [8593718](https://pubmed.ncbi.nlm.nih.gov/8593718/) | 1995 | Clinical study | Clinical and Experimental Dermatology | 62 patients with *Pityrosporum* folliculitis, a condition often misdiagnosed as acne vulgaris; therapeutic trials were in this folliculitis, not in acne vulgaris |
| [20045949](https://pubmed.ncbi.nlm.nih.gov/20045949/) | 2010 | In vitro study | Biological & Pharmaceutical Bulletin | Azole antifungals tested against *P. acnes* isolates from acne vulgaris patients; laboratory susceptibility data only |
| [18627330](https://pubmed.ncbi.nlm.nih.gov/18627330/) | 2008 | Review | Expert Opinion on Pharmacotherapy | Review of the effects of miconazole on skin disorders, including anti-inflammatory actions |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA073507 | MICONAZOLE NITRATE | COSETTE PHARMS NC | Suppository; vaginal | Valid |
| ANDA073508 | MICONAZOLE NITRATE | ACTAVIS PHARMA | Suppository; vaginal | Valid |
| ANDA074164 | MICONAZOLE 7 | ENCUBE | Cream; vaginal | Valid |
| ANDA074444 | MICONAZOLE NITRATE | SUN PHARMA CANADA | Cream; vaginal | Valid |
| ANDA074760 | MICONAZOLE NITRATE | PERRIGO | Cream; vaginal | Valid |

Showing 5 of 233 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The list shows 5 of the 31 authorizations in the local data (20 currently valid, 11 cancelled).

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial and no controlled study in acne vulgaris is available. The literature consists of an in vitro susceptibility study, a review, a study in a different condition (*Malassezia* folliculitis) and one small split-face study in catamenial acne. The high TxGNN score is not enough to support moving forward.

**To proceed, the following is needed:**
- Controlled clinical data of miconazole in acne vulgaris, including the full results of the split-face study
- Mechanism-of-action data and package-insert warnings and contraindications
- Evidence separating any benefit in acne from *Malassezia* folliculitis
- A review of whether the available topical formulations suit acne-prone skin

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL91 (miconazole): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL91) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

