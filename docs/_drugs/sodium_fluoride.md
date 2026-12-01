---
layout: default
title: Sodium Fluoride
parent: Model Prediction Only (L5)
nav_order: 1170
evidence_level: L5
indication_count: 7
monitor_inn: "SODIUM FLUORIDE"
predicted_indications: ["epiglottitis", "urinary tract infection (disease)", "Ureaplasma urethritis", "gonococcal urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis", "laryngitis"]
last_modified_at: 2026-11-24
description: "Sodium Fluoride: predicted new indication Epiglottitis (evidence level L5). In the US: 1 FDA application (0 active), plus 1132 OTC monograph/unapproved NDC listings"
---

# Sodium Fluoride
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

## Sodium Fluoride: Epiglottitis
{: .text-alpha }

## One-Sentence Summary

Sodium fluoride is a fluoride salt, listed in the data compiled for this report under the original indication of vitamin deficiency disorder. It has been marketed in the US mainly as oral and dental products (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **epiglottitis**, but this rests on the model score alone: **0 clinical trials** and **0 publications** support this specific prediction.

<!-- review:begin us-lic-20261201m-sodium_fluoride-1 -->

> **Review correction (2026-12-01)**: Originally stated: "It is marketed in the US mainly as oral and dental products." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-sodium_fluoride-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottitis |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 0 of 1; OTC monograph / unapproved listings: 1132) |
| Number of FDA Applications | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for sodium fluoride: "Fluoride delivered from Clinpro 5000 inhibits the demineralization of sound teeth and enhances the remineralization (i.e., repair) of demineralized teeth. During tooth brushing, fluoride is taken up by teeth and dental plaque." ([DailyMed: Clinpro 5000 (sodium fluoride) prescribing information, Solventum US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a20d3cf0-2e1f-4191-971e-9e47936b4580), label version 2024-08-01; accessed 2026-11-19.) Sodium fluoride is best known as a topical and dietary dental-caries preventive. Its predicted relationship to vitamin deficiency disorder comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Epiglottitis is an acute airway infection, typically caused by *Haemophilus influenzae* type b or other bacteria. It is treated with systemic antibiotics and airway management. Nothing in the data compiled for this report shows an antibacterial or anti-inflammatory mechanism of sodium fluoride relevant to this condition. The very high score (0.999) is most likely a TxGNN model (deep learning) artifact, not a mechanistic signal.

The other top predictions show the same pattern. They are urinary tract infection, Ureaplasma urethritis, gonococcal urethritis, uterine inflammatory disease, xanthogranulomatous pyelonephritis and laryngitis. All score above 0.99, and none has clinical-trial evidence. Ureaplasma and gonococcal urethritis have identical scores, which may reflect similarities the TxGNN model (deep learning) learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for epiglottitis.

For the closely related prediction, laryngitis (rank 7), four papers were retrieved. None supports a therapeutic role, because they are keyword matches:

<!-- review:begin us-lic-20261105-sodium_fluoride-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All three US authorizations in the data are valid, and none carries approved indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-sodium_fluoride-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29245332](https://pubmed.ncbi.nlm.nih.gov/29245332/) | 2017 | Case report | Medicine | Elevated 18F-NaF uptake in the cricoid cartilage of a patient with laryngeal carcinoma (diagnostic imaging, not treatment) |
| [42721223](https://pubmed.ncbi.nlm.nih.gov/42721223/) | 2026 | Imaging study | Cartilage | [18F]NaF and [18F]FDG PET/CT used to assess calcification and glucose metabolism in thyroid cartilage with age |
| [24178785](https://pubmed.ncbi.nlm.nih.gov/24178785/) | 2013 | Animal toxicity study | Biol Trace Elem Res | High dietary fluorine suppressed intestinal development in broilers |
| [235491](https://pubmed.ncbi.nlm.nih.gov/235491/) | 1975 | In vitro | Infect Immun | Ammonium chloride blocked diphtheria toxin action in cultured cells (not directly about fluoride therapy) |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA020231 | COLGATE TOTAL | COLGATE PALMOLIVE | Paste; dental | Discontinued in Drugs@FDA |
| NDC 0126-0016 | PreviDent 5000 Dry Mouth | Colgate Oral Pharmaceuticals, Inc. | Gel, dentifrice | NDC listing, no FDA application (unapproved drug other) |
| NDC 0126-0032 | Colgate Phos-Flur Ortho Defense Alcohol Free Anticavity Mint Fluoride | Colgate Oral Pharmaceuticals, Inc. | Rinse | NDC listing, no FDA application (OTC monograph drug) |
| NDC 0126-0033 | PreviDent Alcohol Free | Colgate Oral Pharmaceuticals, Inc. | Mouthwash | NDC listing, no FDA application (unapproved drug other) |
| NDC 0126-0034 | Colgate Phos-Flur Ortho Defense Alcohol Free Anticavity Gushing Grape… | Colgate Oral Pharmaceuticals, Inc. | Rinse | NDC listing, no FDA application (OTC monograph drug) |

Showing 5 of 1133 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings, contraindications and drug interaction data were not available. No drug interactions were found in the interaction query.

- **Knowledge-graph contraindication signals** (these come from graph relationships, not label text): kidney disease, nephrolithiasis, nephrocalcinosis, acute urate nephropathy, hyperparathyroidism, osteitis fibrosa, hypercalcemia, phosphorus metabolism disease, sarcoidosis, pyoureter, constipation disorder, lytic metastatic bone lesion, and dental fluorosis.

Please refer to the package insert for authoritative safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials or relevant publications (Evidence Level L5). No plausible mechanism links sodium fluoride to epiglottitis, which is already managed with established antibiotic therapy.

<!-- review:begin us-lic-20261105-sodium_fluoride-2 -->

> **Review correction (2026-11-05)**: Originally stated: "No plausible mechanism links sodium fluoride to epiglottitis, which is already managed with established antibiotic therapy. The drug is marketed, with 3 valid US authorizations, and the safety package is incomplete." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-sodium_fluoride-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Any preclinical evidence of antibacterial or anti-inflammatory activity relevant to epiglottitis
- An assessment of route compatibility, since current products are dental or topical, while epiglottitis is an acute airway infection

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All three US authorizations in the data are valid, and none carries approved indication text" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-05 | Removed: "The drug is marketed, with 3 valid US authorizations, and the safety package is incomplete" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Clinpro 5000 (sodium fluoride) prescribing information, Solventum US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a20d3cf0-2e1f-4191-971e-9e47936b4580) |
| 2026-12-01 | “It is marketed in the US mainly as oral and dental products.” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

