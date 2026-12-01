---
layout: default
title: Uric Acid
parent: Model Prediction Only (L5)
nav_order: 1277
evidence_level: L5
indication_count: 4
monitor_inn: "URIC ACID"
predicted_indications: ["rheumatoid arthritis", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "brachydactyly-syndactyly syndrome", "bronchitis"]
last_modified_at: 2026-11-24
description: "Uric Acid: predicted new indication Rheumatoid arthritis (evidence level L5). In the US: no FDA-approved application; 24 OTC monograph/unapproved NDC listings"
---

# Uric Acid
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Uric Acid: Rheumatoid arthritis
{: .text-alpha }

## One-Sentence Summary

Uric acid is an endogenous purine metabolite. The data compiled for this report contain no approved indication for it.
The TxGNN model predicts it may be relevant to **Rheumatoid Arthritis**, but the support is weak: **1 registered clinical trial** (which does not test uric acid) and **19 publications**, nearly all of which describe uric acid as a disease biomarker rather than as a treatment.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9968 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 24) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Uric acid is an endogenous end product of purine metabolism. The US entries on record include liquid products, and no approved indication is listed.

<!-- review:begin us-lic-20261201s-uric_acid-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only US authorization on record is a cancelled liquid product, and it lists no approved indication." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-uric_acid-1 -->

The literature links uric acid to rheumatoid arthritis (RA) as a marker or comorbidity factor, not as a therapy. Reported associations include cardiovascular risk, prognosis of RA-associated interstitial lung disease, skeletal muscle status, and allantoin levels. Oxidized urate can also form reactive electrophiles during inflammation. Elevated uric acid is generally regarded as pro-inflammatory, which argues against a therapeutic role.

The high TxGNN score most likely reflects network proximity between purine metabolism and inflammation pathways, not a plausible treatment mechanism. The prediction should therefore be treated as a computational hypothesis only.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT03194204](https://clinicaltrials.gov/study/NCT03194204) | NA | Completed | 160 | Doxycycline as combination therapy in RA. Uric acid is not an intervention, so this gives no direct evidence for the drug-indication pair. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37627564](https://pubmed.ncbi.nlm.nih.gov/37627564/) | 2023 | Systematic review / meta-analysis | Antioxidants (Basel) | Examines the association of circulating uric acid and allantoin with RA (biomarker association, not treatment) |
| [35110331](https://pubmed.ncbi.nlm.nih.gov/35110331/) | 2022 | Review (recommendations) | Ann Rheum Dis | EULAR cardiovascular risk management recommendations in rheumatic diseases, including gout |
| [21115462](https://pubmed.ncbi.nlm.nih.gov/21115462/) | 2011 | Review | Rheumatology (Oxford) | Uric acid and cardiovascular risk in RA |
| [39968300](https://pubmed.ncbi.nlm.nih.gov/39968300/) | 2025 | Review | Front Endocrinol | Mechanisms linking serum urate to musculoskeletal disorders, including RA |
| [40710524](https://pubmed.ncbi.nlm.nih.gov/40710524/) | 2025 | Review | Metabolites | Uric acid, colchicine, and cardiovascular risk in chronic inflammatory diseases such as gout and RA |
| [38699124](https://pubmed.ncbi.nlm.nih.gov/38699124/) | 2024 | Review | Cureus | Compares adenosine deaminase, CRP, and uric acid levels in RA patients versus those without arthritis |
| [37650291](https://pubmed.ncbi.nlm.nih.gov/37650291/) | 2024 | Cohort | Clin Exp Rheumatol | Association of serum uric acid with all-cause and cardiovascular mortality in RA |
| [40837562](https://pubmed.ncbi.nlm.nih.gov/40837562/) | 2025 | Cohort | Front Med | Serum uric acid as a predictor of prognosis in RA-associated interstitial lung disease |
| [35314903](https://pubmed.ncbi.nlm.nih.gov/35314903/) | 2022 | Observational | Inflammation | Serum uric acid as a diagnostic biomarker for RA-associated interstitial lung disease |
| [38026718](https://pubmed.ncbi.nlm.nih.gov/38026718/) | 2023 | Observational | Open Access Rheumatol | Association between serum uric acid and RA disease activity |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 63083-1547 | Uric Acid 1547 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 83027-0102 | Renal Health Formula | Nutritional Specialties, Inc. | Spray | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 63083-9307 | Uric Acid Combination 9307 | Professional Complementary Health Formulas | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 75053-0009 | Oxaltem | Nucleic Products, LLC | Liquid | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 75053-0012 | Oxaltem | Nucleic Products, LLC | Liquid | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found, and no knowledge-graph contraindications were identified.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a computational score alone. The only trial does not test uric acid, and the literature treats uric acid as a biomarker or risk factor in RA, often a pro-inflammatory one, not as a therapy.

<!-- review:begin us-lic-20261031-uric_acid-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The only trial does not test uric acid, and the literature treats uric acid as a biomarker or risk factor in RA, often a pro-inflammatory one, not as a therapy. The only US authorization is cancelled and has no recorded indication." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-uric_acid-1 -->

**To proceed, the following is needed:**
- Mechanism of action data, plus a plausible hypothesis for how administering uric acid could benefit RA
- Package insert warnings and contraindications
- Preclinical evidence of a therapeutic, not merely associative, effect in RA models
- Clarification of whether the prediction reflects a true therapeutic direction or an artifact of purine-metabolism network proximity

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US authorization is cancelled and has no recorded indication" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “only authorization, cancelled” → entries include liquid products | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

